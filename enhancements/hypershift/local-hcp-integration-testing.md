---
title: local-hcp-integration-testing
authors:
  - "@jparrill"
reviewers:
  - "@bryan-cox" # Feedback on developer workflow and CI adoption.
  - "@csrwng" # Feedback on reconciliation fidelity and E2E scope.
approvers:
  - "@enxebre"
api-approvers:
  - None
creation-date: 2026-12-15
last-updated: 2026-12-15
status: provisional
tracking-link:
  - https://github.com/openshift/hypershift/pull/10577
see-also: []
replaces: []
superseded-by: []
---

# Local Integration Testing for HyperShift

## Summary

Add a local integration test suite for HyperShift reconciliation. Contributors
can run selected production controller code against disposable Kubernetes APIs
and verify the objects it writes without provisioning OpenShift or cloud
infrastructure. Start with image mirror propagation and evaluate which existing
end-to-end (E2E) checks can move to this suite.

## Motivation

Unit tests are a good fit for isolated logic. Some regressions only become
visible when a change crosses controllers or the management and guest APIs.
Provisioning a hosted cluster to check an API object adds time and cost to
developer feedback. Tests that depend on a running workload or real provider
behavior still need that environment.

### User Stories

- As a HyperShift contributor, I want to run a focused reconciliation test
  locally so that I can reproduce failures before opening a PR.
- As a maintainer, I want to know which production boundaries each test covers
  so that I can remove duplicate checks without losing coverage.

### Goals

- Make API-visible reconciliation testable locally without cloud credentials.
- Let contributors add a scenario using existing capabilities without changing
  the runner.
- Establish how to verify equivalent coverage before retiring an E2E check.

### Non-Goals

- Emulate a full OpenShift installation, worker runtime, or cloud data plane.
- Replace API validation tests or existing unit tests.
- Remove E2E jobs or make this suite a required CI gate in the initial rollout.

## Proposal

Use Ginkgo for the scenarios and the repository's existing `envtest` tooling
and CRDs for disposable Kubernetes APIs. A scenario starts with a management
API and adds a guest API only if needed. It runs the production reconciliation
code responsible for the result. Fixtures supply missing dependencies; the test
reads the result back through the API.

### Workflow Description

A contributor adds a spec and any fixtures under `test/integration/hcp/`.
The spec supplies inputs, changes them through the API, and checks the observed
output. For example, a spec changes a HostedCluster's mirror order and verifies
that the guest `ImageDigestMirrorSet` and the management-side ignition
ConfigMap preserve the new order. The runner owns setup and cleanup.

### API Extensions

None. The suite uses existing APIs and CRDs.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Scenarios model the management and guest API boundary without deploying a
hosted cluster. They do not exercise full operator startup.

#### Standalone Clusters

No impact; this suite is specific to HyperShift.

#### Single-node Deployments or MicroShift

No impact; neither topology is deployed by the suite.

#### OpenShift Kubernetes Engine

No impact; this is developer tooling, not a product capability.

### Implementation Details/Notes/Constraints

Keep fixtures and assertions in the specs and reusable setup in the runner.
Share readback checks with E2E where they verify the same outcome. The
[proof of concept](https://github.com/openshift/hypershift/pull/10577) also shows
optional Cluster API (CAPI) and AWS Emulator scenarios. Those add evidence about
worker orchestration and AWS API requests respectively; neither is required to
run the base suite.

### Risks and Mitigations

Local fixtures can drift from production dependencies. Keep production code
responsible for the result under test and document any substituted dependency.
Keep E2E coverage for worker boot, image pulls, networking, and real cloud
behavior.

### Drawbacks

The suite adds fixtures and local test dependencies to maintain. Some assertions
will run at both levels until the integration coverage is proven.

## Alternatives (Not Implemented)

- Keep the checks only in E2E: preserves full-system evidence but leaves slow
  feedback for API reconciliation regressions.
- Add only fake-client unit tests: useful for individual decisions, but they do
  not exercise the API writes and watches across controllers.

## Test Plan

Run the base suite without cloud credentials. Verify mirror propagation, a
change to mirror order, and cleanup by reading both APIs. Check that an
intentionally wrong expectation fails after reconciliation and that resources
are cleaned up on failure. Keep the existing E2E checks during the pilot.

## Graduation Criteria

This is a developer tool with no product feature gate. Adoption is independent
of OpenShift feature graduation.

### Dev Preview -> Tech Preview

Not applicable. The initial milestone is a repeatable local run and a documented
example that uses the existing runner without modifications.

### Tech Preview -> GA

Not applicable. Review the guest IDMS and ignition ConfigMap propagation checks
first. Retire either E2E check only after the team confirms that the integration
test checks the same outcome and that the remaining E2Es cover the production
boundaries it needs. Measure feedback time and reliability before changing CI
requirements.

### Removing a deprecated feature

Not applicable; this proposal deprecates no product feature.

## Upgrade / Downgrade Strategy

No product upgrade or downgrade impact. The tests do not modify a running
cluster.

## Version Skew Strategy

The suite uses test assets aligned with the repository revision. Product version
skew remains covered by existing E2E tests.

## Operational Aspects of API Extensions

Not applicable; there are no API extensions.

## Support Procedures

Test failures are diagnosed from the failing assertion and local controller
logs. No customer-facing support procedure changes.
