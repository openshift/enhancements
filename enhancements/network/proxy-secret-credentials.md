---
title: proxy-secret-credentials
authors:
  - @bertinatto
  - @natamm4
reviewers:
  - TBD # cluster-network-operator (Proxy status owner)
  - TBD # HyperShift
approvers:
  - @natamm4
  - @bertinatto
api-approvers:
  - TBD
creation-date: 2026-11-04
last-updated: 2026-12-09
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-324
see-also:
replaces:
superseded-by:
---

# Secret-based Proxy Credentials

## Summary

Today, OpenShift embeds the cluster-wide proxy username and password in proxy URLs, which can expose those credentials to non-admin users through readable configuration or workloads that inherit proxy settings. This enhancement lets cluster administrators keep credentials in a Kubernetes Secret instead of embedding them in the URLs. Migrated platform components use the credentials at runtime without exposing them in `Proxy` resources, observed operator configuration, or Pod specs. OpenShift does not distribute the Secret-backed credentials to user workloads or OLM-managed operators. When administrators rotate credentials, OpenShift keeps using the last known good configuration if validation fails.

## Motivation

Today, authenticated proxy URLs (`http://user:pass@proxy:3128`) are stored in plaintext in the cluster-scoped `Proxy` CR (`spec` and `status`), copied into operator `observedConfig`, and injected as literal `HTTP_PROXY`/`HTTPS_PROXY` values into Pod specs. These objects are readable by principals far broader than cluster-admin: `cluster-reader`, many operator service accounts, and anyone who can `get pods` in an affected namespace. This is a compliance blocker for regulated customers (OCPSTRAT-324, RFE-2080).

### User Stories

* As a cluster administrator, I want to configure an authenticated cluster-wide proxy without exposing its username and password to users who can view the `Proxy` resource, operator configuration, or platform Pod specs.
* As a cluster administrator, I want a credential rotation to be validated once and rolled out safely to regular pods, static control-plane pods, and nodes without manual restarts. A bad credential should not take down the cluster.

### Goals

- Allow `Proxy.spec` to reference a Secret in `openshift-config` that holds proxy credentials.
- Validate the credentials in one place (CNO), with one set of semantics, and report problems in one place.
- Keep credentials out of `Proxy.spec`, `Proxy.status`, `observedConfig`, and Pod specs for all migrated platform consumers.
- Fail safe. Consumers that are not yet migrated, or that are running an older version, must keep routing through the proxy (they get an explicit authentication failure). They must never silently connect directly.

### Non-Goals

- A local authenticating proxy sidecar/agent.
- External secret manager integration.
- Proxy authentication schemes other than HTTP Basic (e.g. NTLM, Kerberos, Negotiate). Go's `net/http` and CRI-O only support Basic credentials embedded in the proxy URL.
- Secret-backed credentials for the authentication-specific proxy override (`Authentication.spec.proxy` in `operator.openshift.io/v1`). The authentication stack uses the cluster-wide proxy configuration only when this override is omitted.
- Distributing credentials to OLM-managed operators or user workloads. OLM keeps injecting the credential-free URLs from `Proxy.status`. Copying the Secret into operator namespaces would expose it to namespace admins, which defeats the purpose of this enhancement.

## Proposal

### Workflow Description

1. The administrator creates a Secret in `openshift-config` with keys `username` and `password`.
2. The administrator updates `proxies.config.openshift.io/cluster` in a single edit:
   - sets `spec.credentialsSecret.name` to the Secret name, and
   - removes the `user:pass@` userinfo from `spec.httpProxy`/`spec.httpsProxy`.
   - validation rejects userinfo in `spec.httpProxy`/`spec.httpsProxy` while `credentialsSecret` is set.
3. CNO validates the new spec and the Secret together, as one unit:
   - The Secret exists and has non-empty `username` and `password`.
   - If `spec.readinessEndpoints` is set, each endpoint is reachable through the proxy using the credentials.
