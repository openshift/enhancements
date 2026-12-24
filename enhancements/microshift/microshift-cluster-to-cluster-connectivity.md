---
title: microshift-cluster-to-cluster-connectivity
authors:
  - '@pmtk'
  - '@agullon'
reviewers:
  - '@pacevedom'
  - '@eslutsky'
  - '@copejon'
  - '@vthapar, Networking Expert'
approvers:
  - '@jerpeter1'
api-approvers:
  - None
creation-date: 2026-03-30
last-updated: 2026-12-22
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-2898
  - https://redhat.atlassian.net/browse/OCPSTRAT-3857
see-also:
  - https://redhat.atlassian.net/browse/OCPSTRAT-4075
replaces: []
superseded-by: []
---

# MicroShift Cluster-to-Cluster Connectivity (C2CC)

## Summary

This enhancement enables cross-cluster Pod-to-Pod
and Pod-to-Service (ClusterIP and headless, via DNS)
communication between independent MicroShift instances.
C2CC uses OVN static routes for overlay-to-underlay
routing, Linux kernel policy routing for host-level
forwarding, SNAT bypass for source pod IP preservation,
and CoreDNS forwarding for cross-cluster service
discovery. It targets edge deployments where multiple
MicroShift clusters on the same network segment (or
reachable via routable next-hops) need direct workload
communication.

For General Availability (GA), this enhancement adds
the `microshift c2cc status` CLI, hardens the
`c2cc-probe` workload security posture, integrates
C2CC probe readiness into `microshift healthcheck`
(greenboot), reconciles the specification with the
shipped Tech Preview (TP) implementation, and defines
API stability and GA graduation criteria.

## Motivation

MicroShift is deployed on edge devices — for example, in
factory floors, retail locations, or vehicles — where each
device runs its own independent single-node MicroShift
cluster and workloads on one device need to consume
services running on a neighboring device. Today, this
requires relying on external solutions that add
operational complexity, complicate upgrades, and
introduce fragile dependencies.

C2CC replaces these with a built-in, declarative
mechanism to configure cross-cluster networking
directly through the MicroShift config file.

### User Stories

* As a MicroShift user, I want to declare remote cluster
  CIDRs and next-hop addresses in my config file so that
  pods can communicate with pods and services on remote
  clusters without manual route management.

* As a MicroShift user, I want to reach services on a
  remote cluster using DNS names (e.g.,
  `myservice.mynamespace.svc.remote-cluster.local`).

* As a MicroShift user, I want cross-cluster traffic to
  preserve source pod IPs so that NetworkPolicies on the
  remote cluster can enforce access control based on
  originating pod identity.

* As a MicroShift administrator, I want to run
  `microshift c2cc status` (in human-readable table or
  machine-readable JSON/YAML format) so that I can
  inspect configured peers, end-to-end reachability,
  probe latency, and errors directly from the host
  without crafting custom `oc` queries.

### Goals

1. Pod-to-Pod, Pod-to-Service (ClusterIP via DNS),
   and Pod-to-Service (headless via DNS) communication
   between MicroShift clusters with non-overlapping
   CIDRs.
2. Declarative configuration via the MicroShift config
   file with validation.
3. Source pod IP preservation by bypassing SNAT for
   C2CC traffic.
4. IPv4, IPv6, and dual-stack support.
5. Cross-cluster DNS service discovery with configurable
   domain names.
6. Per-remote-cluster health and latency reporting via
   the `RemoteCluster` status CR and the
   `microshift c2cc status` CLI.
7. Controller resilience to OVN-K restarts, DB wipes,
   MicroShift service restarts, host reboots, and
   firewall reloads.
8. Operational and security readiness for GA:
   least-privilege probe workload, greenboot healthcheck
   coverage for local C2CC components, and seamless
   in-place upgrade from Tech Preview.

### Non-Goals

1. Automatic peer discovery — remote clusters must be
   explicitly configured.
2. IPSec or WireGuard tunnel management — C2CC provides
   routing; encryption is user-managed with documented
   Libreswan guidance.
3. Multi-tenancy or per-namespace routing — C2CC
   operates at the cluster network level.
4. Overlapping CIDRs — clusters must use distinct
   network ranges.
5. One-way connectivity — C2CC requires bidirectional
   configuration. Both clusters must configure each
   other as remote peers. One-way setups (only one
   side configured) are not supported.
