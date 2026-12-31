---
title: gcp-hyperdisk-iops-throughput
authors:
  - "@bhuvi-op"
reviewers:
  # GCP installer / CAPG day-0 path and instance↔disk compatibility
  - "@barbacbd"
  # Installer architecture / CAPI embedding
  - "@patrickdillon"
  # Installer platform patterns; analogue Azure IOPS EP authoring experience
  - "@jcpowermac"
  # Machine API / CPMS providerSpec unknown-field and Diff behavior
  - "@joelspeed"
approvers:
  - "@patrickdillon"
api-approvers:
  # Machine API GCPDisk / GCPMachineProviderSpec changes in openshift/api
  - "@joelspeed"
creation-date: 2026-12-31
last-updated: 2026-12-31
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-4198
  - https://redhat.atlassian.net/browse/RFE-8551
status: implementable
see-also:
  - "/enhancements/installer/azure-data-disk.md"
replaces: []
superseded-by: []
---

# GCP Hyperdisk Boot Disk IOPS/Throughput Configuration

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Graduation criteria for dev preview, tech preview, GA
- [ ] User-facing documentation is created in [openshift/openshift-docs]

## Summary

This enhancement adds optional GCP Hyperdisk performance tunables — `provisionedIops` and `provisionedThroughput` — to every OpenShift pathway that provisions GCP boot disks: openshift-installer (`install-config.yaml` `osDisk`), CAPG day-0 provisioning, MachineSet (Machine API), and ControlPlaneMachineSet (CPMS).

OpenShift can already select Hyperdisk disk types (for example `hyperdisk-balanced`) but cannot set create-time IOPS or throughput. That leaves N4 / N4D / N4A and other Hyperdisk-required families without the performance controls customers already have in GKE and Compute Engine.

## Motivation

GCP is shifting customers from Persistent Disk to Hyperdisk. Several current machine families (including N4, N4D, and N4A) require Hyperdisk for boot disks; Persistent Disk is not supported on those families.

Hyperdisk Balanced exposes independently provisioned IOPS and throughput ([GCP docs](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced)): when unset, GCP applies defaults; when set at create time, the volume is created with the requested performance.

GKE already exposes these knobs (gcloud flags and ComputeClass). OpenShift, as of OCP 4.21, has no field in install-config, MachineSet, or CPMS to pass `provisionedIops` / `provisionedThroughput` into the GCE instance insert path.

That is a functional gap relative to peer clouds (AWS gp3/io2, Azure Premium SSD v2 / Ultra SSD) and blocks I/O-sensitive deployments that need predictable boot-disk performance at install and scale-out time.