4. If validation succeeds, CNO first writes `openshift-config-managed/proxy-credentials` with the resolved, credentialed URLs and the computed `noProxy` in one Secret update. Once that write succeeds, CNO updates `Proxy.status` in one status update with the managed Secret reference, credential-free URLs, and the computed `noProxy`. The Secret and status writes are not atomic; CNO retries failed writes. An already-active consumer may observe a new validated Secret snapshot before the compatibility values in status catch up.
5. If validation fails, CNO leaves the previous `Proxy.status` and managed Secret (if any) in place. CNO reports `Degraded=True` on the `network` ClusterOperator with reason `ProxyCredentialsInvalid` and a message naming the Secret and the failing check. A failed first activation from inline credentials can leave the previous inline credentials in status until activation succeeds.
6. Migrated consumers select their configuration source from status and roll out when the selected configuration changes (see Implementation Details).

Rotation is the same flow: the administrator updates the Secret in `openshift-config`, CNO revalidates, and CNO updates the managed Secret only if validation passes. The status reference does not change when the managed Secret is updated in place.

Disabling is the reverse: remove `spec.credentialsSecret` (and, if desired, put userinfo back inline). CNO publishes the replacement configuration and clears the managed Secret reference in the same status update before deleting the managed Secret.

### API Extensions

Extend `ProxySpec` in `config.openshift.io/v1`. This follows the `trustedCA` pattern of referencing an object in `openshift-config` that the platform then publishes into `openshift-config-managed`:

```go
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ProxyCredentialsSecret,rule="!has(self.credentialsSecret) || !has(self.httpProxy) || !self.httpProxy.matches('^[^:/]+://[^/]*@')",message="httpProxy must not contain credentials when credentialsSecret is set"
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ProxyCredentialsSecret,rule="!has(self.credentialsSecret) || !has(self.httpsProxy) || !self.httpsProxy.matches('^[^:/]+://[^/]*@')",message="httpsProxy must not contain credentials when credentialsSecret is set"
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ProxyCredentialsSecret,rule="!has(self.credentialsSecret) || has(self.httpProxy) || has(self.httpsProxy)",message="credentialsSecret requires httpProxy or httpsProxy to be set"
type ProxySpec struct {
	// ... existing fields ...

	// credentialsSecret references a Secret in the "openshift-config" namespace
	// containing HTTP Basic credentials for the proxy, in the keys "username"
	// and "password". The credentials apply to both httpProxy and httpsProxy.
	// When set, httpProxy and httpsProxy must not contain credentials.
	// The cluster-network-operator validates the credentials and publishes the
	// resolved proxy configuration to the "proxy-credentials" Secret in the
	// "openshift-config-managed" namespace for use by platform components.
	// +openshift:enable:FeatureGate=ProxyCredentialsSecret
	// +optional
	CredentialsSecret SecretNameReference `json:"credentialsSecret,omitzero"`
}
```

`SecretNameReference.name` is required and must be a valid DNS-1123 subdomain.

Extend `ProxyStatus` with an optional reference to the **managed** Secret, not the administrator-provided Secret from spec:

```go
type ProxyStatus struct {
	// ... existing fields ...

	// credentialsSecret references the validated proxy configuration published
	// in a Secret in the "openshift-config-managed" namespace. When set, the
	// Secret is the configuration source for migrated consumers, and the proxy
	// URLs in status do not contain credentials. When unset, consumers use the
	// proxy URLs and noProxy from status.
	// +openshift:enable:FeatureGate=ProxyCredentialsSecret
	// +optional
	CredentialsSecret SecretNameReference `json:"credentialsSecret,omitzero"`
}
```

The reference is set only after successful validation and publication of the managed Secret. Its name is `proxy-credentials`. It does not identify the source Secret or a particular rotation. The existing status fields remain available to consumers that do not understand the reference.

**Managed Secret contract** (`openshift-config-managed/proxy-credentials`, written only by CNO, or by HyperShift on hosted clusters):

| Key | Content |
|---|---|
| `httpProxy` | The resolved HTTP proxy URL with percent-encoded `username:password@` userinfo, or an empty value if unconfigured. |
| `httpsProxy` | The resolved HTTPS proxy URL with percent-encoded `username:password@` userinfo, or an empty value if unconfigured. |
| `noProxy` | The computed bypass list also published in `Proxy.status.noProxy`, which may be empty. |