6. Metrics collection / Prometheus exporter — tracked
   separately under
   [OCPSTRAT-4075](https://redhat.atlassian.net/browse/OCPSTRAT-4075)
   and out of scope for C2CC GA.
7. Support for `network.cniPlugin: none` or custom
   user-supplied CoreDNS Corefiles (C2CC DNS blocks are
   injected only into MicroShift's managed Corefile
   template).

## Proposal

C2CC consists of five components:

1. **Configuration & Validation** — A `clusterToCluster`
   section in the MicroShift config defining
   `remoteClusters[]` (each with `nextHop[]`,
   `clusterNetwork[]`, `serviceNetwork[]`, and optional
   `domain`), `probeInterval`, `dns` cache TTLs, and
   `routing` table IDs.

2. **Route Manager Controller** — Maintains OVN static
   routes on the Gateway Router, nftables masquerade
   bypass rules and node annotations for source IP
   preservation, and Linux kernel routes and policy
   rules in dedicated routing tables.

3. **CoreDNS Cross-Cluster DNS** — Server block
   injection for each remote cluster with domain
   rewrite and forwarding to the remote cluster's DNS.

4. **Status CR & Healthcheck Probe** — The controller
   manages `RemoteCluster` CRs and deploys the
   `c2cc-probe` Pod and Service in `openshift-c2cc`.
   `c2cc-probe` verifies end-to-end connectivity through
   the full C2CC data path and updates
   `RemoteCluster.status` with per-target health,
   rolling-window latency statistics, and probe errors.

5. **Status CLI (`microshift c2cc status`)** *(GA)* —
   A host-level read-only CLI subcommand correlating
   active C2CC configuration, `RemoteCluster` CR status,
   and local `c2cc-probe` Deployment readiness in table,
   JSON, or YAML output.

### Workflow Description

**MicroShift user** is a human user responsible for
configuring, operating, and deploying workloads on
MicroShift clusters.

#### Initial Setup

1. The user plans non-overlapping CIDRs for each
   cluster (e.g., Cluster A uses the defaults:
   `10.42.0.0/16` pods, `10.43.0.0/16` services;
   Cluster B: `10.45.0.0/16` pods, `10.46.0.0/16`
   services).

2. On Cluster B, the user overrides the default cluster
   and service networks in the MicroShift config so they
   do not overlap with Cluster A:

   ```yaml
   # Cluster B config — override default subnets
   network:
     clusterNetwork:
       - 10.45.0.0/16
     serviceNetwork:
       - 10.46.0.0/16
   ```

3. On each cluster, the user adds a `clusterToCluster`
   section to the MicroShift config file (or a drop-in)
   pointing at the remote cluster:

   ```yaml
   # Cluster A config
   clusterToCluster:
     remoteClusters:
       - nextHop:
           - "192.168.122.101"
         clusterNetwork:
           - "10.45.0.0/16"
         serviceNetwork:
           - "10.46.0.0/16"
         domain: "cluster-b.remote"
   ```

   ```yaml
   # Cluster B config
   clusterToCluster:
     remoteClusters:
       - nextHop:
           - "192.168.122.100"
         clusterNetwork:
           - "10.42.0.0/16"
         serviceNetwork:
           - "10.43.0.0/16"
         domain: "cluster-a.remote"
   ```

4. On each host, the user configures the firewall to
   allow cross-cluster traffic. The remote cluster's pod
   and service CIDRs must be added to the trusted zone:

   ```bash
   # On Cluster A — trust Cluster B's pod and service CIDRs
   sudo firewall-cmd --permanent --zone=trusted \
     --add-source=10.45.0.0/16
   sudo firewall-cmd --permanent --zone=trusted \
     --add-source=10.46.0.0/16
   sudo firewall-cmd --reload
   ```

   ```bash
   # On Cluster B — trust Cluster A's pod and service CIDRs
   sudo firewall-cmd --permanent --zone=trusted \
     --add-source=10.42.0.0/16
   sudo firewall-cmd --permanent --zone=trusted \
     --add-source=10.43.0.0/16
   sudo firewall-cmd --reload
   ```

   Note: do not add the remote host IP to the trusted
   zone unless IPSec is configured (IPSec IKE negotiation
   requires host-to-host UDP 500/4500 traffic). Omitting
   the host IP prevents host-originated traffic from
   reaching remote pods at the firewall level.

   Firewall configuration is intentionally manual.
   MicroShift does not automate firewall changes because
   edge deployments often have site-specific firewall
   policies managed by external tooling or locked-down
   by organizational policy. Automating firewall rules
   could conflict with these constraints and create
   hard-to-diagnose security issues. Misconfigured
   firewalls are a common failure mode — if cross-cluster
   connectivity does not work, verifying that remote pod
   and service CIDRs are in the trusted zone should be
   the first troubleshooting step.

5. The user restarts MicroShift on each host.

6. MicroShift validates the configuration. If validation
   fails, MicroShift logs errors and does not start.

7. The C2CC controller reconciles OVN routes, SNAT
   policies, kernel routes, CoreDNS config, the
   `c2cc-probe` workload, and `RemoteCluster` CRs.

8. The user verifies connectivity:
   ```bash
   sudo microshift c2cc status
   # or via Kubernetes API:
   oc get remoteclusters
   ```

#### Config Removal

When routing table IDs are at their default values,
the user removes the `clusterToCluster` section from
the config and restarts MicroShift. On startup, the
C2CC controller detects that C2CC is no longer enabled
and performs best-effort cleanup of all C2CC-owned
state: OVN routes, node SNAT annotations, nftables
masquerade bypass rules, Linux kernel routes and
rules, CoreDNS server blocks (removed by template
re-rendering without C2CC blocks), the `c2cc-probe`
workload, and `RemoteCluster` CRs.

If the user has overridden routing table IDs, cleanup
is a two-stage process: first, remove the
`remoteClusters` entries while keeping the `routing`
table ID overrides, then restart MicroShift to clean up
routes from the configured tables. Afterwards, remove
the entire `clusterToCluster` section and restart
again.

### API Extensions

One cluster-scoped CRD: **`RemoteCluster`**
(`remoteclusters.microshift.io`), managed by the C2CC
controller (`spec`) and updated by the `c2cc-probe` pod
(`/status`). One CR is created per configured remote
cluster, named `c2cc-<sanitized-primary-nexthop>` (e.g.,
`c2cc-192-168-122-101`, `c2cc-2001-db8--1`).

- **`spec`**:
  - `probeTargets` (`[]string`): remote probe endpoints
    (`host:port`), derived from the 11th IP of each
    remote `serviceNetwork` CIDR on port `8080`.
  - `probeInterval` (`duration`): interval between probe
    cycles (default `10s`).
- **`status`** (subresource):
  - `state` (`string`): `Healthy`, `Unhealthy`, or
    `NeverProbed`.
  - `lastProbeTime` / `lastSuccessfulProbe`
    (`date-time`).
  - `targetResults[]`: per-target `target`, `state`,
    `error`, and `latency` (`avg`, `min`, `max`, `last`,
    `stddev` over a rolling window of 10 samples).
  - `errors[]`: aggregated probe error strings.

**Printer Columns (GA):** Add `additionalPrinterColumns`
to the `RemoteCluster` CRD so `oc get remoteclusters`
displays `STATE`, `LAST PROBE`, and `TARGETS` alongside
`NAME` and `AGE`.

**API Version Graduation (GA Proposal — see Open
Question 1):** In Tech Preview (4.22, 5.0, 5.1),
`RemoteCluster` shipped as `microshift.io/v1alpha1`.
For GA, we propose one of two options (to be confirmed
during review):
- **Option A (Recommended for public CRD):** Promote to
  `microshift.io/v1` as storage version while continuing
  to serve `microshift.io/v1alpha1` with an identical
  schema (`conversion.strategy: None`), preserving
  seamless in-place upgrades from TP without requiring
  a conversion webhook.
- **Option B (Internal status API):** Retain
  `microshift.io/v1alpha1` explicitly documented as an
  internal status API, positioning
  `microshift c2cc status` as the supported GA operator
  interface.

**RBAC:** The `RemoteCluster` CR contains cluster
topology information (remote probe IPs and health
status). Write access to `/status` and read access to
`remoteclusters` are granted to the
`openshift-c2cc/c2cc-probe` ServiceAccount via the
`microshift-c2cc-probe` ClusterRole. Read access is
intentionally restricted to cluster administrators
(not `system:authenticated`), minimizing topology
exposure by default. Cluster administrators who need
broader read access may bind a custom ClusterRole.

### CLI Design: `microshift c2cc status` (GA)

Add a `microshift c2cc` parent command with a read-only
`status` subcommand (`pkg/cmd/c2cc.go`), while keeping
the existing hidden top-level `microshift c2cc-probe`
command (`pkg/cmd/c2cc_probe.go`) untouched so running
probe pods continue working across upgrades and
rollbacks.

#### Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-o, --output` | string | `""` (table) | Output format: `json` or `yaml`. Suppresses `klog` output so stdout remains machine-parseable. |
| `--kubeconfig` | string | `""` | Optional kubeconfig override. Defaults to active MicroShift admin kubeconfig (`/var/lib/microshift/resources/kubeadmin/kubeconfig`). |
| `--check` *(proposed — Open Question 2)* | bool | `false` | Exit non-zero if C2CC is enabled and the probe deployment or any remote cluster is not `Healthy`. |

#### Privilege & Data Correlation

Running as `root` (the default host-admin path, matching
`microshift show-config` and `microshift certs status`)
reads three read-only sources:
1. **Active config** (`config.ActiveConfig()`):
   enabled/disabled state, per-remote `nextHop[]`,
   `domain`, `clusterNetwork[]`, `serviceNetwork[]`,
   `probeInterval`, and `routing` table IDs.
2. **`RemoteCluster` CRs**: `state`, `lastProbeTime`,
   `lastSuccessfulProbe`, `targetResults[]`, and
   `errors[]`.
3. **Probe Deployment** (`apps/v1`
   `openshift-c2cc/c2cc-probe`): `readyReplicas /
   replicas`, catching the case where C2CC is configured
   but the local probe pod is not running.

If invoked non-root with an explicit `--kubeconfig` (or
`$KUBECONFIG`), the command may degrade gracefully to
displaying `RemoteCluster` CR + Deployment data without
local config correlation if `/etc/microshift` is
unreadable.

#### Output Examples

Default table output (enabled):
```text
C2CC: enabled (probe deployment: 1/1 ready, interval: 10s, tables: 200/201)

NAME                DOMAIN            NEXT HOP                    STATE      TARGETS  LAST PROBE  LATENCY (AVG / LAST)  ERRORS
c2cc-192-168-1-20   cluster-b.remote  192.168.1.20                Healthy    1/1      3s ago      1.58ms / 1.21ms       -
c2cc-192-168-1-30   cluster-c.remote  192.168.1.30, 2001:db8::30  Unhealthy  1/2      5s ago      1.92ms / 1.85ms       [2001:db8::11]:8080: i/o timeout
```

Disabled state:
- Table: `C2CC is disabled (no remoteClusters configured).`
- JSON: `{"enabled": false, "remoteClusters": []}`

Missing CR (configured peer whose `RemoteCluster` CR has
not yet been created or was deleted):
- Rendered from active config with `STATE: Unknown` and
  `ERRORS: RemoteCluster CR not found`.

JSON output (`-o json`; YAML mirrors the same schema):
```json
{
  "enabled": true,
  "probeDeployment": {
    "ready": true,
    "readyReplicas": 1,
    "replicas": 1
  },
  "probeInterval": "10s",
  "routing": {
    "routeTableID": 200,
    "serviceRouteTableID": 201
  },
  "remoteClusters": [
    {
      "name": "c2cc-192-168-1-20",
      "domain": "cluster-b.remote",
      "nextHop": ["192.168.1.20"],
      "clusterNetwork": ["10.45.0.0/16"],
      "serviceNetwork": ["10.46.0.0/16"],
      "state": "Healthy",
      "lastProbeTime": "2026-12-22T10:00:00Z",
      "lastSuccessfulProbe": "2026-12-22T10:00:00Z",
      "targetResults": [
        {
          "target": "10.46.0.11:8080",
          "state": "Healthy",
          "latency": {
            "avg": "1.58ms",
            "min": "0.96ms",
            "max": "3.62ms",
            "last": "1.21ms",
            "stddev": "0.51ms"
          }
        }
      ]
    }
  ]
}
```

#### Exit Codes

- `0`: status retrieved successfully (including when C2CC
  is disabled or a remote peer is `Unhealthy` — safe for
  `-o json | jq` automation, consistent with
  `microshift certs status` and `oc get`).
- `1`: invocation, configuration, or Kubernetes API
  error (e.g., invalid `-o` value, apiserver
  unreachable); or, if `--check` is passed, local probe
  unready or any remote peer not `Healthy`.

#### Backport Compatibility (`release-4.22`)

Because `microshift c2cc status` is targeted for
backport to `release-4.22` (which ships C2CC TP on
`v1alpha1` and does not include 5.x-only CLI packages
such as `pkg/cmd/certs*.go`), the implementation will be
self-contained and initially target `v1alpha1` so the
backport cherry-picks cleanly. If `microshift.io/v1` is
introduced in 5.2, switching the client version is
isolated to a 5.2-only follow-up commit.

### Topology Considerations

#### Hypershift / Hosted Control Planes

N/A

#### Standalone Clusters

N/A

#### Single-node Deployments or MicroShift

This enhancement is designed specifically for MicroShift.
The C2CC controller is lightweight (negligible CPU,
under 1 MB memory for typical deployments). Cross-cluster
traffic travels as plain IP on the underlay network.
Users should account for MTU implications when using
IPSec.

**Resource scaling with N remote clusters**: Each
remote cluster adds a constant number of managed
resources:
- OVN static routes: 1 per remote CIDR (typically
  2–4 per remote cluster: pod + service, per IP
  family)
- nftables rules: 1 masquerade bypass rule per
  remote CIDR
- Linux kernel routes: 1 per remote CIDR in table
  200, plus 1 per local service CIDR in table 201
  (shared across all remotes)
- ip rules: 1 per remote CIDR (source-based policy
  routing for table 201)
- CoreDNS server blocks: 1 per remote cluster with
  a `domain` configured
- Node annotation: single annotation value listing
  all remote CIDRs (comma-separated), plus a C2CC
  tracking annotation (`microshift.io/c2cc-snat-subnets`)

The reconcile loop iterates all subsystems
sequentially. Each subsystem performs an idempotent
diff (desired vs. actual state). With N remotes, the
per-cycle cost grows linearly but remains negligible
for expected deployments (under 10 remote clusters).
The periodic reconcile interval (2s) is independent
of N.

C2CC is tested and supported with up to 3 interconnected
clusters (see Open Question 3). Resource consumption is
not expected to be the limiting factor; operational
complexity of managing N×(N-1) config entries is the
primary constraint.

#### OpenShift Kubernetes Engine

N/A

### Implementation Details/Notes/Constraints

**Configuration**:
- `C2CC` struct (`pkg/config/c2cc.go`) with
  `RemoteClusters []RemoteCluster`, `ProbeInterval`,
  `DNS`, and `Routing`
- Validation: CIDR format, local↔remote overlap,
  remote↔remote overlap, routing loops, mask bounds,
  IP family consistency, host IP containment

Schema for `clusterToCluster.remoteClusters[]`:

| Field | Type | Required | Default | Constraints |
|-------|------|----------|---------|-------------|
| `nextHop` | `[]string` (IPs) | yes | — | 1 or 2 valid IP addresses (max one IPv4, max one IPv6 for dual-stack). Must match the IP families in `clusterNetwork`/`serviceNetwork`. Must not equal local node IP, duplicate another remote's `nextHop`, or be contained in any configured CIDR. |
| `clusterNetwork` | `[]string` (CIDR) | yes | — | At least one entry. Valid CIDR notation. Min mask: /8 (IPv4), /32 (IPv6). Max one IPv4 and one IPv6 entry (dual-stack). Must not overlap with local or other remote CIDRs. Must not contain any host interface IP. |
| `serviceNetwork` | `[]string` (CIDR) | yes | — | Same constraints as `clusterNetwork`. Must have same cardinality as `clusterNetwork` with matching IP families at each index. |
| `domain` | string (DNS name) | no | `""` (no DNS forwarding) | Must be a valid DNS-1123 subdomain. Must not duplicate another remote's domain. When set, CoreDNS server blocks are generated for cross-cluster DNS forwarding. |

Schema for `clusterToCluster` (top-level fields beside
`remoteClusters`):

| Field | Type | Required | Default | Constraints |
|-------|------|----------|---------|-------------|
| `probeInterval` | string (duration) | no | `"10s"` | Go duration string between `1s` and `1h`. Controls how frequently `c2cc-probe` probes remote clusters. |
| `routing.routeTableID` | int | no | `200` | Linux routing table ID (`1..252`) for remote cluster pod/service CIDR routes. Must not conflict with system tables or `routing.serviceRouteTableID`. |
| `routing.serviceRouteTableID` | int | no | `201` | Linux routing table ID (`1..252`) for service traffic rerouting via the management port. Must not conflict with system tables or `routing.routeTableID`. |
| `dns.cacheTTL` | int (seconds) | no | `10` | Maximum TTL for positive DNS cache entries in the CoreDNS server blocks generated for remote clusters. Must be >= 0. Setting to 0 disables positive caching. |
| `dns.cacheNegativeTTL` | int (seconds) | no | `10` | Maximum TTL for denial (NXDOMAIN/NODATA) DNS cache entries in the CoreDNS server blocks generated for remote clusters. Must be >= 0. Setting to 0 disables denial caching. |

C2CC is disabled when `remoteClusters` is empty or
absent. Requires OVN-Kubernetes CNI (`network.cniPlugin`
must be `""` or `"ovnk"`). The table ID fields allow
avoiding conflicts with other software on the host
(e.g., Libreswan, NetworkManager) that may also use
custom routing tables.

**Route Manager Controller**:
- Persistent libovsdb NBDB connection with reconnect
  and full resync on DB wipe
- Small handwritten OVN NB models (`pkg/controllers/c2cc/nbdb.go`)
  avoiding large `ovn-kubernetes` package imports
- Route ownership via ExternalIDs
  (`k8s.ovn.org/owner-controller=microshift-c2cc`)
- Event-driven reconciliation with 2s periodic fallback:
  the controller subscribes to change notifications for
  each managed subsystem and reconciles immediately when
  external modifications are detected (e.g., OVN-K
  flushing nftables chains, routes being deleted). A 2s
  periodic fallback ticker covers subsystems without
  event APIs (IP rules) and acts as a safety net.
  Subscriptions used:
  - OVN routes: libovsdb `Monitor()` on the
    `LogicalRouterStaticRoute` table
  - Linux kernel routes: `netlink.RouteSubscribe()`
    for tables `routeTableID` and `serviceRouteTableID`
  - nftables rules: netlink `NFNLGRP_NFTABLES`
    subscription for chain flush detection
  - Node annotation: Kubernetes `Watch()` on the local
    Node object
  - IP rules: no subscription API available — covered
    by periodic fallback

**SNAT Bypass**: Three-layer approach to preserve pod
source IPs end-to-end:
1. **nftables masquerade bypass** (egress / sending
   side) — inserts `ip daddr <remote CIDR> return` (and
   `ip6` for IPv6) rules at the top of OVN-K's
   `ovn-kube-pod-subnet-masq` nftables chain. Without
   this, OVN-K masquerades all outbound pod traffic to
   the node's underlay IP, destroying the original pod
   source before it even leaves the host. Rules are
   tagged with a `c2cc-no-masq:<cidr>` comment. OVN-K
   flushes this chain on startup and during its own
   reconciliation, destroying all external rules. C2CC
   detects this via nftables netlink event subscription
   (`NFNLGRP_NFTABLES`) and re-inserts rules
   immediately.
2. **Node annotation** (cooperative API) — sets
   `k8s.ovn.org/node-ingress-snat-exclude-subnets`
   on the Node object, tracking C2CC-managed CIDRs in
   `microshift.io/c2cc-snat-subnets` so CIDRs added by
   other components are preserved across updates and
   cleanup. OVN-K reads the exclude annotation and
   internally handles both management port SNAT
   exclusions (via the `mgmtport-no-snat-subnets` nft
   set) and Gateway Router SNAT match modifications.
3. **Service traffic via management port** (inbound
   service traffic) — routes inbound cross-cluster
   service traffic through the management port
   (`ovn-k8s-mp0`) instead of `br-ex` using
   source-based policy routing rules (dedicated
   routing table 201, rule priority 99; remote CIDR
   table 200 uses priority 100). This ensures load
   balancing is handled by the node's logical switch
   (DNAT only) rather than the Gateway Router (which
   adds implicit SNAT to the join switch IP). Only
   traffic from remote cluster sources is rerouted;
   local service traffic is unaffected.

**Linux Kernel Routes**: Dedicated routing tables
isolated from the main table. Remote cluster CIDRs are
routed to the remote node via the physical NIC. A
separate table routes local service CIDRs via the
management port, activated only for traffic from remote
cluster sources.

**CoreDNS Integration**: MicroShift manages the CoreDNS
Corefile via a ConfigMap template
(`assets/components/openshift-dns/dns/configmap.yaml`).
When C2CC is enabled and remote clusters have a `domain`
configured, the DNS controller renders per-remote-cluster
server blocks into the Corefile template at startup via
the `C2CCDNSBlocks` template variable. The
`RenderC2CCDNSBlocks()` function in `pkg/config/c2cc.go`
generates a server block for each remote cluster that has
a non-empty `Domain`. Each block performs domain rewrite
(`.remote-domain` → `.cluster.local`) and forwards to the
remote cluster's DNS IP (10th IP of the remote
`serviceNetwork[0]`, computed during config validation).
Each server block includes a `cache` stanza whose
positive and denial TTLs are controlled by
`dns.cacheTTL` and `dns.cacheNegativeTTL` respectively
(defaults: 10s each). Example output (with defaults):
```
other-cluster.local:5353 {
    bufsize 1232
    errors
    log . {
        class error
    }
    rewrite stop name suffix .other-cluster.local .cluster.local answer auto
    forward . 10.46.0.10
    cache 10 {
        denial 9984 10
    }
}
```
The server blocks are rendered once during the DNS
component startup. Changes to the C2CC config (including
DNS cache TTLs) require a MicroShift restart to take
effect in CoreDNS. Because the blocks are part of the
template rendering pipeline, they do not conflict with
CoreDNS reconciliation — the same template is used on
every render cycle.

