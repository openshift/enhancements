---
title: multi-secret-global-pull-configuration
authors:
  - "@Chandan9112"
reviewers:
  - "@QiWang19"
  - "@haircommander"
approvers:
  - "@haircommander"
api-approvers:
  - "@everettraven"
creation-date: 2026-09-29
last-updated: 2026-12-08
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-3353
  - https://redhat.atlassian.net/browse/OCPNODE-4708
see-also:
  - "/enhancements/node-pull-credentials/pull-credentials.md"
---

# Multi-Secret Global Pull Configuration

## Summary

OpenShift manages global container registry credentials through a single Secret, `openshift-config/pull-secret`. Administrators must download, decode, and hand-edit this file to add a registry, risking corruption of installer-provided credentials and breaking GitOps workflows. This proposal introduces a new cluster-scoped CRD, `GlobalPullCredential` (`config.openshift.io/v1alpha1`), that provides a structured, declarative API for adding registry credentials. Each instance represents exactly one registry hostname with structured, base64-encoded `username` and `password` fields. Duplicate hostnames across `GlobalPullCredential` instances are rejected at admission on a best-effort basis, and any duplicates that race past admission are resolved deterministically by the controller. A controller in MCO's `machine-config-controller` watches all `GlobalPullCredential` instances, merges their auth entries with the existing `pull-secret`, and writes the merged result to a persistent controller-owned Secret `openshift-config/pull-secret-merged`. The original `pull-secret` is never modified and always serves as the baseline. When the feature gate is enabled, `pull-secret-merged` is always present — it reflects the merged content when CRs exist, or a copy of `pull-secret` when no CRs are active. Existing consumers (MCO template controller, `cluster-image-registry-operator`, and the build controller's pull-secret copy) prefer `pull-secret-merged` while the feature gate is enabled; whenever the gate is disabled they read `pull-secret`.

## Motivation

Enterprise and GitOps-managed clusters need to add or revoke registry credentials independently, without a single shared file forcing every change through one risky manual edit. A bad edit today can wipe Red Hat baseline credentials and degrade the whole cluster.

### User Stories

As a cluster administrator, I want to add credentials for a new private registry by creating a `GlobalPullCredential` resource, so that I never have to hand-edit `pull-secret`.

As a GitOps/SRE engineer, I want to manage registry credentials declaratively as independent cluster-scoped objects, so that one bad change does not affect unrelated registries.

As a cluster administrator, I want immediate feedback when I create an invalid pull credential, so that I don't have to search controller logs to discover problems.

### Goals

- Eliminate manual edits to `pull-secret` for adding modular registry credentials.
- Provide a structured, cluster-scoped API (`GlobalPullCredential`) with admission-time validation.
- Deterministic merge: cross-CR hostname uniqueness is enforced at admission on a best-effort basis, and duplicate races are resolved deterministically by the controller.
- Safe create/update/delete lifecycle for `GlobalPullCredential` instances.
- Malformed input never overwrites a working effective configuration (last-known-good).
- Original `pull-secret` is never modified by the controller; merged output is a separate Secret.

### Non-Goals

- Namespace-scoped `imagePullSecrets` / pod-level credential injection.
- External vault integration (Vault, CyberArk).
- Automated migration off the existing manual-edit workflow.
- Console UI components (status contract only).
- Replacing HyperShift's existing `kube-system/additional-pull-secret` sync model.
- Deprecating the existing `openshift-config/pull-secret` in this release. Long-term, controllers may read `GlobalPullCredential` directly, potentially eliminating the intermediate Secret; that is out of scope for this proposal.
- Supporting path-scoped auth keys (for example `registry.example.com/team-a`) or wildcard keys (for example `*.example.com`) in `v1alpha1`. Docker config.json and the kubelet keyring honor these forms; credentials that need them stay in `pull-secret` for now.

## Proposal

### Workflow Description