All three keys are required, even when a value is empty.

CNO computes `noProxy` and percent-encodes the credentials before publishing the resolved configuration. The administrator-provided Secret still contains only `username` and `password`; administrators configure bypasses through `Proxy.spec.noProxy` as before.

### Topology Considerations

#### Hypershift / Hosted Control Planes

`HostedCluster.spec.configuration.proxy` embeds `configv1.ProxySpec`, so the new field shows up there. HyperShift computes the guest `Proxy` status itself (`support/globalconfig/proxy.go`), so HyperShift plays the role CNO plays on standalone clusters:

- The referenced Secret must exist in the HostedCluster namespace on the management cluster. The hypershift-operator copies it into the HCP namespace, as it already does for other referenced configuration Secrets.
- The control-plane-operator validates the credentials and resolves the proxy configuration, including the computed `noProxy`. Hosted control plane components run as Deployments and use `valueFrom.secretKeyRef` for the resolved settings.
- The hosted-cluster-config-operator writes the guest's `openshift-config-managed/proxy-credentials` and publishes the guest `Proxy.status.credentialsSecret` reference using the same snapshot contract and publication order as on standalone clusters. On disable, it clears the guest status reference and publishes the replacement status before deleting the guest Secret. The reference identifies only the guest managed Secret, not a Secret on the management cluster.
- NodePool Ignition (`hypershift-operator/controllers/nodepool/token.go`) currently embeds the proxy configuration. Nodes need the credentials at first boot to pull images, so the payload served by the ignition server includes the credentials file described under Nodes below. That payload is already token-protected and contains the pull secret.

#### Standalone Clusters

This is the primary target. It uses the CNO resolver and every delivery path below.

#### Single-node Deployments or MicroShift

SNO behaves like standalone, with one difference: on a single control-plane node, a static-pod revision rollout restarts the only kube-apiserver. That already happens for any revisioned change. MicroShift does not consume the `Proxy` CR, so no change is needed.

#### OpenShift Kubernetes Engine

No OKE-specific impact.

### Implementation Details/Notes/Constraints

#### Resolver: cluster-network-operator

- Watches `proxies.config.openshift.io/cluster` and the referenced Secret in `openshift-config`.
- Validates the spec and the Secret as one unit (see Workflow). The readiness probe uses the credentialed URL.
- Updates the managed Secret and `Proxy.status` only on success. On failure it keeps last-known-good and reports `Degraded` on the `network` ClusterOperator.
  Only CNO goes Degraded; consumers do not validate the Secret and do not go Degraded for this reason.
- Adds a `proxy-credentials` related object to the `network` ClusterOperator so must-gather records that the object exists. must-gather already omits Secret data.

#### Consumer contract (library-go)

library-go's proxy config observer (`pkg/operator/configobserver/proxy/observe_proxy.go`) reads `Proxy.status` to select the source. It carries the managed Secret reference, not its contents, in `observedConfig` and does not need to read Secrets or consult `Proxy.spec`. Controllers that consume or sync the referenced Secret watch it separately, since rotation need not change status.

Migrated consumers select one source for the whole configuration:

- When `status.credentialsSecret` is set, use the referenced Secret (or its local copy) for `httpProxy`, `httpsProxy`, and `noProxy` as a single snapshot. An empty URL means that proxy is not configured; an empty `noProxy` means no bypasses. Neither case falls back to individual values from status.
- If the reference is set but the Secret or a required key is unavailable, report the error and retain the last working configuration if available. If there is none, do not start the affected workload or issue requests that depend on that proxy configuration until the snapshot is available. Never interpret a missing Secret as a switch to legacy mode.
- When `status.credentialsSecret` is unset, use all three settings from status as before, even if a managed Secret still exists. Unmigrated consumers always use the inline status fields.

Consumers that use environment variables set both upper- and lower-case names in Secret mode. Credentials from the managed Secret are never copied into `observedConfig`. Publishing the resolved settings together prevents a consumer from combining proxy URLs from one update with a bypass list from another, even though consumers may roll out at different times.