**Healthcheck Probe Pod & GA Security Hardening**:
When C2CC is enabled, the controller deploys the
`c2cc-probe` Deployment and a ClusterIP Service
(`assets/components/c2cc/`) in namespace
`openshift-c2cc` using the 11th IP of each local
`serviceNetwork` CIDR on port `8080`. The container uses
MicroShift's existing `ReleaseImage.cli` image and
read-only bind-mounts `/usr/bin/microshift` to invoke
the hidden `microshift c2cc-probe` subcommand — no new
container image onboarding is required.

Each cluster's probe pod serves `GET /` on `:8080` and
probes every remote target computed from the remote's
`serviceNetwork` (11th IP, port `8080`), validating the
full C2CC data path end-to-end (pod → OVN overlay → GR →
underlay → remote GR → remote overlay → remote pod).
RTT statistics (`min`, `max`, `avg`, `last`, `stddev`)
are computed over a rolling window of 10 samples and
written to `RemoteCluster.status`. When C2CC is
disabled, the controller removes the probe Deployment,
Service, RBAC, and `RemoteCluster` CRs.

*GA Security Hardening:* In Tech Preview, `c2cc-probe`
requested `openshift.io/required-scc: privileged` solely
for the read-only `/usr/bin/microshift` `hostPath`
mount, without setting a container `securityContext`.
Because `c2cc-probe` exposes an unauthenticated HTTP
endpoint reachable across all peer clusters, GA hardens
it by:
1. Downgrading the SCC from `privileged` to
   `hostmount-anyuid` (or a minimal read-only `hostPath`
   SCC) and updating namespace PodSecurity labels
   accordingly.
