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
last-updated: 2026-12-02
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

Add DNS and LB policy to `Infrastructure/cluster.spec.networking`, outside the
platform union. The Cluster Network Operator (CNO) validates the request against
cluster state and copies the accepted policy to status. The Machine Config
Operator (MCO) reads that copy to configure the nodes. Machine provisioning
continues under the site's existing platform configuration.

| DNS management | LB type | Result on platform `None` SNO |
| --- | --- | --- |
| `UserManaged` | `UserManaged` | Keep site/installer DNS and site access. On SNO, clients can reach the node directly. |
| `ClusterManaged` | `UserManaged` | DNS-only. CoreDNS resolves `api`, `api-int`, and `*.apps` names to discovered node addresses. |
| `ClusterManaged` | `OpenShiftManagedDefault` | OpenShift manages dedicated API and ingress VIPs. Managed DNS publishes those addresses after the services are reachable. |
| `UserManaged` | `OpenShiftManagedDefault` | Candidate combination. CNO rejects this pairing until site DNS has been qualified for startup and cutover. |

`ClusterManaged` for DNS and `OpenShiftManagedDefault` for LB both assign
ownership to OpenShift. The latter is the existing on-prem LB enum. The two
selectors identify different services. A provider-supplied cloud LB is a third
ownership case, described under [Coexistence and
authority](#coexistence-and-authority).

### Workflow Description

#### New SNO installation on the `None` platform

The payload and cluster FeatureSet determine whether
`UnifiedClusterManagedDNSAndLB` is enabled. Its current self-managed OCP
registration includes DevPreviewNoUpgrade and opt-in through CustomNoUpgrade. On
an eligible new install with the gate enabled, the installer resolves an omitted
networking policy to `ClusterManaged` DNS and `UserManaged` LB and writes both
choices into Infrastructure. A creator can override the default in
`install-config.yaml`. For example, to use site networking:

```yaml
platform:
  none: {}
networking:
  infrastructure:
    dns: {management: UserManaged}
    loadBalancer: {type: UserManaged}
```

For managed LB, the creator supplies the VIPs under
`networking.infrastructure.loadBalancer.openShiftManagedDefault`. The installer
takes the CIDRs from `networking.machineNetwork[].cidr`. Assisted/ABI omits its
dnsmasq MachineConfig when OpenShift owns DNS and preserves the installation
method's supported DNS arrangement on opt-out. Applying install defaults to an
existing object would take over DNS during an upgrade, so defaulting belongs to
the installer. [Shared gate registration][gate] · [Assisted install
decision][assisted]

#### Existing cluster on the `None` platform: managed-LB opt-in

1. Reserve dedicated VIPs reachable on the machine network, verify they are
   unused, and retain console access and the existing API/DNS path.
2. Apply the Infrastructure policy once. CNO acceptance starts the cutover on
   the existing SNO.
3. Keep the working DNS answers while starting the VIP services. Verify API
   access through the API VIP and a route through the ingress VIP before
   publishing either VIP in managed DNS. HAProxy starts only after its
   initializer can reach `api-int`. After an interruption, repeat the checks
   before advancing to DNS publication.
4. CNO reports `Ready` after the final configuration has rolled out and the
   published names serve API and ingress traffic. Verify DNS and access from a
   site client, and Machine Config Server (MCS) reachability and certificates
   on port 22623, before retiring the site's previous access path. [HAProxy startup][haproxy]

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
      type: OpenShiftManagedDefault
      openShiftManagedDefault:
        apiServerInternalIPs: [192.0.2.10] # api and api-int
        ingressIPs: [192.0.2.11]           # *.apps
        machineNetworks: [192.0.2.0/24]
```

Proposed Go field shapes in `config/v1` (validation markers omitted):

```go
type InfrastructureNetworkingSpec struct {
    DNS          InfrastructureDNS          `json:"dns"`
    LoadBalancer InfrastructureLoadBalancer `json:"loadBalancer"`
}
type InfrastructureDNS struct {
    Management InfrastructureDNSManagement `json:"management"`
}
type InfrastructureDNSManagement string
type InfrastructureLoadBalancer struct {
    Type PlatformLoadBalancerType `json:"type"`
    OpenShiftManagedDefault *OpenShiftManagedDefaultNetworking `json:"openShiftManagedDefault,omitempty"`
}
type OpenShiftManagedDefaultNetworking struct {
    APIServerInternalIPs []IP   `json:"apiServerInternalIPs"`
    IngressIPs           []IP   `json:"ingressIPs"`
    MachineNetworks      []CIDR `json:"machineNetworks"`
}
type InfrastructureNetworkingStatus struct {
    Accepted   *AcceptedInfrastructureNetworking    `json:"accepted,omitempty"`
    Endpoints  *InfrastructureNetworkingEndpoints   `json:"endpoints,omitempty"`
    Conditions []metav1.Condition                   `json:"conditions,omitempty"`
}
type AcceptedInfrastructureNetworking struct {
    Generation    int64                        `json:"generation"`
    Configuration InfrastructureNetworkingSpec `json:"configuration"`
}
type InfrastructureNetworkingEndpoints struct {
    APIServerInternalIPs []IP `json:"apiServerInternalIPs,omitempty"`
    IngressIPs           []IP `json:"ingressIPs,omitempty"`
}
```

The managed branch is required for `OpenShiftManagedDefault` and forbidden for
`UserManaged`. Its atomic lists follow the on-prem address model. Each VIP list
contains one address per selected family, up to two. Families and order must
match across lists, and all VIPs must fall within the one to 32 unique machine
CIDRs. Admission enforces syntax, these relationships, and lifecycle rules. A
never-accepted request may be corrected or withdrawn. Once accepted, ownership
may move from user-managed to managed through a supported handoff. Admission
rejects the reverse, removal of an accepted parent, or changes to accepted
managed VIPs and networks. Existing platform-specific VIP mutation rules still
apply to their original fields. [Bare-metal API][onprem-api]

#### Accepted configuration and completion

CNO extends its Infrastructure controller and owns
`Infrastructure/cluster.status.networking`. It checks the proposed owners,
installed DNS assets, and consumer compatibility before publishing
`accepted.configuration` with its source Infrastructure `metadata.generation`.
Probes of newly requested VIPs begin after MCO deploys the services that answer
them. A rejection at generation 13 can therefore leave the generation 12
snapshot serving traffic. The wrapper keeps that payload and its provenance
together. Endpoints report the observed addresses separately, including
discovered node addresses for DNS-only SNO.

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
    accepted:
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

Completion requires both conditions true, their `observedGeneration` and
`accepted.generation` matching the current Infrastructure generation. Health
changes can clear readiness later. These conditions belong only to networking.
The proposed single completion signal serves administrators and future topology
consumers. Reporting continuing health as a separate `Available` condition is an
alternative for API review.

MCO's operator embeds Infrastructure in `ControllerConfig.spec.infra`. Its
template controller uses the retained `status.networking.accepted.configuration`
even when the newest request failed. CNO observes ControllerConfig processing
and the existing MachineConfigPool (MCP) target/applied configuration
references, conditions, and counts. This proposal uses the existing MCP status
API. CNO must associate the accepted policy with the render MCO actually
produced before using those observations. An already updated pool can still be
serving the previous configuration. Identical rendered content may reuse the
existing target. CNO then tests selected DNS answers and forwarding, TLS to the
API VIP with the expected name and CA, and a route through the ingress VIP. The
exact policy-to-render association is an open integration decision.
[ControllerConfig conversion][cc] · [MCP rollout status][mcp]

#### Coexistence and authority

MCO uses the same rule at bootstrap and on the running cluster. Until CNO
accepts a DNS and load-balancer policy, MCO uses the installer or platform
configuration, including DNS enabled by the feature gate alone. When CNO
publishes the policy in `status.networking.accepted.configuration`, MCO observes
the Infrastructure update. Its template controller reads the policy through
`ControllerConfig.spec.infra` and updates the generated MachineConfigs if their
contents change. If a later request conflicts with an existing owner, CNO
rejects the request and MCO continues using the last accepted policy.

Before moving an existing platform field to the shared API, the component owners
must agree on who writes it, what its default is, what its addresses represent,
and which updates are allowed. If an older component still reads that field
after the move, a single writer copies the accepted value into it.

For example, AWS `PlatformDefault` uses provider DNS and provider LBs.
`ClusterHosted` selects cluster-hosted installation DNS while retaining provider
LBs. The cloud selector is immutable after installation. Cloud status has
separate sets of up to 16 addresses **each** for API, internal API, and ingress,
populated after LB creation. The on-prem one-VIP-per-family limit applies to
VIPs OpenShift will serve. A choice of which provider address to publish in DNS
belongs to the cloud renderer. The provider remains authoritative for the full
lists and its bootstrap/resolver path. [Cloud API][cloud-api] · [Cloud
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
   membership, then verifies rollout and access on the expanded cluster. Managed
   networking readiness supplements those checks only for selected services.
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

MCO owns template selection, generated MachineConfigs, and rollout.
baremetal-runtimecfg supplies init and sidecar commands inside the static pods.
Select assets from accepted policy on platform `None`, retaining role and
topology overrides. Loading the entire on-prem directory would also replace the
base node-IP unit with one that depends on VIPs, breaking DNS-only discovery.

| Selected service | Node configuration |
| --- | --- |
| Managed DNS on node addresses | CoreDNS manifest and Corefile for `api`, `api-int`, and application records. Both `runtimecfg render` and `corednsmonitor` use `--discover-node-ip`. Keep node-IP discovery enabled and feed the resolver/monitor the local upstreams. Omit forwarding if no usable upstream exists. |
| Managed LB and DNS on VIPs | Render keepalived, control-plane API HAProxy, VIP health checks, and the VIP-based CoreDNS/resolver configuration. Ingress uses its VIP and router. Enable the non-bootstrap unicast keepalived monitor to accept one real backend on SNO while retaining the guard against an empty backend set. |
| Site-managed service | Preserve the eligible site's serving and resolver configuration. Only activate assets selected for cluster management. |

[Runtime DNS inputs][discovery] · [Keepalived update guard][guard]

#### Installer, Assisted/ABI, and image-based installation

The installer resolves DNS and LB ownership once. Bootstrap-in-place and the
first in-cluster MCO render use those persisted settings and produce the same
node MachineConfig for the same release. A delayed CNO or an MCO restart
before first acceptance preserves the booted networking. On the running
cluster, later edits to `Infrastructure.spec.networking` take effect only after
CNO accepts them. Bootstrap has its own MCO manifest selection and installer
copy step. Test it independently of steady-state templates. [Bootstrap
renderer][bootstrap]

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

- **API and networking:** Qualify site DNS with managed LB. Settle common
  selector names, whether a provider-owned value is needed now, and whether
  operators need ongoing health separately from rollout completion.
- **MCO and CNO:** Identify the accepted policy's rendered target under
  concurrent updates and no-op renders using existing MCO reporting. Establish
  how CNO detects capable consumers during skew.
- **Installer, MCO, and CNO:** Select the durable source for the installer's
  resolved settings. Demonstrate whether one MCO target can enforce the VIP
  checks before DNS publication across restart, or whether two targets are needed.
- **Assisted and MCO:** Identify the supported dnsmasq variants and who retires
  the installed MachineConfig. If the administrator must act, define the safe
  point for that step in the cutover workflow. Qualify image-based
  adoption and additional address families separately.

## Test Plan

| Owner / layer | Required evidence |
| --- | --- |
| API validation and CNO `pkg/controller/infrastructureconfig` | Exercise union/list rules, one-way ownership, parent deletion, and rejected-then-corrected input. Feed CNO delayed render observations, identical targets, and failing network probes. |
| MCO `pkg/operator`, `pkg/controller/template`, and `pkg/controller/bootstrap` | Inspect ControllerConfig inputs, decoded MachineConfig files/units, active and disabled manifests, and bootstrap/first-render equality. Cover site opt-out, DNS-only, single-backend LB, hosted exclusion, and existing on-prem/BGP/cloud paths. |
| Installer, Assisted, and runtimecfg component tests | Verify install policy and machine-network mapping, dnsmasq omission/retention, node/upstream refresh, and one-backend reload across restart. |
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

At GA, begin the proposed three-minor-release adoption window for eligible
producers and consumers. Review usage and migration evidence at its end. Field
removal requires a separate API compatibility decision.

## Upgrade / Downgrade Strategy

Upgrades preserve installed DNS/LB ownership, including installations using the
DNS feature gate alone. Only new eligible installations receive the DNS-only
default. An interrupted accepted change reconciles forward. Disabling the gate
or deleting policy cannot restore the prior site services. Payload recovery
follows the applicable release and FeatureSet policy.

## Version Skew Strategy

Deploy readers capable of interpreting shared policy before enabling writers.
CNO withholds acceptance until installer/bootstrap, MCO, and affected address
and certificate consumers can handle the requested mode. Existing platforms
retain their sole writer until the corresponding adoption path is qualified.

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
the failing check. Keep console access through recovery. Correct the cause and
allow reconciliation to resume from the last accepted policy.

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
