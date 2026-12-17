---
title: hosted-control-plane-bootstrap-responsiveness
authors:
  - "@bryan-cox"
reviewers:
  - "@enxebre, HyperShift architecture and bootstrap sequencing"
  - "@csrwng, CPO reconciliation and component dependency behavior"
  - "@muraee, DNS and bootstrap authentication"
  - "@sjenning, NodePool rollout behavior and fleet safety"
approvers:
  - "@enxebre"
api-approvers:
  - None
creation-date: 2026-12-16
last-updated: 2026-12-17
tracking-link:
  - https://issues.redhat.com/browse/CNTRLPLANE-5242
status: provisional
see-also:
  - "/enhancements/hypershift/predictable-nodepool-rollout-control.md"
  - "/enhancements/hypershift/node-lifecycle.md"
replaces:
superseded-by:
---

# Hosted Control Plane Bootstrap Responsiveness

## Summary

HostedCluster creation can wait for DNS and missing resources after they are available. This OSEP covers event-driven DNS checks and bounded retry tuning. It preserves existing
control-plane and worker readiness dependencies and online TokenRequest behavior. It adds no API, signing-key access, concurrent reconciliation, or worker Ignition input. It makes
no speedup claim until matched E2E runs report per-platform, per-milestone p50 and p90 results.

## Motivation

A controller that checks a missing endpoint once per minute can leave a cluster idle after DNS has converged. This proposal shortens those waits without changing which components gate control-plane or worker startup.

### User Stories

- As a HostedCluster creator, I want controllers to notice available DNS and resources sooner so that a cluster spends less time waiting.
- As a service operator, I want per-platform p50 and p90 timing data so that I can find slow startup stages and catch regressions.
- As a HyperShift engineer, I want retry tuning to preserve readiness gates so that it does not add upgrade or worker-rollout risk.
- As a fleet operator, I want to detect and remediate slow bootstrap stages from existing conditions, logs, and CI artifacts.

### Goals

- Reduce time between prerequisite readiness and the next reconcile.
- Use authoritative DNS when available, with a fallback for private and split-horizon networks.
- Preserve current CPO, HCCO, and NodePool dependency ordering.
- Keep worker Ignition, NodePool hash inputs, API schemas, and service-account credential handling unchanged.
- Measure the change per platform and startup milestone before claiming a speedup.

### Non-Goals

- Offline bootstrap JWTs signed with the HCP service-account key. That work needs a separate security design.
- Parallel Wave 2 reconciliation, initial-install dependency bypasses, or NodePool provisioning before KAS readiness. That work needs a separate concurrency design.
- Worker apiserver-HAProxy changes. They alter the worker Ignition hash and need a separate rollout review.
- The kas-bootstrap timeout fix and Loki event-exporter change tracked by openshift/release#90594 are independent fixes. CMO #3198 is already merged and serves as a benchmark prerequisite. E2E sharding and dump tooling ship separately.
- New CRDs, user-facing fields, or feature gates for the retry changes in this proposal.

## Proposal

This OSEP covers Phase 1 only. Phases 2 and 3 require separate design proposals and are not implementation commitments here.

### Delivery phases

| Phase | Scope | Approval gate |
|---|---|---|
| Phase 1, this OSEP | Event-driven DNS resolution and bounded HO, CPO, HCCO, and ignition-server retries. | Three matched E2E rounds report p50 and p90 by platform and startup milestone. Worker rollout inputs stay unchanged. |
| Phase 2, separate security OSEP | Offline token bootstrap. | Threat model, least-privilege key access, audience and lifetime bounds, token binding, revocation, rotation, audit, and a per-HostedCluster opt-out gate. |
| Phase 3, separate concurrency OSEP | Parallel CPOv2 reconciliation and early worker provisioning. | Explicit dependency state model and failure semantics. Prove partial install, interrupted upgrade, HCP recreation, and rollback. Run race-enabled CI, failure injection, and scale tests. |

Keep worker HAProxy tuning outside this three-phase plan. The prototype changes the full worker Ignition hash while excluding HAProxy from `RolloutHash`. Existing NodePools do not
roll from this management-side HAProxy change on branches with that rollout-control behavior. New nodes receive the updated configuration. Confirm branch behavior and measure the
worker change separately before scheduling it.

