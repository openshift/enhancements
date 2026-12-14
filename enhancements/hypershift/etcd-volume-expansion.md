---
title: etcd-volume-expansion
authors:
  - "@TomerKarniol"
reviewers:
  - "@csrwng, for HCP lifecycle and API design"
  - "@enxebre, for HyperShift architecture"
  - "@ironcladlou, for etcd operations, rollback and failure recovery"
  - "@saschagrunert, for the API change"
approvers:
  - "@csrwng"
api-approvers:
  - "@JoelSpeed"
creation-date: 2026-12-10
last-updated: 2026-12-13
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/RFE-10155
see-also:
  - "/enhancements/hypershift/etcd-sharding-by-resource-kind.md"
replaces: []
superseded-by: []
---

# Expanding managed etcd volumes in Hosted Control Planes

## Summary

Allow `spec.etcd.managed.storage.persistentVolume.size` of an existing
HostedCluster to be increased, never decreased, and expand the etcd
PersistentVolumeClaims (PVCs) in place, without recreating the cluster.

## Motivation

The size can only be set when the cluster is created. Today an administrator
who needs more space expands the PVCs by hand, and the API no longer describes
the real size.

### User Stories

* As a cluster administrator, I want to increase the etcd volume size of a
  running hosted cluster so that I do not have to recreate it.
* As a service operator managing many hosted clusters, I want a status condition
  for the resize so that I can monitor it and act on failures without reading
  controller logs.

### Goals

* Increase the size declaratively, with etcd staying available.
* Report progress and failure on the HostedCluster.
* Do not change clusters whose size is not changed.

### Non-Goals