#### Regular pods (e.g. `cluster-openshift-apiserver-operator`)

1. When the observed status selects Secret-backed mode, the operator syncs the referenced managed Secret into its target namespace under the **fixed** name `proxy-credentials`. If the source is unexpectedly missing, retain the last synced copy rather than propagating the deletion. On disable, retire the local copy after the replacement workload no longer needs it.
2. In Secret-backed mode, the workload controller uses required `secretKeyRef` entries for all three settings, including their lower-case forms. A pod with these references cannot start without the Secret and its required keys. The controller renders inline settings from `observedConfig` only when the observed reference is unset.
3. On a Secret update, including a change to `noProxy` alone, the workload controller writes the synced Secret's `resourceVersion` into a pod-template annotation, which triggers a rollout.
   **Do not hash the Secret contents.** A plain hash of a low-entropy password, stored in an annotation that anyone with `get pods` can read, can be brute-forced offline.

#### Static pods (`cluster-kube-apiserver-operator`, `cluster-kube-controller-manager-operator`)

Static pods cannot use `valueFrom.secretKeyRef`. KASO and KCMO both observe proxy settings today, and they use the existing library-go static-pod machinery for this:

1. **Always-present, fixed-name Secret.** The operator maintains `proxy-credentials` in its target namespace (`openshift-kube-apiserver`, `openshift-kube-controller-manager`):
   - in Secret-backed mode, as a copy of the referenced snapshot; if the snapshot is unavailable, retain the previous working revision and do not publish an empty replacement;
   - in legacy mode, as an **empty** Secret.

   This lets the Secret be registered in `RevisionSecrets` as a **required** (non-optional) revision resource. The workload manifest records the mode selected from status so the entrypoint does not infer it from file presence.
2. The library-go **revision controller** snapshots it into `proxy-credentials-<rev>` when its content changes. The **installer controller** rolls the new revision out node by node. The installer pod writes the keys (mode `0600`) to `/etc/kubernetes/static-pod-resources/<pod>-<rev>/secrets/proxy-credentials/`.
3. `pod.yaml` keeps the inline `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` env vars from `observedConfig`. The existing bash entrypoint of the main container (`kube-apiserver`, `kube-controller-manager`) uses the explicit `PROXY_CREDENTIALS_MODE` setting rendered into that revision. In Secret-backed mode it requires all three snapshot files and replaces all three settings, including with empty values when a proxy URL or the bypass list is empty:

   ```bash
   # credentials must never be traced; KCM's entrypoint runs with `bash -x`
   { set +x; } 2>/dev/null
   creds=/etc/kubernetes/static-pod-resources/secrets/proxy-credentials
   if [ "${PROXY_CREDENTIALS_MODE}" = secret ]; then
     for key in httpProxy httpsProxy noProxy; do
       if [ ! -r "${creds}/${key}" ]; then
         echo "Required proxy configuration file is missing or unreadable: ${key}" >&2
         exit 1
       fi
     done
     HTTP_PROXY="$(cat "${creds}/httpProxy")" || exit 1
     HTTPS_PROXY="$(cat "${creds}/httpsProxy")" || exit 1
     NO_PROXY="$(cat "${creds}/noProxy")" || exit 1
     export HTTP_PROXY HTTPS_PROXY NO_PROXY
     export http_proxy="${HTTP_PROXY}" https_proxy="${HTTPS_PROXY}" no_proxy="${NO_PROXY}"
   fi
   ```

   The files are read as data and never `source`d, so shell metacharacters in a password are not interpreted.

`pod.yaml` and `proxy-credentials` are written by different controllers. Revision publication must check the captured inputs and wait if a manifest selecting Secret-backed mode has no complete snapshot. A legacy-mode manifest uses its inline settings and ignores any snapshot left over from the previous mode.

Only the main container gets the override. The other containers in these pods (e.g. `kube-apiserver-check-endpoints`, `cluster-policy-controller`) keep today's literal credential-free values, unless the consumer inventory shows they need authenticated egress.

