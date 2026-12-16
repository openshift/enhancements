---
title: vsphere-storage-transfer-vmo
authors:
  - "@gnufied"
reviewers:
  - "@jsafrane"
  - "@dobsonj"
approvers:
  - "@jcpowermac"
api-approvers:
  - "@JoelSpeed"
creation-date: 2026-10-21
last-updated: 2026-10-21
status: implementable
tracking-link:
  - https://redhat.atlassian.net/browse/STOR-3166
see-also:
  - https://github.com/openshift/enhancements/pull/1961
replaces: []
superseded-by: []
---

# vSphere Storage Transfer with VMO

## Summary

Extend VMO with storage migration for vSphere CSI volumes as phase two of the
OpenShift cluster migration workflow. VMO will copy CNS volumes to datastores in
the destination vCenter environment and remap volumes, including topology,
without requiring cluster reinstallation or application-level migration.
Migration is coordinated per namespace: customers quiesce and resume workloads,
manage workload placement, and approve validation and optional source cleanup.

## Motivation

The cluster migration work tracked by
[OCPSTRAT-2677](https://redhat.atlassian.net/browse/OCPSTRAT-2677) covers moving
existing OpenShift 4.18+ clusters from vSphere/vCenter 7.x/8.x and VCF 5.x to
VCF9/VVF9, but does not cover vSphere CSI storage. Customers need a storage
migration path to complete these infrastructure upgrades while minimizing manual
work and downtime.

### User Stories

- As a cluster administrator, I want to migrate my cluster's vSphere CSI storage
  to a new vCenter environment so that I can upgrade the underlying infrastructure
  without reinstalling OpenShift or performing application-level migration.

### Goals

- Enable migration of vSphere CSI volumes to the destination vCenter environment.
- Preserve usable volume mappings, including topology, after migration.
- Minimize manual work and downtime during migration.

### Non-Goals

- Implement the infrastructure migration already covered by OCPSTRAT-2677.
- Implement cross-vCenter volume relocation using `CnsRelocateVolume` in this phase.
- Quiesce customer workloads or modify them to fit the target topology.
- Migrate raw block volumes or copy snapshot data.

## Proposal

VMO will copy CNS volumes to new datastores using
[`migtools/pvc-transfer`](https://github.com/migtools/pvc-transfer) as a library,
then remap the volumes, including topology. The copy mechanism should allow a
future replacement of `rsync` with `CnsRelocateVolume` when cross-vCenter volume
relocation becomes feasible.

It should be noted that - this enhancement on purpose omits some implementation details for brevity, so as enhancement remains readable and be read in one sitting. 

### Workflow Description

Without being too verbose following is plan details about how CNS migration of volumes between vCenters will work using VMO:

1. With `VmwareCloudFoundationMigration.spec.migrateStorage` enabled, set
   `spec.state: Planning` and wait for `StoragePlanned=True` with reason
   `Completed` before setting `Running`. Skipping Planning reports
   `Ready=False` with reason `PlanningRequired`. See [why Planning is
   required](#why-vcfm-must-start-in-planning-phase-for-storage-migration).

2. At this stage customer is expected to specify `failureDomainMappings`, `storageClassMapping` if required in VCFM object. See API changes below for more information. This is required so as we can accurately map source and target vcenter deployment targets.

3. Once VMO is in `Planning` mode - VMO will create a inventory of vSphere-backed PVCs per namespace, resolves
   target failure domains and the volume mover, and reports blockers through a `StorageWorkloadMigration` object in each affected namespace. See API changes below for more details.

4. After the migration enters `Running`, VMO configures multi-site and
   reuses worker preparation from `ensureWorkloadMigrated` without retiring
   source workers. VMO labels source and target Nodes and MachineSets with
   `migration.openshift.io/site`, set
   to `<migration-uid>-source` or `<migration-uid>-target`. Before opening
   target workers to scheduling, VMO must verify that workloads can only
   land where their source volumes can attach or fence target workers from
   those workloads. Otherwise, a Pod evicted during precopy could land on a
   target worker that cannot mount its source volume. A target-worker taint
   must still let required OpenShift components become ready. A scheduling
   gate for affected Pods or customer-managed quiescence without precopy
   are alternatives.

5. During `Running`, VMO continues to discover source PVCs, including in
   newly discovered namespaces, and creates or updates the affected
   `StorageWorkloadMigration` objects. A blocker pauses the affected
   namespace and prevents VMO from draining or deleting source workers.
   Other namespaces can continue.

6. Once target capacity is ready and schedulable, VMO revalidates the
   namespace, prepares target volumes, and performs optional precopy.
   Each namespace reports `AwaitingQuiesce` on its
   `StorageWorkloadMigration` object.

7. The customer stops all consumers, suspends mechanisms that could recreate writers, and sets `spec.actions.finalCopyApproved: true` in `StorageWorkloadMigration` object. VMO independently verifies quiescence and attachments before the authoritative final copy.

8. VMO performs and verifies the final copy of every inventoried, supported
   vSphere-backed PVC while the namespace remains quiesced. Only after all
   copies are verified does VMO release the transfer Pods and attachments and
   rebind the original PVC names to target PVs. VMO checks the target bindings
   after cutover, then reports `AwaitingPlacementUpdate` and waits for the
   customer to update placement.

9. At `AwaitingPlacementUpdate`, the customer adds the published target-site constraint to the Namespace's `openshift.io/node-selector`, preserving unrelated constraints. For example:


    ```yaml
    metadata:
     annotations:
       openshift.io/node-selector: >-
         migration.openshift.io/site=<migration-uid>-target
    ```
   

10. VMO validates placement before reporting `ReadyForResume` in `StorageWorkloadMigration` object, which means customer can at this point resume the workloads.
   
11. The customer resumes workloads through their authoritative configuration.
    VMO checks target placement, volume handles, attachments, and readiness,
    and reports `Validating`. After validation succeeds and the customer sets
    `spec.actions.validationApproved: true`, VMO reports
    `WorkloadMigrationComplete`. Source worker retirement can proceed once
    all affected namespaces reach that point.

12. After the source workers are gone, VMO reports `AwaitingPlacementCleanup`.
    The customer removes the temporary target-site selector from workload
    Namespaces, preserving unrelated constraints. VMO removes its temporary
    selectors from supported OpenShift system Namespaces. Once no Namespace
    selectors depend on the migration site labels, VMO removes those labels
    from Nodes and MachineSets and reports `Succeeded`.

13. Removal of data from source vCenter is optional at this stage and will be targeted in next phase.


We execute these steps for every namespace that has pods/pvcs that are using vSphere CSI volumes.

#### Why VCFM must start in `Planning` phase for storage migration

The reason for doing this is - we want users to be accurately aware of what they are getting into. We do not want to do a lot of upfront work only to find migration is blocked for one or more reasons. We want to assess this even before new workers are created and 2nd vCenter is configured. 

Adding 2nd vCenter is a configuration which only had one failure-domain before could disrupt existing workloads and pod scheduling may break (because of PV's nodeAffinity) and hence it is important to validate all of storage migration before starting any work for infrastructure reconfiguration.


### API Extensions

#### VmwareCloudFoundationMigration changes

```yaml
spec:
  migrateStorage: <true|false>  # opt-in for enabling storage migration
  FailureDomainMappings []FailureDomainMapping  # already exists
  state: Planning
  storage:
    # Volume mover used to copy data (see "Volume movers"). Defaults to Auto.
    # this exists to support CnsRelocateVolume in future
    dataMigrationStrategy: <Auto|Rsync>
    # Optional; default chosen through workload contention testing.
    bandwidthLimitMiBPerSecond: <positive integer>
    # optional
    storageClassMapping: 
      - source: thin-csi
        target: thin-csi-2
```

* `storageClassMapping` exists to support the case of SCs with `datastoreurl` or to support vSphere volumes which were migrated from in-tree etc.
* `failureDomainMappings` support migration of one zonal cluster to another.
* A customer may override the mapped target failure domain for an individual source PVC by adding below annotation:

  ```yaml
  metadata:
    annotations:
      migration.openshift.io/target-failure-domain: target-b
  ```

If VMO can't map every vSphere PV/PVC in the cluster to a datastore in target vCenter VMO will block migration during planning phase.

The API server allows adding, editing, or removing `spec.storage` only before
`status.startTime` is set and when both the old and new `spec.state` are
`Pending` or `Planning`. Submit storage edits before switching to `Running`.
If migration has not started, you can switch back to `Planning` without
changing storage, then edit the storage settings and review the updated plan.

#### StorageWorkloadMigration

During Planning, VMO creates one `StorageWorkloadMigration` in every namespace that contains a vSphere-backed PVC. Keeping it in the workload namespace lets it own the namespace's `VolumeCopy` objects; each `VolumeCopy` can in turn own its transfer Pods, temporary target PVC etc.

Example:

```yaml
apiVersion: migration.openshift.io/v1alpha1
kind: StorageWorkloadMigration
metadata:
  name: vcf-storage-<short-migration-uid>
  namespace: payments
spec:
  migrationRef:
    name: cluster
    uid: <migration-uid>
  actions:
    finalCopyApproved: false
    validationApproved: false
status:
  phase: Planning
  volumes: []
  consumers: []
  conditions: []
```

Customers write only `spec.actions`. VMO writes only `status`. VMO must never advance progress by changing the object's spec.

Following is tentative API of various migration phases recorded in `StorageWorkloadMigration`  object. Since a condition like API for phases is more user friendly and easier to support, we will replace `status.phase` with something like `status.migrationCondition`. 

| Phase | Meaning |
| :---- | :---- |
| `Planning` | VMO inventories the namespace, resolves targets, and reports blockers. |
| `PreparingTargets` | The volume mover prepares and VMO verifies target volumes and target ownership. |
| `PreCopying` | The volume mover runs optional, non-authoritative seed copies. Skipped if the mover does not support precopy. |
| `AwaitingQuiesce` | VMO waits for the customer to stop all consumers and approve the final copy. |
| `FinalCopying` | VMO verifies quiescence, runs the authoritative copies, and checks data integrity before cutover. |
| `CuttingOver` | The volume mover releases its attachments and VMO rebinds the original PVC names to the target PVs. |
| `AwaitingPlacementUpdate` | VMO waits for the customer to add the published target-site selector to the Namespace. |
| `ReadyForResume` | Storage and placement are ready and VMO asks the customer to resume the workloads. |
| `Validating` | VMO validates the resumed workloads while the customer performs application validation. |
| `WorkloadMigrationComplete` | Storage cutover and workload validation are complete; source compute retirement may proceed. |
| `AwaitingPlacementCleanup` | Source workers are gone and VMO waits for the customer to remove the temporary Namespace selector. |
| `CleaningPlacement` | VMO verifies the Namespace change and removes migration labels from Nodes and MachineSets. |
| `Succeeded` | Workload migration and all required cleanup are complete. |
| `Failed` | An unrecoverable error requires an explicit recovery action. Retriable waits remain in their current phase with conditions describing the problem. |

`status.conditions` reports readiness, blockers, retries, and customer actions within the current phase. A Planning blocker therefore leaves `phase: Planning` and sets an explanatory condition; it does not change the phase to `Blocked`.

Planning inventory records object identity, not names alone:

```yaml
status:
  volumes:
    - sourcePVC: {name: data-database-0, uid: <pvc-uid>}
      sourcePV:
        name: pvc-1234
        uid: <pv-uid>
        volumeHandle: <source-fcd-uuid>
      targetFailureDomain: target-a
  consumers:
    - apiVersion: apps/v1
      kind: StatefulSet
      name: database
      uid: <statefulset-uid>
```

VMO revalidates this inventory when the migration changes to `Running`,
before precopy, and before each disruptive transition. Newly discovered
or changed volumes are replanned from their current identities while the
namespace is still in `Planning`, including during `Running`. After a
namespace starts execution, inventory changes must preserve existing copy
and cutover checkpoints. A new or replaced PVC or PV invalidates the
affected plan; VMO requires a fresh plan for the affected volume before
continuing and never adopts a same-name replacement into an existing copy.

`status.consumers` is informational. It lists the workload controllers observed consuming the
namespace's PVCs, so the customer knows what to stop and resume, and VMO knows which workloads to
check for readiness during `Validating`. A changed or replaced consumer does not block progress;
safety relies on PVC and PV identities and on the Pod and VolumeAttachment checks. Approval fields
never suppress identity, placement, attachment, or writer checks.


#### VolumeCopy


Since data migration can take long time, we track migration of each PVC via corresponding `VolumeCopy` object:

```go
type VolumeCopy struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	Spec   VolumeCopySpec   `json:"spec"`
	Status VolumeCopyStatus `json:"status,omitempty"`
}
```

`VolumeCopy.spec.method` records the volume mover resolved during Planning and is immutable, like `targetFailureDomain`. Mover-specific progress lives in a per-method field of `VolumeCopy.status` (for example `status.rsync`). The `VolumeCopy` objects have `ownerRef` set to `StorageWorkloadMigration` object of that namespace.

#### Volume Migration blockers

Planning blocks migration for the following reasons, scoped to inventoried vSphere-backed volumes:

1. The PV uses raw block mode (`volumeMode: Block`).
2. The PVC belongs to a generic ephemeral volume.
3. The PV is not `Bound`, including `Available` or `Released` PVs.
4. The PV has no matching PVC, or the binding's UID or volume name is inconsistent.
5. The resolved target StorageClass does not exist.
6. An Immediate-binding source StorageClass lacks an explicit `storageClassMapping`.
7. A source StorageClass with `datastoreurl` or `allowedTopologies` lacks an explicit `storageClassMapping`.
8. The resolved target StorageClass cannot provision a suitable volume in the target failure domain.
9. A policy referenced by the target StorageClass is missing or incompatible with the target datastore.
10. The target failure domain cannot be resolved.
11. The PVC's target-failure-domain override names an unknown target.
12. A non-terminal Pod uses PVCs mapped to different target failure domains.
13. Source and target failure domains share the same region and zone.
14. For a single target, configured CSI topology categories differ from `openshift-zone` and `openshift-region`.
15. A PVC is in an `openshift-*` or `kube-*` namespace without a supported quiesce procedure.
16. The target datastore lacks sufficient free capacity for all volumes planned onto it.

VMO must check aggregate target datastore capacity during Planning and recheck
before precopy and final copy. A final-copy `NoSpace` failure must keep the
namespace quiesced, preserve source data and copy checkpoints, and allow retry
after sufficient capacity is restored.

Source StorageClasses with Immediate binding, `datastoreurl`, or
`allowedTopologies` are supported through explicit `storageClassMapping` entries.
Planning validates the resolved target class; source-class settings alone do not
block migration when a suitable target class is mapped.
The plan defers verification of the CSI operator's default policy to target
preparation, since it is created in the target vCenter after Planning. Planning
currently permits only `openshift-monitoring` and `openshift-image-registry`
among platform namespaces.


### Topology Considerations

#### Hypershift / Hosted Control Planes

At this point vSphere does not support Hypershift so this does not apply to this enhancement.

#### Standalone Clusters

Applies to OpenShift clusters on vSphere undergoing VMO migration. Detailed
placement rules are described below.

#### Single-node Deployments or MicroShift

vSphere although support single node Deployment, I am not sure if VMO will support migration of such clusters to another vCenter.

#### OpenShift Kubernetes Engine

TBD.

### Implementation Details/Notes/Constraints

#### Using VolumeMover to support pluggable data moving strategy

One of the key goals of this KEP is make actual mechanism of copying volumes pluggable. At some point if `CnsRelocateVolume` supports moving
volumes between vCenters, we would like to replace current rsync-based mechanism from `pvc-transfer` library with something like `CnsRelocateVolume`.

To this end both Rsync and `CnsRelocateVolume` will use `VolumeMover` interface to actually move the data.

```go
type VolumeMover interface {
	Method() migrationv1alpha1.VolumeCopyMethod
	Capabilities() MoverCapabilities

	// Validate runs during Planning and returns blockers. It never mutates anything.
	Validate(ctx context.Context, plan VolumePlan) []Blocker

	Prepare(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (StepResult, error)
	PreCopy(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (StepResult, error)
	FinalCopy(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (StepResult, error)
	// Verify reports data-integrity evidence for the completed final copy.
	Verify(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (StepResult, error)
	// Release removes mover-owned Pods and attachments before cutover.
	Release(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (StepResult, error)
	// TargetVolume returns the target volume handle, capacity, and node affinity used by cutover.
	TargetVolume(ctx context.Context, vc *migrationv1alpha1.VolumeCopy) (TargetVolumeRef, error)
}

type MoverCapabilities struct {
	SupportsPreCopy bool // incremental, non-authoritative seed copies
	ConsumesSource  bool // the source FCD no longer exists after FinalCopy
	VolumeModes     []corev1.PersistentVolumeMode
	AccessModes     []corev1.PersistentVolumeAccessMode
}
```

In the proposed `CnsRelocateVolume` flow, VMO would skip precopy. After the
customer sets the migration to `Running`, they would wait for
`StorageWorkloadMigration` to report `AwaitingQuiesce`, stop their workloads,
and set `spec.actions.finalCopyApproved`, as in the rsync flow. Relocation
consumes the source volume, so VMO could not roll back by rebinding the
original source volume after relocation.

#### Transfer admission and verification

The VMO migration reconciler grants reservations against one budget shared by
all namespaces in the migration. The `VolumeCopy` reconciler starts a pass
only with its reservation, reconciles the mover, and records the result. The
`StorageWorkloadMigration` reconciler rechecks the namespace and gates PVC
rebinding on those results.

- **Before starting a pass:** Allow one active transfer across the
  migration. Planning must resolve a finite per-transfer bandwidth cap, and
  the rsync mover must apply it. The same budget covers online precopy, final
  copy, and verification reads; final copy and verification take priority over
  new precopies. Persist each reservation against the copy UID and pass ID
  before enabling transfer I/O. On restart, recover reservations and check
  their recorded resources. Release a slot only when its processes are
  confirmed stopped or fenced. A waiting copy reports why in status.
- **Before rebinding PVCs:** After rsync finishes, compare the quiesced source
  and target through read-only mounts. Verify file contents by checksum and
  compare the paths and filesystem metadata the mover is required to
  preserve. Record the outcome in operator-owned `VolumeCopy.status`, tied to
  the final pass ID and both PVC/PV identities and volume handles. A
  successful rsync exit alone is insufficient. Missing, stale, or mismatched
  results block cutover for the namespace. Keep the volumes and checkpoints
  for retry. Before honoring final-copy approval, VMO must fence new workload
  mounts of the planned claims and check that existing writers are gone.
  Keep the fence through rebinding and placement validation. Block progress
  where VMO cannot establish quiescence, including volumes with unmanaged
  writers. A new pass, changed volume identity, or loss of quiescence
  invalidates verification. Recheck quiescence and identities before
  rebinding; customer application validation still happens after resume.

A future source-consuming mover such as `CnsRelocateVolume` would need an
equivalent verification and recovery design before VMO can admit it.

### Risks and Mitigations

- The vSphere and OpenShift configuration matrix is large and difficult to test
  exhaustively.
- Recovering or resuming migration after errors may be difficult.
- A transfer can produce an incomplete or corrupted target. Cutover requires
  successful verification of every volume in the namespace.
- Long-running copies and checksum scans can contend with production
  workloads. Bound concurrent I/O and throttle rsync traffic as described
  above. The bandwidth cap does not bound datastore I/O; exercise production
  workload contention when choosing the defaults.
- The CRDs and transfer Pods can grant access to source data or authorize a
  disruptive action. Before enabling transfer Pods, VMO maintainers will
  request an OpenShift Product Security review of the CRDs, approval
  permissions, and transfer Pod configuration. Reserve `VolumeCopy` writes
  and migration status writes for VMO, and keep approvals restricted to
  authorized migration administrators. If approvals are delegated, admission
  must restrict edits to `StorageWorkloadMigration.spec.actions`; RBAC alone
  cannot do this.
  Require read-only source mounts, a dedicated ServiceAccount with the
  minimum SCC privileges, and authenticated, encrypted transport with
  per-pass credentials. Verify that namespace users cannot take over the
  transfer identity, Pods, credentials, or endpoints under OpenShift
  admission and NetworkPolicy.

VMO records PVC/PV UIDs and volume handles and revalidates inventory when
entering `Running`, before precopy, and before disruptive transitions. It
never adopts a same-name object with a different UID.
Customer approvals do not bypass identity, placement, attachment, or writer
checks. Source cleanup requires separate approval after validation and rollback
retention, unless explicit early cleanup acknowledgement applies.

### Drawbacks

The broad configuration matrix increases testing and support complexity.

## Alternatives (Not Implemented)

`CnsRelocateVolume` is a potential future alternative to `rsync` when moving CNS
volumes between vCenters becomes feasible.

## Open Questions [optional]

- What configuration and version combinations will be supported?
- What downtime is required for migration?

## Test Plan

I think we need to test following scenarios at very minimum:

1. Single zone OCP cluster migration from one vCenter to another.
2. Zonal OCP cluster migration with more than one datacenter ---> Zonal target vCenter with more than one datacenter
3. Single zone OCP cluster migration from one vCenter to another with RWX volumes.
4. Single zone ocp cluster with in-tree PVs --> Single zone target vCenter
5. Single zone OCP cluster with datastore URL storage classes --> Single zone target vCenter


We may have to test additional configurations such as:

1. Zonal OCP cluster migration with more than one datacenter ---> Single zone target vCenter
2. Zonal OCP cluster migration with more than one computer cluster ---> Zonal target vCenter with more than one compute cluster


At this stage, I don't know how much we will be able to automate via e2e. But we will try to automate as much as possible.

Also exercise the safety checks:

- Add a namespace or PVC after entering `Running` and verify that VMO
  refreshes the inventory. Verify that a blocker pauses only the affected
  namespace and prevents retirement of source workers.
- Corrupt a target after final copy, report success for an old pass, and
  exercise loss of quiescence during verification. In each case, verify
  that no PVC in the namespace is rebound.
- Queue copies in multiple namespaces and restart VMO with a pass still
  active. Verify that transfers and verification stay within the shared
  concurrency limit and that rsync applies the configured bandwidth cap.
- With real OpenShift admission and a default-deny NetworkPolicy, verify
  that namespace users cannot authorize a copy or take over its transfer
  resources, and that the authorized transfer cannot write to the source.

## Graduation Criteria

STOR-3166 requires passing end-to-end CI tests, completed documentation,
successfully executed QE scenarios, and merged engineering stories. Release
milestones beyond Tech Preview are TBD; the plan targets Tech Preview in
OpenShift 5.1.

### Dev Preview -> Tech Preview

TBD

### Tech Preview -> GA

TBD.

### Removing a deprecated feature

Not applicable

## Upgrade / Downgrade Strategy

Not applicable

## Version Skew Strategy

We may want to backport this operator to older versions of Openshift as long as older version of Openshift supports multi-vcenter topology.

## Operational Aspects of API Extensions

`StorageWorkloadMigration.status` is the durable customer interface; Events are
supplemental. Conditions report blockers and retries within the current phase.
Retriable waits keep their phase; unrecoverable errors enter `Failed` and require
explicit recovery. Observed workload consumers are informational; safety checks
use PVC/PV identities, Pods, and VolumeAttachments. VMO observes
customer-applied selectors on workload Namespaces and does not edit them.

### Monitoring and Observability

I think use case of monitoring of progress of migration from Customer perspective is covered by different states recorded in `StorageWorkloadMigration` and `VolumeCopy` objects. Those objects accurately tell the user how far the data migration has progressed and where it is stuck. I am not sure adding any prometheus metrics for user monitoring will improve the situation.

In general though I think we want to report metrics for clusters that have been migrated this way successfully and those that failed to migrate via telemetry. This will be useful to record and know. 

We should also report how PVs were migrated and how long the overall migration took place.

## Support Procedures

- Planning and target-preparation failures leave applications on source storage.
  Precopy failures leave the source authoritative and may be retried.
- Final-copy or cutover failures leave the namespace quiesced by default and
  preserve recorded source and target identities. Pausing preserves checkpoints,
  quiescence, and placement fences. A blocked namespace prevents source cleanup.
- Before target writes, rollback may restore source bindings and placement,
  except for source-consuming movers(Not implemented currently). After a workloads however writes to the target PVC such rollback will not be possible, so users must be informed about that.

### Must gather

As part of this operator we need to ship a must-gather image which can be used for collecting cluster resources which were created for migration. Following resources must be collected for this:

- VmwareCloudFoundationMigration object
- StorageWorkloadMigration
- `VolumeCopy` objects
- `PersistentVolumeClaim` objects

## Infrastructure Needed [optional]

As according to Test Plan we will need access to more than one vCenter with following topologies:

1. Single zone vCenters with RWX volumes
2. Zonal vCenters with multiple datacenters