### Workflow Description

The cluster creator continues to use the existing HostedCluster and NodePool APIs.

1. HO reconciles HostedControlPlane prerequisites. ExternalDNS syncs from object events with a five-second minimum event interval.
2. For public DNS, the controller queries authoritative nameservers to avoid recursive NXDOMAIN caching. It follows cross-zone CNAME targets through the default resolver. Private, split-horizon, and egress-restricted cases keep the default-resolver fallback.
3. If an ignition endpoint, cloud-credential namespace, or API readiness condition is missing, the owning controller uses its bounded retry interval.
4. `ignition-server` validates MCS API URLs and cloud-config hashes before serving a payload. It does not serve invalid or incomplete bootstrap data.
5. CPO and HCCO keep their existing reconcile order. NodePool continues to wait for the current KAS readiness gate, and `token-minter` uses online TokenRequest only.
6. Operators use the existing HostedCluster, HostedControlPlane, and NodePool conditions and logs. CI writes per-cluster timing milestones to `install-timing-<cluster>.json` artifacts.

### API Extensions

This proposal adds no CRDs, webhooks, aggregated API servers, finalizers, OCI capability labels, or user-settable fields. It changes controller retry intervals and DNS resolution behavior only.

### Topology Considerations

#### Hypershift / Hosted Control Planes

The changes apply to HyperShift management-cluster controllers. Validate them on AWS V2, Azure Self-Managed V2, GCP/GKE V2, Azure AKS V1, and KubeVirt V1. The prototype's Round 0 results are not evidence for this proposal because the jobs use different completion endpoints, sample counts, and payloads.

#### Standalone Clusters

Not applicable. Standalone clusters do not use HO, HCCO, or NodePool.

#### Single-node Deployments or MicroShift

Not applicable. This proposal does not change SNO or MicroShift bootstrap.

#### OpenShift Kubernetes Engine

No OKE-specific API or component is added.

### Implementation Details/Notes/Constraints

#### Phase 1 scope

Split the retry changes into three focused PRs.

1. **DNS convergence.** Enable ExternalDNS `--events` with `--min-event-sync-interval=5s`. Add authoritative DNS resolution and cross-zone CNAME fallback in `support/netutil`.
2. **Bounded retries.** Requeue missing ignition dependencies after two seconds, HCCO missing cloud-credential namespaces after five seconds, and HO `NotReadyError` cases after two
    seconds. Retry the KAS connection check every five seconds until its first success. Keep CPO infrastructure retries at three seconds and HCP-not-ready retries at five seconds.
    Health checks start immediately, retry pending prerequisites every three seconds for at most 20 attempts, then every 30 seconds.
3. **Bootstrap validation.** Reject uninitialized MCS API URLs such as `https://:0`. Check cloud-config content before OCI extraction. Requeue missing bootstrap dependencies after two seconds.

Keep HCCO post-foundation reconcilers serial. Do not add the OVN image-prepull Job, early AWS OIDC upload, or worker provisioning before KAS to this OSEP. These changes add asynchronous work, change credential publication timing, or alter readiness dependencies.

#### Measurement requirements

Do not reuse the prototype Round 0 percentages. Those runs use different completion endpoints, sample counts, and payloads. Round 0 predates CMO #3198 and Loki #90594.

After the kas-bootstrap timeout fix, CMO #3198, and Loki #90594 are in the test payload, run three matched rounds for each job. Reuse the existing `install-timing-<cluster>.json` artifacts, which record HostedCluster, ignition endpoint, NodePool, Machine, guest Node, VersionProgress, and ClusterOperator milestones.

| Milestone | Existing artifact field |
|---|---|
| HostedCluster creation | `createdAt` |
| Ignition endpoint available | `ignitionEndpointAvailableAt` |
| HostedCluster and ClusterVersion availability | `availableAt`, `clusterVersionAvailableAt` |
| NodePool, Machine, and guest Node readiness | `nodePools`, `machines` |
| VersionProgress and ClusterOperator transitions | `versionProgress`, `clusterOperators` |

