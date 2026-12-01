---
title: azure-identity-status-reporting
authors:
  - "@muraee"
reviewers:
  - "@vismishr, for managed Azure (ARO HCP) identity configuration and CPO reconciliation"
  - "@machi1990, for ARO HCP identity replacement consumer requirements"
approvers:
  - "@bryan-cox"
api-approvers:
  - "@everettraven"
creation-date: 2026-09-24
last-updated: 2026-12-01
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4491
see-also:
  - "/enhancements/hypershift/api-driven-azure-topology-and-private-connectivity.md"
replaces: []
superseded-by: []
---

# Azure Identity Status Reporting for HyperShift

## Summary

Report the application of ARO HCP managed identities configured through a
HostedCluster (HC). Each control-plane component observes its applied
identity resources and records per-role results on its existing
ControlPlaneComponent (CPC). HCCO records data-plane results on
HostedControlPlane (HCP). HC exposes an aggregate `AzureIdentitiesApplied`
condition. Individual reporting is required for every in-scope identity
consumer. RP compares the desired reference in HC with the role's observed reference after verifying that
HCP contains the requested configuration for that role.
The HC aggregate supplements these records. These observations describe the
configured resources and completion points below; they do not prove that a
workload used a credential.

ACR pull identity reporting and worker VM attachment are outside this
enhancement. The `AzureIdentitiesApplied` condition covers the in-scope
control-plane and data-plane consumers only; it makes no claim about ACR.
The need, owner, and reporting surface for ACR will be determined separately
following Todd's investigation. If reporting is required, it belongs in a
separate enhancement.