2. Setting an explicit container `securityContext`:
   `privileged: false`, `allowPrivilegeEscalation: false`,
   `readOnlyRootFilesystem: true`, `runAsNonRoot: true`,
   `capabilities.drop: ["ALL"]`, and
   `seccompProfile.type: RuntimeDefault`.
3. Adding `ReadTimeout`, `WriteTimeout`, and
   `IdleTimeout` to the probe HTTP server alongside the
   existing `ReadHeaderTimeout: 10s`.

**`microshift healthcheck` / Greenboot Integration
(GA)**: Register `openshift-c2cc` (`Deployments:
["c2cc-probe"]`) in
`pkg/healthcheck/microshift_core_workloads.go`
(`fillOptionalWorkloadsIfApplicable`) whenever
`cfg.C2CC.IsEnabled()`, mirroring the existing Multus
check.
- **Invariant:** `microshift healthcheck` checks *only*
  local `c2cc-probe` Deployment readiness — never remote
  peer `RemoteCluster.status.state`. A remote peer
  rebooting or upgrading must never cause greenboot to
  fail or roll back the local host.

**NetworkPolicy for inbound cross-cluster traffic**:
C2CC does not create any NetworkPolicy resources.
Allowing or restricting ingress from remote cluster
pod CIDRs is the user's responsibility. Users who
deploy NetworkPolicies with default-deny ingress must
add explicit rules to allow traffic from remote pod
CIDRs in each namespace that should be reachable
cross-cluster. Because SNAT is bypassed, remote
traffic arrives with the original pod source IP,
so standard `ipBlock` selectors in NetworkPolicy
work correctly for cross-cluster access control.

