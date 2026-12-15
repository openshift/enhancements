---
title: infrastructure-driven-cluster-dns-and-load-balancing
authors:
  - "@eggfoobar"
reviewers:
  - "@joelspeed" # Infrastructure API and cluster-config-operator integration
  - "@mkowalski" # On-prem networking, cloud DNS, and CNO reconciliation
  - "@cybertron" # Runtime networking and legacy API compatibility
  - "@pmtk" # SNO DNS-only behavior and OCPSTRAT-3609 integration
  - "@team-mco" # MCO rendering and node rollout
  - "@zaneb" # Platform integration, bootstrap, and provisioning isolation
  - "@sadasu" # Installer configuration and bootstrap
  - "@jaypoulz"
  # Assisted/ABI and image-based-install reviewer coverage remains to be confirmed.
approvers:
  - "@jerpeter"
api-approvers:
  - "@joelspeed"
creation-date: 2026-09-04
last-updated: 2026-12-15
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-3602
  - https://redhat.atlassian.net/browse/OCPSTRAT-3609
  - https://redhat.atlassian.net/browse/OCPEDGE-2902
see-also:
  - "/enhancements/topologies/mutable-topology.md"
  - "/enhancements/network/external-lb-vips.md"
  - "/enhancements/network/on-prem-mutable-vips.md"
  - "/enhancements/network/baremetal-networking.md"
  - "/enhancements/cloud-integration/infrastructure-external-platform-type.md"
replaces: []
superseded-by: []
---

# Infrastructure-Driven Cluster DNS and Load Balancing

## Summary

An administrator of a Single Node OpenShift (SNO) cluster on platform `None` can
give the OpenShift cluster ownership of its API and ingress virtual IPs (VIPs)
at installation or later, while continuing to provision the machines themselves.
With the `UnifiedClusterManagedDNSAndLB` feature gate enabled, new eligible
installations default to cluster-managed infrastructure DNS on the node address.
Deploying a load balancer requires an explicit request and dedicated VIPs.

## Motivation

A site can install SNO on platform `None` with the API and application names
pointing at the node. Standard installations can use site DNS. Assisted
Installer and Agent-based Installer (ABI) can also install a MachineConfig that
starts dnsmasq and configures the node resolver. In either case the
administrator owns how clients reach the API and ingress. The DNS Operator
separately serves pods and Services.

Consider a site that now wants stable API and application addresses independent
of that original node, for example before it adds control-plane nodes. Today the
site must provide and operate the load-balancing path itself. On platform
`BareMetal`, OpenShift already maintains VIPs with keepalived and serves the API
through HAProxy when the OpenShift-managed LB is selected. MCO selects those
assets from platform-specific Infrastructure fields. Platform `None` has no
corresponding configuration that an administrator can set on the existing
cluster. An install-time option alone would leave that site with the same
problem. [On-prem configuration][onprem-api] · [MCO template
selection][mco-selection]

[OCPSTRAT-3609][strat-3609] already gives a gate-enabled SNO on platform
`None` node-address DNS through an MCO-managed CoreDNS pod and host resolver.
[OCPSTRAT-3602][strat-3602] adds an explicit choice of DNS and LB ownership
and lets the administrator adopt dedicated VIPs after installation.
[Merged SNO DNS implementation][sno-dns]

### User Stories

- A site administrator wants to hand API and ingress VIP management to OpenShift
  on an installed SNO, without reinstalling or operating a separate LB.
- A cluster creator wants working node-level DNS on a new SNO, with the option
  to keep the site's existing resolver arrangement.

### Goals

- Let an administrator obtain stable API and ingress VIPs on a single-node
  cluster and verify access through them before retiring the old path.
- Offer managed DNS at installation without requiring VIPs or running LB pods.
- Keep site networking in service until the administrator requests a supported
  change and the replacement can serve traffic.

### Non-Goals

Node addition and topology transitions have their own enhancement. Transferring
a running managed service back to the site, replacing accepted VIPs, and
managing authoritative DNS for external clients are outside this delivery.

## Proposal

Without this feature, a platform `None` SNO relies on customer ("site")
infrastructure for API and ingress access, with optional Assisted/ABI dnsmasq
for node-local DNS. This proposal lets administrators choose DNS and
load-balancer ownership independently of machine provisioning:

