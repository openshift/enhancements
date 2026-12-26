---
title: ha-policy-management
authors:
  - "@nahorigu"
reviewers:
  - "@dmesser"
  - "@dgoodwin"
approvers:
  - TBD
api-approvers:
  - None
creation-date: 2026-01-29
last-updated: 2026-12-21
tracking-link:
  - https://issues.redhat.com/browse/OCPSTRAT-2649
replaces: N/A
superseded-by: N/A
---

# HA Policy Management

## Summary

This enhancement adds automated checks for high availability (HA) conventions to OpenShift CI.
A new monitortest in openshift/origin inspects the workloads in OpenShift namespaces at the end of CI jobs and
reports, per namespace and per kind of HA convention, whether the workloads follow the HA conventions.
Results flow through the existing CI tooling (JUnit results, Sippy, Component Readiness) to the owning component teams,
and violations are tracked in Jira.
Once the existing violations are tracked by exceptions, the checks start failing on new violations,
so that new components and regressions cannot enter the payload without HA capabilities unless explicitly approved.

## Motivation

A service on an OpenShift cluster relies on multiple components, so overall cluster availability depends on the product of each component's availability.
If any component in the dependency chain lacks high availability, total availability is degraded.

Currently, HA implementation is often left to developers' discretion, leading to inconsistent or insufficient HA configurations.
Although general guidelines exist ([CONVENTIONS.md](https://github.com/openshift/enhancements/blob/master/CONVENTIONS.md#high-availability)),
they are often overlooked and the overall conformance status is unknown.
As a result, HA levels can be inconsistent across components, especially when new components are added or existing ones undergo major changes.

Therefore, an automated check and an enforcement mechanism are needed.

### User Stories

* As an OpenShift Product Manager, I want a clear overview of HA implementation status across components, so I can identify issues affecting overall HA quality earlier.
* As an OpenShift component developer, I want to be alerted to any HA gaps and have the opportunity to explain why HA is lacking, unnecessary, or when it's planned, reducing repetitive queries from end users.
* As a service provider on OpenShift, I want a stable, reliable platform with consistent HA, enabling easier service development without repeatedly consulting each component team about HA status and plans.

### Goals

* Check the HA conventions for OpenShift components in CI and report violations to the owning component teams.
* Track each existing violation in Jira until it is fixed or explicitly accepted.
* Prevent new violations from entering the payload once the existing ones are tracked.

### Non-Goals

* Checking conventions other than HA.
* Covering components outside the OpenShift core and infrastructure namespaces (for example, optional operators installed from OLM) in this first iteration.
* Introducing new dashboards, storage, or notification mechanisms. The existing CI tooling is used instead.
* Automatically re-evaluating permanent exceptions when a component's architecture changes. This is expected to be rare.

## Proposal

The proposal builds on the established process for introducing new checks into OpenShift CI:
implement the checks as a monitortest, run it in flake-only mode while the existing violations are triaged,
and make it blocking once every existing violation is covered by an exception linked to a Jira.

### HA Conventions to Check

The checks enforce the HA conventions in [CONVENTIONS.md](https://github.com/openshift/enhancements/blob/master/CONVENTIONS.md#high-availability).
Conventions that are checked but not yet documented there (PodDisruptionBudgets and health check probes)
will be added to CONVENTIONS.md in a separate pull request ([openshift/enhancements#2205](https://github.com/openshift/enhancements/pull/2205)),
so that the conventions are agreed on before they are enforced.

The checks in the first iteration are listed below.
The three probe checks are reported together as a single "health checks" test, as described in [Monitortest](#monitortest).

| Check | Target |
| --- | --- |
| Liveness probe | Containers of Deployments, StatefulSets, DaemonSets, and long-running bare pods |
| Readiness probe | Same as above, for containers that serve traffic on ports other than metrics |
| Startup probe | Same as above, for containers that have a liveness probe |
| PodDisruptionBudget | Deployments and StatefulSets with more than one replica |
| Pod anti-affinity | Deployments and StatefulSets with more than one replica |

<!-- TODO: The detailed criteria for each check (exemptions, rationale, and how they map to CONVENTIONS.md)
are still being discussed and will be filled in here. -->

#### Startup Probe

Requiring a startup probe on every container is not realistic.
Startup probes were introduced to protect slow-starting containers from being killed by the liveness probe before they finish starting,
avoiding the anti-pattern of setting a very large `initialDelaySeconds` on liveness and readiness probes.
A container that starts quickly gains little from one.

The check is therefore limited to containers that have a liveness probe.
A startup probe only has an effect together with a liveness probe,
and those are exactly the containers that can be restarted in a loop if the liveness probe fires before they finish starting.
Containers without a liveness probe are reported by the liveness probe check instead.

Within that scope the check is enforced, because its purpose is also to make the component owners take an explicit action:
either add a startup probe, or record why one is not needed (for example, because the container starts quickly) by adding an exception.
Many of the checked containers lack a startup probe today,
so most of them are expected to end up as exceptions with a recorded reason rather than as new probes.

### Monitortest

The checks are implemented as a monitortest (`ha-policy-management-checker`) in openshift/origin,
which runs at the end of most CI jobs.
The monitortest inspects the workloads in each OpenShift namespace and emits three JUnit tests per namespace:

```text
[Jira:"<component>"] workloads in ns/<namespace> should define health checks
[Jira:"<component>"] workloads in ns/<namespace> should have a PodDisruptionBudget
[Jira:"<component>"] workloads in ns/<namespace> should have pod anti-affinity
```

* Splitting the tests by kind of problem gives clearer signal about which kind of problem a team has.
* The liveness, readiness, and startup probe checks share the "health checks" test to keep the number of results down.
  Exceptions are still granted per check (see [Exceptions](#exceptions)),
  so an exception for one probe check does not hide new violations of the other probe checks in the same namespace.
* Every namespace named `default`, `openshift`, `openshift-*`, or `kube-*` is checked.
  The scope is intentionally not limited to the namespaces with a known component mapping, since that would miss important components.
* `<component>` is the Jira component that owns the namespace, so failures are routed to the owning team through Component Readiness.
  Namespaces without a known component are reported under the `Test Framework` component.
* The failure output lists every violating workload and container, which gives the details needed to fix the problem or to file a Jira.
* Every check is reported for every namespace in scope, so each test has a pass rate in Sippy.
* The monitortest runs in a default suite used by many CI jobs, so it must stay fast.
  If it ever takes several minutes, it can be moved to a dedicated job.

### Exceptions

Exceptions are encoded in the monitortest code and are specific to a namespace and a check,
so that an exception for one check does not hide new violations of other checks in the same namespace.
Two kinds of exceptions are kept in separate lists:

* Temporary exceptions, each linked to an open Jira that tracks the fix.
* Permanent exceptions (allowlist), each with a clear justification or a link to a Jira that explains why the violation is accepted.

The Jira link sits next to the exception in the code, so that anyone reading it can check the status of the bug.

Namespaces that match the scope but are not part of the product, such as `openshift-e2e-loki`,
which hosts the log collection installed by CI, are excluded from the checks entirely and report no tests.

### Test Results

Each test reports one of the following results:

| State | Result |
| --- | --- |
| The workloads meet the HA conventions | pass |
| The violation is permanently accepted (allowlisted with a reason or a link to a Jira) | flake |
| The violation is tracked by an open Jira (with a rationale or a plan) | flake |
| No exception exists and the violation is unapproved | fail (flake until rollout completes) |

A flake is reported by emitting a failing and a passing result with the same test name,
which is the mechanism other monitortests use for the same purpose.

### Workflow Description

1. Developers create PRs or commit their code.
2. OpenShift CI runs the HA policy monitortest as part of the regular jobs.
3. Sippy collects the results and shows them per test; Component Readiness surfaces them per component.
4. For each violation found, a human (possibly assisted by AI tooling) files a Jira in the OCPBUGS project against the owning component,
   with the `ha-policy` label for tracking, and adds an exception linked to the Jira to the monitortest.
   There is no automation for filing these Jiras.
5. Component owners respond on the Jira in one of the following ways:
   * fix the violation by implementing the HA capability, after which the exception is removed;
   * close the Jira as not applicable or won't fix with a reason, after which the exception becomes a permanent allowlist entry with a comment or a link to the Jira;
   * keep the Jira open with a plan, in which case the test keeps flaking.
6. Exception Jiras are reviewed periodically to catch closed ones and take the appropriate action
   (reopen in disagreement, or move the exception to the permanent allowlist).
   This requires ongoing human effort; tooling such as a Claude command in openshift/origin may help with this.

Filing Jiras is mainly needed for the violations that exist when the checks are introduced.
Once the monitortest is blocking, new violations are reported on the PRs that introduce them and are expected to be fixed before merging.
If a violation slips through, Component Readiness in Sippy detects it quickly and the offending change is usually reverted.

### Roll Out the Process

1. The monitortest is merged in flake-only mode, so violations never fail jobs. CI data is collected to find all existing violations.
2. Jiras are filed and exceptions are added for the existing violations.
3. Once all existing violations are covered by exceptions, the monitortest starts failing on unapproved violations.
   New violations then fail jobs immediately and are reported to the owning teams through the existing process.
   This prevents new components from coming in without HA capabilities unless someone explicitly approves it, as well as regressions in existing components.

### API Extensions

N/A

### Topology Considerations

No specific changes required

#### Hypershift / Hosted Control Planes

No specific changes required.
In HyperShift CI jobs, the monitortest inspects only the guest cluster; the hosted control plane components running on the management cluster are not checked.

#### Standalone Clusters

No specific changes required

#### Single-node Deployments or MicroShift

Workloads run a single replica, so the PodDisruptionBudget and pod anti-affinity checks are skipped; the probe checks still apply.

#### OpenShift Kubernetes Engine

No specific changes required

### Implementation Details/Notes/Constraints

The changes are limited to the monitortest in openshift/origin; no OpenShift component changes are needed.
Violations are fixed by the component teams in their own repositories.

### Risks and Mitigations

* Risk: Component teams bear the burden of responding to the Jiras and planning HA work.
  * Mitigation: The monitortest only flakes until all existing violations are tracked,
    and owners can accept a violation with a reason instead of fixing it.
* Risk: A bug in the check logic reports false violations against other teams' namespaces.
  * Mitigation: The check functions are covered by unit tests, and the results are reviewed during the flake-only phase before the test becomes blocking.
* Risk: The probe checks only verify that a probe is defined, so teams may add trivial probes just to pass them.
  A poorly designed liveness probe can be worse than none, for example one that depends on other services and restarts every replica at once.
  * Mitigation: Owners can record an exception instead of adding a probe they do not need.
    Checking the quality of the probes is listed as an open question.

### Drawbacks

None

## Alternatives (Not Implemented)

* A dedicated system for collecting HA status, storing results, and notifying component owners was considered in earlier revisions of this proposal.
  It was dropped in favor of the existing CI tooling (monitortests, Sippy, Component Readiness, and Jira), which already provides these functions and fits the existing workflows.

## Open Questions [optional]

* Startup probe: is enforcing the startup probe check on containers with a liveness probe acceptable, given that it is expected to produce many exceptions?
  Dropping the check is an option if recording the reasons is not worth the effort.
* Liveness probe: Kubernetes does not recommend a liveness probe for every container,
  since a container that exits on its own when it becomes unhealthy does not need one.
  Should the check stay mandatory, with owners recording an exception when a probe is not needed,
  or should it instead check the quality of the liveness probes that are defined
  (for example, flagging a liveness probe identical to the readiness probe)?
  Since the startup probe check applies to containers with a liveness probe, this also affects the scope of that check.
* Readiness probe: whether a container serves traffic is currently judged from its declared ports, excluding a port named exactly `metrics`.
  This reports containers such as `kube-rbac-proxy`, whose port only proxies metrics under another name,
  and misses containers that listen without declaring ports, such as some host network pods.
  Alternatives are to treat any port whose name contains `metrics` as a metrics port,
  or to require readiness probes only on containers targeted by a Service.
* Coverage: only Deployments, StatefulSets, DaemonSets, and bare pods without a controller are checked.
  Static pods (whose mirror pods are owned by the node), pods managed by operators through custom resources,
  and native sidecar containers are not checked. Should they be covered?
* How should temporary exceptions linked to Jiras be structured in the monitortest code?
  In particular, exceptions are currently specific to a namespace and a check,
  so once an exception exists, a new workload in the same namespace that violates the same check does not fail the test.
  Should exceptions also identify the violating workload (and container), so that only the existing violations are accepted?
* Per-workload results are only available in the failure output of the JUnit tests.
  If more detailed querying is needed later, the monitortest could publish its results to BigQuery through the autodl framework.
* Are there HA conventions other than redundancy and health checks that should be checked in the future?

## Test Plan

* The check logic is covered by table-driven unit tests in openshift/origin.
* The monitortest runs in flake-only mode across the CI fleet first, and its results are reviewed to verify the checks before the test becomes blocking.

## Graduation Criteria

N/A

### Dev Preview -> Tech Preview

N/A

### Tech Preview -> GA

N/A

### Removing a deprecated feature

N/A

## Upgrade / Downgrade Strategy

N/A

## Version Skew Strategy

N/A

## Operational Aspects of API Extensions

N/A

## Support Procedures

N/A

## Infrastructure Needed [optional]

N/A