**Host-to-Pod traffic prevention**: C2CC is designed
for pod-to-pod and pod-to-service communication only.
Traffic originating from a host (whether the configured
nextHop or any other host on the subnet) should not
reach pods on a remote cluster. C2CC does not prevent
host-to-pod traffic by itself — Kubernetes
NetworkPolicies are namespace-scoped and cannot
reliably cover all workloads without introducing
isolation side-effects that break local traffic.
Host-to-pod prevention requires IPSec: when configured
with transport or tunnel mode between cluster subnets,
only authenticated peers can exchange traffic, and any
unauthenticated host on the subnet is rejected at the
network layer. The firewall configuration also
contributes by trusting only remote pod and service
CIDRs, not host IPs.

### Risks and Mitigations

**No mutual authentication**: Any host reachable at the
configured nextHop is implicitly trusted. Without
IPSec, the threat model is: any host on the same L2
segment (or any host that can route to the local node)
can spoof the nextHop IP address and inject traffic
into pods on the cluster. Because C2CC bypasses SNAT,
spoofed traffic would arrive with an attacker-chosen
source IP, potentially bypassing NetworkPolicies that
allow traffic from remote pod CIDRs. IPSec is strongly
recommended for production deployments to provide both
encryption and mutual authentication between cluster
nodes. Documentation covers Libreswan configuration with
shunt policies (`failureshunt=drop`,
`negotiationshunt=drop`) and nftables
`meta ipsec missing` rules to prevent plaintext traffic.
GA requires Product Security sign-off on this threat
model and the `c2cc-probe` hardening changes.