Customer demand is tracked by [RFE-8551](https://redhat.atlassian.net/browse/RFE-8551) (Ford Motor Company), with adjacent Hyperdisk throughput demand in RFE-9545. Product tracking is [OCPSTRAT-4198](https://redhat.atlassian.net/browse/OCPSTRAT-4198).

Closest OpenShift design analogue: Azure data-disk IOPS/throughput ([enhancement PR #2017](https://github.com/openshift/enhancements/pull/2017), building on [azure-data-disk](/enhancements/installer/azure-data-disk.md)).

This proposal follows the same “optional create-time performance fields on an already-supported disk type” pattern, adapted to GCP’s CAPI (installer) + MAPI (MachineSet/CPMS) split.

### User Stories

* As an OpenShift cluster administrator deploying on GCP, I want to set Hyperdisk boot-disk IOPS and throughput in `install-config.yaml` so that control-plane and worker nodes are created with the required performance at day-0.
* As an OpenShift cluster administrator, I want the same tunables on MachineSet and ControlPlaneMachineSet provider specs so that day-1 / day-2 scaled or replaced nodes match install-time boot-disk performance.
* As an OpenShift cluster administrator on Hyperdisk-required machine families (for example N4), I want OpenShift to expose the same create-time Hyperdisk performance knobs available in GKE / Compute Engine so that I am not forced to accept GCP defaults.
* As a support engineer, I want documented verification commands (`oc` for desired state, `gcloud` for actual provisioned IOPS/throughput) so that misconfiguration and provider skew are diagnosable.

### Goals

- Add optional `provisionedIops` and `provisionedThroughput` to GCP `osDisk` in `install-config.yaml`.
- Propagate those values into installer-generated CAPG `GCPMachine` objects used for day-0 provisioning.
- Extend `machine/v1beta1.GCPDisk` in `openshift/api` so MachineSet and CPMS provider specs can express the same tunables.
- Have machine-api-provider-gcp (MAPG) set GCE `AttachedDiskInitializeParams.ProvisionedIops` / `ProvisionedThroughput` when creating disks.
- Ensure CPMS retains the fields across failure-domain injection and provider-spec Diff (vendor updated `openshift/api`; no separate disk schema).
- Reject tunables on non-Hyperdisk disk types in installer validation (and preferably MAPG / MAO validation); defer exact numeric ceiling enforcement to the GCE API.
- Document supported disk types, units, Hyperdisk Balanced ranges, and the GCP live-update rate limit for any future day-2 mutation work.

### Non-Goals

- PVC / StorageClass IOPS/throughput tuning (OCPSTRAT-3746 / GCP PD CSI parameters).
- Adding new Hyperdisk disk-type enums beyond types OpenShift already supports for machine boot disks (`hyperdisk-balanced` today).
- Day-2 live mutation of IOPS/throughput on already-attached disks (future work; GCP rate-limits to one change per disk per 4 hours).
- Encoding every GCP size-/machine-specific IOPS/throughput ceiling in the installer (limits change; GCE rejects invalid create requests).
- Hyperdisk Storage Pool attachment for machine boot disks.
- Changing default Hyperdisk performance when tunables are omitted (GCP defaults remain).

## Proposal

Add optional create-time Hyperdisk performance fields end-to-end on both stacks OpenShift uses for GCP machines:

1. **CAPI / day-0 (installer):** extend CAPG root-disk (and attached-disk) specs; installer maps `osDisk` tunables into `GCPMachine.Spec`; CAPG writes them into GCE `AttachedDiskInitializeParams` in `InstanceImageSpec`.
2. **MAPI / day-1 (MachineSet, CPMS):** extend `GCPDisk` in `openshift/api`; installer also writes the fields into Machine / CPMS provider specs; MAPG sets the same GCE initialize params when inserting instances.

Field names match the GCP Compute API and GKE/CSI conventions (`provisionedIops`, `provisionedThroughput`), not Azure’s `diskIOPSReadWrite` / `diskMBpsReadWrite`.

```mermaid
sequenceDiagram
    actor Admin
    participant IC as install-config osDisk
    participant Inst as openshift-installer
    participant CAPG as CAPG GCPMachine
    participant MAPG as MAPG Machine actuator
    participant GCE as GCE Instances.insert

    Admin->>IC: set diskType + provisionedIops/Throughput
    Admin->>Inst: create cluster
    Inst->>Inst: validate Hyperdisk-only tunables
    Inst->>CAPG: RootDevice* + provisioned fields
    Inst->>MAPG: GCPDisk provisioned fields (CPMS/MachineSet)
    CAPG->>GCE: InitializeParams.ProvisionedIops/Throughput
    Note over Admin,MAPG: Day-1 scale / replace
    Admin->>MAPG: MachineSet/CPMS providerSpec disks[]
    MAPG->>GCE: InitializeParams.ProvisionedIops/Throughput
```

### Workflow Description

**cluster administrator** is a human user who installs and operates an OpenShift cluster on GCP.

**Starting state:** The administrator has valid GCP credentials, a project/region that supports the chosen machine type and Hyperdisk Balanced, and an `install-config.yaml` targeting GCP IPI.

1. The administrator sets `platform.gcp` region/project and chooses a Hyperdisk-compatible machine type (for example `n4-standard-4`).
2. Under each machine pool’s `platform.gcp.osDisk`, the administrator sets:
   - `diskType: hyperdisk-balanced` (already supported)
   - optional `provisionedIops` (IOPS)
   - optional `provisionedThroughput` (MiB/s)
3. The administrator runs `openshift-install create cluster` (or `create manifests` then create).
4. Installer validation fails fast if tunables are set with a non-Hyperdisk `diskType` (for example `pd-ssd`).
5. Installer emits:
   - CAPG `GCPMachine` objects whose root-device fields carry the tunables (day-0 create path)
   - Machine API Machines / MachineSets / CPMS provider specs whose `disks[]` entries carry the same tunables (day-1 lifecycle)
6. CAPG and MAPG pass non-zero / non-nil values into GCE `AttachedDiskInitializeParams` at instance insert. Omitted fields leave GCP defaults.
7. After install, the administrator may edit MachineSet or CPMS provider-spec disks with the same fields; newly created machines pick up the values. Existing disks are not mutated.

**Error handling:**

- Invalid disk-type + tunable combination → installer (and ideally MAPG/MAO) validation error before cloud calls.
- Valid fields but out-of-range for size/machine → GCE rejects instance insert; error surfaces in CAPG/MAPG machine conditions / installer bootstrap failure logs.
- Tunables present in providerSpec before CPMS has vendored the updated `openshift/api` → CPMS unknown-field check can reject the providerSpec (see Version Skew).

#### Example Configuration

`install-config.yaml` (field casing matches existing installer types: `DiskSizeGB` JSON tag is historically capitalized):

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

MachineSet / CPMS `providerSpec.value.disks` fragment:

```yaml
disks:
- autoDelete: true
  boot: true
  sizeGb: 128
  type: hyperdisk-balanced
  image: projects/rhcos-cloud/global/images/<rhcos-image>
  provisionedIops: 3000
  provisionedThroughput: 140
```

Example values `3000` / `140` are the published Hyperdisk Balanced minima for typical volume sizes (≥6 GiB); administrators may raise them within [GCP size and attachment limits](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced).

### API Extensions

This enhancement extends existing APIs (no new CRDs, webhooks, or aggregated APIs). Parties owning CAPG, Machine API, installer, MAPG, and CPMS should review.

#### openshift/cluster-api-provider-gcp (CAPG) — day-0 gate

Today CAPG `GCPMachineSpec` exposes `RootDeviceSize` / `RootDeviceType`, and `InstanceImageSpec` (`cloud/scope/machine.go`) builds:

```go
disk := &compute.AttachedDisk{
    InitializeParams: &compute.AttachedDiskInitializeParams{
        DiskSizeGb:  m.GCPMachine.Spec.RootDeviceSize,
        DiskType:    path.Join("zones", m.Zone(), "diskTypes", string(diskType)),
        SourceImage: sourceImage,
        // ProvisionedIops / ProvisionedThroughput are NOT set today
    },
}
```

GCE `AttachedDiskInitializeParams` already defines `ProvisionedIops` and `ProvisionedThroughput`. CAPG must plumb optional fields into those initialize params.

**Proposed CAPG API** (mirror existing `RootDevice*` naming for boot disks):

```go
// RootDeviceProvisionedIops is the provisioned IOPS for the root Hyperdisk.
// Only applicable when RootDeviceType is a Hyperdisk type.
// +optional
RootDeviceProvisionedIops *int64 `json:"rootDeviceProvisionedIops,omitempty"`

// RootDeviceProvisionedThroughput is the provisioned throughput (MiB/s)
// for the root Hyperdisk.
// +optional
RootDeviceProvisionedThroughput *int64 `json:"rootDeviceProvisionedThroughput,omitempty"`
```

On `AttachedDiskSpec` (additional disks; installer does not expose these via `osDisk` today, but CAPG should accept them for API completeness):

```go
ProvisionedIops       *int64 `json:"provisionedIops,omitempty"`
ProvisionedThroughput *int64 `json:"provisionedThroughput,omitempty"`
```

Wiring rule: if pointer is non-nil and value > 0, set the corresponding `InitializeParams` field; otherwise omit (GCP defaults).

Precedent: CORS-3561-style CAPG disk-type extensions for `hyperdisk-balanced` / `pd-balanced`.

#### openshift/api — day-1 gate (MachineSet / CPMS)

Extend `GCPDisk` in `machine/v1beta1/types_gcpprovider.go`:

```go
// provisionedIops is the provisioned IOPS for Hyperdisk disks.
// Only valid when type is a Hyperdisk type (for example hyperdisk-balanced).
// +kubebuilder:validation:Minimum=1
// +optional
ProvisionedIops *int64 `json:"provisionedIops,omitempty"`

// provisionedThroughput is the provisioned throughput in MiB/s for Hyperdisk disks.
// Only valid when type is a Hyperdisk type (for example hyperdisk-balanced).
// +kubebuilder:validation:Minimum=1
// +optional
ProvisionedThroughput *int64 `json:"provisionedThroughput,omitempty"`
```

#### openshift/installer

Extend `pkg/types/gcp.OSDisk`:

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

Map into:

| Target | File(s) | Behavior |
|--------|---------|----------|
| CAPG `GCPMachine` | `pkg/asset/machines/gcp/gcpmachines.go` (`createGCPMachine`) | Set `RootDeviceProvisionedIops` / `RootDeviceProvisionedThroughput` alongside existing `RootDeviceType` / `RootDeviceSize` |
| Machine API / CPMS | `pkg/asset/machines/gcp/machines.go` (`provider`) | Set `GCPDisk.ProvisionedIops` / `ProvisionedThroughput` on generated disks |
| Schemas | `data/data/install.openshift.io_installconfigs.yaml`, vendored CAPG CRDs | Reflect optional fields |

**Installer validation:**

| Rule | Where |
|------|-------|
| Tunables only when `diskType` is Hyperdisk (initially `hyperdisk-balanced`, the only Hyperdisk enum value installer accepts today) | `pkg/types/gcp/validation` |
| Values ≥ 1 when set | kubebuilder tags + validation |
| Existing instance-family ↔ disk-type maps unchanged | existing validation |
| Exact IOPS/throughput ceilings for size/machine | GCE at create time |

#### openshift/machine-api-provider-gcp

Today MAPG builds disks in `pkg/cloud/gcp/actuators/machine/reconciler.go` roughly as:

```go
initParams := &compute.AttachedDiskInitializeParams{
    DiskSizeGb: disk.SizeGB,
    DiskType:   fmt.Sprintf("zones/%s/diskTypes/%s", zone, disk.Type),
    // ProvisionedIops / ProvisionedThroughput not set
}
```

Implementation: when `disk.ProvisionedIops` / `disk.ProvisionedThroughput` are non-nil and > 0, assign them on `initParams`. Prefer rejecting tunables on non-Hyperdisk `disk.Type` with a clear `InvalidMachineConfiguration` error (fail closed) rather than silently dropping.

#### openshift/cluster-control-plane-machine-set-operator

CPMS does **not** invent a separate disk schema. It unmarshals `GCPMachineProviderSpec`, injects failure-domain zone, and Diffs provider configs (already comparing `Disks` except `Image` in `providerconfig/gcp.go`).

Required CPMS work:

- Vendor the updated `openshift/api` so `provisionedIops` / `provisionedThroughput` are known fields. Until that vendor lands, CPMS `checkForUnknownFieldsInProviderSpecAndUnmarshal` can reject providerSpecs that include the new fields.
- No new CPMS controllers are required for create-time application; MAPG applies the fields when Machines are created.
- Diff behavior: changing IOPS/throughput on the CPMS template correctly appears as a provider-spec diff and can roll control-plane Machines (same as other disk field changes). Document that this replaces Machines rather than live-updating disks.

### Topology Considerations

#### Hypershift / Hosted Control Planes

- **Where disks are created:** Guest (hosted) cluster worker boot disks are created by the guest cloud provider path (Machine API / CAPI in the guest or the Hosted Cluster Config Operator / nodepool machinery depending on platform wiring), not by management-cluster etcd/KAS.
- **Management cluster:** No change to HostedControlPlane components’ own storage. No new management-cluster CRDs or webhooks.
- **Guest workers:** Once `GCPDisk` (and/or CAPG) fields exist, NodePools that pass through GCP provider configuration inherit tunables without Hypershift-specific schema **if** the NodePool platform type embeds or forwards `GCPMachineProviderSpec` / CAPG disk fields unchanged.
- **Follow-on:** If Hypershift GCP NodePool types expose only a subset of disk fields, a separate Hypershift API change may be needed to surface tunables in the NodePool API. That is out of scope for the initial standalone IPI delivery but should not block this EP.
- **Version skew:** Management and guest versions can differ; guest MAPG/CAPG must understand the fields for them to take effect.

#### Standalone Clusters

Primary topology. Applies to GCP IPI control-plane and compute pools for both day-0 (CAPG) and day-1 (MachineSet / CPMS) paths.

#### Single-node Deployments or MicroShift

- **SNO on GCP via installer:** Applies; the single control-plane node’s `osDisk` may set tunables. No material extra CPU/memory cost beyond whatever Hyperdisk performance the administrator provisions (cloud billing, not node compute overhead from OpenShift components).
- **MicroShift:** Not applicable. MicroShift does not use openshift-installer GCP machine provisioning, CAPG, MachineSet, or CPMS.

#### OpenShift Kubernetes Engine

Applies to OKE on GCP the same as OCP for installer / Machine API machine provisioning. The feature does not depend on OKE-excluded layered operators; it is platform machine configuration only.

### Implementation Details/Notes/Constraints

**Repository sequencing (from OCPSTRAT-4198):**

| Order | Path | Repository | Change | Gates |
|------:|------|------------|--------|-------|
| 1a | Day-0 | `openshift/cluster-api-provider-gcp` | CAPG fields + `InstanceImageSpec` / additional-disk wiring | Installer vendor |
| 1b | Day-1 | `openshift/api` | `GCPDisk` fields + CRD/deepcopy | MAPG, CPMS vendor |
| 2 | Day-0 | `openshift/installer` | `OSDisk` fields, validation, CAPG + MAPI manifest generation | after 1a (and 1b for MAPI manifests) |
| 2 | Day-1 | `openshift/machine-api-provider-gcp` | Set initialize params; validate disk type | after 1b |
| 2 | Day-1 | `openshift/cluster-control-plane-machine-set-operator` | Vendor `openshift/api` (unknown-field + Diff) | after 1b |

1a and 1b proceed in parallel. Order-2 items proceed in parallel after their gates.

**Hyperdisk Balanced published ranges** (informational; enforce only Hyperdisk-type membership in OpenShift validation):

| Parameter | Typical configurable range | Notes |
|-----------|----------------------------|-------|
| Size | 4 GiB–64 TiB | Installer already enforces its own `DiskSizeGB` bounds |
| IOPS | 3,000–160,000 (size-dependent below 320 GiB) | Minima differ for 4–5 GiB volumes |
| Throughput | 140–2,400 MiB/s | Coupled to provisioned IOPS per GCP rules |
| Defaults | GCP defaults if unset | OpenShift must not invent alternate defaults |

Source: [About Hyperdisk Balanced](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced).

**Units:**

- `provisionedIops`: IOPS
- `provisionedThroughput`: MiB/s (GCP Compute `provisionedThroughput`)

**GCP live-update rate limit:** One `provisionedIops` / `provisionedThroughput` modification per disk per 4 hours. This enhancement only sets values at **create** time; the limit is documented for future day-2 work and for support clarity when customers attempt manual `gcloud` updates.

**Allow-list:** Installer `OSDisk.DiskType` enum today is `pd-balanced|pd-ssd|pd-standard|hyperdisk-balanced`. Validation should allow tunables only for `hyperdisk-balanced` until additional Hyperdisk types are added to that enum.

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| GCE rejects out-of-range IOPS/throughput only at create time | Document ranges; fail fast on non-Hyperdisk types; surface GCE errors in machine conditions |
| CAPI and MAPI stacks diverge | OCPSTRAT-4198 requires both; installer writes both from the same `osDisk` fields |
| CPMS unknown-field rejection before API vendor | Sequence CPMS vendor with `openshift/api`; call out in version skew / support |
| Customers expect live day-2 retune | Explicit non-goal; document 4-hour GCP rate limit |
| Maintenance of duplicated CAPG + MAPG plumbing | Shared field names and identical GCE initialize-param mapping; optional future consolidation via MAPI→CAPI (OCPSTRAT-1906) without blocking this RFE |

**Security / UX review:** No new credentials, RBAC, or network exposure. UX is additive optional fields on an existing disk stanza; review with installer + docs for field naming and examples.

### Drawbacks

- Touches five repositories and both CAPI and MAPI stacks, increasing coordination cost versus a single-path change.
- Duplicates disk performance plumbing until GCP MAPI→CAPI migration (OCPSTRAT-1906) completes.
- Deferring numeric limit validation to GCE means some errors appear only during provisioning rather than at `install-config` validate time.
- Optional fields without a feature gate graduate as GA-shaped API surface once merged; mistakes in naming/units are harder to correct (mitigated by matching GCP API names exactly).

These drawbacks are accepted because partial delivery (installer-only or CAPG-only) fails OCPSTRAT-4198 acceptance criteria and leaves MachineSet/CPMS customers without parity.

### Feature Gate

No new install-config feature gate is proposed initially: `hyperdisk-balanced` is already generally available, and these fields are optional create-time parameters on that type.

If API or installer reviewers require gated graduation, introduce a dedicated gate for Hyperdisk tunables rather than overloading unrelated gates. Final gate decision may be made in implementation PRs without changing the field names proposed here.

## Alternatives (Not Implemented)

**1. CSI / StorageClass-only tunables**

Rejected. CSI covers PVCs, not node boot disks created by installer / Machine API.

**2. Installer / CAPG only (no MachineSet / CPMS)**

Rejected. Day-1 scale and control-plane replacement would not preserve performance; fails OCPSTRAT-4198.

**3. Wait for MAPI→CAPI migration (OCPSTRAT-1906) and implement only CAPG**

Rejected as the sole approach. Migration is related but not a blocker; customers need MAPI fields until migration completes.

**4. Nested root-disk object in CAPG instead of `RootDevice*` fields**

Rejected for this iteration. CAPG already uses flat `RootDeviceSize` / `RootDeviceType`; adding `RootDeviceProvisionedIops` / `RootDeviceProvisionedThroughput` minimizes API churn. A future nested object would be a larger redesign.

**5. Installer-side static tables of every GCP IOPS/throughput ceiling**

Rejected. Limits vary by size, machine type, and time; GCE is the source of truth. OpenShift only enforces Hyperdisk type membership and minimum ≥ 1.

## Open Questions

1. **Feature gate:** ship as ungated optional fields (proposed) vs dedicated Tech Preview gate? Prefer ungated unless API review objects.
2. **MAO webhook:** add explicit rejection of tunables on `pd-*` types in machine-api-operator, or rely on MAPG `InvalidMachineConfiguration`? Prefer both installer + MAPG; MAO webhook optional hardening.
3. **Hypershift NodePool first-class fields:** confirm pass-through sufficiency after API lands; track follow-on if not.

Resolved for this EP:

- CAPG root naming → `RootDeviceProvisionedIops` / `RootDeviceProvisionedThroughput`.
- Installer scope → boot `osDisk` only; CAPG `AttachedDiskSpec` still gains fields for completeness.
- Allow-list → `hyperdisk-balanced` only until installer enum grows.
- CPMS → vendor bump required; no separate disk API.

## Test Plan

**Unit tests**

- Installer validation: accept tunables with `hyperdisk-balanced`; reject with `pd-ssd` / `pd-balanced` / `pd-standard`; reject values < 1.
- Installer mapping: `osDisk` → CAPG `RootDevice*` fields and → Machine API `GCPDisk` fields preserve values (including omitempty when unset).
- CAPG: `InstanceImageSpec` sets `InitializeParams.ProvisionedIops` / `ProvisionedThroughput` only when configured.
- MAPG: reconciler initialize params include fields when set; non-Hyperdisk + tunables → clear error.
- openshift/api: CRD generation / verification for new `GCPDisk` properties.
- CPMS: unmarshalling providerSpec with new fields succeeds after API vendor; Diff detects IOPS/throughput changes.

**Integration / e2e / manual**

- Install GCP cluster with Hyperdisk-required machine type (for example N4), `diskType: hyperdisk-balanced`, explicit IOPS/throughput.
- Verify with `gcloud compute disks describe … provisionedIops,provisionedThroughput`.
- MachineSet scale-up with same disk tunables.
- CPMS template retains fields post-install; optional rolling replacement after template IOPS change.
- Negative: install-config with `pd-ssd` + tunables fails validation.

**CI**

- Extend existing GCP installer / machine-api jobs with a Hyperdisk-tunables variant where quota and N4 (or equivalent) availability allow. If periodic-only, document manual verification for GA.

**Managed offerings**

- Same provider fields apply wherever MachineSet/CPMS or installer GCP IPI is used; no separate managed API in this EP.

## Graduation Criteria

### Dev Preview -> Tech Preview

- CAPG + `openshift/api` fields merged
- Installer + MAPG consume fields; CPMS vendors API
- Unit coverage for validation and initialize-param wiring
- Docs draft: field meaning, units, Hyperdisk-type constraint, verification commands

### Tech Preview -> GA

- Create-time IOPS/throughput verified on Hyperdisk boot disks (install + MachineSet scale-up)
- CPMS retention / Diff behavior verified
- User-facing documentation in [openshift/openshift-docs](https://github.com/openshift/openshift-docs/)
- Sufficient soak without API renames
- E2E or regularly executed job covering at least one Hyperdisk tunables install path for non-optional GA

### Removing a deprecated feature

N/A

## Upgrade / Downgrade Strategy

- **Upgrade, keep previous behavior:** do nothing; omitted fields keep GCP Hyperdisk defaults.
- **Upgrade, use enhancement:** set tunables on new installs or on MachineSet/CPMS disks for newly created Machines. Existing disks are unchanged.
- **Downgrade providers:** older CAPG/MAPG ignore unknown fields → new Machines get GCP defaults while spec may still show requested values (desired ≠ actual).
- **Downgrade CPMS before API understanding:** providerSpecs containing new fields may fail unknown-field checks; avoid writing tunables until CPMS vendors `openshift/api`.

Include upgrade/downgrade provider skew in test plans.

## Version Skew Strategy

| Skew | Behavior |
|------|----------|
| New installer + old CAPG | Manifests may include CAPG fields CAPG ignores → GCP defaults at day-0 |
| New API + old MAPG | Machines accepted; disks get GCP defaults |
| New API fields in providerSpec + old CPMS | Possible unknown-field rejection |
| New CAPG/MAPG + unset fields | Unchanged defaults |

When tunables are set, day-0 needs CAPG that understands root-device provisioned fields; day-1 needs MAPG + CPMS that understand `GCPDisk` fields.

## Operational Aspects of API Extensions

- **No new CRDs, admission webhooks, or aggregated APIs** in the baseline design.
- Extends existing CAPG CRD schema and Machine API `GCPMachineProviderSpec` / `GCPDisk` OpenAPI.
- Optional MAO webhook hardening is additive validation only.
- Failure mode if controllers absent: N/A for create-time fields; missing provider support yields defaults or unknown-field errors as above, not stuck finalizers.
- No new finalizers.

## Support Procedures

**Desired state (Machine API):**

```bash
oc get controlplanemachineset cluster -n openshift-machine-api -o yaml
oc get machineset -n openshift-machine-api \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.template.spec.providerSpec.value.disks}{"\n"}{end}'
```

**Actual provisioned performance (GCP):**

```bash
gcloud compute disks describe <disk-name> --zone <zone> \
  --format='yaml(type,sizeGb,provisionedIops,provisionedThroughput)'
```

**Common issues:**

| Symptom | Likely cause |
|---------|--------------|
| Installer rejects config | Tunables with non-Hyperdisk `diskType` |
| Machine create fails with GCE invalid IOPS/throughput | Values outside size/machine limits |
| Spec shows tunables but disk has defaults | Provider (CAPG/MAPG) too old |
| CPMS rejects providerSpec | CPMS not yet vendoring new API fields |
| Expectation of live retune | Not supported; GCP 4-hour rate limit on updates |

## Future Enhancements (Optional)

- Day-2 live update path with explicit 4-hour rate-limit handling.
- Additional Hyperdisk types as installer enums expand.
- Hypershift NodePool first-class fields if pass-through is insufficient.
- RHACM console form fields (YAML install-config Secret already works with Hive).

## Infrastructure Needed [optional]

GCP CI project access to Hyperdisk-required machine types (for example N4) and quota for Hyperdisk Balanced boot disks with non-default IOPS/throughput.