Rotation, node-by-node rollout, and last-known-good fallback (the installer does not advance a node whose new revision fails to become ready) all come from the existing revision/installer flow. No new node-level controller is needed.

#### In-process consumers (e.g. `cluster-version-operator`)

The CVO builds its update-service transport from `Proxy.status` (`pkg/cvo/egress.go`). When status selects Secret-backed mode, the CVO builds the transport from all three settings in the referenced Secret. It watches status and the selected Secret, including in-place rotations. If the selected Secret is missing, it retains the last working transport or defers requests if none is available.

#### Nodes (`machine-config-operator`)

CRI-O image pulls and kubelet use the node-level proxy environment that MCO renders from `Proxy.status` into `/etc/mco/proxy.env`. That file and the systemd drop-ins that reference it keep the credential-free values. In addition:

- `ControllerConfig.spec` carries the managed Secret reference selected by `Proxy.status`, following the pattern of the existing pull-secret reference.
- The template controller renders `/etc/mco/proxy-credentials.env` (mode `0600`, owned by root). When the reference is set, the file sets `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, and their lower-case forms from that snapshot. It writes empty assignments for unconfigured URLs and an empty bypass list so no value carries over from `proxy.env`. If the referenced snapshot is unavailable, do not publish a replacement configuration. The file is empty only when rendering in legacy mode.
- The CRI-O and kubelet drop-ins add `EnvironmentFile=-/etc/mco/proxy-credentials.env` **after** `proxy.env`, so the snapshot replaces all three settings when present.
- The rendered `MachineConfig`s already contain the pull secret (`templates/common/_base/files/pull-secret.yaml`). Credentials in that file have the same sensitivity and the same readers.
- A change to this file is added to MCO's no-reboot actions, like the pull secret: write the file and restart CRI-O. Rotations then don't drain or reboot nodes.

#### Day-0 (installer)

For Tech Preview, `credentialsSecret` is Day-2 only.

For GA, the installer must:

- accept credentials in `install-config` (as userinfo in `proxy.httpProxy` / `proxy.httpsProxy`, as today);
- when the feature is enabled, split them into an `openshift-config` Secret manifest plus a credential-free `Proxy` manifest with `credentialsSecret` set;
- redact the credentials from the copy of install-config stored in `kube-system/cluster-config-v1`.

Bootstrap Ignition still contains the credentials (see Non-Goals).

#### Known consumer inventory

This list comes from a code search and is not exhaustive. Completing it is a GA requirement.

| Consumer | Mechanism | Phase |
|---|---|---|
| cluster-network-operator | resolver / validator | TP |
| library-go proxy observer + workload helpers | consumer contract | TP |
| cluster-openshift-apiserver-operator | regular pod | TP |
| cluster-kube-apiserver-operator | static pod | TP |
| cluster-kube-controller-manager-operator | static pod | TP |
| cluster-version-operator | in-process | TP |
| machine-config-operator | node file | TP |
| HyperShift (HO, CPO, HCCO, ignition server) | resolver + regular pods + nodes | TP |
| cluster-authentication-operator (oauth-server, oauth-apiserver) | regular pod | GA |
| cluster-image-registry-operator | regular pod | GA |
| insights-operator, cluster-monitoring-operator, cloud-credential-operator, console, ingress, samples | per-component | GA |
| installer | Day-0 split + redaction | GA |
| OLM | keeps credential-free URL (non-goal) | n/a |

### Risks and Mitigations

- **Credentials in process environments.** Pods still receive the credentials in their runtime environment. Anyone with `pods/exec` on those pods, or root on the node, can read them. Mitigation: only platform namespaces receive copies of the Secret. A local authenticating proxy is the follow-up if zero exposure is required.
- **More copies of the Secret.** Every synced copy adds the readers of Secrets in that namespace. Mitigation: copies go only to platform namespaces that already hold control-plane credentials. OLM and user namespaces never receive copies.
- **Credentials on node disk.** Static-pod revision files (`0600`) and `/etc/mco/proxy-credentials.env` (`0600`) live on node disks, next to existing control-plane secrets and the pull secret. The revision pruner keeps several old revisions, so **rotated-out credentials stay on control-plane nodes until their revisions are pruned**. Administrators who need immediate revocation must revoke the old credential at the proxy, which is recommended practice in any case.
- **Bad credentials.** CNO validates the credentials before anything is published, and keeps last-known-good on failure. Without `readinessEndpoints`, validation can only check that the Secret is well-formed. The documentation will recommend setting `readinessEndpoints` together with `credentialsSecret`.
- **Consumers not yet migrated.** They keep using the credential-free URL from `Proxy.status`. They fail with explicit `407 Proxy Authentication Required` errors and never connect directly. This makes coverage gaps visible.

### Drawbacks

- Proxy configuration is now split across `Proxy.spec` (location, `noProxy`) and a Secret (credentials). This is the same split that `trustedCA` already uses.
- Static-pod entrypoints and MCO drop-ins gain a credentials-override step.
- Every consumer of authenticated egress has to be migrated before it works in a credentials-secret cluster.

## Alternatives (Not Implemented)

- **The administrator-provided Secret holds the full proxy URLs and `noProxy` instead of configuring those values in `Proxy.spec`** (the earlier draft). This is distinct from CNO publishing a resolved snapshot in the managed Secret while keeping `Proxy.status` populated. Rejected because:
  - every consumer would validate the Secret independently, which leads to split-brain results;
  - the CNO readiness check and the `noProxy` defaulting would be bypassed;
  - clearing the inline fields would make every unmigrated or older consumer see "no proxy" and connect directly, which fails open.
- **Consumers infer the active mode from the managed Secret's existence.** Rejected because a missing Secret cannot distinguish explicit disablement from deletion or a sync failure. Status records the selected source explicitly.
- **Each consumer reads `openshift-config` directly.** Rejected. There would be no single validation point and no last-known-good, and many operators would need read access to `openshift-config` Secrets.
- **Local authenticating proxy sidecar/agent.** Gives stronger isolation (no credentials in pod environments), but at a significantly larger scope and operational footprint. Deferred as a follow-up.
- **Keep inline credentials and redact them in tooling.** Does not stop credentials being read from the `Proxy` CR or pod environments.

## Open Questions

1. Do separate credentials for the HTTP and HTTPS proxies need to be supported (e.g. optional `httpUsername`/`httpsUsername` keys), or is one pair enough?
2. Should the managed Secret be published in its own new namespace instead of `openshift-config-managed`, to limit who can read it?
3. Should Upgradeable=False be set when `credentialsSecret` is configured but `readinessEndpoints` is not?
4. Do the secondary containers in the KAS/KCM pods, or other static pods (etcd, kube-scheduler), need authenticated egress?
5. HyperShift: is the guest `openshift-config-managed/proxy-credentials` needed, or do all guest-side consumers that need credentials run in the control plane?

## Test Plan

- Unit tests:
  - CNO: validation of spec plus Secret as one unit, last-known-good on failure,
    percent-encoding of userinfo, readiness probe with credentials, managed
    Secret lifecycle.
  - API: the CEL rules (userinfo rejected while `credentialsSecret` is set).
  - library-go: `secretKeyRef` rendering, `resourceVersion` annotation,
    always-present revision Secret, and selecting one complete configuration
    without falling back for an empty `noProxy` or an empty proxy URL.
  - Static-pod entrypoint: passwords containing `$`, `` ` ``, `"`, `'`, `@`,
    `:`, and no credential output with xtrace enabled.