1. An administrator creates a `GlobalPullCredential` cluster-scoped resource specifying a single registry hostname and base64-encoded username and password.
2. Admission rejects the resource before any controller acts on it. The CRD schema rejects a malformed object (missing hostname or auth, invalid base64, an invalid hostname or port, or a decoded username containing a colon). A validating admission plugin rejects a create or update whose `spec.hostname` is already claimed by another `GlobalPullCredential`.
3. The merge controller (inside MCO's `machine-config-controller`) watches all `GlobalPullCredential` instances and `openshift-config/pull-secret`. On any create, update, or delete it reads the current `openshift-config/pull-secret` as the baseline and lists all `GlobalPullCredential` instances.
4. Baseline (original `pull-secret` content) always wins for a given registry hostname. A CR whose hostname overlaps with the baseline is stored, but its credential is not merged, and the overlap is reported in the CR's status. Overlap with `pull-secret` is not an admission failure.
5. The merged result is written to the persistent controller-owned Secret `openshift-config/pull-secret-merged`. The original `pull-secret` is never modified.
6. Consumers (MCO template controller, `cluster-image-registry-operator`, and the build controller's pull-secret copy) prefer `pull-secret-merged` while the feature gate is enabled — it contains the merged output when CRs exist, or a copy of `pull-secret` when no CRs are active. Whenever the gate is disabled, on the same version or during version skew, they read `pull-secret` directly.

```mermaid
flowchart TD
    A[Create CR] --> V{Admission}
    V -->|valid| C[Merge Controller]
    V -->|invalid or duplicate hostname| R[Rejected]
    PS[pull-secret] --> C
    C --> PM[pull-secret-merged]
    PM --> MCO[MCO Template]
    PM --> IR[Registry Operator]
```

### API Extensions

This proposal introduces one new CRD:

**`GlobalPullCredential`** — a cluster-scoped resource in the `config.openshift.io` API group.

```go
// GlobalPullCredential is a cluster-scoped resource for declaring a single
// registry credential to merge into the cluster pull configuration. Each
// instance represents exactly one registry hostname.
// +genclient
// +genclient:nonNamespaced
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
// +kubebuilder:subresource:status
// +openshift:compatibility-gen:level=4
type GlobalPullCredential struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    // +required
    Spec GlobalPullCredentialSpec `json:"spec"`
    // +optional
    Status GlobalPullCredentialStatus `json:"status,omitempty"`
}

type GlobalPullCredentialSpec struct {
    // hostname is the registry host that this credential applies to, for
    // example "quay.io" or "registry.example.com:5000". Each hostname may
    // only be claimed by one GlobalPullCredential instance across the cluster.
    // The value must be a lowercase DNS hostname of one or more labels
    // separated by dots, with an optional numeric port in the range 1 to 65535.
    // +required
    // +kubebuilder:validation:MinLength=1
    // +kubebuilder:validation:MaxLength=259
    // +kubebuilder:validation:XValidation:rule="!self.contains('://')",message="hostname must not include a scheme (e.g. http://)"
    // +kubebuilder:validation:XValidation:rule="self.split(':')[0].matches('^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\\\\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)*$')",message="hostname must start and end with a lowercase alphanumeric character, and must only contain lowercase alphanumeric characters, '-' or '.'"
    // +kubebuilder:validation:XValidation:rule="!self.contains(':') || self.contains('://') || (self.split(':').size() == 2 && self.split(':')[1].matches('^[0-9]{1,5}$') && int(self.split(':')[1]) >= 1 && int(self.split(':')[1]) <= 65535)",message="port must be between 1 and 65535"
    Hostname string `json:"hostname"`

    // auth holds the registry credential for this hostname.
    // +required
    Auth RegistryAuth `json:"auth"`
}

// RegistryAuth holds the base64-encoded username and password for a single registry.
// The controller decodes these fields and constructs the Docker config.json auth
// value base64("username:password") at reconcile time.
type RegistryAuth struct {
    // username is the base64-encoded UTF-8 registry username. Its decoded value
    // must not contain a colon. The encoded value is at most 684 characters
    // (513 decoded bytes).
    // +required
    // +kubebuilder:validation:MinLength=1
    // +kubebuilder:validation:MaxLength=684
    // +kubebuilder:validation:XValidation:rule="!string(self).contains(':')",message="decoded username must not contain a colon"
    Username []byte `json:"username"`

    // password is the base64-encoded registry password or token. The encoded
    // value is at most 684 characters (513 decoded bytes).
    // +required
    // +kubebuilder:validation:MinLength=1
    // +kubebuilder:validation:MaxLength=684
    Password []byte `json:"password"`
}

// +kubebuilder:validation:MinProperties=1
type GlobalPullCredentialStatus struct {
    // conditions represent the latest available observations of this resource's
    // state. The known condition type is "Applied".
    // +optional
    // +kubebuilder:validation:MinItems=1
    // +kubebuilder:validation:MaxItems=1
    // +listType=map
    // +listMapKey=type
    // +patchStrategy=merge
    // +patchMergeKey=type
    Conditions []metav1.Condition `json:"conditions,omitempty" patchStrategy:"merge" patchMergeKey:"type"`
}
```

Example `GlobalPullCredential` instances (one per registry):

```yaml
apiVersion: config.openshift.io/v1alpha1
kind: GlobalPullCredential
metadata:
  name: team-a-quay
spec:
  hostname: quay.io
  auth:
    username: dXNlcg==
    password: cGFzcw==
---
apiVersion: config.openshift.io/v1alpha1
kind: GlobalPullCredential
metadata:
  name: team-a-example-registry
spec:
  hostname: registry.example.com:5000
  auth:
    username: cm9ib3Q=
    password: czNjcmV0LXRva2Vu
```

The two auth fields are base64-encoded independently. A colon is forbidden only in the decoded username; it remains valid in the decoded password.

The CRD schema enforces at admission time:

- `spec.hostname` is required (non-empty, lowercase DNS hostname with an optional port in the range 1 to 65535, max 259 characters — 253 for the hostname plus an optional `:port`). A scheme such as `http://` must not be included; such values are rejected with a scheme-specific error and the port validation does not run for them.
- `spec.auth.username` is required, valid base64 that decodes to non-empty UTF-8, and at most 684 encoded characters (513 decoded bytes). A CEL rule rejects a decoded username that contains a colon, preventing an ambiguous `username:password` value when MCO constructs Docker auth.
- `spec.auth.password` is required, valid base64, non-empty, and at most 684 encoded characters (513 decoded bytes).

Cross-CR hostname uniqueness is enforced on a best-effort basis by a validating admission plugin, because the CRD schema cannot compare sibling objects. A create, or an update that changes `spec.hostname`, is rejected when another `GlobalPullCredential` already claims that exact hostname; the object being updated is ignored.
Because a List-then-admit check cannot be atomic — two concurrent creates for the same hostname can both be stored — the merge controller additionally resolves any duplicates that slip through deterministically: the CR with the lexicographically first name wins and the loser reports `Applied=False` with `reason=DuplicateHostname`. A hostname that already exists in `pull-secret` is not rejected.

Because schema and admission validation complete before the controller acts, a stored `GlobalPullCredential` has distinct, structurally valid fields. MCO decodes the username and password, constructs the Docker config.json `auth` value `base64("username:password")`, and writes it into the merged output Secret.

**Status conditions:** The controller sets `Applied` on each `GlobalPullCredential` instance:

- `Applied=True`: The CR's credential was successfully included in `pull-secret-merged`.
- `Applied=False`, `reason=BaselinePrecedence`: The CR's hostname overlaps with the baseline `pull-secret`, so the CR's credential is not merged and the baseline credential is used instead.
- `Applied=False`, `reason=DuplicateHostname`: Another `GlobalPullCredential` with a lexicographically smaller name claims the same hostname (possible when concurrent creates race past admission); that CR's credential is used instead.

The `GlobalPullCredential` CRD is gated behind the `MultiSecretGlobalPullConfig` feature gate. The CRD is only included in the cluster payload when a feature set that enables the gate is active; when the gate is disabled the CRD is not installed and the controller does not run.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Where the merge controller runs in Hosted Control Planes and how it aligns with HyperShift's `kube-system/additional-pull-secret` model is not defined in this proposal. The CRD and controller are designed for standalone clusters; HyperShift integration is deferred to a follow-up enhancement if needed.

#### Standalone Clusters

Primary topology. `GlobalPullCredential` instances are merged with `openshift-config/pull-secret` content and the result is written to the persistent `openshift-config/pull-secret-merged` by the controller inside `machine-config-controller`. Consumers read from `pull-secret-merged` when the feature gate is enabled.

#### Single-node Deployments or MicroShift

SNO uses the same control-plane reconcile path as multi-node. MicroShift is out of scope for MVP.

#### OpenShift Kubernetes Engine

Uses the same global pull-secret model as standalone OCP; no OKE-specific exclusion identified for MVP.

### Implementation Details/Notes/Constraints

The merge controller runs inside `machine-config-controller` as a new reconcile loop. Cross-CR hostname uniqueness is enforced by a validating admission plugin in `openshift/kubernetes` under `openshift-kube-apiserver/admission/customresourcevalidation`; the decoded username colon check is enforced by the CRD schema (CEL).
The Node team owns the CRD definition, that admission plugin, merge logic, and controller correctness; the MCO team owns propagation of merged content to nodes and consumer coordination.

The controller watches all `GlobalPullCredential` cluster-scoped instances and `openshift-config/pull-secret`. On any change it runs the reconcile described below.

**Separate rendered Secret:**

The controller writes the merged output to a **persistent** Secret `openshift-config/pull-secret-merged` of type `kubernetes.io/dockerconfigjson`, labeled `machineconfiguration.openshift.io/managed-by: global-pull-credential-controller` to indicate controller ownership. The original `openshift-config/pull-secret` is **never modified** — it always serves as the baseline. This design eliminates the baseline persistence problem entirely: because `pull-secret` is never written to, the controller can always read the true installer/administrator-provided credentials fresh on every reconcile. There is no need for an annotation, snapshot, or any other baseline storage mechanism.

When the feature gate is enabled, `pull-secret-merged` is **always present**. When `GlobalPullCredential` instances exist, it contains the merged output. When all `GlobalPullCredential` instances are deleted, the controller updates `pull-secret-merged` to be a copy of `pull-secret` — it is not deleted. This persistent design ensures consumers always have a single, reliable source of truth without fallback logic when the feature gate is active.

Direct edits to `pull-secret-merged` are not supported — the controller overwrites this Secret on every reconcile, and any manual changes will be silently lost. The controller uses server-side apply with a dedicated field manager to establish ownership over `pull-secret-merged`, providing Kubernetes-native conflict detection. The `managed-by` label provides additional informational signaling. Users should create or update `GlobalPullCredential` resources instead.

**Consumer coordination:**

The following consumers must prefer `pull-secret-merged` while the feature gate is enabled, falling back to `pull-secret` otherwise:

- **MCO template controller** (`machine-config-operator` `pkg/controller/template/template_controller.go`): Reads `openshift-config/pull-secret` to render node pull configuration. Must be updated to prefer `pull-secret-merged` while the gate is enabled.
- **`cluster-image-registry-operator`**: Copies `pull-secret` by name into `openshift-image-registry/installation-pull-secrets`. Must be updated to prefer `pull-secret-merged` while the gate is enabled.
- **MCO build controller pull-secret copy**: `reconcileGlobalPullSecretCopy` copies `pull-secret` to `openshift-machine-config-operator/global-pull-secret-copy` for build base-image pulls, and the build system context reads `openshift-config/pull-secret`.
  Both must be updated to prefer `pull-secret-merged` while the gate is enabled, so registries added through a `GlobalPullCredential` also work for build base images.

This consumer coordination is within scope of this proposal. These changes are small (prefer `pull-secret-merged` while the gate is enabled, fall back to `pull-secret`).
Because `pull-secret-merged` is persistent when the feature gate is enabled, consumers always have a single source of truth and do not need fallback logic during normal operation. The fallback to `pull-secret` exists for version skew during upgrades and for whenever the feature gate is disabled; it may be removed post-GA.

**Reconcile algorithm:**

1. Read `openshift-config/pull-secret` as the baseline (always fresh, never cached).
2. List all `GlobalPullCredential` instances. If none exist, write `pull-secret-merged` as a copy of `pull-secret` (persistent Secret) and return.
3. Field-level validation is already enforced at admission, so every stored CR is structurally valid. The admission plugin rejects duplicate hostnames on a best-effort basis, but a List-then-admit check cannot be atomic, so the controller does not assume uniqueness.
4. Build the effective `auths` map starting from the baseline `auths` entries (read-only, never overridden). Then iterate the CRs in name order. For each CR's hostname:
   - If the hostname exists in the baseline, **skip** — baseline always wins. Set `Applied=False` with `reason=BaselinePrecedence` and a message noting that the baseline credential is used.
   - If a CR with a smaller name already claimed this hostname in this pass, **skip**. Set `Applied=False` with `reason=DuplicateHostname` and a message naming the CR that won.
   - Otherwise, decode the CR username and password, construct the Docker config.json `auth` value (`base64("username:password")`), add it to the effective map, and set `Applied=True`.
5. Preserve any non-`auths` top-level keys from the baseline (e.g. `HttpHeaders`).
6. Serialize the complete output as canonical JSON with stable ordering for all object keys and stable whitespace, to guarantee byte-identical output for equivalent inputs.
7. Write to `openshift-config/pull-secret-merged` only if the serialized content differs from the current value.

**Example:** an installed cluster's `pull-secret` baseline contains `registry.redhat.io` and `quay.io`. CR `team-a-ghcr` (hostname: `ghcr.io`) and CR `team-a-internal` (hostname: `private-registry.example.com:5000`) are created; the controller adds both to the merged map and sets both CRs `Applied=True`.
A CR for `quay.io` is stored but set to `Applied=False`, `reason=BaselinePrecedence`, because the baseline credential wins. To manage such a credential through a CR, an administrator creates the CR first — it reports `BaselinePrecedence` while the baseline entry wins — and then removes the entry from `pull-secret`.
The hostname is never without a credential, and the merged output only changes if the baseline entry carried extra fields such as an email, so nodes see at most one re-render.
A second CR for `ghcr.io` is rejected at admission while `team-a-ghcr` exists; if two creates for the same hostname race past admission, the lexicographically first CR name is merged and the other reports `Applied=False` with `reason=DuplicateHostname`. If all CRs are deleted, `pull-secret-merged` is updated to a copy of `pull-secret`.

When the feature gate is **off**, the controller does not start — no watching, no merging, no writing. The CRD is only included in the payload for feature sets that enable the gate, so with the gate off the API is not served on the cluster. Consumers check the gate before preferring `pull-secret-merged`, so with the gate off they read `pull-secret` and the modular credentials are not served.

**MCO node update behavior:** Today, the MCO operator sets `ControllerConfig.Spec.PullSecret` to reference `openshift-config/pull-secret`, and the template controller reads that Secret to render `/var/lib/kubelet/config.json` into a `MachineConfig`. This reference is not changed by this feature.
Instead, the template controller is updated to check for `openshift-config/pull-secret-merged` first while the gate is enabled — if it exists, use its content; otherwise fall back to `pull-secret`.
The template controller's secret event filter watches `pull-secret-merged` directly and enqueues a re-render on changes to it, so re-renders do not depend on `ControllerConfig.Spec.PullSecret` pointing at the merged Secret.
When `pull-secret-merged` is created or updated, the template controller re-renders the `MachineConfig` and MCD applies it as a **non-reboot** update — nodes pick up the new credentials without a drain or reboot cycle.

### Risks and Mitigations

- **Sensitive data in a CRD:** `GlobalPullCredential` stores registry credentials (username and password) in spec fields rather than a Kubernetes Secret. The fields are `[]byte` values and therefore serialize as base64, but base64 is encoding rather than encryption; the controller decodes them and constructs the Docker config.json auth value at reconcile time. By default, only cluster-admins have access to new CRDs. The etcd encryption controller must be updated to include `GlobalPullCredential` in its encrypted resources list, ensuring credentials are protected at rest without requiring manual administrator action. The API is documented as security-sensitive. RBAC must be configured carefully if non-admin access is ever granted.
- **Support bundle exposure:** `GlobalPullCredential` resources are collected by must-gather and contain base64-encoded credentials (the same exposure exists for `pull-secret` today). A must-gather redaction for this resource is tracked as a follow-up.
- **Consumer coordination:** MCO template controller, `cluster-image-registry-operator`, and the MCO build controller pull-secret copy must be updated to prefer `pull-secret-merged`. These changes are small (prefer new Secret while the gate is enabled, fall back to original). Until all consumers are updated, the merged credentials are not propagated to that consumer.
  The fallback-to-`pull-secret` path exists for version skew during upgrades and for whenever the feature gate is disabled; during normal operation with the gate enabled `pull-secret-merged` is always present.
- **Controller-vs-manual-edit isolation:** The controller never modifies `pull-secret`. Administrators can continue editing `pull-secret` via `oc` at any time; those changes are picked up on the next reconcile and included in the merged output. There is no mutual exclusivity between manual edits and CR-based credentials.
- **Ownership boundary:** The Node team owns the CRD, merge logic, validation, and controller correctness. The MCO team owns ensuring that merged content is propagated to nodes and that consumer coordination changes land.
- **Blast-radius shift:** A controller defect can affect cluster-wide pulls; mitigations include admission-time validation, last-known-good retention on `pull-secret-merged`, and disabling the feature gate.

### Drawbacks

- Introduces a new cluster-scoped CRD and a new Secret (`pull-secret-merged`), adding API surface and operational complexity.
- Registry credentials in a CRD rather than a Secret may be perceived as less secure, though access control is equivalent (cluster-admin by default) and the credentials use the same username/password pairing as Docker config.json and the existing `pull-secret`.
- Requires coordinated changes in MCO template controller and `cluster-image-registry-operator` to read from the new Secret.

## Alternatives (Not Implemented)

### Labeled Secrets (original proposal)

The original design used labeled `kubernetes.io/dockerconfigjson` Secrets in `openshift-config` as modular inputs, with a controller merging them into `pull-secret` in place. This required no new CRD.

This was rejected based on arch and API review feedback during the enhancement review process:

- **No admission-time validation:** Invalid Secrets would only manifest as controller logs or events — opaque to administrators and easy to miss.
- **Baseline persistence problem:** Merging into `pull-secret` in place required the controller to capture and persist a baseline snapshot of the original content. On controller restart, if the snapshot was lost, the already-merged `pull-secret` would be incorrectly treated as baseline, permanently baking in stale modular entries.
- **History loss:** If a contributing Secret was deleted after merge and before the baseline could be reconstructed, the controller could not distinguish which entries came from modular Secrets vs the original installer credentials.

A structured CRD with a separate rendered output Secret avoids all three problems.

### Merge-in-place (write back to `pull-secret`)

Writing the merged result directly back into `openshift-config/pull-secret` instead of a separate Secret.

This was considered because it requires no consumer changes — MCO and `cluster-image-registry-operator` already read `pull-secret` by name. However, it introduces a fragile baseline problem: the controller must capture and persist the original `pull-secret` content before its first write, and any annotation or snapshot mechanism used for this is vulnerable to tampering, data loss, or stale state on controller restart. The separate rendered Secret approach eliminates this problem by design — `pull-secret` is always the untouched baseline.

### Multi-registry list per CR

An earlier iteration of this proposal used a `registries` list field in each `GlobalPullCredential` spec, allowing multiple hostname/auth entries per CR. This was changed to one-per-CR (each instance represents exactly one hostname) based on API review feedback: a list combined with multiple instances creates ambiguity about why entries are grouped, complicates cross-CR hostname conflict resolution, and does not provide a meaningful advantage over creating separate CR instances. The one-per-CR model is simpler, makes ownership per hostname unambiguous, and enables straightforward cross-CR hostname uniqueness enforcement.

### CRD with Secret reference

A CRD where each instance references a Kubernetes Secret containing the actual credentials, rather than embedding them in the CRD spec.

This was rejected because it does not provide stronger admission-time validation — the Secret payload remains an unstructured blob validated only post-admission by the controller. It adds an extra object per credential without meaningful UX improvement.

### Render-time merge for nodes

Merging `GlobalPullCredential` entries into the node pull configuration at render time — the pattern MCO already uses in `IRISecretMerger` for internal release image credentials — instead of writing a persistent merged Secret. This would remove the re-render trigger problem for the node path and never write a second Secret.

It was not chosen because the merged output must also serve consumers outside the template controller (the `cluster-image-registry-operator` and the build controller's pull-secret copy), which cannot merge at render time; a persistent Secret gives all consumers a single source of truth without duplicating merge logic per consumer.

## Test Plan

Unit and integration tests validate:

- CRD admission validation (required `hostname`, `auth.username`, and `auth.password`; lowercase hostname with optional port 1 to 65535 and no scheme; valid base64; non-empty and maximum encoded lengths; decoded username must be valid UTF-8 and must not contain a colon). Invalid resources are rejected at admission — they never reach the controller.
- Cross-CR hostname uniqueness: a create or hostname update that matches another `GlobalPullCredential` `spec.hostname` is rejected at admission and is not stored.
- Duplicate race resolution: when two stored CRs claim the same hostname (concurrent creates that raced past admission), the lexicographically first name is merged and the other reports `Applied=False` with `reason=DuplicateHostname`; the merged output is deterministic.
- Merge algorithm: baseline wins over CR hostnames, auth values are constructed from decoded credentials, and output is deterministic byte-stable canonical JSON.
- Persistent rendered Secret: `pull-secret-merged` created when gate is enabled; updated to copy of `pull-secret` when all CRs removed (not deleted).
- Baseline integrity: `pull-secret` is never modified by the controller.
- Create/update/delete lifecycle: adding a CR adds its hostname to `pull-secret-merged`, updating changes the auth, deleting removes the hostname.
- Feature gate disabled: controller does not start, no `pull-secret-merged` created.
- Diff-before-write: no-op update when merged output equals current `pull-secret-merged`.
- Controller restart: `pull-secret` baseline is always fresh; no stale entries.
- Consumer fallback: when `pull-secret-merged` does not exist (feature gate disabled), consumers read `pull-secret`.
- Baseline overlap signaling: CR whose hostname matches baseline is `Applied=False`, `reason=BaselinePrecedence`, with a message noting that the baseline credential is used.

End-to-end tests on a multi-node cluster with a private test registry validate:

- `GlobalPullCredential` create → hostname's credential appears in node `/var/lib/kubelet/config.json`.
- `GlobalPullCredential` delete → hostname's credential removed from node `config.json`.
- All CRs deleted → `pull-secret-merged` reverts to copy of `pull-secret`, nodes use original baseline content.
- Duplicate hostname across CRs → the second create is rejected at admission; the existing CR is unchanged.
- Invalid CR (missing fields, invalid base64, or a decoded username containing a colon) → rejected at admission time, never reaches controller.
- Feature gate toggle behavior.

## Graduation Criteria

### Dev Preview -> Tech Preview

- CRD defined in `config.openshift.io/v1alpha1` behind `MultiSecretGlobalPullConfig` feature gate.
- End-to-end CR-to-node-pull flow working via `pull-secret-merged`.
- Consumer changes landed in MCO template controller and `cluster-image-registry-operator`.
- Unit and integration coverage for merge, duplicate-hostname admission, baseline integrity, and last-known-good.
- No impact when feature gate is disabled.

### Tech Preview -> GA

- CRD promoted to `config.openshift.io/v1`.
- Consumer behavior confirmed with owning teams (MCO, builds, registry).
- Blast-radius mitigations tested (invalid CR, controller restart, feature gate disable).
- Upgrade/downgrade tested.
- User-facing documentation in openshift-docs.

### Removing a deprecated feature

N/A

## Upgrade / Downgrade Strategy

On upgrade to a version with this feature and the `MultiSecretGlobalPullConfig` feature gate enabled, the controller starts and creates `pull-secret-merged` as a copy of `pull-secret` (even if no `GlobalPullCredential` instances exist). Consumers on the new version read from `pull-secret-merged`.
With the gate disabled, an upgrade changes nothing: the CRD is not installed and consumers keep reading `pull-secret`. Existing `pull-secret` content is unchanged.

On downgrade to a version without this feature, `GlobalPullCredential` CRD instances remain in etcd as orphaned resources. The `pull-secret-merged` Secret persists but is no longer updated. Consumers in the older version read `pull-secret` (they do not know about `pull-secret-merged`), so behavior reverts to pre-feature state. Administrators should delete all `GlobalPullCredential` instances and the `pull-secret-merged` Secret before downgrading to clean up orphaned resources.

## Version Skew Strategy

Not applicable for MVP — control-plane-only reconciliation. Nodes continue to consume pull credentials through MCO as today. The `GlobalPullCredential` CRD and controller exist only on the control plane; no node-side component is introduced. During upgrade, if MCO template controller is updated before `cluster-image-registry-operator`, node pulls use merged credentials while image-registry still uses original `pull-secret` until it is updated.

## Operational Aspects of API Extensions

The `GlobalPullCredential` CRD introduces a cluster-scoped resource with the following operational characteristics:

- **Expected scale:** Tens of instances per cluster (one per registry hostname). Does not impact general API throughput.
- **Controller health:** The merge controller sets `Applied` on each `GlobalPullCredential`; baseline overlap reports `Applied=False`, `reason=BaselinePrecedence`.
- **Failure modes:**
  - Controller not running (pod crash/restart): `pull-secret-merged` retains last-known-good content. `pull-secret` is unchanged. No new CR changes are reconciled until the controller restarts.
  - Merge or apply failure (RBAC on the merged Secret, API server error): every affected `GlobalPullCredential` is set `Applied=False` with `reason=ReconcileError`; `pull-secret-merged` retains last-known-good content and `pull-secret` is unchanged. Failures are also visible in the `machine-config-controller` logs.
  - Duplicate hostname: the API server rejects the create or hostname update. The existing CR is unchanged. Duplicates that race past admission are resolved deterministically by the controller (lexicographically first name wins; the loser reports `Applied=False` with `reason=DuplicateHostname`).
  - RBAC misconfiguration: Non-admin users creating `GlobalPullCredential` resources could inject registry credentials cluster-wide. No custom ClusterRole is defined; this relies on existing OpenShift RBAC where cluster-admins have full access to all CRDs by default.
- **Escalation teams:** Node team (CRD, admission plugin, and controller issues), MCO team (propagation to nodes, consumer coordination).

## Support Procedures

- **Detect:** A duplicate hostname or invalid decoded username is rejected by admission. Check `Applied` with `oc get globalpullcredentials -o yaml`: `Applied=False` with `reason=BaselinePrecedence` is expected when the baseline credential wins, `reason=DuplicateHostname` when another CR with a smaller name won the hostname, and `reason=ReconcileError` signals a merge or apply failure.
  Review `machine-config-controller` logs for the `global-pull-credential-controller` messages.
- **Recover:** For a rejected duplicate, delete the existing CR for that hostname or choose a different hostname, then create again. Verify merged content: `oc get secret pull-secret-merged -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq .auths`. Verify baseline is intact: `oc get secret pull-secret -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq .auths`.
- **Disable:** Turn off the `MultiSecretGlobalPullConfig` feature gate; the controller stops reconciling and consumers read `pull-secret` again (the gate is checked before preferring `pull-secret-merged`), so the modular credentials are no longer served.
  `pull-secret-merged` retains its last content until cleaned up. To fully clean up, delete all `GlobalPullCredential` instances and the `pull-secret-merged` Secret.