This is a provisional design for [CNTRLPLANE-4491](https://redhat.atlassian.net/browse/CNTRLPLANE-4491).
The current spec mirror in
[CNTRLPLANE-4493](https://redhat.atlassian.net/browse/CNTRLPLANE-4493)
is not an applied-state signal and must be replaced before the RP consumes it
for identity replacement.

## Motivation

The ARO resource provider (RP) is taking ownership of all cluster managed
identities. The identities have different configuration paths, but RP should
use one rule for their HyperShift consumers: wait for positive evidence that
every applicable consumer has applied the requested reference. A single spec
mirror can advance before a Secret or SecretProviderClass write
succeeds. A single cluster-wide flag cannot diagnose which consumer is
behind. Status must also distinguish a completed write from a mounted or used
credential.

The RP is the intended writer of HC desired state through kube-applier. The
current Clusters Service (CS) implementation is evidence for the identity
inventory, not an enduring dependency of this API. CS currently maps eight
control-plane and three data-plane roles into
`spec.platform.azure.azureAuthenticationConfig.managedIdentities`, optional
KMS into `spec.secretEncryption.kms.azure.kms`. CS also configures ACR pull
through `spec.platform.azure.containerRegistry.credentials.managedIdentity.resourceID`,
but worker VM attachment and cleanup are a separate concern. The
`nodePoolManagement` control-plane identity used by the CAPZ pods remains in
scope.

### User Stories

1. As an ARO HCP operator, I can see which identity consumers already use the
   requested reference and which still have a different or unconfirmed
   reference, even when two roles belong to the same component.
2. As an ARO HCP operator, I can tell whether all applicable HyperShift
   consumers have applied the in-scope HC identity configuration, so I can advance the
   replacement workflow without mistaking a desired spec for applied state.
3. As an on-call engineer, I can tell which consumers have applied the new
   reference and which still need mount or workload-use evidence before the
   RP can retire the old identity.

### Goals

1. Cover control-plane and data-plane managed identities configured through
   the ARO HCP HC, including optional KMS and the CAPZ pod's
   `nodePoolManagement` control-plane identity.
2. Report a role's current reference only after checking the complete set of
   resources for that role. Clear the reference when a complete observation
   is unavailable or the resources disagree.
3. Preserve individual reporting for control-plane and data-plane identity
   consumers, including KMS. Each role reports its evaluated HCP generation
   and the reference observed across its resources, when known. Keep control-plane detail on existing
   CPCs and data-plane detail on HCP, with an aggregate condition on HC.
   Each role has one status owner; higher-level APIs do not mirror another
   owner's list.
4. Define the boundary between applied-resource status and later mount or
   workload-use evidence.

### Non-Goals

1. The ARO Service Managed Identity (SMI). CS uses it for service-side Azure
   operations and does not configure it in the HC CR. RP must track its own
   service-side operations; HyperShift cannot report its application.
2. Self-managed Azure workload identities. They use a different ownership and
   replacement flow; this proposal targets ARO HCP managed identities.
3. Proving certificate mount, token acquisition, Azure authorization, or image
   pull success from a Kubernetes resource write.
4. Authorizing old-identity deletion from `AzureIdentitiesApplied` alone. RP
   needs the consumer evidence and cleanup gate described below.
5. ACR pull identity reporting, worker VM attachment, and worker identity
   cleanup. ACR is excluded from the expected consumer set and from
   `AzureIdentitiesApplied`; a separate enhancement can define its status
   contract if Todd's investigation shows one is needed.
6. Removing an active role from a running cluster. This enhancement covers
   replacing the identity assigned to a role and the evidence RP needs
   before retiring the old identity.

## Proposal

### Workflow Description

1. RP writes the desired HC spec. HO persists the corresponding HCP spec
   before reconciling identity resources against that HCP generation.
2. HO, CPO, and HCCO reconcile their respective resources. The component's
   CPC reconciler observes the complete control-plane role resource set,
   including resources written by another controller. HCCO observes each
   guest Secret it reconciles and writes that role's result to HCP status.
   On each evaluation the observer writes the HCP generation and the current
   reference it could verify for that role.
3. HO computes the expected consumers from the current HC authentication
   mode, KMS configuration, and enabled capabilities. It correlates HC and
   HCP generations as described below. HC reports
   `AzureIdentitiesApplied=True` only when every applicable role has a
   current observation matching its desired reference.
4. RP uses the HC condition to show cluster-wide progress. Before recording a
   replacement as applied, it checks every affected control-plane role on its
   CPC and data-plane role on HCP against the current HCP UID, generation and
   operation target. Retiring the old identity also requires the workload
   evidence described under [CAPZ rollout and cleanup](#capz-rollout-and-cleanup).
   See [Reading an individual role from the RP](#reading-an-individual-role-from-the-rp).

A record identifies a HyperShift consumer, not a distinct Azure resource.
One Azure identity reused by multiple roles must converge at every role and
consumer before RP considers its HyperShift application complete. RP matches
the configured ARM resource to the HC field(s) it supplied, then applies the
same comparison to all corresponding observations. No CS-specific control
plane, data plane, or service identity type changes the comparison rule.

### Expected roles, writers, and completion points

The following inventory defines the control-plane and data-plane observers.
All named CPCs represent existing workloads. Their existing component
reconcilers are the sole writers of their CPC status, including identity observations. Creating a
status-only CPC, opting a CPC out of normal rollups, or granting HCCO access
to another controller's CPC status is unnecessary.

The observer checks **all** listed resources before reporting a reference.
A successful write response or a fresh read supplies evidence for the resource
it covers. Cross-controller resources must be read from applied objects.
Changes to any required resource enqueue the observer.

| HC role and reference | Required resources and observer |
| --- | --- |
| Control plane `cloudProvider` (`credentialsSecretName`) | CPO observes on `azure-cloud-controller-manager` CPC: `managed-azure-cloud-provider` SecretProviderClass, `azure-cloud-config` Secret containing `AADMSIDataPlaneIdentityPath`, and CCM Deployment reference. |
| Control plane `controlPlaneOperator` (`credentialsSecretName`) | HO observes on `control-plane-operator` CPC: `managed-azure-cpo` SecretProviderClass and CPO Deployment volume reference. |
| Control plane `nodePoolManagement` (`credentialsSecretName`) | HO observes on `capi-provider` CPC: `managed-azure-nodepool-management` SecretProviderClass, AzureClusterIdentity credential path, and a completed CAPZ Deployment rollout with the expected CSI object version mounted on every current CAPZ pod. |
| Control plane `imageRegistry` (`credentialsSecretName`) | CPO observes on `cluster-image-registry-operator` CPC: `managed-azure-image-registry` SecretProviderClass and operator Deployment reference, when enabled. |
| Control plane `ingress` (`credentialsSecretName`) | CPO observes on `ingress-operator` CPC: `managed-azure-ingress` SecretProviderClass and operator Deployment reference, when enabled. |
| Control plane `network` (`credentialsSecretName`) | CPO observes on `cluster-network-operator` CPC: `managed-azure-network` SecretProviderClass and network controller Deployment reference. |
| Control plane `disk` and `file` (separate `credentialsSecretName` values) | CPO observes on `cluster-storage-operator` CPC: disk requires `azure-disk-csi-config` Secret and `managed-azure-disk-csi` SecretProviderClass; file requires `azure-file-csi-config` Secret and `managed-azure-file-csi` SecretProviderClass. Each also requires its workload reference. Disk success does not advance file. |
| Data plane `imageRegistry`, `disk`, `file` (separate client IDs) | HCCO observes on HCP `status.azureIdentities`: respectively `openshift-image-registry/installer-cloud-credentials`, `openshift-cluster-csi-drivers/azure-disk-credentials`, and `openshift-cluster-csi-drivers/azure-file-credentials` guest Secrets. Registry is required only when enabled; disk and file are required. Managed-mode guest ingress is a placeholder and is excluded. |
| KMS (`spec.secretEncryption.kms.azure.kms.credentialsSecretName`) | CPO observes on `kube-apiserver` CPC: the shared `managed-azure-kms` SecretProviderClass, `azure-kms-config` Secret, CPO Deployment KMS volume/mount reference, and kube-apiserver workload/configuration reference. Required only when Azure KMS is configured. |

`managed-azure-kms` is currently reconciled by both HO and CPO. Collapsing its
status onto `kube-apiserver` does not transfer resource ownership. Both
resource writers must use the persisted HCP reference, including the pinned
version, and reconcile identical SPC content. The CPO observer checks the
entire KMS resource set, including the HO-managed CPO mount, before reporting
success. Supported version-skew tests must verify that neither writer
reverts the other's pinned version. A new HO with a CPO that still writes
an unpinned SPC is not a supported combination for identity replacement;
the CPO fix must be backported or the hosted release upgraded before enabling
replacement. A transient matching observation cannot make that pair safe.

HCP data-plane records are HCCO's original observations of guest resources,
not copies of CPC status or desired spec. Individual reporting is required
for registry, disk, and file: RP must distinguish each role's progress and
currently observed client ID. A cluster-wide condition cannot identify which
guest Secret has switched. HCP therefore has at most three data-plane records;
HC remains the only cluster-wide aggregate. When one Azure identity is reused
by several roles, RP requires success for every consumer of that identity;
a successful role does not imply that the other consumers have switched.

Determine the expected roles from the cluster configuration. For example,
control-plane disk and file are required. HyperShift makes the control-plane
registry identity optional, and registry observations apply when the registry
is enabled. ARO fixes the registry configuration and etcd key-management
mode at creation. A role that was never enabled is outside the expected set.
If an expected role record disappears, RP lacks evidence for that consumer.
Disappearance of a record or CPC cannot authorize cleanup.
See the [HyperShift role definitions](https://github.com/openshift/hypershift/blob/4b849a30c4a8bfb47015d9c1f0ea8f762e32653d/api/hypershift/v1beta1/azure.go#L863-L915),
[ARO registry validation](https://github.com/Azure/ARO-HCP/blob/e9d38a16ea62de17203d7708fde7780bc4e9de62/internal/validation/validate_cluster.go#L453-L458), and
[ARO etcd validation](https://github.com/Azure/ARO-HCP/blob/e9d38a16ea62de17203d7708fde7780bc4e9de62/internal/validation/validate_cluster.go#L1053).

### API Extensions

Add an optional `credentialsSecretVersion` to the HC Azure managed-identity
reference (including KMS), and propagate it to HCP. It is the immutable Key
Vault object version RP expects for `credentialsSecretName`, not a
certificate value. RP supplies it for every new Key Vault reference or
replacement it writes. Admission continues to accept name-only references
on create and update. HyperShift reconciles them by name and leaves the
SPC unpinned, including after an upgrade. With no expected version, the
observer omits `appliedReference` and HC reports `Unknown/VersionUnavailable`.
Existing clients and workloads can continue using name-only references.

When RP supplies `credentialsSecretVersion`, the SPC writer pins the secret
to that version using the CSI provider's existing `objectVersion` field.
Status uses `credentialsSecretVersion` too. Client IDs do not have a
Key Vault version.

The completion check also compares the applied SPC's Key Vault location and
`objectEncoding` with the values derived from the persisted HCP, including
`managedIdentitiesKeyVault`. Name/version equality alone is insufficient.
A change to these inputs requires a new current-generation observation of
every affected role even if its identity reference is unchanged. They remain
configuration in spec rather than duplicated identity-reference members.

#### Proposed API field placement

The following YAML excerpts show the affected paths in the existing APIs;
unrelated required fields are omitted. `credentialsSecretVersion` is a new
optional string member of the existing `ManagedIdentity` type. That type is
used by `cloudProvider`, `nodePoolManagement`, `controlPlaneOperator`,
`imageRegistry`, `ingress`, `network`, `disk`, `file`, and Azure KMS. HO projects
the HC desired values into the corresponding HCP spec paths. Existing
data-plane MSI client ID fields remain unchanged.

| Existing API type | Proposed addition |
| --- | --- |
| `ManagedIdentity` in `HostedClusterSpec` and `HostedControlPlaneSpec` | `credentialsSecretVersion` beside `credentialsSecretName` and `objectEncoding` at `spec.platform.azure.azureAuthenticationConfig.managedIdentities.controlPlane.<role>` and `spec.secretEncryption.kms.azure.kms`. |
| `ControlPlaneComponentStatus` | `azureIdentities` holds control-plane observations. `azureIdentitiesObservedHCPUID` identifies the HCP evaluated for the whole list. |
| `HostedControlPlaneStatus` | `azureIdentities` beside the existing `conditions`; only HCCO-owned data-plane role observations. |
| Each `status.azureIdentities[]` record | `scope`, `role`, the HCP `observedGeneration` evaluated for that role, and optional `appliedReference`. |
| `HostedClusterStatus` | `AzureIdentitiesApplied` in the existing `conditions` list; no identity-record list. |

On HC, the new spec member appears in context as follows:

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster
metadata:
  name: example
spec:
  platform:
    type: Azure
    azure:
      azureAuthenticationConfig:
        azureAuthenticationConfigType: ManagedIdentities
        managedIdentities:
          controlPlane:
            managedIdentitiesKeyVault: # existing ControlPlaneManagedIdentities member
              name: example-key-vault
              tenantID: 00000000-0000-0000-0000-000000000001
            cloudProvider: # existing ManagedIdentity member; same addition on the other control-plane roles
              objectEncoding: utf-8
              credentialsSecretName: cloud-provider-v2
              credentialsSecretVersion: 4d71... # NEW on ManagedIdentity
          dataPlane:
            diskMSIClientID: 00000000-0000-0000-0000-000000000002 # existing; no version
  secretEncryption:
    type: kms
    kms:
      provider: Azure
      azure:
        kms: # existing ManagedIdentity member
          objectEncoding: utf-8
          credentialsSecretName: kms-v2
          credentialsSecretVersion: 7a35... # NEW on ManagedIdentity
```

The HCP spec receives the same desired members through HO's projection:

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedControlPlane
metadata:
  name: example
spec:
  platform:
    type: Azure
    azure:
      azureAuthenticationConfig:
        azureAuthenticationConfigType: ManagedIdentities
        managedIdentities:
          controlPlane:
            cloudProvider:
              objectEncoding: utf-8
              credentialsSecretName: cloud-provider-v2
              credentialsSecretVersion: 4d71... # NEW, projected from HC
          dataPlane:
            diskMSIClientID: 00000000-0000-0000-0000-000000000002
  secretEncryption:
    type: kms
    kms:
      provider: Azure
      azure:
        kms:
          objectEncoding: utf-8
          credentialsSecretName: kms-v2
          credentialsSecretVersion: 7a35... # NEW, projected from HC
```

The existing `HCP.status.platform.azure.managedIdentities` spec mirror is
superseded as evidence for identity replacement. Preserve its existing
behavior for released clients during migration.

Add a bounded `status.azureIdentities` map list to CPC for control-plane
roles and to HCP for HCCO's data-plane roles. HC adds the standard
`AzureIdentitiesApplied` condition without a per-role list. No ACR or
NodePool identity-status field is added.

Each `(scope, role)` record contains the HCP `observedGeneration` evaluated
for that role and an optional `appliedReference`. A complete observation can
report the old reference while all resources still carry it. If the observer
finds mixed references, cannot read a required resource, or cannot establish
the role's completion criteria, it omits the reference. It publishes the
generation and reference together, clearing any previous value on omission.

In this example, both storage roles were evaluated at HCP generation 42.
Disk has switched to its new credential. The file resources disagree.

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: ControlPlaneComponent
metadata:
  name: cluster-storage-operator
  generation: 1 # CPC generation; separate from the HCP generation
status:
  conditions: [] # existing component conditions (Available, RolloutComplete) omitted
  observedGeneration: 42 # existing CPC field
  azureIdentitiesObservedHCPUID: 85c22ded-313a-44b5-bad1-b133bc76d815
  azureIdentities: # NEW map list on CPC status
  - scope: ControlPlane
    role: Disk
    observedGeneration: 42
    appliedReference:
      type: CredentialsSecretName
      credentialsSecretName: disk-identity-v2
      credentialsSecretVersion: 4d71...
  - scope: ControlPlane
    role: File
    observedGeneration: 42
    # File resources carry different versions, so appliedReference is omitted.
```

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedControlPlane
metadata:
  name: example
  uid: 85c22ded-313a-44b5-bad1-b133bc76d815
  generation: 42
status:
  conditions: [] # existing HCP conditions omitted
  azureIdentities: # NEW map list on HCP status
  - scope: DataPlane
    role: Disk
    observedGeneration: 42
    appliedReference:
      type: ClientID
      clientID: 00000000-0000-0000-0000-000000000002
```

```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster
metadata:
  name: example
  generation: 28
status:
  conditions: # existing HC condition list
  - type: AzureIdentitiesApplied # NEW condition type
    status: "False"
    reason: Incomplete
    observedGeneration: 28
    lastTransitionTime: "2026-10-29T10:00:00Z"
    message: cluster-storage-operator/File has no confirmed reference
```

The identity list is a Kubernetes map list keyed by `(scope, role)`. Each
record requires both key fields and a positive `observedGeneration`. Scope values are
`ControlPlane` and `DataPlane`; role values are the PascalCase forms of the
inventory names, including `KMS`. Each CPC accepts only its assigned roles;
HCP accepts only `DataPlane/ImageRegistry`, `DataPlane/Disk`, and
`DataPlane/File`. The largest CPC list has the two storage roles. HCP has at
most three records. The SMI
creates no service-scope record.

The role's `observedGeneration` refers to the persisted HCP spec, including
on a CPC. It advances when the observer evaluates a new HCP generation,
including an unsuccessful evaluation. Two roles on a CPC can therefore
report different generations. The HC condition's `observedGeneration`
continues to refer to its own HC generation.

On CPC, `status.azureIdentitiesObservedHCPUID` is an optional Kubernetes UID
string, required and nonempty whenever `azureIdentities` contains a record.
The status writer publishes the UID and role records in one update with a
`resourceVersion` precondition. When the HCP UID changes, that update replaces
the whole list with only the roles evaluated against the new HCP. For example,
a fresh disk observation cannot carry file forward from the previous HCP.
After a conflict the writer re-reads the HCP and CPC and evaluates again.
HCCO writes against the HCP object it read using optimistic concurrency. Its
records are already bound to that object's `metadata.uid`.

The reference is a discriminated union: `CredentialsSecretName` requires
`credentialsSecretName` and `credentialsSecretVersion`; `ClientID` requires
`clientID`. Exactly the matching member is populated, and the version is
allowed only with `CredentialsSecretName`.
Validation rejects empty values, duplicate identity-record keys, unsupported
scope/role pairs, invalid generations, and malformed references. A missing
or malformed observation cannot satisfy an expected role. Status contains no certificate,
token, or secret value. CNTRLPLANE-4493's spec mirror cannot serve as an
authoritative applied-state signal.

#### Interpreting a role observation

| Observation | What RP knows about this replacement |
| --- | --- |
| Current generation and verified reference equals the requested reference | This role reached its documented completion point. |
| Current generation and verified reference differs | The role still carries a different reference. |
| Current generation with no reference | The observer evaluated the role but could not confirm one reference across its resources. |
| Missing role, wrong HCP UID, or wrong generation | RP lacks a current observation. |

Only the first case satisfies the role check. For a shared identity, RP
checks every applicable consumer. The role record carries no failure reason.
An operator can inspect the CPC's existing `RolloutComplete` condition for a
reconciliation error and use controller logs or resource events for detail.
A component error alone cannot attribute a failure to disk or file.

#### HC and HCP generation correlation

HO correlates the generation evaluated by each role with its persisted HCP
projection before publishing the HC condition.

For each aggregate reconciliation, HO:

1. Reads HC at UID/generation `(C, c)` and persists its desired HCP
   projection, including managed identities, Key Vault versions, KMS,
   authentication mode, and capabilities. It captures the returned HCP
   UID/generation `(P, p)`. HC and HCP generation numbers need not be equal.
2. Verifies the applied HCP projection still corresponds to that HC
   snapshot. For a CPC, require `status.azureIdentitiesObservedHCPUID` to
   equal `P`. Read HCCO observations from the HCP with UID `P`. Require each expected role's `observedGeneration` to
   equal `p`, even when the reference already matches.
3. Compares each role's `appliedReference` with the desired typed reference
   for that role. Only a present, exact match satisfies the comparison.
4. Rechecks the HC/HCP snapshots and applicable consumer membership before
   publishing. If they changed, it retries instead of attributing the result
   to a newer HC generation. It writes the HC condition with
   `observedGeneration: c` using optimistic concurrency. Consumers compare
   that generation with the current HC before trusting the result.

There is no persisted assumption that HC generation 28 always maps to HCP
42; the mapping is established from the persisted projection on each pass.
An HC change that leaves the HCP projection unchanged can reuse the same
HCP generation. An ACR-only HC change may also advance HCP generation;
in that case, the in-scope roles must be observed again at the new HCP
generation before HC reports success. In either case, the current HC
condition makes no claim about ACR. An unrelated HCP spec change also
conservatively requires a new whole-role observation. Writers and observers must use persisted HCP state;
HO must not tag writes made from an unpersisted HC projection with an old
HCP generation.

The component's `status.observedGeneration` describes its reconcile attempt.
Disk and file may be evaluated independently. During A -> B -> A, the disk
observer must check the full disk resource set again before reporting A for
the new generation, regardless of the file observation.

#### Reading an individual role from the RP

RP can check a replacement independently while an unrelated name-only role
keeps HC `Unknown/VersionUnavailable`. Its operation identifies the cluster,
the old and new identities, the requested references, and the affected roles.

1. Read the current HC in the operation's cluster and verify its UID and
   desired values against the operation. Use the pre-replacement assignments
   recorded by RP and the current HC to identify every consumer of the old identity.
2. Read that cluster's HCP and record its UID and generation. Compare the
   persisted HCP spec with the current HC intent for those roles. Compare
   authentication mode, capability and KMS settings that determine membership,
   and each role's client ID or Key Vault name, tenant, secret name, version
   and encoding as applicable. If HO has yet to project a change, wait.
3. Evaluate each affected role independently on its designated CPC or HCP. For
   a CPC require the list's HCP UID to match. For both sources require the
   role's HCP generation and typed reference to match the verified HCP
   generation and the operation's desired reference.
4. Before recording progress, re-read HC, HCP and the affected role records
   from the management API. Retry if either object's UID or generation, role
   membership, or any relevant observation changed. Update the RP operation
   conditionally on its target revision still being current. A cached read can
   trigger this check. A reader in the management cluster can perform the
   reads on RP's behalf and return the result for the current operation.
   Record each matching role independently. Before marking the replacement
   applied, verify every affected consumer against the same current HCP UID
   and generation and the operation's current targets. This check also
   applies when HC already reports success.

For example, a CPC can still report the requested secret name and version
while HCP has the previous encoding. Step 2 keeps that role pending. These
checks establish application. The RP cleanup gate also requires evidence
from the workloads that consumed the old identity.

#### Reporting compatibility and aggregate result

Identity replacement and cleanup may consume this API only with a deployed
HO/CPO/HCCO combination that supports the required reporting and immutable
Key Vault versions. Establish those supported combinations through release
qualification before enabling RP consumption. A supporting controller
upgrade does not by itself invalidate an observation of unchanged resources;
when the desired HCP generation changes, each role must observe it again.

HC publishes one standard `AzureIdentitiesApplied` condition. HO evaluates
the following rows in order. The condition describes its last observation
for that HC generation. Recreating HCP can leave the HC generation unchanged
and the previous `True` visible until HO reconciles. RP may use the condition
to trigger a check. Recording replacement completion always requires current
observations for the affected roles.

| Observation | HC status / reason |
| --- | --- |
| An applicable Key Vault reference has no requested version | `Unknown / VersionUnavailable` |
| HO cannot establish the current HC/HCP projection or read a valid, current record for every expected role | `Unknown / StatusUnavailable` |
| All expected records are current, but at least one reference is omitted or differs from the desired value | `False / Incomplete` |
| Every applicable role has a current, matching reference | `True / AsExpected` |

`Incomplete` covers both a rotation in progress and a failed write. The
message can name the affected roles. Workload health and reconciliation
errors remain visible through the component's existing conditions.

A rollback below reporting support can leave matching observations visible at
the same generation. RP follows the [rollback recovery procedure](#recovery-after-an-unsupported-rollback)
before consuming status again.

### Key Vault version, CAPZ consumption, and cleanup

RP records the returned immutable Key Vault object version when it writes a
reference or replacement, then sends the name and version through HC. The
SPC pins that version. On the first replacement of a name-only reference,
RP can write the new version directly. RP compares the observed name and
version with the ones recorded for its replacement operation. For example,
if Key Vault returned v2 but HC still requests v1, even a current HC success
for v1 cannot advance the v2 operation.

#### Renewal of a pinned credential

A Key Vault pin also applies when the same Azure identity receives a renewed
credential. Under this design, the MSI credential refresher owns renewal in Key
Vault, and RP owns publishing the resulting version in HC for every role
pinned to that credential. The refresher must make the current renewal result
recoverable by RP, including the identity, vault, secret name and the immutable
version returned by the successful write. RP checks that authoritative result
and the current assignment, records its intended version, and conditionally
updates the previous pin for the affected roles. It retries until HC reflects
the current intent. Duplicate delivery is harmless. A delayed renewal for
an earlier assignment or superseded pin cannot overwrite a later renewal or
replacement. Opaque Key Vault version strings have no ordering semantics.

If B renews from v2 to v3 while it is replacing A, RP keeps the same
replacement operation and the original inventory of A's consumers. Before
publishing v3 to HC, RP atomically advances the operation's target revision,
records v3 for each role using that credential, and invalidates the v2
application and cleanup evidence for those roles. It serializes this change
with the final cleanup decision. Workers carrying the previous revision
cannot mark the operation complete or delete A. A retry resumes from the
persisted target, including after a failed HC write. RP retains A until the
roles using the renewed credential have fresh v3 observations and workload
evidence, and all other consumers satisfy their own current targets.
Redelivery of the same renewal preserves the revision and any v3 progress.

RP enables pinning only after the renewal handoff can recover a missed
notification and a failed HC write. It monitors the expiry of the version
consumers still use and the rollout of its successor. If a renewal stalls,
RP alerts before expiry, retains both versions and keeps cleanup suspended.
A renewal of the same identity never schedules deletion of that identity.
ARO already provisions [refresher access to the MSI vault](https://github.com/Azure/ARO-HCP/blob/e9d38a16ea62de17203d7708fde7780bc4e9de62/dev-infrastructure/templates/svc-mgmt-permissions.bicep#L42-L53)
and [monitors credential expiry](https://github.com/Azure/ARO-HCP/blob/e9d38a16ea62de17203d7708fde7780bc4e9de62/observability/alerts/msi-credential-refresher-prometheusRule.yaml#L13-L31).

#### CAPZ rollout and cleanup

CAPZ needs a stronger boundary than an AzureClusterIdentity or SPC write.
The pinned CAPZ credential cache keys UAMI credentials by authority host and
credential type; it does not include `credsPath` or invalidate on a path
change. The pinned MSI dataplane reload watches file `Write` events and uses
a six-hour fallback; it can reject a replacement whose certificate NotBefore
is not newer. Each change to the effective pinned credential must therefore
start fresh CAPZ processes, including a return to a previous configuration.

HO compares a digest of the vault name and tenant, secret name, version,
object encoding and credential path. On the first pin or a digest change,
HO generates a fresh UUID as the rollout ID. It persists the ID and digest
in annotations on `managed-azure-nodepool-management` in the same write as
the SPC settings, using optimistic concurrency. On a conflict or uncertain outcome,
HO re-reads HCP and the SPC. A matching digest with a valid ID reuses that ID
across retries and controller restarts. A missing or invalid ID starts a new
rollout. Existing name-only references keep their unpinned templates on upgrade.
Removing a pin clears the SPC annotations, the ID on the pod template and
the verified reference.

After the SPC write succeeds, HO reconciles AzureClusterIdentity and copies
the persisted rollout ID to the CAPZ Deployment pod template. The sequence
A → B → A produces three distinct IDs once B reaches the SPC, even if B's
Deployment rollout never finishes.
Kubernetes can reuse a ReplicaSet whose pod template matches. The new ID
ensures that a pod surviving from the first A cannot qualify for the second
A. The ID is internal to the rollout. RP reads the usual role observation.
[Kubernetes Deployment ReplicaSet selection](https://github.com/kubernetes/kubernetes/blob/v1.34.0/pkg/controller/deployment/util/deployment_util.go#L628-L639)

The `capi-provider` CPC observer checks the live SPC settings and digest and
the AzureClusterIdentity against the persisted HCP configuration. The
Deployment template and every current CAPZ pod must carry the SPC's rollout
ID. The desired replicas must be available, at least one pod must be running,
and all pods from previous rollouts, including terminating pods, must have
exited. For each current pod, a mounted `SecretProviderClassPodStatus` for
that pod UID and SPC must confirm the expected secret object and version.
Missing evidence keeps the reference absent. These checks also apply if an
upstream CAPZ cache fix lands.

[CNTRLPLANE-4495](https://redhat.atlassian.net/browse/CNTRLPLANE-4495)
delivers mount/version evidence for the other CSI consumers. Under
[ARO-29197](https://redhat.atlassian.net/browse/ARO-29197), RP owns the
deletion decision. It records the consumers of the old Azure identity before
replacement, verifies that no current assignment still requires that identity,
and obtains rollout, mount or workload-use evidence appropriate to each
consumer. It keeps the old identity when a consumer is missing or ambiguous.
A grace period may supplement positive evidence of a switch. An elapsed
timer or a successful HC condition alone cannot authorize deletion. RP must
implement and qualify this policy before enabling automatic cleanup.
Worker VM attachment and ACR cleanup are out of scope.

### Topology Considerations

#### Hypershift / Hosted Control Planes

CPC control-plane detail, HCP data-plane detail, and the HC condition live
in the management cluster. HCCO observes guest
Secrets through its guest client and patches its own HCP status fields
through its management client. HO watches these sources and updates the HC
condition on meaningful changes. RP's existing HC ReadDesire supplies the
aggregate. To record individual progress, RP also needs current HC, HCP
and CPC reads from the management cluster.
The HC message is for support, never a machine API.

#### Standalone Clusters

Not applicable: this API targets ARO HCP.

#### Single-node Deployments or MicroShift

No MachineConfig or ignition change is proposed.

#### OpenShift Kubernetes Engine

Only enabled components contribute expected roles. Registry configuration
and capability settings determine which observers are applicable.

### Implementation Details/Notes/Constraints

Extend the existing component reconcilers with role-specific observation
hooks. HO owns observations on `control-plane-operator` and `capi-provider`;
CPO owns the other listed CPCs. Each hook reads the role's resources after
HCP persistence and publishes one observation, including when a reconcile
returns an error. Repeat the observation on relevant Secret, SPC, workload,
or mount-status changes, even at the same HCP generation.

Of the managed Azure identity resources, `azure-kms-config` is currently
written by the critical `SecretEncryptionSync` step before `CoreHCPChain`.
The CPO, node-pool-management, and KMS SPC writes already follow HCP
persistence in `reconcilePlatformSpecific`. Move only the managed Azure KMS
configuration write after successful HCP persistence and derive it from that
persisted spec; retain its critical error handling before dependent work.
Other encryption modes keep their existing ordering. Initial cluster creation
must write the Secret without waiting for kube-apiserver readiness, since
kube-apiserver needs it to start. On upgrade, a failed write preserves the
existing Secret and is retried. KMS can report only a reference supported
by the whole observed resource set. Test creation and upgrades with injected
failures at HCP persistence and Secret writes.

Storage reports disk and file independently. HCCO returns per-Secret
outcomes and patches only its data-plane HCP records with conflict retries,
preserving HCP status maintained by other controllers. HCCO never patches a
CPC. The existing `hosted-cluster-config-operator` CPC continues normal
workload availability/version reporting. All existing CPCs remain in the
normal rollups; no opt-out label or synthetic component is added.

The new aggregate reads only CPC and HCP role observations. Before retiring
any existing `reconcileAzurePlatformStatus` spec-mirror field, check which
released clients read it and preserve its existing behavior through their
migration. RP uses only observed references as evidence of application.
HO aggregates the CPC and HCP observations
using the documented generation mapping, references, and applicability
within the qualified supporting versions. It does not copy control-plane
records to HCP or any per-role records to HC.

A partial write can leave resources at different versions. Clear the
reference when that happens, including on repeated evaluations at the same
generation. On a status write conflict, retry with fresh state so an older
observation cannot overwrite a newer one. A failed status write can leave
prior data visible. Watches and reconciliation detect same-generation drift,
so the published observation is asynchronous. RP must serialize replacements and
apply its final cleanup policy.

Generated CRDs, clients, deepcopy code, API documentation, and vendored
copies change together during implementation.

### Risks and Mitigations

- **Applied is not used.** Keep RP cleanup protection until a separate policy
  accounts for mounts, workload use, and Azure propagation.
- **Partial writes or rollback.** Require the current HCP generation and an exact
  reference match across each role's full resource set.
- **Rollback below reporting support.** Suspend RP replacement and cleanup
  before the rollback. Same-generation retained status cannot detect this
  case; recovery requires operational verification before resuming.
- **CAPZ stale credentials.** Restart when the effective credential configuration changes,
  wait for old pods to exit, and verify the secret object and version mounted
  by each new pod. Azure platform maintainers own the upstream cache fix.
- **Credential expiry.** Qualify same-identity renewal before enabling a pin.
  RP monitors the version deployed to consumers until its successor converges.
- **Fleet scale.** Bound CPC and HCP role records, avoid mirrored lists
  and no-op status writes, and measure watch/update rates
  before GA.

### Drawbacks

RP needs CPC and HCP reads for per-identity detail. Implementation adds
component observation hooks, HCCO-owned data-plane records, and an HO
aggregator. An HC-only reader can wait for cluster-wide convergence, but one unrelated stalled role delays
its progress. Exceptional rollback below reporting support needs an
operational suspension and recovery procedure; the API cannot automatically
detect retained success from a controller that no longer updates it.

## Alternatives (Not Implemented)

### Copy per-role status to HCP and HC

Mirroring all control-plane records onto HCP and HC duplicates observations
and increases status write/watch traffic. HCP stores only HCCO's original
data-plane observations; HC stores only the aggregate condition.

### Copy desired Azure spec into status

The current CNTRLPLANE-4493 mirror can advertise a new identity before any
resource apply. It is useful only as desired-state diagnostics and must not
be presented as applied or active state.

### Use only the component's observed generation

A component generation advances after an attempted reconcile. Using it for
both roles could make a new disk observation appear to refresh file as
well. Each role therefore carries its own evaluated HCP generation.

### Use one data-plane condition on HCP

A single current-generation condition could gate an operation that waits
for all guest Secrets to match. It cannot expose individual role progress
or expose each role's current client ID. Individual identity-consumer
reporting is a requirement, so HCCO writes at most three per-role
observations on HCP. An alternative API shape must preserve those individual
observations, including the case where disk has converged but file has not.

### Track the observing controller's build in each role

Per-record controller revisions, schema markers, and Deployment lookups add
API and lifecycle machinery to every observation. They are unnecessary for
individual reporting or generation checks during qualified upgrades that
retain reporting support. A Deployment template hash also repeats across
an A -> B -> A build change, so it is not a complete invalidation mechanism.
This design uses per-role observations and one HC condition. It documents
the operational limitation for exceptional rollback
below reporting support. The CAPZ pod's `nodePoolManagement` identity still
needs its consumer rollout and mounted-version checks.

### Query Key Vault on every reconcile

External calls add latency and load and cannot show which pods mounted or
used the returned credential. Mount evidence belongs to the later phase.

## Jira Delivery Alignment

| Task | Required outcome under this enhancement |
| --- | --- |
| [CNTRLPLANE-4493](https://redhat.atlassian.net/browse/CNTRLPLANE-4493) | Replace the early CPO spec mirror with current per-role generation and reference observations on existing workload CPCs and HCCO-owned HCP records. |
| [CNTRLPLANE-4494](https://redhat.atlassian.net/browse/CNTRLPLANE-4494) | Observe the full KMS resource set on kube-apiserver CPC, including shared SPC, config Secret, and CPO mount. Verify shared writers preserve the pinned version during supported skew. |
| [CNTRLPLANE-4495](https://redhat.atlassian.net/browse/CNTRLPLANE-4495) | Deliver per-pod mount/version evidence for non-CAPZ CSI consumers and the RP cleanup gate; resource-applied status alone cannot satisfy ARO-29197 requirement 3. |
| [CNTRLPLANE-4496](https://redhat.atlassian.net/browse/CNTRLPLANE-4496) | Test CP, DP and KMS observation, CAPZ rollout on effective input changes, HC/HCP correlation for individual RP reads, HCP recreation, partial failures and supported skew. ACR worker identity reporting is excluded. |
| [CNTRLPLANE-4509](https://redhat.atlassian.net/browse/CNTRLPLANE-4509) | Deliver versioned HC references and SPC pinning. Qualify the RP and refresher handoff for same-identity renewal before RP starts pinning credentials. |
| [CNTRLPLANE-4491](https://redhat.atlassian.net/browse/CNTRLPLANE-4491) | Align acceptance criteria with existing CPC observations, HCCO-owned HCP detail, and HC aggregation; replace the superseded HC/HCP spec mirror. Exclude ACR worker identity reporting. |
| [ARO-29197](https://redhat.atlassian.net/browse/ARO-29197) | RP owns the cleanup decision for CP/DP consumers and the suspension and recovery procedure for rollback below reporting support. Worker-node cleanup is excluded. |

## Test Plan

- Unit tests for expected roles, disk/file independence, and A -> B -> A.
  Verify that a uniform old reference is reported, a mixed or unreadable
  resource set clears it, and recovery republishes a verified value.
- API validation tests for bounded map lists, unique `(scope, role)` keys,
  valid scope/role ownership, positive `observedGeneration`, the nonempty CPC
  HCP UID when records exist, and typed references for pins and client IDs.
- Aggregator tests for missing and stale records, omitted and mismatched
  references, and exact current matches. A component error leaves a pending
  role incomplete without attributing the error to a particular identity.
- Aggregator tests for HC/HCP generations that differ, HC changes that leave
  HCP unchanged, unrelated HCP changes, stale reference matches, object UID
  replacement, concurrent spec changes, and condition-reason precedence.
- Recreate HCP with the same name and generation. Retain a storage CPC from
  the old HCP. Keep HC at the same generation with its previous
  `True` condition. RP must reject the old CPC and leave the replacement
  pending until the new HCP's affected roles qualify. HO must reject the
  old CPC when it next aggregates. After only disk is reevaluated,
  the CPC must publish the new UID and disk alone. A conflicting stale file
  write cannot restore the old record or mark it current.
- Delay HC-to-HCP projection after an encoding-only change. With disk's old
  name and version still matching and an unrelated role unversioned, RP must
  wait. After projection and a fresh disk observation, RP may record disk
  progress while HC remains Unknown. Change the assignment during the RP
  reads and verify the superseded operation cannot advance.
- Integration tests with injected Secret/SPC failures, persisted-HCP
  ordering, cross-controller KMS observation and version pinning, HCCO guest
  reads/HCP patches, Key Vault location/encoding changes, KMS Secret ordering
  during creation and upgrade, and untouched CPC availability/version rollups.
- Upgrade a cluster with two name-only Key Vault roles. Verify that their
  references reconcile by name, each role omits its reference, and HC reports
  `Unknown/VersionUnavailable`. Replace one under the same name and supply
  its version. Verify its role reports the verified version while the other
  role remains unversioned and keeps the aggregate Unknown. Also exercise
  name-only create and update with an older client.
- Supported-upgrade and skew tests with both controllers retaining reporting,
  missing or pruned status fields, and independently advancing role records.
  Verify that a missing record blocks HC success. Legacy KMS writers that
  can undo version pinning cannot be qualified for replacement.
  Roll back with retained success and restore support at the same HCP
  generation. Verify suspension covers queued cleanup and a controller that
  fails to republish one role keeps the affected operation paused.
- Change the CAPZ credential path, pinned version, vault and encoding one at
  a time, then repeat an unchanged reconcile. Each effective change requires
  a rollout. A terminating old pod, unavailable desired replica, or mount
  status for the wrong pod UID, SPC, object or version blocks completion.
  Missing CRDs or read permissions also block completion.
- Interrupt a CAPZ A → B rollout with an original A pod still running, then
  request A again. The second A must get a new rollout ID. Even with a
  matching mounted version, the original pod blocks completion until it
  exits. Restart HO after the SPC write and before the Deployment update.
  Retrying must reuse the persisted ID and converge in one rollout.
- Renew a credential under the same identity and secret name. Verify the
  pin advances and all affected consumers switch before expiry. Exercise a
  missed notification, failed HC write, duplicate result and delayed renewal
  racing an identity replacement. Verify recovery preserves the newest
  assignment and never schedules deletion of the renewed identity.
- During A's replacement with B at v2, renew B to v3 after one role has
  reported v2. Replay a v2 completion or cleanup worker and fail the first
  v3 HC write. RP must retain A, retry v3 and wait for fresh evidence for
  every affected role. A duplicate v3 notification must preserve progress.
- Azure end-to-end tests for RP reads of HC aggregation and per-role CPC/HCP
  detail. Verify that disk convergence remains observable while file is
  incomplete, and that a reused identity requires observations
  from all of its consumers. None of these observations alone authorizes
  old-identity deletion.

## Graduation Criteria

### Dev Preview -> Tech Preview

API approval, role inventory and observer ownership, and tests that prove
observation of CP, DP, and KMS resources. ACR worker identity reporting is
outside these criteria.

### Tech Preview -> GA

End-to-end replacement coverage, supported-upgrade and version-skew tests,
measured status cost, and end-to-end validation of RP cleanup and rollback
recovery. Before RP enables production pinning, the renewal test must pass
for all pinned consumers. Before automatic deletion, RP must demonstrate that
a missing consumer, stale observation or suspended operation blocks cleanup.

### Removing a deprecated feature

Not applicable.

## Upgrade / Downgrade Strategy

An upgrade requires no spec migration for existing clients. A name-only
Key Vault reference continues to reconcile with its existing unpinned SPC
behavior. The new role record appears on first evaluation and omits the
reference until a version can be verified. Client-ID roles continue to
report their observed IDs independently. The HC condition follows the
[aggregate rules](#reporting-compatibility-and-aggregate-result).
Older CRDs may prune new fields; absence is not success. Deploy compatible
CRDs and supporting HO/CPO/HCCO versions before enabling RP consumption.

Normal supported upgrades retain reporting. A desired HCP generation change
requires a new per-role observation; a restart or controller build change
with unchanged desired resources does not alone invalidate a prior
observation. No new controller-revision field or API heartbeat is introduced.

### Recovery after an unsupported rollback

For an exceptional rollback below reporting support, RP on-call pauses new
replacements and cleanup for the affected clusters, drains in-flight deletion
work and confirms the pause before the release operator changes any controller.
RP continues servicing renewals for existing pins. Before a planned rollback,
the release operator must verify that the target versions preserve those
pins and can apply renewals throughout the rollback window.

After restoring qualified versions, HyperShift on-call forces a fresh
evaluation at the current HCP generation. With RP still paused, clear only
the identity records and their CPC UID, HCCO's HCP identity records and the
HC aggregate, using status patches with resource-version preconditions.
Preserve all other status, retry conflicts and enqueue the owning reconcilers.
For each cleared source, confirm a subsequent publication by a restored
controller. RP on-call then verifies the current role observations for every
affected consumer of each pending operation. A missing publication, mismatched
reference or unverified consumer keeps that operation paused. Retained pre-rollback
status and a controller restart alone provide no evidence of reevaluation.

## Version Skew Strategy

CPO follows the hosted release and can differ from HO. Qualify the supported
HO/CPO/HCCO combinations for reporting and pinned SPC versions. For those
combinations, HO uses current source generations, reference equality, and
the persisted HC/HCP correlation. An expected role with a missing or stale
record stays in the expected set and leaves HC Unknown. A current record
with no reference cannot satisfy the comparison. RP follows the
[individual role read](#reading-an-individual-role-from-the-rp) for per-role progress.

Both KMS writers must preserve identical versioned SPC content. An older CPO
that can undo pinning requires a backport or hosted-release upgrade before
replacement is enabled. Merely observing the new HO's write once is
insufficient. Version-skew tests must verify continued agreement across
reconciliation by both writers.

## Operational Aspects of API Extensions

Role records change when their reference or evaluated generation changes.
CPC also replaces its records when the observed HCP UID changes. HO updates
HC only on meaningful changes. Measure the time from
a requested replacement to a current reference match for each role and to HC
aggregate convergence, along with counts and ages of incomplete replacements
and status write rates. RP uses its operation start time and subsequent
observations to track progress.
HyperShift maintainers measure status cost and convergence in fleet tests;
RP owners define and calibrate alert thresholds before GA. These thresholds
are operational policy rather than HyperShift API or cleanup deadlines.

HyperShift on-call owns missing observations, reconciliation failures, and
CAPZ rollout. ARO RP on-call owns desired version supply, replacement
orchestration, alerting policy, and the final cleanup gate. Alert timing is RP operational
policy, not an API guarantee or cleanup deadline. Azure platform maintainers
own the upstream CAPZ cache follow-up. Delayed status retains the old
identity; a late observer alone does not make the cluster unavailable.

## Support Procedures

Inspect HC `AzureIdentitiesApplied` reason and message. For one role, check
that HCP contains the current HC inputs and, for a control-plane role, that the CPC's
observed HCP UID matches HCP `metadata.uid`. Compare the role generation and reference as in
[Reading an individual role from the RP](#reading-an-individual-role-from-the-rp). If the reference is absent or differs,
check the component's `RolloutComplete` condition, controller logs, and the
role's Secret, SPC, workload, or guest Secret. Check mount/use evidence
separately before cleanup.

## Infrastructure Needed

- HO needs bounded CPC and HCP watches and an HC condition reconciler.
  Component observers need read/watch access to their listed Secrets, SPCs, workloads, and other completion resources.
- CAPZ observation depends on the Secrets Store CSI driver's
  `SecretProviderClass` and `SecretProviderClassPodStatus` CRDs in the
  management cluster. Register their types and configure HO get/list/watch
  RBAC for `secretproviderclasses` and `secretproviderclasspodstatuses` in
  `secrets-store.csi.x-k8s.io`, plus the relevant Deployments, ReplicaSets,
  and Pods. Map mount-status events to the owning CAPZ role. Missing CRDs,
  denied reads, or absent per-pod evidence must prevent publication of a
  replacement reference. The observer retries when the evidence is available.
- HCCO uses guest Secret reads and management-cluster HCP status updates;
  extend its existing HCP status patch path while preserving other writers'
  fields. No CPC status permission or field-level RBAC is introduced.
- RP needs current management-cluster reads of the HC, HCP and relevant CPCs
  for individual progress. Release and deployment procedures must establish
  reporting support before enabling consumption and exercise rollback recovery.
  No observer Deployment reads or controller-revision injection are added
  for identity status validation.

No new external service is required. These watches and RBAC changes are
implementation prerequisites, including the CAPZ mounted-version dependency.
