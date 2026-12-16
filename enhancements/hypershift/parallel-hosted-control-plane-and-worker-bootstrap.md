---
title: parallel-hosted-control-plane-and-worker-bootstrap
authors:
  - "@bryan-cox"
reviewers:
  - "@enxebre, HyperShift architecture and bootstrap sequencing"
  - "@csrwng, CPOv2 reconciliation and component dependencies"
  - "@muraee, bootstrap authentication, DNS, and availability"
  - "@sjenning, NodePool rollout behavior and fleet safety"
approvers:
  - "@enxebre"
api-approvers:
  - None
creation-date: 2026-12-16
last-updated: 2026-12-16
tracking-link:
  - https://issues.redhat.com/browse/CNTRLPLANE-5242
status: provisional
see-also:
  - "/enhancements/hypershift/predictable-nodepool-rollout-control.md"
  - "/enhancements/hypershift/node-lifecycle.md"
replaces:
superseded-by:
---

# Parallel Hosted Control Plane and Worker Bootstrap

## Summary

HostedCluster creation serializes infrastructure, DNS, control-plane startup, workers, and guest operators. This proposal overlaps safe startup work,
preserves upgrade ordering, and keeps NodePool `RolloutHash` stable as endpoint status becomes complete.
Prototype [PR #10551](https://github.com/openshift/hypershift/pull/10551) shows 19% to 34% faster completion in five platform jobs.
Twelve PRs follow three phases. No API changes are proposed.

## Motivation

External DNS polling, API readiness, serial operator reconciliation, and delayed worker provisioning extend the time before a cluster can run workloads. The Gantt shows the dependency change. Its intervals are illustrative. The table contains measured Round 0 results.

```mermaid
gantt
    title Serial gates versus overlapping bootstrap
    dateFormat mm:ss
    axisFormat %M:%S

    section Today: four serial gates
    LB and DNS propagation            :crit, lb, 00:00, 03:00
    etcd, PKI, ignition               :crit, core, after lb, 02:30
    KAS and serial CPO operators      :crit, cpo, after core, 04:00
    NodePool, then HCCO and CVO        :crit, finish, after cpo, 05:00

    section Proposed startup
    LB and event-driven DNS            :infra, 00:00, 01:45
    Pre-infra control-plane work       :active, pre, 00:00, 02:30
    KAS apply and Wave 2 start         :active, waves, after infra, 02:30
    NodePool VM provisioning           :workers, 01:45, 04:30
    HCCO and ClusterOperator convergence :co, after waves, 03:45
```

### User Stories

- As a HostedCluster creator, I want control-plane and worker bootstrap to overlap so that I can use a cluster sooner.
- As a service operator, I want bootstrap status and failures visible so that I can find and remediate slow clusters across the fleet.
- As a HyperShift engineer, I want initial-install concurrency to preserve upgrade ordering so that faster startup stays safe.

### Goals

- Reduce median creation time on the measured paths and move common creates toward eight minutes.
- Start infrastructure-independent control-plane work and worker provisioning before KAS readiness.
- Preserve valid ignition URLs and keep NodePool `RolloutHash` stable across Route and LoadBalancer publication when both resolve to the same API endpoint.
- Enforce dependency order after a component's initial rollout. Keep bootstrap and parallel control-plane changes free of worker rollout inputs. Gate the worker HAProxy change separately.

### Non-Goals

- Separate fixes, including the `kas-bootstrap` timeout and Loki `event-exporter` change `openshift/release#90594`, are outside this bootstrap design.
- Upstream `openshift/cluster-monitoring-operator#3198`, already merged, and E2E sharding or dump tooling that ships independently.
- New APIs or feature gates. Standalone OpenShift, SNO, and MicroShift are out of scope.

## Proposal

HO, CPO, HCCO, `ignition-server`, `availability-prober`, and `token-minter` start independent work earlier. Initial install may bypass selected kube-apiserver (KAS) dependencies. Components with `UpgradeOnlyDependencies` keep those dependencies during upgrades.

### Delivery phases

1. **Phase 1: Bootstrap responsiveness.** Six PRs, with no worker rollout inputs.
2. **Phase 2: Parallel control-plane startup.** Five PRs, no worker rollout inputs, with a maximum dependency stack of three PRs.
3. **Phase 3: Worker HAProxy tuning.** One isolated PR, gated on `e2e-aws-upgrade-hypershift-operator`.

### Workflow Description

The cluster creator uses the existing HostedCluster and NodePool APIs.

1. HO creates the HostedControlPlane prerequisites. ExternalDNS uses event sync with a five-second minimum interval. HO publishes AWS OIDC documents to S3 when `sa-signing-key` appears.
2. While load balancers and DNS are provisioning, CPO reconciles its pre-infra prerequisites and CPOv2 components.
3. After `InfrastructureStatus` is ready, CPO applies its ordered waves. Selected workloads start before KAS accepts TokenRequest. Image pre-pulls and the offline token path let them use startup time.
4. `token-minter` first requests an online token. If KAS is unavailable and the CPO image advertises support, it signs an RS256 bootstrap JSON Web Token (JWT) with the HostedControlPlane (HCP) `sa-signing-key`. It atomically replaces that token after online TokenRequest succeeds.
5. HO starts worker Machines once the API endpoint exists, without waiting for the admin kubeconfig Secret. The endpoint hash stays stable when kubeconfig later reports that same endpoint.
6. HCCO runs independent post-foundation task groups concurrently. It preserves NetworkingAndSecrets before StorageAndMisc and retries missing cloud-credential namespaces after five seconds.

### API Extensions

No CRD, webhook, aggregated API server, finalizer, or user-settable field is added. HO reads an internal OCI image capability label before passing offline-bootstrap flags to `token-minter`. The Kubernetes API schema is unchanged.

### Topology Considerations

#### Hypershift / Hosted Control Planes

This applies to HyperShift. Measurements cover AWS V2, Azure Self-Managed V2, GCP/GKE V2, Azure AKS V1, and KubeVirt V1. No performance claim is made for unmeasured platforms.

#### Standalone Clusters

Not applicable. Standalone clusters do not use HO, CPO, HCCO, or NodePool.

#### Single-node Deployments or MicroShift

Not applicable. Bootstrap behavior is unchanged.

#### OpenShift Kubernetes Engine

No OKE-specific API or component is added.

### Implementation Details/Notes/Constraints

#### Round 0 measurements

Round 0 compares PR #10551 snapshot `a4d34dad2f` with `main`. The code audit covers the requested PR head `d97c4ff4a0`. Endpoints differ by job. AWS and Azure Self-Managed report medians from 11 and 7 clusters, GCP/GKE has two runs.

| Platform and job | Round 0 metric: `main` → prototype | Change |
|---|---|---|
| AWS V2, `e2e-v2-aws` | `14m 56s` → `9m 52s`, ClusterVersion Completed | `-34%`, `-5m 04s`, no stalls at or above 15m |
| Azure Self-Managed V2, `e2e-v2-azure-self-managed` | `12m 18s` → `8m 42s`, ClusterVersion Completed | `-29%`, `-3m 36s`, 3 of 7 at or below 8m |
| GCP/GKE V2, `e2e-v2-gke` | `20m 34s` → `14m 51s`, `hypershift-gcp-create-guests` | `-28%`, `-5m 43s` |
| Azure AKS V1, `e2e-aks` | ValidateHostedCluster: Create `10m 54s` → `8m 49s`, Custom `13m 30s` → `10m 24s`, Autoscale `10m 22s` → `7m 49s` | `-19%` to `-25%`, CustomConfig kubeconfig time fell 33% |
| KubeVirt V1, `e2e-kubevirt-aws-ovn-reduced` | `12m 23s` → `10m 04s`, TestCreateCluster/ValidateHostedCluster | `-19%`, `-2m 19s`, kubeconfig time fell 57% |

<!-- TIMING-UPDATE -->
**Timing update pending.** Replace Round 0 with three-round E2E results after CMO #3198 and Loki #90594 are in the tested payload. Keep each job endpoint and sample count.

#### Pre-infra bootstrap and CPOv2 waves

CPO starts a small CPOv2 set while `InfrastructureStatus` is not ready, then reconciles the full component set in three waves.

```mermaid
flowchart TB
    start["CPO reconcile"] --> ready{"Infrastructure ready?"}
    ready -- "No" --> prereq["Default SA, PKI subset, pull secret, ignition ConfigMaps, default security group if needed, unmanaged etcd if configured"]
    prereq --> pre["Pre-infra CPOv2: etcd and shards, featuregate-generator, ignition-server when CPO-owned"]
    pre --> retry["Log errors, requeue in 3 seconds"]
    retry --> ready
    ready -- "Yes" --> w1["Wave 1, sequential: pki-operator, etcd and shards, featuregate-generator, kube-apiserver, ignition-server, endpoint-resolver, metrics-proxy"]
    w1 --> w2["Wave 2, max 8 concurrent: all registered components except Wave 1 and router"]
    w2 --> w3["Wave 3, sequential: router"]
```

Wave 2 gives each component an HCP copy and ApplyProvider, while sharing synchronized Secret and ConfigMap caches. If `IgnitionPayloadSystem` is enabled, HO owns ignition components and CPO omits its legacy ignition server.

#### Phase 1: Bootstrap responsiveness

- ExternalDNS `--events` with `--min-event-sync-interval=5s`.
- Authoritative DNS in `support/netutil`, cross-zone CNAME fallback, and a two-second retry for missing ignition dependencies.
- Run HCCO post-foundation groups in parallel with deterministic error ordering. Preserve NetworkingAndSecrets before StorageAndMisc, remove the duplicate ClusterOperator watch, and retry missing namespaces in five seconds.
- A non-blocking, colocation-affine `ovn-image-prepull` Job with restricted-compatible security settings. The GCP path applies the Restricted context explicitly. The KAS checker retries every five seconds until its first success.
- Two-second HO not-ready retries and early AWS OIDC S3 upload after `sa-signing-key` appears.
- Start NodePool VMs from `HostedCluster.status.controlPlaneEndpoint` before kubeconfig exists, preserve the same endpoint in `RolloutHash`.

#### Phase 2: Parallel control-plane startup

- `ignition-server` retries missing dependencies after two seconds, validates machine-config-server (MCS) API URLs such as `https://:0`, checks cloud-config content before image extraction, and extracts multiple OCI files in one pass. Different image references can download concurrently.
- `availability-prober` queries only required GroupVersions. `token-minter` signs an offline RS256 JWT and switches to TokenRequest after KAS starts.
- The component framework adds `UpgradeOnlyDependencies`, pre-pull init containers, `InsertAfter`, hot-reloaded Secret hash exclusions, shared wave caches, a thread-safe `SimpleReleaseImageProvider`, and multi-file OCI extraction.
- CPO adds pre-infra bootstrap, three waves, an upward-only status predicate, 3s infrastructure and 5s HCP-not-ready requeues. Health checks start immediately, retry pending prerequisites every 3s up to 20 times, then use 30s retries.
- CPOv2 starts selected components during initial KAS startup. CVO batches payload-manifest preparation and waits for its serving certificate before the console operator starts, avoiding an abandoned leader-election lease. Pre-pulls and adjusted probes overlap image download with API readiness.

The prototype's actual image label is `io.openshift.hypershift.token-minter-supports-offline-bootstrap=true`. HO omits the new flags when an older CPO image lacks this label.

```mermaid
sequenceDiagram
    participant HO as HO
    participant IMG as CPO image
    participant TM as token-minter
    participant KEY as HCP sa-signing-key
    participant KAS as Hosted KAS
    participant OP as Wave 2 operator

    HO->>IMG: Read capability labels
    alt offline bootstrap label is true
        HO->>OP: Pass bootstrap flags and issuer
        OP->>TM: Start sidecar
        TM->>KAS: Request online token
        KAS-->>TM: Not ready
        TM->>KEY: Read signing key
        TM->>TM: Sign short-lived RS256 JWT
        TM->>OP: Atomically write bootstrap token
        loop Until TokenRequest succeeds (2s target, 10s in prototype)
            TM->>KAS: TokenRequest
            KAS-->>TM: Retry while starting
        end
        KAS-->>TM: Return bound token
        TM->>OP: Replace token file atomically
    else label absent on older CPO
        HO->>OP: Omit bootstrap flags
        OP->>TM: Use online-only token minting
    end
```

The prototype uses a one-hour default JWT lifetime. Two-second retries apply while the signing key is missing. After writing an offline token, `token-minter` retries KAS every ten seconds. Confirm the intended online retry interval.

#### Phase 3: Worker HAProxy tuning

The isolated worker `apiserver-haproxy` PR changes DNS negative-cache hold from 5m to 5s, health checks from 10s to 2s, `fall` from 3 to 15, and `rise` from 3 to 1. It changes the full worker Ignition hash. Treat it as rollout-impacting and require `e2e-aws-upgrade-hypershift-operator`.

The prototype excludes HAProxy from `RolloutHash()`, although full `Hash()` changes. Verify the target branch's effective rollout behavior and coordinate with [Predictable NodePool Rollout Control](/enhancements/hypershift/predictable-nodepool-rollout-control.md).

#### PR stack and rollout boundary

The graph shows the dependency stack and the isolated worker change.

```mermaid
flowchart LR
    subgraph P1["Phase 1: Bootstrap responsiveness, 6 PRs, zero worker rollouts"]
        p11["ExternalDNS events"]
        p12["Authoritative DNS"]
        p13["Parallel HCCO"]
        p14["OVN pre-pull"]
        p15["HO retries and AWS OIDC"]
        p16["Early NodePool start"]
    end

    subgraph P2["Phase 2: Parallel CPO startup, 5 PRs, zero worker rollouts"]
        p21["Ignition and OCI"]
        p22["Prober and token-minter"]
        p23["Component framework"]
        p24["CPO pre-infra and waves"]
        p25["CPOv2 and CVO"]
        p21 --> p24
        p23 --> p24
        p22 --> p25
        p23 --> p25
        p24 --> p25
    end

    subgraph P3["Phase 3: Worker HAProxy, 1 isolated rollout gate"]
        p31["Worker Ignition hash"]
        gate["AWS operator-upgrade E2E"]
        p31 --> gate
    end
```

### Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Offline JWT is a bearer credential until it expires. | Restrict signing-key access, use the one-hour default lifetime, and replace the token atomically. |
| Parallel work increases API and registry load. | Cap Wave 2 at eight and isolate each component's mutable state. |
| Bootstrap emits an invalid URL. | Validate MCS URLs and cloud-config hashes before serving ignition. |
| Endpoint status creates a false worker rollout. | Hash the same resolved endpoint before and after kubeconfig appears. |
| Worker HAProxy changes worker bootstrap data. | Isolate the PR and require the AWS operator-upgrade E2E gate. |

### Drawbacks

Concurrency adds startup states and short-lived API and registry load. Earlier VM provisioning can expose provider quota limits sooner. The design does not add idle warm-pool capacity.

## Alternatives (Not Implemented)

- Shorter polling alone reduces check latency but leaves readiness gates serialized.
- Keeping every operator behind KAS readiness avoids new install dependencies but leaves image pulls and independent work idle.
- Warm pools reduce VM boot time but add idle cost and do not remove control-plane or guest-operator gates.

## Open Questions

1. @muraee: The requested design uses a two-second TokenRequest retry and label `io.openshift.hypershift.token-minter.offline-bootstrap`. The prototype uses ten seconds after offline-token creation and label `io.openshift.hypershift.token-minter-supports-offline-bootstrap`. Which values should the enhancement standardize?
2. @enxebre and @csrwng: Is `ControlPlaneComponent.Status.Version != ""` a safe install-to-upgrade boundary after partial install, interrupted upgrade, or rollback?
3. @sjenning: The worker HAProxy change changes full `Hash()` but not prototype `RolloutHash()`. Does each target branch replace workers, report drift, or both? What coverage is needed beyond the AWS upgrade job?

## Test Plan

- Unit tests cover authoritative DNS and CNAME fallback, URL and cloud-config validation, OCI extraction, targeted discovery, offline JWT and label fallback, dependency ordering, caches, and rollout-hash stability.
- Run the five platform E2E jobs, N-1 to N upgrade jobs, and `e2e-aws-upgrade-hypershift-operator` before the worker HAProxy change.
- After CMO #3198 and Loki #90594 enter the payload, run three timing rounds and record commit, job, endpoint, sample count, and median.
- Confirm bootstrap and parallel control-plane changes replace no workers during endpoint publication. Validate worker HAProxy behavior on its target branch.

## Graduation Criteria

This internal change has no feature gate. Use these criteria as release gates.

### Dev Preview -> Tech Preview

- Unit and platform E2E jobs pass.
- Three post-CMO and post-Loki rounds show lower medians on each measured path.
- Upgrade ordering holds. The first 11 PRs replace no workers, and the worker HAProxy PR passes its upgrade gate.

### Tech Preview -> GA

- One production release cycle completes without bootstrap or upgrade regressions.
- Compare E2E create-time results with matched baselines. Use existing conditions and logs to detect bootstrap regressions.
- Publish support guidance. No user-facing API documentation is required.

### Removing a deprecated feature

Not applicable. This proposal deprecates no feature.

## Upgrade / Downgrade Strategy

No API or persistent state changes. On initial install, `UpgradeOnlyDependencies` allows selected components to start with KAS.
Once a component reports a version, CPO enforces its dependencies during upgrades. Older CPO images without the capability label receive no offline flags.
Rollback restores the previous HO and CPO behavior. Keep the worker HAProxy PR isolated because it changes worker bootstrap data.

## Version Skew Strategy

HO gates offline flags on the CPO image label. An older image without the label remains online-only. `UpgradeOnlyDependencies` retains ordering while component versions differ. Test the worker HAProxy change against each target branch's rollout policy.

## Operational Aspects of API Extensions

Not applicable. No API extension or new API-server dependency is added. Existing HostedCluster, HostedControlPlane, ControlPlaneComponent, and NodePool status, events, and logs remain the operational signals. The CI timing artifact is produced by independent test tooling.

## Support Procedures

Inspect HostedCluster and HostedControlPlane conditions, CPO component availability, HO/CPO/HCCO logs, ExternalDNS logs and records, and `token-minter` logs. Offline-token retries mean KAS has not accepted online requests. Missing namespace and ignition dependencies retry after five and two seconds.

For worker replacement, inspect NodePool rollout status and determine whether a spec change or worker HAProxy payload caused it. Follow [NodePool Rollout Control](/enhancements/hypershift/predictable-nodepool-rollout-control.md).

## Infrastructure Needed

No new infrastructure. Use the existing five platform E2E environments and AWS operator-upgrade job.
