---
title: gcp-hyperdisk-iops-throughput
authors:
  - "@bhuvi-op"
reviewers:
  - "@barbacbd" # GCP installer / CAPG
  - "@patrickdillon" # installer
  - "@jcpowermac" # installer / platform
approvers:
  - "@patrickdillon"
api-approvers:
  - TBD
creation-date: 2026-12-31
last-updated: 2026-12-31
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-4198
  - https://redhat.atlassian.net/browse/RFE-8551
status: implementable
see-also:
  - "/enhancements/installer/azure-data-disk-iops-throughput.md"
---

# GCP Hyperdisk Boot Disk IOPS/Throughput Configuration

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Graduation criteria for dev preview, tech preview, GA
- [ ] User-facing documentation is created in [openshift/openshift-docs]

## Summary

This enhancement adds GCP Hyperdisk performance tunables — `provisionedIops` and `provisionedThroughput` — across all OpenShift machine creation pathways:

- openshift-installer (`install-config.yaml` OS disk)
- ControlPlaneMachineSet (CPMS)
- MachineSet (Machine API)

Today OpenShift can select Hyperdisk disk types (for example `hyperdisk-balanced`) for GCP boot disks, but cannot set provisioned IOPS or throughput. That gap blocks customers on N4 / N4D / N4A (and other Hyperdisk-required families) from matching GKE and GCP Compute capabilities for I/O-intensive workloads.

## Motivation

GCP is migrating customers from Persistent Disk to Hyperdisk. Several modern machine families (including N4, N4D, and N4A) require Hyperdisk; Persistent Disk is not supported on those families. Hyperdisk Balanced exposes independently provisioned IOPS and throughput, which customers need for latency-sensitive control-plane and data-path workloads.

GKE already exposes Hyperdisk boot-disk IOPS/throughput tunables (gcloud flags and ComputeClass CRDs). OpenShift as of OCP 4.21 has no way to configure `provisionedIops` or `provisionedThroughput` in install-config, MachineSet, or CPMS. This is table-stakes storage configuration across cloud providers (AWS gp3/io2, Azure Premium SSD v2 / Ultra SSD).

Customer demand is tracked by RFE-8551 (Ford Motor Company) and adjacent Hyperdisk throughput demand in RFE-9545.

### User Stories

* As an OpenShift administrator deploying on GCP, I want to set Hyperdisk boot-disk IOPS and throughput in `install-config.yaml` so control-plane and worker nodes are created with the required performance at day-0.
* As an OpenShift administrator, I want the same tunables on MachineSet and ControlPlaneMachineSet provider specs so day-1 / day-2 scaled nodes match install-time performance.
* As an OpenShift administrator on N4+ instance families, I want OpenShift to expose the same Hyperdisk performance knobs already available in GKE / Compute Engine.

### Goals

- Extend GCP OS disk configuration in `install-config.yaml` with optional `provisionedIops` and `provisionedThroughput`.
- Propagate those values into installer-generated CAPG `GCPMachine` / `GCPMachineTemplate` manifests used for day-0 provisioning.
- Extend `GCPMachineProviderSpec` / `GCPDisk` in `openshift/api` so MachineSet and CPMS can specify the same tunables.
- Have machine-api-provider-gcp (MAPG) and CPMS consume the fields and pass them to the GCE disk create API.
- Validate that tunables are only accepted for Hyperdisk-capable disk types; defer GCP numeric limit enforcement to the Compute API where practical.
- Document supported disk types, parameter meaning, and the GCP live-update rate limit (one IOPS/throughput change per disk per 4 hours) for any future day-2 mutation path.

### Non-Goals

- PVC / StorageClass-level IOPS/throughput tuning (covered by OCPSTRAT-3746 and GCP PD CSI StorageClass parameters).
- Adding new Hyperdisk disk type enums beyond what OpenShift already supports for machine boot disks (disk type selection already exists since OCP 4.16–4.18).
- Day-2 live mutation of IOPS/throughput on already-provisioned disks (future work; must surface GCP’s 4-hour rate limit).
- Semantic validation of every GCP IOPS/throughput combination against published per-size / per-machine limits in the installer (limits change over time; Compute API rejects invalid values at create time).
- Hyperdisk Storage Pool attachment for machine boot disks (out of scope unless required later).