**IPSec MTU overhead**: C2CC itself does not adjust MTU
settings — pod MTU is determined by the OVN-Kubernetes
CNI based on the configured Geneve overlay overhead.
The default OVN Geneve overhead is 100 bytes (on a
1500-byte physical MTU, pod MTU is 1400). When IPSec
is added, the additional encapsulation overhead depends
on the mode and cipher suite: ESP with AES-GCM-256 in
transport mode adds ~54–74 bytes, tunnel mode adds
~73–93 bytes (including the outer IP header). The user
must ensure that the physical network MTU accommodates
the combined overhead (Geneve + IPSec). If the physical
MTU cannot be increased, the user should reduce the OVN
MTU via MicroShift configuration to prevent
fragmentation and packet drops. MTU sizing guidance and
a calculation reference are included in documentation.

**Half-configured state**: If any subsystem (e.g., kernel
routes) fails while others succeed, the controller
does not roll back the successfully applied changes.
Because subsystems operate on shared OS resources
(routing tables, OVN DB, nftables), a failure
typically indicates a systemic problem rather than a
peer-specific one, and a rollback would likely fail
for the same reason. Instead, the controller logs the
subsystem failure (`journalctl -u microshift`) and
retries on the next reconciliation cycle (every 2s or
upon incoming event); end-to-end impact surfaces as
`Unhealthy` in `RemoteCluster.status` and
`microshift c2cc status`.

