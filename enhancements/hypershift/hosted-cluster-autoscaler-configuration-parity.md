---
title: hosted-cluster-autoscaler-configuration-parity
authors:
  - "@georgelipceanu"
reviewers:
  - "@csrwng"
  - "@sdminonne"
  - "@devguyio"
  - "@jparill"
  - "@mehabhalodiya"
  - "@JoelSpeed"
approvers:
  - "@devguyio"
api-approvers:
  - "@JoelSpeed"
creation-date: 2026-10-02
last-updated: 2026-12-02
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-3600
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4426
see-also:
  - https://redhat.atlassian.net/browse/OCPSTRAT-1806
  - https://github.com/openshift/hypershift/pull/6236
  - https://github.com/openshift/hypershift/pull/10085
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4427
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4428
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4429
  - https://redhat.atlassian.net/browse/CNTRLPLANE-4430
replaces: []
superseded-by: []
---

# ClusterAutoscaler configuration parity for hosted control planes

## Summary

This enhancement lets hosted cluster administrators configure seven remaining
ClusterAutoscaler settings through `HostedCluster.spec.autoscaling`: local-storage
node protection, balancing of similar NodePools, DaemonSet utilization,
cluster-wide CPU/memory/GPU limits, cordoning during scale-down, a delay for new
pods during scale-up, and autoscaler log level. HyperShift translates these
settings into arguments for its per-hosted-cluster autoscaler. Omitted settings
retain the current HyperShift behavior.

## Motivation