## Proposal

### Workflow Description

**cluster administrator** is a user responsible for installing and configuring an OpenShift cluster.

1. The cluster administrator edits `install-config.yaml` and, for a GCP machine pool, sets `platform.gcp.osDisk.diskType` to a Hyperdisk type (for example `hyperdisk-balanced`) and optionally sets `provisionedIops` / `provisionedThroughput`.
2. The administrator runs `openshift-install create cluster` (or `create manifests` then create).
3. The installer validates that tunables are only set for Hyperdisk disk types, then writes:
   - CAPG `GCPMachine` / template objects used for bootstrap and control-plane / compute provisioning (CAPI day-0 path)
   - Machine API / CPMS provider specs that retain the tunables for post-install lifecycle
4. CAPG / MAPG pass `provisionedIops` and `provisionedThroughput` into GCE `AttachedDiskInitializeParams` when creating boot (and optionally additional) disks.
5. For day-1 / day-2, administrators set the same fields on MachineSet or CPMS `providerSpec` disks; MAPG / CPMS apply them on new machine provisioning.

#### Example Configuration

Example `install-config.yaml` with Hyperdisk boot-disk tunables:

```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: mycluster
platform:
  gcp:
    projectID: my-project
    region: us-central1
controlPlane:
  name: master
  replicas: 3
  platform:
    gcp:
      type: n4-standard-4
      osDisk:
        diskType: hyperdisk-balanced
        DiskSizeGB: 128
        provisionedIops: 3000
        provisionedThroughput: 140
compute:
- name: worker
  replicas: 3
  platform:
    gcp:
      type: n4-standard-4
      osDisk:
        diskType: hyperdisk-balanced
        DiskSizeGB: 128
        provisionedIops: 3000
        provisionedThroughput: 140
```

Example MachineSet / CPMS disk fragment (Machine API):

```yaml
disks:
- autoDelete: true
  boot: true
  sizeGb: 128
  type: hyperdisk-balanced
  image: <rhcos-image>
  provisionedIops: 3000
  provisionedThroughput: 140
```

### API Extensions

This enhancement modifies types across multiple OpenShift repositories, spanning both the CAPI (installer) and MAPI (MachineSet / CPMS) stacks.

#### openshift/cluster-api-provider-gcp (CAPG) — day-0 gate

Extend root-disk and attached-disk specs so CAPG can set GCE `AttachedDiskInitializeParams.ProvisionedIops` / `ProvisionedThroughput` (already present on the Compute API types CAPG uses).

```go
// On GCPMachineSpec (root / boot disk), matching RootDeviceSize / RootDeviceType:
// RootDeviceProvisionedIops is the provisioned IOPS for the root Hyperdisk.
// +optional
RootDeviceProvisionedIops *int64 `json:"rootDeviceProvisionedIops,omitempty"`

// RootDeviceProvisionedThroughput is the provisioned throughput (MiB/s) for the root Hyperdisk.
// +optional
RootDeviceProvisionedThroughput *int64 `json:"rootDeviceProvisionedThroughput,omitempty"`
```

```go
// On AttachedDiskSpec (additional disks):
// ProvisionedIops is the provisioned IOPS for Hyperdisk volumes.
// +optional
ProvisionedIops *int64 `json:"provisionedIops,omitempty"`

// ProvisionedThroughput is the provisioned throughput in MiB/s for Hyperdisk volumes.
// +optional
ProvisionedThroughput *int64 `json:"provisionedThroughput,omitempty"`
```

`InstanceImageSpec` / `instanceAdditionalDiskSpec` in CAPG must copy non-nil values into `compute.AttachedDiskInitializeParams`.

Precedent: CORS-3561 added `hyperdisk-balanced` / `pd-balanced` disk type support by extending CAPG disk typing; IOPS/throughput follows the same layering.

#### openshift/api — day-1 gate (MachineSet / CPMS)