* Decreasing the size.
* Migrating etcd to another StorageClass. This is out of scope here. It is tracked by
  [RFE-9275](https://redhat.atlassian.net/browse/RFE-9275) and
  [OCPSTRAT-3949](https://redhat.atlassian.net/browse/OCPSTRAT-3949), and will be proposed in a
  separate enhancement that builds on this one.
* Changing the etcd backend quota (8 GiB).
* Resizing `EmptyDir` shards.

## Proposal

1. **API:** with the `EtcdVolumeExpansion` feature gate, `size` can be increased
   but never decreased. Without it, `size` stays immutable as it is today, and a
   `persistentVolume` added after creation must use 8Gi. `persistentVolume`
   cannot be removed, and `storageClassName` cannot be added,
   changed or removed after creation.
2. **HyperShift Operator:** keeps the previous size on the HostedControlPlane
   unless all of these hold: the `EtcdVolumeExpansion` feature gate is enabled,
   the control plane operator image has the label
   `io.openshift.hypershift.control-plane-operator-supports-etcd-volume-expansion`,
   and that operator has finished rolling out. While a size is held it cannot be
   withdrawn, because the size cannot be decreased.
3. **Control Plane Operator:** raises the storage request of the etcd PVCs,
   including PV-backed shards. It never lowers one.
4. **Status:** a new `EtcdVolumeSizeUpToDate` condition.

StatefulSet `volumeClaimTemplates` are immutable, so their existing size is kept
on apply and the PVCs are patched directly.

`EmptyDir` shards are not resized. Their data volume `sizeLimit` and the etcd
container memory limit derived from it keep the values of the existing
StatefulSet, so an increase does not change their pod template or restart them.
A shard StatefulSet that is created later uses the new size.

### Workflow Description

1. The cluster administrator confirms that the StorageClass of the etcd PVCs
   allows volume expansion.
2. They raise `size` on the HostedCluster.
3. The HyperShift Operator propagates the size once the conditions above hold.
4. The Control Plane Operator patches the PVCs and the CSI driver expands them.
5. `EtcdVolumeSizeUpToDate` becomes `True`.

| Status | Reason | Meaning |
| --- | --- | --- |
| True | AsExpected | Every etcd PVC has at least the requested size; `EmptyDir` shards are not resized |
| False | Resizing | Not yet applied, or expansion in progress |
| False | ResizeFailed | The expansion was rejected or failed |
| False | UnsupportedControlPlaneOperator | The release cannot expand volumes |
| False | FeatureGateDisabled | A larger size is stored but the operator's gate is off |
| Unknown | StatusUnknown | The volumes could not be read |

### API Extensions

No new CRDs, webhooks or finalizers. Validation rules and one condition change
on HostedCluster and HostedControlPlane.

### Topology Considerations

#### Hypershift / Hosted Control Planes

This change is specific to HyperShift. It runs in the management cluster and
does not change guest cluster components.

#### Standalone Clusters

Not affected.

#### Single-node Deployments or MicroShift

Not affected.

#### OpenShift Kubernetes Engine

No dependency on features excluded from OKE.

### Implementation Details/Notes/Constraints

* Feature gate `EtcdVolumeExpansion`, part of `TechPreviewNoUpgrade`, on the
  HyperShift Operator and in the validation rules. The CRD generator can only add
  a rule when a gate is enabled, so an API-only inverse gate,
  `EtcdVolumeSizeImmutable`, carries the immutability rules. Gates are listed
  explicitly for each feature set, nothing is inherited:

  | Feature set | `EtcdVolumeExpansion` | `EtcdVolumeSizeImmutable` | `size` |
  | --- | --- | --- | --- |
  | Default | disabled | enabled | immutable |
  | TechPreviewNoUpgrade | enabled | disabled | increase only |

  The no-decrease rule is not gated and applies to every feature set.
* PV-backed shards inherit the size of the main etcd storage.
* A failed resize does not block the rest of the reconcile.
* Implementation: https://github.com/openshift/hypershift/pull/10467

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| A resize cannot be undone, even if storage cannot provide the size | Documented. Condition reports `ResizeFailed` |
| Promotion enables the gate but leaves the inverse gate on | Fails closed: `size` stays immutable |
| An older control plane operator receives a larger size | Held back by the image label and rollout check |
| An overwritten image tag defeats the label check | Digest-pinned release images are not affected |
| Rollback after a resize | See Upgrade / Downgrade Strategy |

Security review: TBD. The control plane operator patches PVCs in the control
plane namespace. UX review: API reviewers, for the condition and messages.

### Drawbacks

* A field of a GA API that was immutable becomes mutable once the gate is enabled.
* The operation is one-way.
* Rolling back is not safe after the size was changed.

## Alternatives (Not Implemented)

* **Manual PVC expansion:** works today, but the API stays wrong and nothing
  reports failures.
* **Recreate the StatefulSet with new templates:** more disruptive than patching
  the PVCs, and shard configuration would still need the same API change.
* **Gate only in the operator:** the API would accept an increase while the gate
  is off and hold it. The request could not be withdrawn and would be applied
  later when the gate is enabled.

## Test Plan

* Unit tests for both operators and envtest suites for the validation rules.
* An e2e test that increases the size and checks PVCs, members and restarts.
  It needs the feature gate, so it needs a tech preview CI lane.
* Done so far: unit, envtest and a simulation on `kind`.
* Needed before GA: real OpenShift and cloud disks, member replacement during
  and after a resize, upgrade, rollback, backup and restore.

## Graduation Criteria

### Dev Preview -> Tech Preview

* Expansion works end to end with the feature gate enabled.
* User documentation and unit and envtest coverage.

### Tech Preview -> GA

* The e2e test runs regularly on at least AWS and Azure.
* Upgrade and rollback behavior tested and documented.
* openshift-docs updated.

### Removing a deprecated feature

Not applicable.

## Upgrade / Downgrade Strategy

**Upgrade:** no action is needed. Existing clusters keep their size.

**Downgrade.** These come from reading the code and are not tested:

* *Control plane operator rolled back after a resize:* it renders the new size
  into the immutable `volumeClaimTemplates`, so etcd StatefulSet updates fail.
  `EmptyDir` shards can restart, which loses data with a single replica.
* *HyperShift Operator and CRDs rolled back while a larger size is held (only
  possible with the gate enabled):* the
  older operator copies it to the HostedControlPlane, whose older rule rejects
  any size change, and the older HostedCluster rule does not allow lowering it
  either.

**Rollback guard and recovery.** Nothing blocks a rollback, and these steps are
not tested:

* Do not roll back a cluster that has single-replica `EmptyDir` shards after
  increasing the size. The restart loses their data and there is no recovery
  other than a backup taken before.
* If etcd StatefulSet updates fail after a rollback, the preferred fix is to
  return to a release that supports expansion. It keeps the existing claim
  templates, so updates succeed again.
* If the cluster is not sharded and has to stay on the older release, delete the
  `etcd` StatefulSet with `kubectl delete statefulset etcd --cascade=orphan`.
  Pods and PVCs are kept, and the older operator recreates the StatefulSet with
  the current size.
* Do not delete shard StatefulSets. An operator that predates sharding does not
  recreate them. For a sharded cluster, return to a release that supports
  expansion.
* Before rolling back the HyperShift Operator and CRDs, confirm that no
  HostedCluster has a held size, that is, a size that differs from the one on its
  HostedControlPlane. A held size is applied only when the
  `EtcdVolumeExpansion` gate is enabled and a control plane operator that
  supports expansion has rolled out, so restore both first. Restoring them
  applies the held increase. Then wait for it to be applied.
* If they were already rolled back while a size was held, the older rules neither
  accept it on the HostedControlPlane nor allow lowering it on the
  HostedCluster. Roll the HyperShift Operator and CRDs forward again.

## Version Skew Strategy

A newer HyperShift Operator with an older control plane operator keeps the
previous size and reports `UnsupportedControlPlaneOperator`. During a rollout
the size is held until the new operator is the only one running.

## Operational Aspects of API Extensions

No webhooks or aggregated API servers, so no new SLIs. The impact of the added
validation rules on the API server has not been measured.

Failure modes: the StorageClass does not allow expansion, or the CSI driver
fails or is slow. etcd keeps running on the existing volumes.

## Support Procedures

* Check `EtcdVolumeSizeUpToDate` on the HostedCluster, then the PVC events in
  the control plane namespace and the CSI driver logs.
* Disabling the gate stops the HyperShift Operator from passing further
  increases to the HostedControlPlane. It does not shrink volumes.
* The control plane operator does not check the gate. It keeps retrying PVCs
  toward a size already on the HostedControlPlane.
* Pausing reconciliation with `pausedUntil` stops it from patching PVCs.
  Neither action cancels a request already accepted on a PVC: the CSI driver
  continues it.

Recovering from a failed expansion:

* A resize can partly succeed. Expanded PVCs keep their new size, the others
  keep the old one, and the condition names the ones that failed. etcd keeps
  running on the volumes it has.
* If the cause can be fixed, such as a StorageClass that does not allow
  expansion, a storage quota or a CSI driver fault, fix it. The expansion of the
  remaining PVCs is retried. No volume has to shrink.
* If the storage can never provide the requested size, there is no supported
  recovery. The size cannot be lowered, even to a value that every volume could
  reach, and `EtcdVolumeSizeUpToDate` stays `False`.