### Drawbacks

- Static configuration does not scale beyond small
  deployments without external automation.
- No overlapping CIDR support; requires upfront
  planning.
- Tightly coupled to OVN-K internals.

## Alternatives (Not Implemented)

- **OVN Interconnect (OVN-IC)** — Requires central
  IC-NB/IC-SB databases and extends L2 between
  clusters via transit switches, neither of which
  is desirable for independent edge deployments.
- **Submariner** — Feature-rich but higher resource
  consumption, and being a third-party solution
  introduces additional maintenance burden.
- **OVN-Kubernetes + Route Advertisement** — Depends
  on BGP infrastructure, which may be too heavy for
  edge deployments.

## Open Questions

1. **`RemoteCluster` CRD API version for GA:** Promote
   to `microshift.io/v1` (serving both `v1` and
   `v1alpha1` with identical schema and
   `conversion.strategy: None` for seamless TP→GA
   upgrades), or keep `microshift.io/v1alpha1` as an
   internal status API behind `microshift c2cc status`?
2. **`microshift c2cc status` exit codes & backport
   targets:** Confirm exit `0` on successful status
   retrieval with optional `--check` for non-zero on
   unhealthy remotes, and confirm backport branches
   (`release-4.22` only vs `release-4.22`,
   `release-5.0`, and `release-5.1`).
3. **GA graduation gates & scale statement:** Confirm
   Nokia TP validation satisfies the adopter gate and
   GA supported scale remains **up to 3 interconnected
   clusters**.

## Test Plan

Requires multi-VM test infrastructure: up to three VMs
with independent MicroShift configs.

**Functional**: Pod-to-Pod (IP), Pod-to-ClusterIP-Service
(DNS), and Pod-to-Headless-Service (DNS) in both
directions; IPv4, IPv6, dual-stack; config removal
cleanup. All cross-cluster service access is via DNS
(`<svc>.<ns>.svc.<remote-domain>`). ClusterIP Services
exercise the service routing path (table 201); headless
Services (`clusterIP: None`) resolve directly to pod IPs,
exercising the pod routing path (table 200).

**CLI (`microshift c2cc status`) *(GA)***: Unit and
Robot Framework E2E tests covering default table output,
`-o json` and `-o yaml` schema validation (without klog
noise on stdout), disabled-C2CC output, healthy and
unhealthy peer states (including dual-stack partial
failure), missing `RemoteCluster` CR handling, and
exit codes (including `--check` if adopted).

**Security & Healthcheck *(GA)***: Verify `c2cc-probe`
runs without the `privileged` SCC under hardened
`securityContext`, verify `oc get remoteclusters`
printer columns, and verify `microshift healthcheck`
checks `openshift-c2cc/c2cc-probe` readiness while
still passing when a remote peer is unreachable.

**NetworkPolicy**: Verify that NetworkPolicies on the
remote cluster can enforce access control based on
cross-cluster source pod IPs. A pod from Cluster A
should be able to reach a pod in a namespace where
ingress is allowed but be blocked in a namespace where
a NetworkPolicy denies ingress from Cluster A's pod
CIDR. This validates end-to-end SNAT bypass — without
source IP preservation, the remote cluster would see
the node IP and pod-level NetworkPolicies would not
match.

**Networking Regression**: Run existing MicroShift
networking test suites (networking smoke, DNS, router)
against a C2CC-configured cluster to verify that C2CC's
extra OVN routes, ip rules, nftables rules, and node
annotations do not break normal single-cluster
networking.

**Resilience**: MicroShift restart, host reboot, network
loss, OVN-K restart, firewall reload, OVN NB DB wipe.

**Route Stability**: C2CC routes persist across OVN-K
reconciliation cycles.

**DNS**: Negative caching, multiple remote cluster
domain isolation. Custom `dns.cacheTTL` and
`dns.cacheNegativeTTL` values are reflected in the
generated CoreDNS server blocks.

**IPSec**: Libreswan setup, ESP verification, MTU
validation with double encapsulation, plaintext
rejection (verify traffic is dropped — not sent in
plaintext — when IPSec SAs are absent and enforcement
policies are configured), host-to-pod rejection (curl
directly from Cluster A's host to a pod on Cluster B
— should be rejected since the host does not have
IPSec credentials and cannot establish a security
association with the remote node).

**Upgrade (including TP → GA)**: Verify C2CC
connectivity, configuration, and `RemoteCluster` CRs
survive in-place upgrades from TP releases (4.22 / 5.0 /
5.1) to 5.2 GA on one or all clusters (including
`v1alpha1` → `v1` compatibility if `v1` is introduced).

**Cross-version / Cross-OS**: Validate connectivity
between hosts running different RHEL versions (e.g.,
RHEL 9 and RHEL 10) and different MicroShift versions
(max version difference is between EUS releases).