Extend `GCPDisk` in `machine/v1beta1/types_gcpprovider.go`:

```go
type GCPDisk struct {
    AutoDelete bool              `json:"autoDelete"`
    Boot       bool              `json:"boot"`
    SizeGB     int64             `json:"sizeGb"`
    Type       string            `json:"type"`
    Image      string            `json:"image"`
    Labels     map[string]string `json:"labels"`
    EncryptionKey *GCPEncryptionKeyReference `json:"encryptionKey,omitempty"`

    // provisionedIops is the provisioned IOPS for Hyperdisk boot/data disks.
    // Only valid when type is a Hyperdisk type (for example hyperdisk-balanced).
    // +kubebuilder:validation:Minimum=1
    // +optional
    ProvisionedIops *int64 `json:"provisionedIops,omitempty"`

    // provisionedThroughput is the provisioned throughput in MiB/s for Hyperdisk disks.
    // Only valid when type is a Hyperdisk type (for example hyperdisk-balanced).
    // +kubebuilder:validation:Minimum=1
    // +optional
    ProvisionedThroughput *int64 `json:"provisionedThroughput,omitempty"`
}
```

#### openshift/installer

Extend installer `pkg/types/gcp` `OSDisk`:

```go
// ProvisionedIops is the provisioned IOPS for Hyperdisk OS disks.
// +kubebuilder:validation:Minimum=1
// +optional
ProvisionedIops *int64 `json:"provisionedIops,omitempty"`

// ProvisionedThroughput is the provisioned throughput in MiB/s for Hyperdisk OS disks.
// +kubebuilder:validation:Minimum=1
// +optional
ProvisionedThroughput *int64 `json:"provisionedThroughput,omitempty"`
```

Wire fields into:

- CAPG `GCPMachine` generation (`pkg/asset/machines/gcp/gcpmachines.go`)
- Machine API / CPMS provider spec generation (`pkg/asset/machines/gcp/machines.go`)
- install-config CRD schema (`data/data/install.openshift.io_installconfigs.yaml`)
- vendored CAPG types / CRDs as required by the installer embed

Validation (installer):

| Rule | Enforcement |
|------|-------------|
| `provisionedIops` / `provisionedThroughput` only with Hyperdisk disk types (initially `hyperdisk-balanced`) | install-config validation |
| Values must be >= 1 when set | kubebuilder / installer validation |
| Disk type still subject to existing instance-family compatibility maps | existing installer validation |
| Exact GCP IOPS/throughput ceilings | GCE API at create time |

#### openshift/machine-api-provider-gcp

Read `GCPDisk.ProvisionedIops` / `ProvisionedThroughput` and set the corresponding GCE disk create parameters when provisioning nodes from MachineSets.

#### openshift/cluster-control-plane-machine-set-operator

Ensure CPMS retains and applies the provider-spec disk tunables for control-plane machines (no separate disk schema; consumes `GCPMachineProviderSpec`).

### Topology Considerations

#### Hypershift / Hosted Control Planes

OCPSTRAT-4198 marks hosted control planes as applicable. Worker NodePools that surface GCP Machine API / CAPI disk configuration should inherit the same provider fields once the API exists. Any Hypershift-specific schema exposure is follow-on work if NodePool platform types do not already pass through `GCPMachineProviderSpec` / CAPG disk fields unchanged.

#### Standalone Clusters

Applies to standalone OpenShift on GCP for both control-plane and compute machine pools.

#### Single-node Deployments or MicroShift

Applies to single-node OpenShift when installed via the OpenShift installer on GCP. Does not apply to MicroShift.

### Implementation Details/Notes/Constraints

**Data flow (day-0 / CAPI):**

```text
install-config.yaml (osDisk.provisionedIops / provisionedThroughput)
  -> installer GCPMachine / GCPMachineTemplate
  -> CAPG InstanceImageSpec InitializeParams.ProvisionedIops / ProvisionedThroughput
  -> GCE Instances.insert attached disk
```

**Data flow (day-1 / MAPI):**