- E2E tests:
  - Enable `credentialsSecret` against an authenticating proxy. Verify that openshift-apiserver, kube-apiserver, kube-controller-manager, the CVO, and CRI-O image pulls succeed, and that no credentials appear in `Proxy`, `observedConfig`, Pod specs, or container logs.
  - Rotate the credentials without changing the status reference. Verify that regular pods and static pods roll out, and that nodes do not reboot.
  - With the managed Secret enabled, change only `Proxy.spec.noProxy` and verify that migrated consumers pick up the new computed bypass list. Change a proxy URL and the bypass list together and verify that consumers do not combine settings from the two snapshots.
  - Fail validation on first activation from inline credentials and on rotation. Verify that CNO reports `Degraded` and does not change the previous status or managed snapshot.
  - Delete the managed Secret while status still references it. Verify that migrated consumers report the missing configuration, retain the last working configuration where available, and do not fall back to the inline status fields.
  - A consumer that is not migrated gets `407` and does not connect directly.
  - Verify publication order on enable and disable. A managed Secret without a status reference must not select Secret-backed mode. Verify that inline configuration is restored and the managed and synced Secrets are eventually removed on disable.
  - Upgrade with the feature enabled, and z-stream rollback.
  - The HyperShift equivalents of the above.

## Graduation Criteria

