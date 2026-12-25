---
title: etcd-storageclass-migration
authors:
  - "@roiblum1"
reviewers:
  - "@csrwng, for HCP lifecycle and API design"
  - "@enxebre, for HyperShift architecture"
  - "@ironcladlou, for etcd operations, member replacement and failure recovery"
  - "@saschagrunert, for the API change"
  - "@TomerKarniol, for consistency with etcd volume expansion"
approvers:
  - "@csrwng"
api-approvers:
  - "@JoelSpeed"
creation-date: 2026-12-13
last-updated: 2026-12-13
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-3949
  - https://redhat.atlassian.net/browse/RFE-9275
see-also:
  - "/enhancements/hypershift/etcd-sharding-by-resource-kind.md"
  - "/enhancements/hypershift/hcp-etcd-backup-crd-for-oadp-integration.md"
replaces: []
superseded-by: []
---

# Migrating managed etcd to another StorageClass in Hosted Control Planes

## Summary

Allow `spec.etcd.managed.storage.persistentVolume.storageClassName` of an
existing HostedCluster to be changed, and move etcd to the new StorageClass
without recreating the cluster. The Control Plane Operator replaces the etcd
members one at a time, as etcd recovery already does, so the hosted API stays
available. This builds on etcd volume expansion
([openshift/enhancements#2194](https://github.com/openshift/enhancements/pull/2194)).

## Motivation

The StorageClass can only be set when the cluster is created. Moving etcd to
other storage today means restoring the cluster from a backup, with control
plane downtime. Clusters need to move when a storage backend is retired, or to
a faster tier, such as gp2 to gp3 on AWS, to fix etcd latency.

### User Stories

* As a cluster administrator, I want to move the etcd of a running hosted
  cluster to another StorageClass without a hosted API outage, so that I do not
  have to recreate it.
* As a service operator managing many hosted clusters, I want a status condition
  for the migration so that I can monitor it and act on failures without reading
  controller logs.

### Goals

* Change `storageClassName`, or set it for the first time, with etcd staying
  available. At most one member is unavailable at any time.
* Report progress and failure on the HostedCluster.
* Do not change clusters whose `storageClassName` is not changed.

### Non-Goals

* Etcd with a single member: a single-replica control plane, or a shard with one
  replica. See Open Questions.
* Removing `storageClassName` to return to the default StorageClass. Name the
  StorageClass explicitly instead.
* Changing the volume size. That is etcd volume expansion, but both can be
  changed together.
* Unmanaged etcd and `EmptyDir` shards.

## Proposal

1. **API:** with the `EtcdStorageClassMigration` feature gate,
   `storageClassName` can be changed, or added when it was not set. It cannot be
   removed, and an empty string can only be set at creation. Without the gate it
   stays immutable, as it is today. The StorageClass override of a shard that sets PersistentVolume
   storage follows the same rules.
2. **HyperShift Operator:** keeps the previous StorageClass on the
   HostedControlPlane unless the gate is enabled, the control plane operator image
   has the label
   `io.openshift.hypershift.control-plane-operator-supports-etcd-storageclass-migration`,
   that operator has finished rolling out, and the StorageClass exists on the
   management cluster. This is the hold-back of etcd volume expansion, plus the
   StorageClass check, which needs cluster-scoped read access that only the
   HyperShift Operator has.
3. **Control Plane Operator:** recreates the etcd StatefulSet with the new
   StorageClass and replaces the members one at a time.
4. **Status:** a new `EtcdStorageClassUpToDate` condition.

### Workflow Description

1. The cluster administrator creates the target StorageClass, and optionally
   takes an etcd backup.
2. They set `storageClassName` on the HostedCluster.
3. The HyperShift Operator propagates it once the conditions above hold,
   including that the StorageClass exists. Until then the condition says why.
4. The Control Plane Operator checks that etcd has more than one member. If not,
   nothing changes and the condition says why.
5. Right after it applies the control plane components, it deletes the etcd
   StatefulSet with orphan propagation, and the next reconcile creates it again
   with the new StorageClass. It does this only when the etcd component was
   applied without error in that reconcile, so a reconcile that stops before the
   components does not leave etcd without its StatefulSet. That apply keeps the
   live `volumeClaimTemplates`, StorageClass included, because they are
   immutable; only the StatefulSet created after the deletion uses the new
   StorageClass. The pods and PVCs keep running. The new StatefulSet adopts the
   pods and keeps using the PVCs.
6. For each member whose PVC uses another StorageClass, highest ordinal first,
   it deletes the member's PVC and pod, as `recover-etcd` does. A member that is
   not ready goes first, because replacing it does not reduce availability. The
   StatefulSet creates both again, the PVC on the new StorageClass. The
   `reset-member` init container finds no data, replaces the old member entry,
   and the member syncs from its peers. If the PVC was deleted but the pod was
   not, the next pass deletes the pod. A member whose PVC is being deleted counts
   as not moved, whatever its StorageClass, so this also happens when the
   previous StorageClass was set back in the meantime.
7. It moves to the next member only when the replaced one is ready and etcd
   itself reports the other members healthy, as described below.
8. PersistentVolume shards migrate the same way. In each pass the Control Plane
   Operator works on the first StatefulSet that needs it, main first, so members
   are usually replaced in one StatefulSet at a time. A new request while a shard
   member syncs can start a replacement in a StatefulSet earlier in that order.
   Each StatefulSet is a separate etcd cluster with its own replacement rules, so
   the order limits the load on the storage, not the fault tolerance.
9. `EtcdStorageClassUpToDate` becomes `True` once every member has a PVC on the
   new StorageClass that is not being deleted, the StatefulSet template uses it,
   and the replaced members are ready. A last member that is not
   ready keeps it `False`, and after 20 minutes it reports `MigrationStalled`.
   The condition itself records that a migration is running, so this also holds
   after a restart of the Control Plane Operator. Outside a migration, an etcd
   member that is not ready does not change the condition; `EtcdAvailable`
   reports it.

A member is replaced only when every other member's pod is ready, no
`etcd-recovery` Job exists in the control plane namespace, and
reconciliation is not paused. Right before it deletes the member, the Control
Plane Operator also checks quorum through etcd, as the cluster-etcd-operator's
`clustermemberremovalcontroller` does before it removes a member: every other
member must be a started voting member in etcd's member list and answer a
linearizable read. If any of them does not, nothing is deleted and the
condition reports `MigrationBlocked` with the member and the error. Pod
readiness alone does not show quorum: the etcd readiness probe does a
serializable read on the member's own endpoint, which keeps succeeding when the
member has lost contact with the others. A linearizable read goes through the
leader, which confirms it with a quorum, and returns only once the member has
applied the leader's log up to the read. So the check also shows, at the time
of the deletion, that the member replaced before is still caught up. Readiness
already shows it once, when the member starts: etcd serves clients only after
the member's own publish request has been applied.

The member itself may be unhealthy, and goes
first when it is, so a member that stalled can be moved back even after the
members before it in the order have moved. Progress is read from the
StorageClass of each PVC, so a restart of the operator continues where it
stopped.

Migration and etcd recovery cannot replace members at the same time:

* The migration replaces no member while the `etcd-recovery` Job exists or
  another member is not ready.
* `recover-etcd` only replaces a member when it is the only unhealthy one, so it
  does nothing while a member that the migration replaced is still syncing.
* Recovery runs in the HyperShift Operator's reconcile, which stops while
  reconciliation is paused.
* The checks and the deletion are not atomic. If another member fails between
  them, the migration still replaces its member. A recovery Job started for the
  failed member does no harm: `recover-etcd` checks etcd when its pod runs,
  seconds after the deletion, and does nothing while more than one member is
  unhealthy. What remains is the risk of another member failing while one is
  replaced, listed under Risks, as during a rolling update.
* `recover-etcd` deletes a member based on the status it read when its pod
  started, without checking etcd again. Because the migration does not replace
  a member while the `etcd-recovery` Job exists, both act at once only if the
  migration's check misses a Job whose pod has already read the status: the Job
  would have to stay out of the Control Plane Operator's cache for longer than
  its pod takes to start. Closing this completely needs `recover-etcd` to check
  etcd again before it deletes, a change to `recover-etcd` outside this
  proposal.

| Status | Reason | Meaning |
| --- | --- | --- |
| True | AsExpected | Every etcd PVC uses the requested StorageClass, and the replaced members are ready |
| False | Migrating | In progress; the message says how many members are done |
| False | MigrationBlocked | A check or rule above is not met; nothing is changed |
| False | MigrationStalled | A replaced member is not ready 20 minutes after it was created |
| False | SingleMemberUnsupported | etcd has one member |
| False | UnsupportedControlPlaneOperator | The release cannot migrate etcd storage |
| False | FeatureGateDisabled | A new StorageClass is stored but the operator's gate is off |
| Unknown | StatusUnknown | The PVCs or etcd health could not be read |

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

* Feature gate `EtcdStorageClassMigration`, part of `TechPreviewNoUpgrade`, with
  an API-only inverse gate, `EtcdStorageClassImmutable`, for the current rules,
  as for etcd volume expansion:

  | Feature set | `EtcdStorageClassMigration` | `EtcdStorageClassImmutable` | `storageClassName` |
  | --- | --- | --- | --- |
  | Default | disabled | enabled | immutable |
  | TechPreviewNoUpgrade | enabled | disabled | can be changed or added |

  The rule that it cannot be removed is not gated.
* A shard's `storage` is immutable today. With the gate, only its
  `persistentVolume.storageClassName` can change. Shards without one follow the
  main StorageClass. `storage` still cannot be added to a shard after creation,
  so a shard created without it always follows the main StorageClass.
* `volumeClaimTemplates` are immutable, so a StorageClass change recreates the
  StatefulSet: it is deleted after the components are applied, and the next
  apply creates it. New PVCs get the size requested at that time.
* The etcd shard components are registered when the Control Plane Operator
  starts, so they read the shard's StorageClass from the current
  HostedControlPlane on each apply.
* Deleting a pod directly bypasses the PodDisruptionBudget. The replacement
  rules above do its job.
* Old PersistentVolumes follow the reclaim policy of the old StorageClass.
* The quorum check before each replacement uses the health check of the
  cluster-etcd-operator, which HyperShift already carries in `pkg/etcdcli` for
  the defrag sidecar. That code reads the client certificate from files mounted
  in the etcd pod, so the Control Plane Operator gets a variant that takes the
  `etcd-client-tls` Secret, which it already manages. It connects to the
  StatefulSet's client service and to each member's client URL in its own
  namespace, which the existing same-namespace NetworkPolicy allows. The check
  runs only right before a deletion, so etcd sees no extra requests outside a
  migration, and each request has a short timeout so a member that hangs does
  not block the reconcile.
* The HyperShift Operator gets `get` on `storageclasses` for the StorageClass
  check.
* Implementation: stacked on https://github.com/openshift/hypershift/pull/10467.
  The draft https://github.com/openshift/hypershift/pull/10604 is closed until
  that one merges; a new pull request will link it.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Another member fails while a replaced member syncs, and quorum is lost | One member at a time, only when etcd reports every other member healthy and the member replaced before has caught up. The database is at most 8 GiB, so the window is short. A backup first is recommended |
| The new volume cannot be provisioned | The member stalls with `MigrationStalled`. Setting the StorageClass back moves it back; a cluster created with an empty StorageClass sets another named one, see Support Procedures |
| etcd recovery and the migration act at the same time | They exclude each other, except for a narrow race described in Workflow Description. A member that recovery recreates uses the new StorageClass |
| A pod dies while the StatefulSet is being recreated | Its recreation is delayed until the StatefulSet exists again, normally the next reconcile, because the StatefulSet is only deleted right after its component was applied |
| Rollback during a migration | See Upgrade / Downgrade Strategy |

Security review: TBD. The Control Plane Operator deletes and recreates the etcd
StatefulSet, and deletes etcd pods and PVCs, in the control plane namespace. It
already has these permissions. UX review: API reviewers, for the condition and
messages.

### Drawbacks

* A field of a GA API that was immutable becomes mutable once the gate is enabled.
* While a replaced member syncs, etcd cannot tolerate another failure, as during
  a rolling update.
* The Control Plane Operator gains a multi-step operation.

## Alternatives (Not Implemented)

* **Restore from a backup:** works today, but the hosted API is down.
* **Add a member on the new storage before removing one:** keeps the fault
  tolerance, but the StatefulSet, the discovery service and `reset-member`
  assume fixed member names.
* **A migration Job, like `recover-etcd`:** recreating the StatefulSet has to be
  coordinated with its apply, which the Control Plane Operator owns.
* **Cloning volumes into the new StorageClass:** not supported across
  provisioners.

## Open Questions

1. Single-member etcd: replacing its only member loses the data. Temporarily
   scaling to three members has no downtime but needs room for two more pods.
   Copying the data to a new volume is simpler but stops etcd. Decide before GA.
2. Resolved: does pod readiness prove that a replaced member has caught up with
   the leader? When the member starts, yes, because etcd serves clients only
   after the member's publish request has been applied. It does not show that
   the members still have quorum, so the Control Plane Operator also checks
   through etcd before each replacement, as the cluster-etcd-operator does. See
   Workflow Description.

## Test Plan

* Unit tests for the choice of the next member and the replacement rules, the
  quorum check against a fake etcd client, and envtest suites for the
  validation rules.
* An e2e test that migrates a highly available cluster and checks that the
  hosted API stays available and the data is intact. It needs the feature gate,
  so it needs a tech preview CI lane.
* Failure tests: a StorageClass that cannot provision, a restart of the Control
  Plane Operator in the middle, and a sharded cluster.
* Done so far: unit tests for both operators, and envtest suites for the
  validation rules in both feature sets. On minikube, the migration code moved
  a 3-member etcd StatefulSet built like the HyperShift one, with the same
  `reset-member` script, between two StorageClasses. It covered an interrupted
  and resumed run, a revert, and a StorageClass that cannot provision volumes.
  A client writing every 0.5s saw no failed write, and the members' data
  matched. Not yet tested with a real HostedCluster.

## Graduation Criteria

### Dev Preview -> Tech Preview

* Migration works end to end with the feature gate enabled.
* User documentation and unit and envtest coverage.

### Tech Preview -> GA

* The e2e test runs regularly on at least AWS and one on-premises platform.
* Single-member etcd is decided.
* Upgrade and rollback behavior tested and documented.
* openshift-docs updated.

### Removing a deprecated feature

Not applicable.

## Upgrade / Downgrade Strategy

**Upgrade:** no action is needed. Existing clusters keep their StorageClass.

**Downgrade.** These come from reading the code and are not tested:

* *Control Plane Operator rolled back during a migration:* the StatefulSet
  already has the new StorageClass, which the older operator also renders, so
  its updates succeed. It does not replace members, so the rest stay on the old
  StorageClass until the newer operator returns.
* *HyperShift Operator and CRDs rolled back while a StorageClass is held:* the
  same rule as for etcd volume expansion. Restore the gate and a supporting
  Control Plane Operator, and wait for the StorageClass to reach the
  HostedControlPlane, before rolling back. If already rolled back, roll forward
  again.

## Version Skew Strategy

A newer HyperShift Operator with an older Control Plane Operator keeps the
previous StorageClass and reports `UnsupportedControlPlaneOperator`. During a
rollout the StorageClass is held until the new operator is the only one running.

## Operational Aspects of API Extensions

No webhooks or aggregated API servers, so no new SLIs. Failure modes: the
StorageClass cannot provision, or the CSI driver fails or is slow. etcd keeps
running with at most one member down.

## Support Procedures

* Check `EtcdStorageClassUpToDate` on the HostedCluster.
* See which members are done:
  `oc get pvc -n <control-plane-namespace> -o custom-columns=NAME:.metadata.name,CLASS:.spec.storageClassName`
* Pausing reconciliation with `pausedUntil` stops the migration between members.
  A pause that starts after the StatefulSet was deleted and before it is created
  again leaves the etcd pods running without a StatefulSet until reconciliation
  resumes, so the guide advises against pausing while the condition says
  `recreating the StatefulSet`.
* To undo, set the previous StorageClass. Moved members are moved back the same
  way. When the HostedCluster did not set one, the PVCs use the StorageClass that
  was the default when they were created, and that name can be set. A cluster
  created with `storageClassName: ""` uses PersistentVolumes without a
  StorageClass; an empty string cannot be set after creation, so it can only
  move to another named StorageClass, not back.
* A shard with `storage.type: PersistentVolume` but no StorageClass of its own
  keeps an explicit override when its StorageClass is changed and then set back,
  because an override cannot be removed. Later changes of the main StorageClass then do not reach that
  shard, and it has to be changed on its own.