```text
MachineSet / CPMS providerSpec.disks[].provisionedIops / provisionedThroughput
  -> machine-api-provider-gcp (and CPMS-managed Machines)
  -> GCE disk create parameters
```

**Repository order (from OCPSTRAT-4198):**

| Order | Path | Repository | Change |
|------:|------|------------|--------|
| 1a | Day-0 | `openshift/cluster-api-provider-gcp` | Add provisioned IOPS/throughput to CAPG disk specs + wiring |
| 1b | Day-1 | `openshift/api` | Add fields to `GCPDisk` |
| 2 | Day-0 | `openshift/installer` | install-config fields + CAPG/MAPI manifest generation |
| 2 | Day-1 | `openshift/machine-api-provider-gcp` | Pass fields to GCE on node create |
| 2 | Day-1 | `openshift/cluster-control-plane-machine-set-operator` | Consume provider-spec fields for CPMS |

Gates 1a and 1b are independent and can proceed in parallel. Order-2 work waits on its respective gate.

**GCP API constraint:**

GCP enforces a rate limit of one `provisionedIops` / `provisionedThroughput` modification per disk per 4 hours. That limit applies to live disk updates, not to day-0 create. This enhancement only sets values at disk creation time. Any future day-2 mutate path must document and handle the rate limit.

**Field naming:**

Use GCP Compute API names (`provisionedIops`, `provisionedThroughput`) for install-config and Machine API JSON, consistent with GKE / CSI parameter naming and distinct from Azure’s `diskIOPSReadWrite` / `diskMBpsReadWrite`.

**Units:**

- `provisionedIops`: IOPS
- `provisionedThroughput`: MiB/s (GCP Compute `provisionedThroughput`)

### Risks and Mitigations

**Risk:** Invalid IOPS/throughput combinations are rejected only when GCE creates the disk.

**Mitigation:** Document supported Hyperdisk types and point to GCP Hyperdisk limits. Installer rejects tunables on non-Hyperdisk types. Optional follow-up can add conservative static ranges if support load warrants it.

**Risk:** CAPI and MAPI stacks diverge if only one path is implemented.

**Mitigation:** Ship both paths as required by OCPSTRAT-4198; installer writes both CAPG and Machine API / CPMS specs from the same install-config fields.

**Risk:** Existing clusters / older providers ignore unknown fields.

**Mitigation:** Fields are optional with `omitempty`. Version skew behavior is described below.

### Feature Gate

No new install-config feature gate is proposed for the initial implementation: Hyperdisk disk types are already generally available in the installer, and these fields are additive optional performance parameters on an already-supported disk type.

If API review or installer maintainers require a gate for graduation control, introduce a dedicated GCP Hyperdisk tunables feature gate rather than overloading unrelated gates. Final gate decision is deferred to engineering review during implementation PRs.

## Design Details

### Open Questions

1. Should CAPG expose root-disk tunables as `rootDeviceProvisionedIops` / `rootDeviceProvisionedThroughput` (mirroring `rootDeviceSize` / `rootDeviceType`), or introduce a nested root disk object? **Proposal:** mirror existing `RootDevice*` fields for minimal API churn.
2. Should tunables also apply to CAPG `additionalDisks` in this enhancement, or boot disk only for the first iteration? **Proposal:** add fields on `AttachedDiskSpec` in CAPG for completeness, but installer `install-config` scope is OS / boot disk only (matching current `osDisk`).
3. Feature gate vs GA-directly as optional fields — see Feature Gate section.
4. Exact Hyperdisk type allow-list for validation (`hyperdisk-balanced` only vs any `hyperdisk-*` OpenShift already accepts).

### Test Plan

**Unit tests:**

- Installer validation accepts tunables with `hyperdisk-balanced` and rejects them with `pd-ssd` / `pd-balanced` / `pd-standard`.
- Installer maps install-config values into CAPG root-device fields and Machine API `GCPDisk` fields.
- CAPG `InstanceImageSpec` sets `InitializeParams.ProvisionedIops` / `ProvisionedThroughput` when configured and omits them when unset.
- MAPG builds GCE disk create requests with the same fields.
- openshift/api CRD generation / verification for new `GCPDisk` fields.