### Dev Preview -> Tech Preview
- `Proxy.spec.credentialsSecret` and `Proxy.status.credentialsSecret` behind the `ProxyCredentialsSecret` FeatureGate.
- Implemented in the CNO, library-go, KASO, KCMO, OASO, CVO, MCO, and HyperShift, with unit and e2e tests against an authenticating proxy.

### Tech Preview -> GA
- Consumer inventory completed, and every platform consumer that needs authenticated egress migrated.
- Installer Day-0 support and `cluster-config-v1` redaction.
- Upgrade, rollback, and rotation e2e coverage passing.
- User documentation published in `openshift-docs`, including the
  revocation guidance and the `readinessEndpoints` recommendation.

### Removing a deprecated feature
Not applicable. Inline `Proxy.spec` fields remain supported.

## Upgrade / Downgrade Strategy

- **Upgrade.** The field is optional and opt-in. Clusters using inline fields are unaffected.
- **Rollback.** A z-stream rollback to a version without the field brings an older CNO that ignores `credentialsSecret`:
  - `Proxy.status` keeps the credential-free URLs;
  - the managed Secret is no longer refreshed;
  - consumers from the older version get `407` errors but still route through
    the proxy.

  Before rolling back, administrators should put the userinfo back inline and
  remove `credentialsSecret`. The rollback documentation will say so.

## Version Skew Strategy

- While the cluster upgrades from N to N+1, the CRD (applied early by the CVO) may accept `credentialsSecret` before CNO is upgraded. An N-version CNO ignores the field and does not publish the managed Secret. Because the CEL rules require the inline URLs to be credential-free, every consumer still routes through the proxy (with `407` errors) until the N+1 CNO publishes. This is fail-safe, not fail-open.
- An N+1 consumer running against an N-version CNO before activation sees no status reference and uses the inline status fields.
- While Secret-backed mode is active, status exposes only credential-free URLs to older consumers. Inline mode retains the existing behavior.

## Operational Aspects of API Extensions

The change adds one optional field each to `ProxySpec` and `ProxyStatus` (`config.openshift.io/v1`) and three CEL rules. It adds no new CRDs or webhooks.

Failure mode: an invalid or missing Secret, or a failed readiness probe, sets the `network` ClusterOperator to `Degraded=True` with reason `ProxyCredentialsInvalid`. The previously validated configuration stays in effect.

## Support Procedures

- **Detect.** Check `oc get co network -o jsonpath='{.status.conditions[?(@.type=="Degraded")]}'` for reason `ProxyCredentialsInvalid`. A message naming the Secret and the failing check (missing key, readiness endpoint failure). Unmigrated consumers show `407 Proxy Authentication Required` in their logs.
- **Verify activation.** Run `oc get proxy cluster -o jsonpath='{.status.credentialsSecret.name}'` to check whether status selects the managed Secret. The name does not change on rotation. To verify a regular-pod rollout, compare the local synced Secret's `resourceVersion` with the pod-template annotation.
- **Disable.** Remove `spec.credentialsSecret` from `proxies.config.openshift.io/cluster`, and if needed put the userinfo back inline.
- **Rotate.** Update the Secret in `openshift-config`. CNO revalidates and consumers roll out automatically. Then revoke the old credential at the proxy.

## Infrastructure Needed

An authenticating HTTP/HTTPS proxy in CI, extending the existing proxy CI jobs.