- `UserManaged` leaves the service to customer/site infrastructure (or the
  installer's existing DNS setup).
- `ClusterManaged` hands ownership of the service to OpenShift. A
  provider-supplied cloud LB is a third case, described under [Coexistence and
  authority](#coexistence-and-authority).

| DNS management | LB type | Availability | Result on platform `None` SNO |
| --- | --- | --- | --- |
| `UserManaged` | `UserManaged` | Existing baseline (explicit opt-out new in 3602) | Keep site/installer DNS and site access. On SNO, clients can reach the node directly. |
| `ClusterManaged` | `UserManaged` | Existing behind gate (`OCPSTRAT-3609`); explicit choice in 3602 | DNS-only. CoreDNS resolves `api`, `api-int`, and `*.apps` names to discovered node addresses. |
| `ClusterManaged` | `ClusterManaged` | New in `OCPSTRAT-3602` | OpenShift manages dedicated API and ingress VIPs. Managed DNS publishes those addresses after the services are reachable. |
| `UserManaged` | `ClusterManaged` | Deferred (rejected initially) | Rejected by CNO in this initial delivery because OpenShift cannot gate external `api-int` cutover against HAProxy's startup check (see [Open Questions](#open-questions)). |

The policy is stored on the `Infrastructure/cluster` resource (see [API
Extensions](#api-extensions)). The Cluster Network Operator (CNO) validates
requests against cluster state and publishes the accepted policy in status; the
Machine Config Operator (MCO) renders node configuration only from that status.

| Component | Reads | Owns / Writes | Out of Scope |
| --- | --- | --- | --- |
| **Installer / Assisted / ABI** | `install-config.yaml`, `install-config-overrides`, FeatureSet | Rejects mixed legacy platform DNS/LB + `networking.infrastructure`; resolves Day-1 defaults; writes `spec.networking` and seeds initial `status.networking.{configuration,generation}` in `cluster-infrastructure-02-config.yml`; ABI forwards `networking.infrastructure` via `install-config-overrides` and Assisted honors it in `UsesClusterManagedDNS` before omitting `50-master-dnsmasq-configuration`. | Day-2 reconciliation; mutating existing clusters on upgrade; Assisted host-level VIP pre-flight checks on `platform: None`. |
| **CRD Admission (CEL)** | `Infrastructure/cluster` (`spec` vs. `status`) | Schema, platform eligibility, distinct usable unicast VIPs in `machineNetworks`, one-way ownership, and post-acceptance immutability via root-level `FeatureGateAwareXValidation`. | New webhooks; cross-object or LAN checks. |
| **CNO (`infrastructureconfig`)** | `Infrastructure`, `FeatureGate`, `ClusterOperator/machine-config`, `MachineConfig/50-master-dnsmasq-configuration`, `ControllerConfig`, `MachineConfigPool/master`, `Node` addresses, live endpoints | Sole writer of `Infrastructure/cluster.status.networking` (`configuration`, `generation`, `endpoints`, `conditions`), prerequisite checks, rollout correlation, and endpoint probes. | Rendering MachineConfigs, managing static pods, or mutating `spec.networking`. |
| **MCO** | `ControllerConfig.spec.infra` (`status.networking.configuration` only) | Renders `openshift-kni-infra` assets (node + bootstrap), rolls `MachineConfigPool/master`, and stamps merged source MC revision + target name on the pool. *(Networking template content: networking/on-prem/SNO OWNERS.)* | Reading unaccepted `spec.networking`, policy approval, VIP probing, or back-reading user/Assisted MachineConfigs. |
| **`baremetal-runtimecfg`** | Node-IP files, NetworkManager upstreams, VIP/cluster inputs | Init and monitor sidecars inside CoreDNS, keepalived, and HAProxy pods (node-IP discovery, single-backend unicast keepalived on SNO, VIP-before-DNS cutover gating). | Reading or writing `Infrastructure` status. |
| **CBO, BMO, Machine API, DNS Operator, KAS, Ingress** | Existing cluster interfaces | **Unchanged.** `platform: None` does not activate CBO/BMO/Machine API; DNS Operator still serves `cluster.local`; KAS, MCS, and Ingress keep serving `api`, `api-int`, and `*.apps` hostnames. | Never triggered by `spec.networking`. |

### Workflow Description

#### New SNO installation on the `None` platform

On an eligible new install with the FeatureGate `UnifiedClusterManagedDNSAndLB` enabled, the installer resolves an omitted
networking policy to `ClusterManaged` DNS and `UserManaged` LB and writes both
choices into Infrastructure. A creator can override the default in
`install-config.yaml`. For example, to use site networking:

```yaml
platform:
  none: {}
networking:
  infrastructure:
    dns:
      management: UserManaged
    loadBalancer:
      type: UserManaged
```

For managed LB, the creator supplies the VIPs under
`networking.infrastructure.loadBalancer.clusterManaged`. The installer
takes the CIDRs from `networking.machineNetwork[].cidr`. In
`install-config.yaml`, `networking.infrastructure` and legacy platform-specific
DNS or load-balancer fields (such as `platform.<name>.apiVIPs`, `ingressVIPs`,
`loadBalancer`, or `userProvisionedDNS`) are mutually exclusive; installer
validation fails if a consumer supplies both. Assisted/ABI omits its
dnsmasq MachineConfig when OpenShift owns DNS and preserves the installation
method's supported DNS arrangement on opt-out. Applying install defaults to an
existing object would take over DNS during an upgrade, so defaulting belongs to
the installer. [Shared gate registration][gate] · [Assisted install
decision][assisted]

#### Existing cluster on the `None` platform: managed-LB opt-in

In this initial delivery, Day-2 managed-LB opt-in requires setting both
`dns.management` and `loadBalancer.type` to `ClusterManaged` (`UserManaged` DNS
with `ClusterManaged` LB is rejected initially because OpenShift cannot gate
external `api-int` cutover against HAProxy's startup check; see [Open
Questions](#open-questions)). Clusters already running `OCPSTRAT-3609` DNS-only
keep managed DNS and transition its answers from node IPs to the VIPs.

1. The administrator reserves dedicated VIPs reachable on the machine network,
   verifies they are unused, and retains console access and the existing API/DNS
   path.
2. The administrator applies `Infrastructure/cluster` `spec.networking` once
   (see the Day-2 YAML example in [Desired configuration](#desired-configuration)).
   CNO validates and accepts the policy in status, starting the cutover.
3. MCO and `baremetal-runtimecfg` deploy the VIP stack while keeping working DNS
   answers active:
   1. MCO rolls out `keepalived`, `haproxy`, and VIP-aware `coredns` in one
      MachineConfig.
   2. HAProxy starts only after its `verify-api-int-resolvable` init container
      reaches `api-int` over the existing path.
   3. `corednsmonitor` keeps serving discovered node IPs until local checks
      against the API VIP and a cluster-owned ingress health target through the
      ingress VIP pass, then publishes the VIPs in CoreDNS.
   4. After an interruption or reboot, `corednsmonitor` repeats those checks
      before publishing the VIPs.
4. MCO does not write `Infrastructure.status.networking`. Instead, CNO observes
   `ControllerConfig` template completion and `MachineConfigPool/master` rollout
   (see [Accepted configuration and completion](#accepted-configuration-and-completion)),
   probes the selected DNS, API, and ingress endpoints, and sets `Ready=True`.
5. The administrator verifies DNS and API/ingress access from a site client, as
   well as Machine Config Server (MCS) reachability and certificates on port
   22623, before retiring the site's previous access path. [HAProxy startup][haproxy]

#### Legacy configuration and DNS adoption

A new install can omit dnsmasq. On an installed Assisted/ABI cluster,
`50-master-dnsmasq-configuration` can start dnsmasq and install a NetworkManager
dispatcher that rewrites the node resolver. CNO accepts adoption only for
recognized manifest contents with a supported handoff. The handoff transfers
both the DNS listener and the node resolver so a later NetworkManager event
cannot restore the old settings. For a customized or unknown configuration,
CNO reports the conflict and leaves the working DNS path in service. Assisted
and MCO must qualify the retirement procedure for installed clusters.
Image-based installations require their own inventory. [Assisted
manifest][dnsmasq]

### API Extensions

#### Desired configuration

The optional `spec.networking` is one unit of adoption. Both selectors are
required so that accepting the request establishes who owns each service. With
only one selector, different installers or legacy platform defaults could supply
a different owner for the other service during the same handoff.

```yaml
apiVersion: config.openshift.io/v1
kind: Infrastructure
metadata:
  name: cluster
spec:
  networking:
    dns:
      management: ClusterManaged
    loadBalancer:
      type: ClusterManaged
      clusterManaged:
        apiServerInternalIPs: [192.0.2.10] # api and api-int
        ingressIPs: [192.0.2.11]           # *.apps
        machineNetworks: [192.0.2.0/24]
```

Proposed Go field shapes in `config/v1` (validation markers omitted):

```go
// Attached to InfrastructureSpec and InfrastructureStatus:
//   Networking *InfrastructureNetworkingSpec   `json:"networking,omitempty"`
//   Networking *InfrastructureNetworkingStatus `json:"networking,omitempty"`

type InfrastructureDNSManagement string
const (
    InfrastructureDNSManagementClusterManaged InfrastructureDNSManagement = "ClusterManaged"
    InfrastructureDNSManagementUserManaged    InfrastructureDNSManagement = "UserManaged"
)
type InfrastructureLoadBalancerType string
const (
    InfrastructureLoadBalancerTypeClusterManaged InfrastructureLoadBalancerType = "ClusterManaged"
    InfrastructureLoadBalancerTypeUserManaged    InfrastructureLoadBalancerType = "UserManaged"
)
type InfrastructureNetworkingSpec struct {
    DNS          InfrastructureDNS          `json:"dns"`
    LoadBalancer InfrastructureLoadBalancer `json:"loadBalancer"`
}
type InfrastructureDNS struct {
    Management InfrastructureDNSManagement `json:"management"`
}
type InfrastructureLoadBalancer struct {
    Type           InfrastructureLoadBalancerType    `json:"type"`
    ClusterManaged *ClusterManagedLoadBalancerConfig `json:"clusterManaged,omitempty"`
}
type ClusterManagedLoadBalancerConfig struct {
    APIServerInternalIPs []IP   `json:"apiServerInternalIPs"`
    IngressIPs           []IP   `json:"ingressIPs"`
    MachineNetworks      []CIDR `json:"machineNetworks"`
}
type InfrastructureNetworkingStatus struct {
    Generation    int64                              `json:"generation,omitempty"`
    Configuration *InfrastructureNetworkingSpec      `json:"configuration,omitempty"`
    Endpoints     *InfrastructureNetworkingEndpoints `json:"endpoints,omitempty"`
    Conditions    []metav1.Condition                 `json:"conditions,omitempty"`
}
type InfrastructureNetworkingEndpoints struct {
    APIServerInternalIPs []IP `json:"apiServerInternalIPs,omitempty"`
    IngressIPs           []IP `json:"ingressIPs,omitempty"`
}
```

The `clusterManaged` branch is required when `loadBalancer.type` is
`ClusterManaged` and forbidden for `UserManaged`. Its atomic lists follow the
on-prem address model. Each VIP list
contains one address per selected family, up to two. Families and order must
match across lists, and all VIPs must be distinct, usable unicast host addresses
(excluding network and broadcast addresses) within the one to 32 unique machine
CIDRs. Admission enforces syntax, platform eligibility (rejecting `spec.networking` on
unsupported platforms immediately), these relationships, and lifecycle rules
using root-level `FeatureGateAwareXValidation` CEL rules comparing
`spec.networking` against `status.networking.configuration` and
`status.platformStatus.type`, following the pattern used by `MutableTopology`
without adding a webhook. A never-accepted request may be
corrected or withdrawn. Once accepted, ownership may move from user-managed to
managed through a supported handoff. Admission rejects the reverse, removal of
an accepted parent, or changes to accepted managed VIPs and networks. Because
accepted VIPs are immutable in this delivery, resolving a post-acceptance LAN IP
conflict requires freeing the address on the site network while existing DNS
remains in service. Existing platform-specific VIP mutation rules still apply to
their original fields. [Bare-metal API][onprem-api]

#### Accepted configuration and completion

CNO extends its Infrastructure controller and owns
`Infrastructure/cluster.status.networking`. Before publishing
`status.networking.configuration` alongside its source `metadata.generation` in
`status.networking.generation`, CNO verifies:

- `Infrastructure.status.platformStatus.type == None` and
  `controlPlaneTopology != External`,
- `FeatureGate/cluster` enables `UnifiedClusterManagedDNSAndLB`,
- the requested DNS/LB pairing is supported (rejecting `UserManaged` DNS with
  `ClusterManaged` LB in this initial delivery),
- `ClusterOperator/machine-config` is at the target release version and neither
  progressing nor degraded, and
- `MachineConfig/50-master-dnsmasq-configuration` is absent or matches a
  recognized Assisted/ABI handoff variant.

Probes of newly requested VIPs begin after MCO deploys the services that answer
them. A rejection at generation 13 leaves the generation 12 configuration serving
traffic. CNO populates `status.networking.endpoints` with the currently serving
addresses: read from `Node.status.addresses` for DNS-only SNO, and updated to
the configured VIPs only after cutover completes rather than immediately on
acceptance.

For example, this status excerpt identifies the DNS-only policy MCO still serves
after CNO rejects a newer request on the same Infrastructure object:

```yaml
apiVersion: config.openshift.io/v1
kind: Infrastructure
metadata:
  name: cluster
  generation: 13
status:
  networking:
    generation: 12
    configuration:
      dns:
        management: ClusterManaged
      loadBalancer:
        type: UserManaged
    endpoints:
      apiServerInternalIPs: [192.0.2.20]
      ingressIPs: [192.0.2.20]
    conditions: # excerpt
      - type: Accepted
        status: "False"
        observedGeneration: 13
        reason: ConflictingDNSOwner
        message: "Installed DNS configuration has no supported handoff."
        lastTransitionTime: "2026-11-30T12:00:00Z"
```

| Condition in `status.networking.conditions`, keyed by type | Meaning for the candidate Infrastructure generation |
| --- | --- |
| `Accepted` | CNO accepted the request for deployment, or rejected it with a reason and message. A rejection retains the last accepted snapshot. |
| `Ready` | The accepted configuration has rolled out to affected nodes and the selected services pass their checks. Rejection, rollout in progress, and failed health checks make it false with distinct reasons. |

Completion requires both conditions true, with their `observedGeneration` and
`status.networking.generation` matching the current Infrastructure generation.
CNO setting `Accepted=False` or `Ready=False` on `status.networking.conditions`
does not itself force unrelated `ClusterOperator`s to report `Degraded` (though
a broken active ingress VIP path would still surface normally through
`ClusterOperator/ingress` canary checks). Reporting ongoing service health in a
separate `Available` condition rather than clearing `Ready` later is an open
alternative for API review.

MCO's operator embeds Infrastructure in `ControllerConfig.spec.infra`. Its
template controller reads `status.networking.configuration` even when a newer
request failed. CNO reuses the existing MachineConfigPool (MCP) status API
without schema changes. Because `status.configuration.source` records only
MachineConfig names (not revisions) and no-op renders reuse the existing target
hash, MCO's render controller stamps the merged source MachineConfig `(name,
uid, generation)` and rendered target name in an MCO-owned annotation on the
affected pool (including on the same-target path). CNO waits for
`ControllerConfig` template completion matching `status.networking.generation`,
confirms that annotation matches the current `00-master` revision, and then
observes standard MCP rollout status. Once rolled out, CNO tests selected DNS
answers and forwarding, TLS to the API VIP with the expected hostname and CA,
and a cluster-owned ingress health target (such as the ingress canary endpoint)
through the ingress VIP.
[ControllerConfig conversion][cc] · [MCP rollout status][mcp]

#### Coexistence and authority

MCO uses the same precedence rule at bootstrap and on the running cluster: once
`status.networking.configuration` is present, MCO renders from it; otherwise it
uses the existing platform or gate-only `OCPSTRAT-3609` inputs. If a later
request conflicts with an existing owner, CNO rejects it and MCO continues
serving the retained `status.networking.configuration`.

At installation, `install-config.yaml` validation rejects supplying both
`networking.infrastructure` and legacy platform-specific DNS or load-balancer
fields so the active owner is unambiguous from Day 1. On `platform: None`,
there are no legacy Infrastructure platform networking fields to migrate. Other
platforms keep their existing fields and writers until a separate per-platform
adoption path is defined; no bidirectional synchronization is permitted.

Cloud platforms retain their own provider-LB and address-discovery semantics.
For example, AWS `ClusterHosted` DNS is an immutable install-time choice that
retains provider LBs and separate status lists of up to 16 addresses each for
API, internal API, and ingress. The one-VIP-per-family limit applies only to
on-prem VIPs OpenShift serves. [Cloud API][cloud-api] · [Cloud
renderer][cloud-render]

### Topology Considerations

#### Hypershift / Hosted Control Planes

Restrict acceptance and rendering to eligible standalone clusters, including at
bootstrap. A hosted ControllerConfig can have platform `None` with
`controlPlaneTopology: External`. A platform check alone would activate
standalone assets on guest nodes. [Hosted bootstrap fixture][hcp]

#### Standalone Clusters

The install interface can express ownership on standalone SNO or HA clusters.
This delivery qualifies SNO on platform `None`. Platform `External` is a
consumer to coordinate with its networking proposal. HA requires separate
bootstrap, multi-node rollout, and failover qualification.

##### Future mutable-topology integration

1. Before growth, establish stable API and ingress access. Administrators with
   suitable site-managed endpoints verify them. A site using node-address DNS
   can select and verify managed VIPs while still on SNO. A site already using
   managed VIPs keeps those addresses.
2. Join the two additional control-plane nodes using that working path. The LB
   must discover new backends while the observed topology can still be
   single-node.
3. Request compact topology through its own workflow. The
   cluster-config-operator checks node readiness and healthy voting etcd
   membership, then verifies rollout and access on the expanded cluster. When
   managed networking is selected, CNO evaluates `Ready` against the expanded
   control-plane node set and pool rollout so a pre-transition SNO `Ready=True`
   cannot certify the expanded cluster.
   [Mutable topology EP](topologies/mutable-topology.md)

#### Single-node Deployments or MicroShift

A single-node VIP provides a stable address with one backend. A node outage
still interrupts service. Measure CPU, memory, and reboot recovery for DNS-only
and managed-LB modes on supported SNO hardware. MicroShift uses a different
configuration path.

#### OpenShift Kubernetes Engine

OKE uses the same API and qualification criteria wherever the gate and platform
combination are supported.

### Implementation Details/Notes/Constraints

#### MCO and baremetal-runtimecfg

MCO owns the rendering machinery, generated MachineConfigs, and node rollout;
networking, on-prem, and SNO template owners maintain the networking template
content under MCO's `OWNERS` structure. `baremetal-runtimecfg` supplies init and
sidecar commands inside the static pods. On platform `None`, static pods run in
`openshift-kni-infra` (matching `OCPSTRAT-3609`'s merged `sno-coredns` pod).
Select assets from accepted policy while retaining role and topology overrides.
Loading the entire on-prem directory would override `_base`'s
`nodeip-configuration.service` with one that depends on VIPs, breaking DNS-only
discovery.

| Selected service | Node configuration |
| --- | --- |
| Managed DNS on node addresses | Reuse `OCPSTRAT-3609`'s `sno-coredns` static pod, Corefile, and `sno-resolv-prepender` for `api`, `api-int`, and application records. Both `runtimecfg render` and `corednsmonitor` use `--discover-node-ip`. Keep `_base`'s `nodeip-configuration.service` enabled and feed the resolver/monitor local upstreams, omitting forwarding if no usable upstream exists. |
| Managed LB and DNS on VIPs | Render on-prem `keepalived`, control-plane API `haproxy`, VIP health checks, and VIP-based `coredns` and `on-prem-resolv-prepender` in `openshift-kni-infra`. Ingress uses its VIP and router. Enable the non-bootstrap unicast keepalived monitor to accept one real backend on SNO while retaining the guard against an empty backend set. |
| Site-managed service | Preserve the eligible site's serving and resolver configuration. Only activate assets selected for cluster management. |

[Runtime DNS inputs][discovery] · [Keepalived update guard][guard]

#### Installer, Assisted/ABI, and image-based installation

The installer resolves DNS and LB ownership once and writes both
`spec.networking` and initial `status.networking.{configuration,generation}`
into `cluster-infrastructure-02-config.yml` (matching how it populates
`status.platformStatus`). Bootstrap-in-place and the first in-cluster MCO
render therefore read `status.networking.configuration` identically and never
fall back to unaccepted `spec.networking`. A delayed CNO or an MCO restart
before first reconciliation preserves the booted networking, while later edits
to `spec.networking` take effect only after CNO accepts them. Bootstrap has its
own MCO manifest selection and installer copy step; test it independently of
steady-state templates. [Bootstrap renderer][bootstrap]

Both Assisted Service and ABI execute `openshift-install create manifests` from
an `assisted-service`-rendered `install-config.yaml`, so ABI must forward
`networking.infrastructure` in `agent-install.openshift.io/install-config-overrides`
and `assisted-service` must add it to `InstallerConfigBaremetal.Networking`
(which decodes overrides with `DisallowUnknownFields`). Update
`assisted-service`'s `UsesClusterManagedDNS` to honor explicit
`networking.infrastructure.dns.management` before falling back to the
`UnifiedClusterManagedDNSAndLB` gate default; on explicit `UserManaged` opt-out
with `ENABLE_SINGLE_NODE_DNSMASQ=true`, Assisted/ABI retains its legacy
`50-master-dnsmasq-configuration`. Assisted/ABI continues to treat `platform:
None` SNO as `UserManagedNetworking: true`, so Day-1 managed-LB VIPs are
validated by `openshift-install` rather than `AgentClusterInstall` VIP fields
unless Assisted adds host-level VIP pre-flight checks separately.

### Risks and Mitigations

The principal failure is losing the only working API or resolver during cutover.
Verify traffic through the new VIPs using the expected hostnames before
switching DNS, preserve the old path through rollout, and test interruption
after each stage. Check external DNS and certificate trust from a site client
before the administrator relinquishes the old path.

### Drawbacks

Day-2 adoption adds cross-operator state and a disruptive operation on the only
control-plane node. Managed LB also consumes resources even with one backend.

## Alternatives (Not Implemented)

- **Extend per-platform fields.** PR #2130 places on-prem fields in
  installer-owned `ExternalPlatformStatus` and makes LB type immutable once set.
  Replicating that pattern could cover the install-time choice. Covering an
  existing SNO also requires mutable desired policy, validation against
  installed assets, and a safe ownership handoff. Those requirements motivate
  sharing the on-prem workflow. Provider-specific address discovery remains
  separate. [External networking proposal][external]
- **Use a user MachineConfig or a gate as the API.** Either can cause node files
  to appear. Neither records who owns each service or whether a requested
  takeover has succeeded.
- **Wait for topology growth.** Joining the new nodes can itself require working
  API and MCS access through the intended addresses. Enabling LB on SNO first
  removes that dependency.

## Open Questions

- **API and networking:** Decide whether to support `UserManaged` DNS with
  `ClusterManaged` LB (requires handling or changing HAProxy's
  `verify-api-int-resolvable` startup check when external site DNS owns
  `api-int`). Decide whether a `PlatformManaged` value is needed now and whether
  ongoing health needs a separate `Available` condition. Coordinate shared
  fields with PR #2130.
- **MCO and CNO:** Confirm whether MCO prefers the pool annotation over
  populating `UID`/`ResourceVersion` on `configuration.source`, and agree on
  steady-state probe cadence.
- **Installer, MCO, and runtimecfg:** Confirm installer seeding of initial
  `status.networking.{configuration,generation}` in
  `cluster-infrastructure-02-config.yml`. Verify single-rollout local gating in
  `corednsmonitor` across reboot (falling back to a two-stage CNO-driven
  rollout only if local gating cannot reliably verify both VIPs).
- **Assisted and MCO:** Identify the supported dnsmasq variants and who retires
  `50-master-dnsmasq-configuration` (without MCO back-reading user
  MachineConfigs). If the administrator must act, define the safe point in the
  cutover workflow. Decide whether ABI should deprecate its legacy dnsmasq path
  once managed DNS reaches GA, and qualify image-based adoption and additional
  address families separately.

## Test Plan

| Owner / layer | Required evidence |
| --- | --- |
| API validation and CNO `pkg/controller/infrastructureconfig` | Exercise union/list rules, one-way ownership, parent deletion, and rejected-then-corrected input. Feed CNO delayed render observations, identical targets, and failing network probes. |
| MCO `pkg/operator`, `pkg/controller/template`, and `pkg/controller/bootstrap` | Inspect ControllerConfig inputs, decoded MachineConfig files/units, active and disabled manifests, and bootstrap/first-render equality. Cover site opt-out, DNS-only, single-backend LB, hosted exclusion, and existing on-prem/BGP/cloud paths. |
| Installer, Assisted, and runtimecfg component tests | Verify install policy and machine-network mapping, rejection of `install-config.yaml` combining `networking.infrastructure` with legacy platform DNS/LB fields, dnsmasq omission/retention, node/upstream refresh, and one-backend reload across restart. |
| SNO installation and cutover | Delay CNO, edit the desired policy, and restart MCO during first boot. Verify the install settings persist until acceptance. For Day-2 opt-in, delay HAProxy and reboot before DNS publication. Verify the old path during the delay, then TLS API, ingress traffic, MCS reachability, external-client DNS, and loss of readiness. Record disruption and resource use. |
| Installed Assisted DNS | Trigger a NetworkManager event after adoption and verify the node still resolves cluster and upstream names through the intended resolver. |

## Graduation Criteria

### Entering Dev Preview

Agree the API, eligible starting states, bootstrap handoff, and readiness
contract. Demonstrate DNS-only installation, opt-out, and managed LB on SNO at
installation and after installation.

### Dev Preview -> Tech Preview

Qualify each advertised address family and install method. Exercise mixed
versions, interrupted adoption, and recovery. Publish measured SNO overhead,
known disruption, and installation, verification, and recovery documentation.

### Tech Preview -> GA

Demonstrate supported workflows in e2e and upgrade coverage. Confirm stable API
semantics, component ownership, support diagnostics, and user-facing
documentation.

### Removing a deprecated feature

This enhancement does not deprecate existing platform-specific networking
fields. Any future consolidation or field removal requires consumer migration
evidence and a separate API compatibility decision.

## Upgrade / Downgrade Strategy

Upgrades preserve installed DNS/LB ownership, including installations using the
DNS feature gate alone. Only new eligible installations receive the DNS-only
default. An interrupted accepted change reconciles forward. Disabling the gate
or deleting policy cannot restore the prior site services. Payload recovery
follows the applicable release and FeatureSet policy.

## Version Skew Strategy

Deploy readers capable of interpreting `status.networking.configuration` before
enabling writers. During upgrades, CNO withholds acceptance of new networking
requests while `ClusterOperator/machine-config` is progressing, degraded, or
behind the target release version. Existing platforms retain their current
fields and writers unchanged.

## Operational Aspects of API Extensions

The API adds infrequent writes to the Infrastructure singleton. If CNO is
unavailable, MCO can continue serving the last accepted configuration. Monitor
acceptance latency, deployment time, and availability of the selected services.
SNO disruption can affect all clients and workloads on that node.

## Support Procedures

Inspect the desired and accepted Infrastructure generations and networking
condition reasons first. On rejection, correct or withdraw the pending request.
On rollout failure, inspect ControllerConfig and the affected pool's target,
current configuration, and degraded nodes. After rollout, inspect CoreDNS and
resolver ownership, VIP advertisement, API TLS, and router traffic according to
the failing check. If an accepted VIP conflicts with another host on the site
network, existing DNS stays active while `Ready` remains false; free the
conflicting address on the site network so keepalived and reconciliation can
complete. Keep console access through recovery. Correct the cause and allow
reconciliation to resume from the last accepted policy.

## Infrastructure Needed

A platform `None` SNO lab with reservable API and ingress VIPs, controllable
DNS, console access, and both external-DNS and Assisted/ABI starting
configurations.

[strat-3602]: https://redhat.atlassian.net/browse/OCPSTRAT-3602
[strat-3609]: https://redhat.atlassian.net/browse/OCPSTRAT-3609
[sno-dns]: https://github.com/openshift/machine-config-operator/pull/6622
[gate]:
    https://github.com/openshift/api/blob/41d935148e5e0cba1fb89c6ac086aa24aa9e4058/features/features.go#L236
[onprem-api]:
    https://github.com/openshift/api/blob/41d935148e5e0cba1fb89c6ac086aa24aa9e4058/config/v1/types_infrastructure.go#L1026-L1090
[mco-selection]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/pkg/controller/template/render.go#L245
[assisted]:
    https://github.com/openshift/assisted-service/blob/26b03107d14a2eae1516979c46afc30934e82627/internal/installcfg/cluster_managed_dns.go#L17
[dnsmasq]:
    https://github.com/openshift/assisted-service/blob/26b03107d14a2eae1516979c46afc30934e82627/internal/network/manifests_generator.go#L154
[haproxy]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/templates/master/00-master/on-prem/files/haproxy.yaml#L35
[cc]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/pkg/operator/render.go#L141
[mcp]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/pkg/controller/node/status.go#L174
[cloud-api]:
    https://github.com/openshift/api/blob/41d935148e5e0cba1fb89c6ac086aa24aa9e4058/config/v1/types_infrastructure.go#L955-L1024
[cloud-render]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/templates/common/cloud-platform-alt-dns/files/coredns-corefile.yaml#L14-L35
[hcp]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/pkg/controller/bootstrap/testdata/bootstrap-hypershift/machineconfigcontroller-controllerconfig.yaml#L20
[discovery]:
    https://github.com/openshift/baremetal-runtimecfg/blob/e72f9bcc1e34428fc5662035e8b54754e16a20b9/cmd/runtimecfg/render.go#L111
[guard]:
    https://github.com/openshift/baremetal-runtimecfg/blob/e72f9bcc1e34428fc5662035e8b54754e16a20b9/pkg/monitor/dynkeepalived.go#L133
[bootstrap]:
    https://github.com/openshift/machine-config-operator/blob/4dabc4b5d41a94701ddbff69ab0af1b0f69a4996/pkg/operator/bootstrap.go#L210
[external]: https://github.com/openshift/enhancements/pull/2130