**End-to-end / manual:**

- Install a GCP cluster with `n4` (or other Hyperdisk-required) machine type, `diskType: hyperdisk-balanced`, and explicit IOPS/throughput.
- Verify provisioned values with `gcloud compute disks describe`.
- Scale a MachineSet with the same disk tunables and verify new nodes.
- Confirm CPMS template retains tunables after install.

**CI:**

- Prefer extending existing GCP installer / machine-api jobs with a Hyperdisk-tunables variant where quota and machine-type availability allow.

## Graduation Criteria

### Dev Preview -> Tech Preview

- API fields merged in CAPG and openshift/api
- Installer + MAPG (+ CPMS as needed) consume fields
- Unit test coverage for validation and wiring
- Docs draft covering field meaning and Hyperdisk type constraint

### Tech Preview -> GA

- E2E or regularly executed manual verification of create-time IOPS/throughput on Hyperdisk boot disks
- Install + MachineSet scale-up paths verified
- User-facing documentation published
- Sufficient soak time without API renames

### Removing a deprecated feature

N/A

## Upgrade / Downgrade Strategy

Fields are optional. Upgrading adds the ability to set tunables on new machines; existing disks are unchanged.

Downgrading components that do not understand the fields causes them to ignore tunables: new machines get GCP Hyperdisk defaults instead of requested values. Spec objects may still retain the fields in etcd.

## Version Skew Strategy

- Older CAPG / MAPG: ignore unknown fields; disks created with Hyperdisk defaults.
- Older installer: cannot author the fields into manifests.
- Newer API with older provider: Machine objects accepted (providerSpec is opaque `RawExtension` to many layers) but performance may not match the spec until providers are upgraded.

When tunables are set, clusters need CAPG (day-0) and MAPG / CPMS (day-1) versions that understand the fields for correct provisioning.

## Operational Aspects of API Extensions

No new CRDs or aggregated APIs. Existing CAPG and Machine API types gain optional fields. No new admission webhook is required for the installer path; Machine API webhook validation may be extended to reject tunables on incompatible disk types if MAPG does not already fail closed.

## Support Procedures

**Verify requested configuration (Machine API):**

```bash
oc get machine <name> -n openshift-machine-api \
  -o jsonpath='{.spec.providerSpec.value.disks}'
```

**Verify provisioned disk performance (GCP):**

```bash
gcloud compute disks describe <disk-name> --zone <zone> \
  --format='yaml(type,sizeGb,provisionedIops,provisionedThroughput)'
```

**Common issues:**

- Tunables set with `pd-*` disk types: rejected by installer / provider validation.
- GCE rejects out-of-range IOPS/throughput: check GCP Hyperdisk limits for disk size and machine type.
- Expectation of live day-2 retune: not supported in this enhancement; GCP also rate-limits updates to once per 4 hours per disk.

## Alternatives (Not Implemented)

**Alternative 1: CSI-only / StorageClass tunables**

Rejected for this RFE. CSI covers PVCs, not node boot disks created by installer / Machine API.

**Alternative 2: Installer-only, no MachineSet / CPMS**

Rejected. Customers managing node pools post-install need day-1 parity (OCPSTRAT-4198 acceptance criteria).

**Alternative 3: Encode tunables only in CAPG and rely on MAPI→CAPI migration**

Rejected as the sole approach. OCPSTRAT-4198 notes MAPI→CAPI migration for GCP is a related but separate track (OCPSTRAT-1906). MachineSet / CPMS still require MAPI fields until that migration is complete.

## Future Enhancements (Optional)

- Day-2 live update of Hyperdisk IOPS/throughput with explicit handling of the 4-hour GCP rate limit.
- Broader Hyperdisk type coverage as OpenShift adds types.
- Hypershift NodePool first-class fields if pass-through is insufficient.
- RHACM / Hive UI exposure of the install-config fields (YAML already works via install-config Secret).

## Infrastructure Needed [optional]

GCP CI project access to machine types that require Hyperdisk (for example N4) and quota for Hyperdisk Balanced boot disks with non-default IOPS/throughput.