The current artifact does not have a dedicated KAS Ready or admin-kubeconfig publication field. Add those fields through the separately owned CI timing tooling if the job needs
them to attribute a delay. Report sample count, p50, p90, and 95% confidence intervals per job and milestone. Use enough cluster samples to make p90 meaningful. Do not aggregate
jobs with different end conditions. Add results and a p90 regression threshold before claiming a speedup in the Summary.

#### Prototype benchmark data and remaining bottlenecks

Three sequential post-CMO (#3198) and post-Loki (#90594) rounds were collected on prototype PR openshift/hypershift#10551 (`d97c4ff4a0`, 17/21 job runs passed). Because the
prototype combines Phase 1 retries with deferred concurrency and offline-token changes, these numbers do not claim a Phase 1-only speedup; they establish matched per-platform
milestone baselines (95% bootstrap confidence intervals, 4,000 resamples) and isolate the remaining bottlenecks.

**V2 jobs (`install-timing-<cluster>.json`, end condition: `ClusterVersionAvailable=True`):**

| Job / topology | Rounds passed | Samples (`n`) | `ignitionEndpoint` p50 / p90 (95% CI) | `available` p50 / p90 (95% CI) | `nodesReady` p50 / p90 (95% CI) | `monitoringAvailable` p50 / p90 (95% CI) | `clusterVersionAvailable` p50 / p90 (95% CI) |
|---|---|---|---|---|---|---|---|
| `e2e-v2-aws` (standard) | 3/3 | 27 | 16s [14–21s] / 26s [22–33s] | 349s [291–457s] / 631s [508–637s] | 403s [395–410s] / 421s [410–453s] | 548s [535–581s] / 618s [594–627s] | 584s [563–631s] / 644s [637–665s] |
| `e2e-v2-aws` (Karpenter) | 3/3 | 6 | 16s [13–21s] / 21s [16–22s] | 496s [283–620s] / 620s [454–620s] | 651s [594–676s] / 676s [645–678s] | 714s [692–748s] / 748s [714–749s] | 734s [715–764s] / 764s [734–771s] |
| `e2e-v2-azure-self-managed` | 1/3 | 14 (10 mon.) | 25s [23–26s] / 28s [26–31s] | 218s [160–236s] / 243s [230–245s] | 379s [369–398s] / 472s [386–597s] | 530s [502–630s] / 653s [541–756s] | 556s [527–658s] / 732s [623–773s] |
| `e2e-v2-gke` | 3/3 | 6 | 54s [52–58s] / 58s [54–59s] | 378s [338–510s] / 510s [378–538s] | 440s [392–605s] / 605s [440–682s] | 702s [532–824s] / 824s [701–837s] | 726s [554–844s] / 844s [717–851s] |

**V1 jobs (`ValidateHostedCluster`, distinct end condition — reported separately):**

| Job | Rounds passed | Samples (`n`) | `ValidateHostedCluster` p50 (95% CI) | `ValidateHostedCluster` p90 (95% CI) |
|---|---|---|---|---|
| `e2e-aks` | 3/3 | 24 | 532s [302–558s] | 658s [564–795s] |
| `e2e-aws` | 2/3 | 42 | 990s [852–1096s] | 1539s [1192–1847s] |
| `e2e-aws-upgrade-hypershift-operator` | 3/3 | 3 | 859s [673–867s] | 865s [673–867s] |
| `e2e-kubevirt-aws-ovn-reduced` | 2/3 | 4 | 959s [883–1148s] | 1108s [902–1148s] |

Milestone and worker-journal analysis on those runs isolated three remaining bottlenecks:

1. **AWS PrivateLink `.hypershift.local` DNS negative-cache stall (57s–657s on 21/21 initial AWS workers).** Early worker provisioning booted EC2 instances before
    `AWSEndpointService` populated VPC endpoint `DnsEntries` and Route53 private records, poisoning the AWS VPC resolver `NXDOMAIN` cache for
    `ignition-server.apps.<cluster>.hypershift.local`. Candidate PR openshift/hypershift#10651 prevents `AWSEndpointAvailable=True` when `DnsEntries` are empty, reduces the
    pending-endpoint requeue from 30s to 5s, and gates `.hypershift.local` NodePool ignition readiness on `AWSEndpointAvailable=True`.
2. **CAPI manager bootstrap PKI race (~120–150s on AWS and Azure).** Starting `capi-manager` before bootstrap PKI secrets existed caused a leader-election restart stall. Both
    #10551 (`5134e4593b`) and #10651 gate `capi-manager` on PKI readiness.
3. **RHCOS 10 layered first-boot `rpm-ostree rebase` and reboot (~142s, outside HyperShift).** Inspection of `machine-config-daemon-firstboot` worker journals confirmed HyperShift
    does not emit cgroup `kargs` or trigger an unnecessary reboot. Instead, the base RHCOS 10 AMI lacks `cri-o`, `openshift-kubelet`, `openshift-clients`, and `openvswitch3.5`,
    forcing a 521.2 MB `rpm-ostree rebase` to the payload `rhel-coreos-extensions` image plus `kargs` and a reboot. Removing this ~2.4-minute worker floor requires a payload-matched
    RHCOS bootimage AMI rather than HyperShift controller changes.

#### Deferred security design

The prototype enables offline signing only for `CloudToken` in `capi-provider` and `control-plane-operator`. It does not enable it for `KubeAPIServerToken`. The prototype's
`CloudToken` audience is `openshift`. Hosted KAS uses `HCP.Spec.IssuerURL` for `api-audiences` and enables service-account lookup, so the cloud token is not accepted by hosted KAS.

The helper signs only the configured service-account namespace and name, with a one-hour default lifetime, and does not bind the token to a Pod or service-account UID. It writes to
a memory-backed, pod-local `emptyDir` shared with the consuming container. The CAPI provider Role already grants broad Secret access in its HCP namespace. The helper's current
scope does not limit the signing authority of a compromised key reader.

External cloud identity providers trust configured issuer keys and claims without calling hosted KAS TokenReview. Online TokenRequest cloud tokens have the same external revocation
limit until expiry. A separate security OSEP must define key access, allowed service accounts and audiences, Pod and UID binding, maximum lifetime, revocation, rotation, audit, and
a per-HostedCluster opt-out gate before any offline signer ships.

#### Deferred concurrency design

A separate OSEP must define exact CPOv2 wave membership, pre-pull and `InsertAfter` ordering, failure and retry semantics, degraded-state budgets, and management-cluster load limits. It must document isolated HCP and ApplyProvider state versus shared caches, and explain how aggregate errors, idempotent apply, and partial waves converge on retry.

The prototype writes `ControlPlaneComponent.Status.Version` only after `RolloutComplete=True` and does not clear it during interrupted upgrades or rollback. Those states keep dependencies enforced. HCP recreation or manual component deletion resets this status.

| State | Prototype status | Required behavior |
|---|---|---|
| Partial initial install | Version is empty. | Allow selected initial-install dependencies to be bypassed. |
| Initial rollout complete | Version is set. | Enforce dependencies. |
| Interrupted upgrade or rollback | Previous version remains set. | Continue enforcing dependencies. |
| HCP recreation or component deletion | Component status can reset. | Check durable HCP version or workload state before bypassing dependencies. |

The follow-up must prove this state model, run `go test -race` for the CPO and component-framework packages, and add concurrent stress and partial-failure injection. Add a management-cluster gate or HCP opt-out so operators can disable concurrency during rollout.

#### Separate worker HAProxy change

The existing `RolloutHash()` on `upstream/main` excludes management-side HAProxy changes. The full worker `Hash()` changes, but existing NodePools do not replace workers from that change alone. New nodes get the new config, and existing nodes get it on a later spec-driven rollout. Confirm the target branch before scheduling the change.

The prototype changes HAProxy `inter` from 10s to 2s, `fall` from 3 to 15, `rise` from 3 to 1, and the DNS negative-cache hold from five minutes to five seconds. A 2s steady-state
interval raises health-check traffic fivefold across workers, while `rise 1` can mark a flapping backend healthy after one response. Evaluate `downinter 2s` with `inter 10s`, `fall
3`, and `rise 2`. Measure DNS retry load and the change's standalone startup benefit. Require the AWS operator-upgrade job and upgrade coverage for each affected platform.

### Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Faster retries raise management-cluster API or DNS load. | Bound each retry interval and compare API request volume and p90 startup time at representative scale. |
| Authoritative DNS is unavailable in private or split-horizon networks. | Keep the default-resolver fallback and test both paths. |
| Incomplete endpoint data could produce invalid Ignition. | Validate MCS API URLs and cloud-config hashes before serving the payload. |
| Retry tuning changes timing but does not remove KAS or worker readiness gates. | Report per-milestone timing so the remaining serial wait is visible. |

### Drawbacks

This proposal reduces polling delay only. It does not overlap KAS startup with worker provisioning or CPOv2 components, so its total startup-time improvement may be limited. Shorter retries increase controller activity during bootstrap.

## Alternatives (Not Implemented)

- Keep the existing retry intervals. This avoids extra reconcile traffic but leaves clusters waiting for the next poll after resources appear.
- Use worker warm pools. They may reduce VM startup time and can stack with this proposal, but they add idle infrastructure cost. Compare cost and Node Ready time against the same workload before deciding.
- Start CPOv2 components and workers before KAS is ready. Defer this until the separate concurrency design settles upgrade state, failure recovery, and API load.

## Open Questions

1. @muraee: Are authoritative DNS and the default-resolver fallback sufficient for private and split-horizon clusters? Is a five-second ExternalDNS event interval safe at service scale?
2. @csrwng and @enxebre: Which milestone p50 and p90 values define success? What p90 regression threshold is acceptable for each platform?
3. @sjenning: Confirm that Phase 1 leaves worker Ignition, NodePool hashes, and existing KAS readiness gates unchanged.

## Test Plan

- Unit tests cover authoritative DNS discovery, cross-zone CNAME fallback, default-resolver fallback, retry timing, MCS URL validation, and cloud-config hash checks.
- Run the existing E2E jobs for AWS V2, Azure Self-Managed V2, GCP/GKE V2, Azure AKS V1, and KubeVirt V1.
- After the listed baseline fixes are in the payload, run three matched rounds. Record per-job sample count, p50, p90, confidence intervals, and milestone timestamps.
- Confirm that the candidate does not change NodePool configuration hashes or worker replacement behavior.

## Graduation Criteria

This internal controller change adds no feature gate or API. Use these criteria as release gates.

### Dev Preview -> Tech Preview

- Unit and platform E2E tests pass.
- Matched three-round data shows lower time at targeted wait milestones and no accepted p90 regression on any measured platform.
- Worker Ignition and NodePool rollout hashes remain unchanged.

### Tech Preview -> GA

- One production or managed-service release cycle completes without bootstrap or upgrade regressions.
- Support teams can diagnose slow waits using existing status conditions and controller logs.
- Publish per-platform p50 and p90 results and the accepted regression threshold.

### Removing a deprecated feature

Not applicable. This proposal deprecates no feature.

## Upgrade / Downgrade Strategy

The change adds no API fields or persistent state. Existing KAS and worker readiness dependencies remain in place. Reverting HO, CPO, or HCCO restores the previous retry intervals and DNS behavior without cleanup.

## Version Skew Strategy

The change does not add a token format, image capability label, guest-cluster API, or dependency bypass. Existing TokenRequest and component ordering behavior remain unchanged.

## Operational Aspects of API Extensions

Not applicable. This proposal adds no API extension or API-server dependency. Existing HostedCluster, HostedControlPlane, ControlPlaneComponent, and NodePool conditions and logs remain the operational signals.

## Support Procedures

Inspect HostedCluster and HostedControlPlane conditions, HO/CPO/HCCO logs, ExternalDNS logs and records, and NodePool status. Missing ignition dependencies requeue after two seconds, HCCO missing cloud-credential namespaces after five seconds, and initial KAS connection checks retry every five seconds.

If p90 startup time worsens or API request volume rises beyond the agreed threshold, revert the corresponding retry or DNS change. Worker replacement indicates an out-of-scope change and requires NodePool hash inspection.

## Infrastructure Needed

No new infrastructure. Use the five existing platform E2E environments and the standard management-cluster monitoring stack.