[OCPSTRAT-1806](https://redhat.atlassian.net/browse/OCPSTRAT-1806) and
[HyperShift PR 6236](https://github.com/openshift/hypershift/pull/6236) introduced
`ClusterAutoscaling`, including expanders, scale-down timings, and several global
limits. HyperShift still hardcodes `--skip-nodes-with-local-storage=false`,
`--balance-similar-node-groups=true`, and `--v=4` in its
[Deployment template](https://github.com/openshift/hypershift/blob/main/control-plane-operator/controllers/hostedcontrolplane/v2/assets/cluster-autoscaler/deployment.yaml).
The other four settings have no public fields or generated flags yet.

### User Stories

1. As a hosted cluster administrator, I want to protect nodes running pods with

   local volumes so that scale-down follows my workload's eviction policy.
2. As a platform engineer, I want aggregate resource limits across NodePools so that

   autoscaler-driven growth stays within a capacity budget.
3. As a hosted cluster administrator, I want to tune balancing, DaemonSet utilization,

   cordoning, and new-pod delay so that autoscaling follows my workload pattern.
4. As an SRE, I want to raise the hosted cluster autoscaler's log level to inspect

   scaling decisions and restore normal log volume afterward.

### Goals

* Make the seven settings in
[CNTRLPLANE-4426](https://redhat.atlassian.net/browse/CNTRLPLANE-4426)
configurable per hosted cluster.
* Preserve effective behavior for every omitted setting, including on existing clusters.
* Define admission validation, upgrade behavior, and documentation for every new setting.

### Non-Goals

* Changing the existing HyperShift defaults.
* ROSA/OCM API integration, tracked by
[ROSA-88](https://redhat.atlassian.net/browse/ROSA-88).
* Installing or using the standalone `ClusterAutoscaler` CR or its operator inside
a hosted cluster.
* Guaranteeing that resource limits constrain manual NodePool changes or capacity
already present above a configured maximum.
* Propagating the GPU accelerator label through the NodePool scale-from-zero path
(see [Future Work](#future-work)).

## Proposal

Add typed fields to the existing `ClusterAutoscaling`, `ScaleDownConfig`, and
`ScaleUpConfig` types, plus a `ResourceLimits` type. Scale-down policies live under
`scaleDown` and scale-up balancing under `scaleUp`. `HostedCluster` and
`HostedControlPlane` share the `ClusterAutoscaling` type. The HostedCluster
controller already copies `spec.autoscaling` to the HostedControlPlane as a whole, so
no per-field propagation code is needed; the control plane operator (CPO) adapts the
cluster-autoscaler Deployment arguments from the HostedControlPlane.

### Workflow Description

1. On a management cluster with the gate enabled, the administrator configures

   `HostedCluster.spec.autoscaling` and enables autoscaling on one or more NodePools.
2. The HostedCluster controller mirrors the configuration to the HostedControlPlane.

   CPO reconciles one autoscaler Deployment in that hosted control plane's
       management-cluster namespace.
3. The autoscaler reads guest-cluster pods and nodes using its kubeconfig. With

   `--cloud-provider=clusterapi`, it discovers and scales the backing CAPI node groups
       in the management cluster, so a resource limit applies to the aggregate guest nodes
       across all autoscaled NodePools.
4. Updating or removing a field reconciles the arguments and rolls the Deployment.

   Removing all new fields restores the effective pre-enhancement configuration.

Example (partial `spec`; a complete HostedCluster also needs its existing required fields):

```yaml
spec:
  autoscaling:
    scaling: ScaleUpAndScaleDown
    logLevel: Trace
    resourceLimits:
      cores:            # whole CPU cores
        min: 0
        max: 128
      memory:           # whole GiB
        min: 0
        max: 512
      gpus:
        - type: nvidia-tesla-t4
          min: 0
          max: 8
    scaleDown:
      nodeTerminationPolicy: Cordon
      nodesWithLocalStoragePolicy: Skip
      daemonSetUtilization: Exclude
    scaleUp:
      newPodScaleUpDelaySeconds: 30
      similarNodePoolsBalancing: Balance
```

### API Extensions

Changes to `api/hypershift/v1beta1/hostedcluster_types.go` (doc comments abridged; the
implementation PR carries the full text):

```go
type ScaleDownConfig struct {
	// ... existing fields unchanged. delayAfterDeleteSeconds' doc comment gains a note
	// that it must be >= 60 when a resourceLimits minimum is set (see the CEL rule below).

	// nodeTerminationPolicy controls whether the autoscaler cordons a node before
	// draining and terminating it. When omitted, no flag is rendered and the autoscaler's
	// built-in default applies (currently Cordon).
	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	NodeTerminationPolicy NodeTerminationPolicy `json:"nodeTerminationPolicy,omitempty"`

	// nodesWithLocalStoragePolicy controls whether nodes running pods with local storage
	// (emptyDir, hostPath) are eligible for scale-down. When omitted, this is Delete.
	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	NodesWithLocalStoragePolicy NodesWithLocalStoragePolicy `json:"nodesWithLocalStoragePolicy,omitempty"`

	// daemonSetUtilization controls whether DaemonSet pod requests count toward node
	// utilization. When omitted, no flag is rendered and the autoscaler default (Include) applies.
	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	DaemonSetUtilization DaemonSetUtilizationPolicy `json:"daemonSetUtilization,omitempty"`
}

// +kubebuilder:validation:Enum=Cordon;DoNotCordon
type NodeTerminationPolicy string // NodeTerminationPolicyCordon, NodeTerminationPolicyDoNotCordon

// +kubebuilder:validation:Enum=Delete;Skip
type NodesWithLocalStoragePolicy string // NodesWithLocalStorageDelete, NodesWithLocalStorageSkip

// +kubebuilder:validation:Enum=Include;Exclude
type DaemonSetUtilizationPolicy string // DaemonSetUtilizationInclude, DaemonSetUtilizationExclude

// +kubebuilder:validation:Enum=Balance;DoNotBalance
type SimilarNodePoolsBalancingPolicy string // SimilarNodePoolsBalancingBalance, SimilarNodePoolsBalancingDoNotBalance

// +kubebuilder:validation:MinProperties=1
type ScaleUpConfig struct {
	// newPodScaleUpDelaySeconds delays scale-up for pods younger than this, measured from
	// the pod's creation timestamp. A shorter per-pod
	// "cluster-autoscaler.kubernetes.io/pod-scale-up-delay" annotation cannot override it.
	// +optional
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=3600
	NewPodScaleUpDelaySeconds *int32 `json:"newPodScaleUpDelaySeconds,omitempty"`

	// similarNodePoolsBalancing controls whether the autoscaler keeps similar NodePools
	// (same instance type and labels) at similar sizes during scale-up. Valid values are Balance
	// and DoNotBalance. When omitted, this defaults to Balance.
	// +optional
	SimilarNodePoolsBalancing SimilarNodePoolsBalancingPolicy `json:"similarNodePoolsBalancing,omitempty"`
}

// ResourceLimits bounds aggregate guest-cluster node resources across all NodePools.
// Maximums cap scale-up; minimums are floors that scale-down preserves.
// +kubebuilder:validation:MinProperties=1
type ResourceLimits struct {
	// cores, in whole cores. When omitted, the autoscaler default (0:320000) applies.
	// +optional
	Cores ResourceRange `json:"cores,omitzero"`

	// memory, in whole GiB. When omitted, the autoscaler default (0:6400000) applies.
	// +optional
	Memory ResourceRange `json:"memory,omitzero"`

	// gpus bounds GPU devices per type. Each type must match the "cluster-api/accelerator"
	// label on the GPU-capable NodePool's guest Nodes.
	// +optional
	// +listType=map
	// +listMapKey=type
	// +kubebuilder:validation:MinItems=1
	// +kubebuilder:validation:MaxItems=64
	GPUs []GPULimit `json:"gpus,omitempty"`
}

// Both bounds are required, so a minimum of zero is stated explicitly (min is *int32).
// +kubebuilder:validation:XValidation:rule="self.min <= self.max",message="min must not exceed max"
type ResourceRange struct {
	// +required
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=2147483647
	Min *int32 `json:"min,omitempty"`
	// +required
	// +kubebuilder:validation:Minimum=1
	// +kubebuilder:validation:Maximum=2147483647
	Max int32 `json:"max,omitempty"`
}

// +kubebuilder:validation:XValidation:rule="self.min <= self.max",message="min must not exceed max"
type GPULimit struct {
	// type is a label value; "cpu" and "memory" are reserved because the autoscaler keys
	// its CPU, memory and GPU limits in one map, so either would overwrite that limit.
	// +required
	// +kubebuilder:validation:MinLength=1
	// +kubebuilder:validation:MaxLength=63
	// +kubebuilder:validation:XValidation:rule="self.matches('^(([A-Za-z0-9][-A-Za-z0-9_.]*)?[A-Za-z0-9])$')",message="type must be a valid label value"
	// +kubebuilder:validation:XValidation:rule="self != 'cpu' && self != 'memory'",message="type must not be \"cpu\" or \"memory\""
	Type string `json:"type,omitempty"`

	// +required
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=2147483647
	Min *int32 `json:"min,omitempty"`

	// max of 0 blocks all scale-up of this GPU type.
	// +required
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=2147483647
	Max *int32 `json:"max,omitempty"`
}

// ClusterAutoscaling gains three fields and one gated cross-field rule. The rule requires
// scaleDown.delayAfterDeleteSeconds >= 60 whenever scaling is ScaleUpAndScaleDown and any
// resourceLimits minimum is > 0. It is skipped for ScaleUpOnly, where scale-down is disabled
// and the existing rule already forbids scaleDown.
// +openshift:validation:FeatureGateAwareXValidation:featureGate=HostedClusterAutoscalerConfiguration,rule="self.scaling != 'ScaleUpAndScaleDown' || !((has(self.resourceLimits) && ((has(self.resourceLimits.cores) && self.resourceLimits.cores.min > 0) || (has(self.resourceLimits.memory) && self.resourceLimits.memory.min > 0) || (has(self.resourceLimits.gpus) && self.resourceLimits.gpus.exists(g, g.min > 0))))) || (has(self.scaleDown) && has(self.scaleDown.delayAfterDeleteSeconds) && self.scaleDown.delayAfterDeleteSeconds >= 60)",message="scaleDown.delayAfterDeleteSeconds must be explicitly set to at least 60 seconds when scaling is ScaleUpAndScaleDown and resourceLimits configures a minimum greater than 0 for cores, memory, or any gpu type"
type ClusterAutoscaling struct {
	// ... existing fields unchanged ...

	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	ResourceLimits ResourceLimits `json:"resourceLimits,omitzero"`

	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	ScaleUp ScaleUpConfig `json:"scaleUp,omitzero"`

	// logLevel sets only the autoscaler container's verbosity, independent of scaling policy.
	// Normal, Debug, Trace and TraceAll map to --v=2, 4, 6 and 8. When omitted, this is Debug.
	// +optional
	// +openshift:enable:FeatureGate=HostedClusterAutoscalerConfiguration
	LogLevel LogLevel `json:"logLevel,omitempty"`
}
```

`logLevel` reuses the existing shared `LogLevel` enum (`Normal`, `Debug`, `Trace`,
`TraceAll`) that other HyperShift components already use, rather than a raw klog integer.

Flag mapping and omission behavior:

| Field | Flag | When omitted |
| --- | --- | --- |
| `scaleDown.nodesWithLocalStoragePolicy` | `--skip-nodes-with-local-storage` | `Delete` (`false`), HyperShift's historical behavior |
| `scaleUp.similarNodePoolsBalancing` | `--balance-similar-node-groups` | `Balance` (`true`), HyperShift's historical behavior |
| `scaleDown.daemonSetUtilization` | `--ignore-daemonsets-utilization` | No flag; autoscaler default (`Include`). `Exclude` renders `=true`, `Include` renders `=false` |
| `resourceLimits.cores` / `.memory` | `--cores-total` / `--memory-total` | No flag; autoscaler defaults |
| `resourceLimits.gpus[]` | `--gpu-total` (once per entry) | No flag; no GPU limit |
| `scaleDown.nodeTerminationPolicy` | `--cordon-node-before-terminating` | No flag; autoscaler default (currently cordons), as in standalone OCP. `Cordon` renders `=true`, `DoNotCordon` renders `=false` |
| `scaleUp.newPodScaleUpDelaySeconds` | `--new-pod-scale-up-delay` | No flag; autoscaler default (`0s`). Rendered as `<n>s` |
| `logLevel` | `--v` | `4` (`Debug`), current behavior |

**Intentional default divergence.** Two flags keep HyperShift's historical values, which
differ from the upstream cluster autoscaler and standalone OpenShift, so existing clusters
see no change:

| Flag | Autoscaler / standalone OCP default | HyperShift default (unchanged) | Field value |
|------|------|------|------|
| `--balance-similar-node-groups` | `false` | `true` | `similarNodePoolsBalancing: Balance` |
| `--skip-nodes-with-local-storage` | `true` | `false` | `nodesWithLocalStoragePolicy: Delete` |

There is deliberately no `Default` enum value for these two: a `Default` that meant the
autoscaler's own default would silently turn off balancing HyperShift has always done.
Users who want upstream behavior set `DoNotBalance` and `Skip` explicitly.

### Topology Considerations

#### Hypershift / Hosted Control Planes

The autoscaler and CPO run in the management cluster's hosted-control-plane namespace. The
autoscaler uses its guest kubeconfig for pods, nodes, utilization, local volumes, and
cordoning, and its Cluster API client to scale management-cluster CAPI node groups. These
settings add no network path, credential, RBAC grant, or sidecar.

- **Cordon/taint/deletion ordering:** scale-down always applies the autoscaler's deletion  
taint and waits on drain before the [CAPI provider](https://github.com/openshift/kubernetes-autoscaler/blob/a819db459f3e0a88becba4c58bf053c6dbda28f2/cluster-autoscaler/cloudprovider/clusterapi/clusterapi_nodegroup.go)
marks the Machine for deletion; cordoning only adds `spec.unschedulable` ahead of that
drain. DaemonSet eviction is best-effort either way, and empty nodes skip the drain wait.
- **Log level** changes the pod template and rolls the autoscaler; high verbosity has a  
real log-volume and overhead cost (see the [autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#how-can-i-increase-the-information-that-the-ca-is-logging)).
- **GPU limits** require the GPU-capable NodePool's guest Nodes to carry a
`cluster-api/accelerator` label matching `resourceLimits.gpus[].type`; HyperShift does not
infer it from the instance type:
  ```yaml
  spec:
    nodeLabels:
      cluster-api/accelerator: nvidia-tesla-t4
  ```

  Real guest Nodes already receive this label through the existing NodePool and Node
  controllers, but the scale-from-zero template path can drop it when the infrastructure
  template carries native `Status.Capacity`. That gap is not addressed by this proposal's
  initial implementation; see [Future Work](#future-work).

#### Standalone Clusters

Not applicable. Standalone OCP keeps its own `ClusterAutoscaler` CR and operator.

#### Single-node Deployments or MicroShift

Not applicable. MicroShift does not consume HostedCluster or this CPO Deployment.

#### OpenShift Kubernetes Engine

No OKE-specific component or setting; the fields apply identically to any supported
hosted-cluster/NodePool autoscaling combination.

### Implementation Details/Notes/Constraints

Ticket split: [CNTRLPLANE-4427](https://redhat.atlassian.net/browse/CNTRLPLANE-4427) is this
proposal; [CNTRLPLANE-4428](https://redhat.atlassian.net/browse/CNTRLPLANE-4428) covers node
and pod behavior; [CNTRLPLANE-4429](https://redhat.atlassian.net/browse/CNTRLPLANE-4429)
covers resource limits; [CNTRLPLANE-4430](https://redhat.atlassian.net/browse/CNTRLPLANE-4430)
covers cordoning and new-pod delay. `logLevel` has no dedicated ticket. The reference
implementation, [openshift/hypershift#10085](https://github.com/openshift/hypershift/pull/10085),
delivers all of them in one change and may be split per ticket once the direction is agreed.

* Add the fields to `hostedcluster_types.go`. Because `ClusterAutoscaling` is shared,
generate gated schemas for both HostedCluster and HostedControlPlane, with the fields
present only in the Tech Preview variant. Regenerate deepcopy, apply configurations,
feature-gated manifests, and the API reference.
* Register `HostedClusterAutoscalerConfiguration` in the HyperShift operator and CPO
feature-gate registries: enabled for `TechPreviewNoUpgrade` in the `Hypershift` and
`SelfManagedHA` manifests, disabled in `Default`, and driven by the management-cluster
`HYPERSHIFT_FEATURESET`, never the guest cluster's feature gates.
* Remove `--skip-nodes-with-local-storage=false`, `--balance-similar-node-groups=true`, and
`--v=4` from `v2/assets/cluster-autoscaler/deployment.yaml` and render exactly one of each
in `autoscalerArgs()`, using the same values when fields are omitted. Render the other new
arguments only when their fields are set.
* Guard every new field with the CPO's management-cluster gate check, so that a stored value
left by an earlier gated schema is ignored and historical arguments are emitted when the
gate is off.
* Keep the HostedCluster-to-HostedControlPlane copy as is. CPO must never depend on the
standalone `ClusterAutoscaler` CR. The vendored `cluster-autoscaler-operator` types are only
used by standalone test setup, so syncing them is not part of this work.
* Update `docs/content/how-to/autoscaling.md` for every field, how to select
`TechPreviewNoUpgrade` at install time, that the hosted cluster's own
`spec.configuration.featureGate` does not enable these fields, that a Default CRD may prune
them on read-back, and the GPU label caveat above.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Moving hardcoded flags changes existing clusters | Render `false`, `true` and `--v=4` for omitted values, preserving the effective argument values across upgrade. `--skip-nodes-with-local-storage` now renders after the `--leader-elect-*` flags, so the Deployment's desired-state hash changes and each cluster-autoscaler pod restarts once when CPO is upgraded, even with the gate off. |
| The autoscaler's built-in cordon default (`true`, confirmed by live testing) differs from the standalone operator's example docs, which describe "Disabled" | Render `--cordon-node-before-terminating` only when `nodeTerminationPolicy` is set. Omission preserves today's behavior and matches standalone OCP. |
| Invalid enum, range, GPU type, or delay stops autoscaler startup | With the gate enabled, reject invalid values at CRD admission. |
| GPU flag accepted but label or template capacity missing | Document the NodePool label requirement and a warning that scale-from-zero propagation is pending; require the GPU manual validation before GA. |
| A tight limit blocks pending workloads from scaling | Validate ranges, document cluster-wide accounting, and point support to autoscaler events and logs. |
| Scale-down settings increase eviction risk | Keep current defaults; document local-volume exceptions, PodDisruptionBudgets, and `safe-to-evict`. |
| High `logLevel` increases log volume and overhead | Bound the API to four named levels; document the cost and that removing the field restores `--v=4`. |
| New fields reach an older CPO during version skew | See [Version Skew Strategy](#version-skew-strategy). |
| A gated field is submitted while the management gate is off | Omit it from Default CRDs and document read-back, since Kubernetes may prune unknown keys without rejecting. A current CPO ignores retained gated values. |
| An older operator or CRD drops configured fields on emergency rollback | Document that rollback can silently revert to historical arguments; check live Deployment arguments instead of trusting the spec. |
| `scaleDown.*` fields cannot be set under `ScaleUpOnly` | Document that they need `ScaleUpAndScaleDown`; switching to `ScaleUpOnly` requires removing the whole `scaleDown` block, so stale values cannot reactivate later. |
| With a `resourceLimits` minimum and `delayAfterDeleteSeconds` at its `0` default, the autoscaler can delete a second node before Cluster API accounts for the first, transiently breaching the floor. The `60`s floor is empirically tested, not derived from a bound on CAPI convergence time, so a slow cloud deletion could still exceed it | Reject the combination at admission (CEL rule above; `ScaleUpOnly` exempt). Document `60` as a heuristic, not a guarantee. Closing the race needs autoscaler-side accounting of in-flight deletions, outside CPO; see [Future Work](#future-work). |

### Drawbacks

- HyperShift maintains another set of public policy enums and a translation table alongside
the standalone API.
- Because settings are per HostedCluster, CPO restarts that cluster's autoscaler when they
change.

## Alternatives (Not Implemented)

* **Copy the standalone** `ClusterAutoscaler` **CR or install its operator in the guest
cluster.** HyperShift already owns a different API and deploys the autoscaler directly
with a management/guest dual-client setup; a second authority would create conflicting
reconciliation.
* **Expose a raw** `--v` **integer (standalone's** `logVerbosity`**).** Rejected in favor of the
shared `LogLevel` enum that other HyperShift components use, which keeps one vocabulary
across the API at the cost of the odd intermediate klog levels.
* **Expose an arbitrary list of autoscaler flags.** This would bypass schema validation,
allow duplicate or conflicting arguments, and tie users to one autoscaler image's CLI.
* **Change the local-storage or balancing defaults to match standalone OCP.** This would
change behavior for existing hosted clusters; administrators can opt in with `Skip` and
`DoNotBalance`.
* **Ship GPU limits only after label propagation lands.** Rejected for the first
implementation: the field is gated, documented with a warning, and verified manually
before GA, rather than blocking the other six settings.

## Future Work

* **GPU scale-from-zero propagation.** Extend the NodePool scale-from-zero path
(`hypershift-operator/controllers/nodepool/scale_from_zero.go`) to keep the
`cluster-api/accelerator` label and GPU extended-resource capacity on AWS/Azure templates
regardless of capacity source, then verify GPU limit enforcement on the target autoscaler
image. Required before GA and before docs drop the GPU warning.
* `delayAfterDeleteSeconds` **race.** Fully closing it requires the autoscaler to treat nodes
it has already asked Cluster API to delete as removed when evaluating `--cores-total`,
`--memory-total` and `--gpu-total`. That logic lives in `openshift/kubernetes-autoscaler`
(ideally upstreamed to `kubernetes/autoscaler`), not CPO. The `>= 60` floor is a stopgap.
* `AutoscalerConfigurationApplied` **status condition** on HostedCluster and
HostedControlPlane, confirming a setting reached the running autoscaler. Out of scope here
(standalone OCP has no equivalent either); a candidate follow-on under
[CNTRLPLANE-4426](https://redhat.atlassian.net/browse/CNTRLPLANE-4426).

## Open Questions

The API names and enum values above are the proposed review surface and may be refined before
merge. Omission behavior, action semantics, and validation rules are design requirements.

## Test Plan

All tests run with `HostedClusterAutoscalerConfiguration` enabled unless stated.

### Unit Tests

Flag rendering (`v2/autoscaler/component_test.go`), table-driven:

- One case per new field asserting the rendered flag.
- Omitted fields render no flag, except the three historical flags (`--skip-nodes-with-local-storage=false`,
`--balance-similar-node-groups=true`, `--v=4`), each rendered exactly once. This includes a
nil or empty `scaleDown`, which renders no `--cordon-node-before-terminating`.
- Explicit zeros are preserved: GPU `max: 0`, `min: 0` on cores, memory and GPUs, and
`newPodScaleUpDelaySeconds: 0` (`0s`); the maximum `3600` renders `3600s`.
- `logLevel` maps `Normal`, `Debug`, `Trace`, `TraceAll` to `--v=2/4/6/8`, and exactly one `--v`
is rendered.
- `ScaleUpOnly` honors balancing and renders no scale-down fields.
- Gate disabled with every new field set: only the three historical flags are rendered.
- Golden fixtures (`TestControlPlaneComponents`) differ only by the expected `desired-state-hash`
change from the `--skip-nodes-with-local-storage` reorder, for the Default and
`TechPreviewNoUpgrade` feature sets across platforms.

API serialization compatibility (`api/hypershift/v1beta1/clusterautoscaling_types_test.go`):

- The previous `ClusterAutoscaling` shape reads JSON written by the current one and keeps
every field it knows; the current type reads previous JSON with every new field nil or zero.
- Edge cases: `omitzero` for `resourceLimits` and `scaleUp`, explicit zero `min`, GPU `max: 0`,
`newPodScaleUpDelaySeconds: 0`, nil pointers, and empty-string enum values.

The HostedCluster-to-HostedControlPlane copy assigns the whole `spec.autoscaling` struct, so it
has no per-field logic to unit test and is exercised by the existing controller tests and
manual validation.

### API Validation Tests (envtest)

HostedCluster and HostedControlPlane each have a gated suite
(`featuregated.hostedclusters.autoscalerconfiguration.testsuite.yaml`,
`featuregated.hostedcontrolplanes.autoscalerconfiguration.testsuite.yaml`), 63 specs each.
Both carry the same cases because HostedControlPlane is a separate CRD schema where a CEL rule
can regress independently. Coverage:

- Valid and invalid enum values for every policy field, including `nodeTerminationPolicy` and
`logLevel` (an empty string and unknown values rejected).
- `newPodScaleUpDelaySeconds`: `0`, `30`, `3600` accepted; negative, non-integer, `3601` and
larger rejected. Empty `scaleUp` and empty `resourceLimits` rejected.
- `resourceLimits`: `max >= 1` for cores and memory, `min <= max`, explicit `min: 0` and GPU
`max: 0` accepted, values above the int32 maximum (`2147483648`) rejected for every `min` and
`max`. `min <= max` is covered for cores, memory and GPU entries. GPU rules: unique `type`, at
least one and at most 64 entries, `type` at most 63 characters and a valid label value (`nvidia/t4`
and `-t4` rejected), reserved `cpu` and `memory` types each rejected.
- CEL guard: with `ScaleUpAndScaleDown` (including `scaling` omitted and defaulted), any positive
minimum requires `delayAfterDeleteSeconds >= 60` (omitted, `0` and `59` rejected; `60`
accepted; zero minimums need nothing).
- `ScaleUpOnly`: a positive minimum without `scaleDown` is accepted; with `scaleDown`, or with
`scaleDown.nodesWithLocalStoragePolicy` / `daemonSetUtilization`, it is rejected;
`similarNodePoolsBalancing` is accepted.
- Updates: `ScaleUpAndScaleDown` with a positive minimum and delay `60` can move to `ScaleUpOnly`
with `scaleDown` removed in one write (keeping `scaleDown` is rejected); moving back requires
`delayAfterDeleteSeconds >= 60` in the same write.

### E2E Tests

The reference implementation adds no e2e coverage. Autoscaler behavior belongs to
`openshift/autoscale-tests/cas`, which targets the standalone stack (CAO, MachineSet,
MachineAutoscaler) and does not run against hosted clusters today. No existing test in that
repo, CAO, `cluster-api-actuator-pkg` or the upstream autoscaler exercises the behavior of
`nodeTerminationPolicy`, `nodesWithLocalStoragePolicy`, `daemonSetUtilization`, or
`resourceLimits`. HyperShift therefore has no CI proof that a field changes autoscaler behavior on a hosted
cluster; behavior was checked by hand (below).

HyperShift owns only the flag-rendering e2e: a subtest group in `TestAutoscaling`
(`test/e2e/autoscaling_test.go`), run only on a management cluster installed with
`--tech-preview-no-upgrade`. Not yet implemented. It checks:

1. **Omission baseline:** three historical flags, none of the new ones.
2. **Set every field:** a ready Deployment with the expected flags, proving the autoscaler binary

   accepts them.
3. **Day-2 changes:** changing and then unsetting fields rolls out the new flags and returns to

   the baseline.
4. **Rejection UX:** an invalid value is rejected with a legible error on create and on update of

   a running HostedCluster (the `EnsureAPIUX` pattern in `test/e2e/util/util.go`).

Steps 1 and 2 land first; steps 3 and 4 are required for GA.

### Manual Validation

- **Live behavior** on a `TechPreviewNoUpgrade` management cluster for node and pod behavior
fields, resource minimums and maximums (including a floor and a limit shared across NodePools),
`newPodScaleUpDelaySeconds`, cordon timing (omitted, `Cordon`, `DoNotCordon`), and `logLevel`.
- **GPU** `max: 0`**:** with a zero-node NodePool whose label and template capacity advertise a GPU
type, a pending GPU Pod stays pending while `max` is 0 and scales up once raised. Requires
GPU-capable workers; whether a CI-runnable variant with a fake label and capacity is feasible
is still to be investigated.
- **Race evidence** for the `>= 60` floor: with several removable nodes and a minimum, compare
delay `0` against `60` and record whether the minimum is breached. Repeat per supported platform
before GA.
- **Upgrade and gate states:** capture autoscaler Deployment arguments before and after
upgrading, after setting and removing every field, and after disabling the gate with a stored
non-default `spec.autoscaling`. Repeat with a pre-enhancement CPO and a HostedCluster that already
carries the new fields: the control plane keeps reconciling with historical arguments.
- **Operator rollback** with fields configured, with and without the CRD rolled back: the cluster
keeps reconciling and autoscaling.

### Traceability to Graduation Criteria

| Graduation criterion | Test | Layer | Needed for |
|---|---|---|---|
| Gated HC/HCP schemas valid | HC and HCP envtest suites; CRD verify checks | envtest, CI | Tech Preview |
| Every emitted flag recognized by the autoscaler | Rendering unit tests; live behavior | unit, manual | Tech Preview |
| Omission preserves today's behavior | Rendering matrix; golden fixtures | unit | Tech Preview |
| Explicit zeros honored | Zero-value unit, envtest and serialization tests | unit, envtest | Tech Preview |
| Admission-failure UX on create and update | e2e step 4; envtest CEL guard, `ScaleUpOnly`, reserved-type cases | e2e, envtest | GA |
| GPU enforcement verified, multi-NodePool limits verified | GPU and live behavior validation | manual | GA |
| 60s floor reassessed or superseded | Race evidence | manual | GA |
| Upgrade, old-CPO and rollback behavior | Upgrade/gate states; rollback | manual | GA |
| Day-2 changes and failure handling | e2e step 3; gate-disable (manual) | e2e, manual | GA |

## Graduation Criteria

### Dev Preview -> Tech Preview

HyperShift's management-cluster feature gates have no Dev Preview equivalent: per
[Feature Gates](https://github.com/openshift/hypershift/blob/main/docs/content/how-to/feature-gates.md), all sit under `TechPreviewNoUpgrade` .

### Tech Preview -> GA

Promote `HostedClusterAutoscalerConfiguration` to `Default` only after:

- The gated API works reliably across supported platforms, and default/gated CRD compatibility holds.
- Upgrade behavior (omitted and configured settings, old-CPO states) and operator rollback (with and
without CRD rollback) are verified.
- Per the
[feature-gate promotion criteria](https://github.com/openshift/hypershift/blob/main/docs/content/how-to/feature-gates.md#promoting-a-feature-gated-api-field),
each of the following is met:
  - Impact analysis for ROSA, ARO, IBM Cloud and MCE is done.
  - Day-1 and day-2 behavior is documented, and the Tech Preview admonitions are removed.
  - The e2e in [E2E Tests](#e2e-tests) passes in CI, including day-2 changes and the create-time
  and update-time rejection cases.

Then enable the gate in `Default` manifests and runtime registries, remove the feature-gate markers
on the new fields, regenerate CRDs, and verify the fields are present by default without changing
omission behavior.

### Removing a deprecated feature

Not applicable. This is a new feature with no deprecated predecessor.

## Upgrade / Downgrade Strategy

**Upgrade:** New CRD fields install only when the management-cluster feature set is
`TechPreviewNoUpgrade`; Default schemas keep omitting them. Existing HostedClusters keep producing
the historical `--skip-nodes-with-local-storage=false`, `--balance-similar-node-groups=true` and
`--v=4`, and no `--cordon-node-before-terminating` argument is added, so behavior is unchanged apart
from a one-time cluster-autoscaler pod restart on CPO upgrade (the flag order changes). No
data migration or NodePool-bounds change. The gated mixed-version rollout is a controlled
compatibility exercise, not a promised `TechPreviewNoUpgrade` upgrade path; at GA the same path is
fully supported.

**Planned rollback:** remove the new fields from HostedCluster and wait for baseline arguments to
reconcile before changing the operator binary.

**Emergency rollback while fields are configured:** an older operator's typed API can drop the new  
fields on a full-object write, and an older CRD schema can prune them ([field-pruning rules](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#field-pruning)).
Neither path guarantees the values survive in spec or effective arguments. If
`nodesWithLocalStoragePolicy: Skip` cannot be confirmed and scale-down must stop immediately, fall
back to `scaling: ScaleUpOnly` (removing any `scaleDown` block in the same update) and verify
`--scale-down-enabled=false`. This works even with positive `resourceLimits` minimums, because the
`>= 60` rule does not apply to `ScaleUpOnly`. After restoring compatible operators and CRDs,  
re-apply fields from your own saved record; HyperShift keeps no recovery copy. Control-plane release  
downgrades remain unsupported per the existing [upgrade policy](https://github.com/openshift/hypershift/blob/main/docs/content/how-to/upgrades.md).
Reinstalling with the Default feature set while fields are configured can also prune them on write;
treat it as a compatibility concern and re-apply values afterward.

## Version Skew Strategy

The HyperShift operator, CPO, autoscaler image, and guest cluster can move independently. The
HC-to-HCP copy needs no new translator, but an older CPO cannot act on new fields. The feature needs
the management-cluster gate and a payload carrying both the CPO translator and an autoscaler image
that accepts the flags; support is determined per release stream, not inferred from a newer operator.

During mixed-version rollout, old CPO behavior stays in force until the new CPO reconciles, and an
old CPO keeps `--v=4` regardless of a stored `logLevel`. There is no signal distinguishing "stored
but not rolled out" from "fully applied", so check the live Deployment arguments rather than trusting
the stored spec. The same applies after rollback to older binaries: previously rolled-out arguments
can persist and an older schema may have pruned fields.

If a current CPO sees retained new HCP fields while the management gate is off, it renders
historical arguments; a Default CRD can instead prune the fields. There is no status signal for a
disabled gate, so check the stored specs and feature set directly. No new kubelet, Machine, or guest
operator API is required.

## Operational Aspects of API Extensions

Extends the existing HostedCluster/HostedControlPlane CRDs: no new CRD, webhook, finalizer, API
server, or network dependency, and negligible API overhead. With the gate enabled, invalid
configurations fail admission with field-specific messages; with it disabled, Default CRDs omit the
fields and Kubernetes may prune unknown keys instead of rejecting the request.

There is no dedicated status signal confirming a setting reached the running autoscaler.
Administrators inspect the live Deployment's container arguments and its `Available`/`Progressing`
conditions against the stored spec. CPO repairs the Deployment after spec changes, but a valid
resource maximum can still block growth while the Deployment reports healthy.

An unsupported flag can fail the container to start (visible via `Available` and CPO availability),
leaving pending pods unscheduled. A tight but valid limit leaves the Deployment healthy while scale-up
is blocked; autoscaler logs, guest pod events and the `kube-system/cluster-autoscaler-status`
ConfigMap distinguish the two. HyperShift owns API/argument translation and CPO availability; the
autoscaler/CAPI provider maintainers own resource-accounting failures.

## Support Procedures

The user-facing [HyperShift autoscaling guide](https://github.com/openshift/hypershift/blob/main/docs/content/how-to/autoscaling.md) includes support steps, starting with inspecting the live autoscaler Deployment's effective arguments against the stored spec, including after an operator rollback.

## Infrastructure Needed

No new infrastructure, external dependency, or hardware is required, apart from GPU-capable workers
for the one-time GPU manual validation.