## Graduation Criteria

### Dev Preview -> Tech Preview *(Completed)*

- Documentation
- Core functionality works end-to-end for 2 clusters
- Status CR reports accurate state
- E2E tests cover functional and basic resilience
- IPv4 and IPv6 validated
- All resilience scenarios pass
- IPSec validated end-to-end
- Upgrade path validated across consecutive
  MicroShift releases with C2CC enabled
- Cross-version and cross-OS compatibility validated
  (RHEL 9 ↔ RHEL 10, EUS version skew)

### Tech Preview -> GA

- `microshift c2cc status` CLI implemented with unit
  and E2E coverage (table, JSON, YAML) and backported
  per agreed release targets
- `c2cc-probe` hardened off `privileged` SCC and
  Product Security review signed off (threat model +
  probe workload)
- `openshift-c2cc/c2cc-probe` integrated into
  `microshift healthcheck` (greenboot) without gating
  on remote peer reachability
- `RemoteCluster` API version decision resolved and
  printer columns shipped; in-place TP→GA upgrade
  validated in CI
- Performance and scale profiling completed for up to
  3 clusters (including IPSec overhead, tracked in
  `PERFSCALE-6138` / `PERFSCALE-6162`)
- Tech Preview adopter validation confirmed (Nokia)
- GA product documentation and support matrix published
  (`OSDOCS-23319`), removing Tech Preview banners and
  clearly stating supported configurations vs
  user-managed prerequisites (firewall, IPSec)

### Removing a deprecated feature

No features to be deprecated.

## Upgrade / Downgrade Strategy

Upgrade: C2CC is disabled by default and only activates
when the user configures `clusterToCluster.remoteClusters`
in the MicroShift config. Upgrading from Tech Preview
(4.22 / 5.0 / 5.1) to 5.2 GA preserves existing
`clusterToCluster` config without breaking changes;
existing `RemoteCluster` CRs continue to be reconciled
in-place.

Downgrades are not supported on MicroShift, only
rollbacks. If a user rolls back to a version without
C2CC support (without prior reconfiguration), the
following C2CC-owned state may persist:
- Linux kernel routes in routing tables 200/201 and
  associated ip rules
- nftables masquerade bypass rules in the
  `ovn-kube-pod-subnet-masq` chain
- Node annotations
  `k8s.ovn.org/node-ingress-snat-exclude-subnets` and
  `microshift.io/c2cc-snat-subnets`
- `RemoteCluster` CRs and `openshift-c2cc` namespace

OVN static routes are cleaned up by the existing
`microshift-pre-rollback.sh` script, which wipes the
OVN NB DB as part of the standard rollback procedure.
The nftables rules and node annotation are reconciled
by OVN-K on restart. Linux kernel routes in dedicated
tables do not interfere with the main routing table.
`RemoteCluster` CRs are inert. To manually clean up
remaining state, flush the routing tables
(`ip route flush table 200; ip route flush table 201`)
and delete the `openshift-c2cc` namespace and
`RemoteCluster` CRs.

## Version Skew Strategy

C2CC operates within a single MicroShift instance.
Cross-cluster version skew is handled by the fact that
C2CC operates at the routing level (OVN static routes +
kernel routes) and probes an unversioned HTTP endpoint
(`GET /` on port `8080`), which is version-independent.

## Operational Aspects of API Extensions

The `RemoteCluster` CRD has no webhooks or finalizers.
Its `spec` is reconciled by the C2CC controller on
startup/config change, and its `/status` subresource is
updated by `c2cc-probe` every `probeInterval`.

**Failure modes:**
- NBDB connection lost: libovsdb reconnects
  automatically, monitor subscription triggers full
  resync on reconnect; probes report `Unhealthy` until
  recovery.
- OVN-K restart / nftables flush: detected via netlink
  event subscription, rules re-inserted within seconds.
- Kernel route deletion: detected via
  `RouteSubscribe()`, routes re-created immediately.
- Kernel route failure: OVN routes exist but traffic
  cannot exit overlay; controller logs error and
  probes report `Unhealthy`.
- CoreDNS failure: IP connectivity works (probes
  continue to pass because targets use direct ClusterIPs)
  while cross-cluster DNS lookups fail.
- Probe Deployment down: `microshift healthcheck` flags
  `openshift-c2cc/c2cc-probe` unready and
  `microshift c2cc status` reports `0/1 ready`.

## Support Procedures

**Detecting issues**: `sudo microshift c2cc status`,
`oc get remoteclusters`, and
`journalctl -u microshift --grep c2cc`.

**Diagnosing**: Check OVN routes (`ovn-nbctl
lr-route-list`), kernel routes (`ip route show table
200`, `ip route show table 201`, `ip rule show`), node
annotations, nftables rules (`nft list chain inet
ovn-kubernetes ovn-kube-pod-subnet-masq`), CoreDNS
config, and `oc -n openshift-c2cc logs deploy/c2cc-probe`.

**Disabling**: Remove `clusterToCluster` from config and
restart MicroShift (two-stage if custom table IDs are
configured). Emergency: `ip route flush table 200;
ip route flush table 201`.

## Infrastructure Needed

- Multi-VM test harness support (already delivered in
  Tech Preview for up to 3 interconnected VMs with
  independent configs).
- No new container image onboarding is required:
  `c2cc-probe` reuses `ReleaseImage.cli` with a
  read-only bind-mount of `/usr/bin/microshift`.
