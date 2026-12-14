---
title: no-default-ingress-controller
authors:
  - "@patjlm"
reviewers:
  - "@csrwng, for HyperShift control plane architecture"
  - "@ironcladlou, for HyperShift architecture and API shape"
  - "@deads2k, for supportability and managed-service perspective"
  - "@JoelSpeed, for API review"
approvers:
  - "@csrwng"
api-approvers:
  - "@JoelSpeed"
creation-date: 2026-12-14
last-updated: 2026-12-14
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/GCP-1577
see-also:
  - "/enhancements/hypershift/support-disabling-image-registry-via-capability.md"
  - "/enhancements/hypershift/hypershift-ingress-default-certificate.md"
replaces:
  - N/A
superseded-by:
  - N/A
---

# HostedClusters Without a Default Ingress Controller

## Summary

This enhancement adds a new field,
`spec.operatorConfiguration.ingressOperator.defaultIngressControllerPolicy`, to the
HyperShift HostedCluster and HostedControlPlane APIs. The field is a string enum with
two values: `Deployed` (the default, today's behavior) and `None` (no default
IngressController is created). It gives managed HostedCluster offerings (ROSA HCP,
ARO HCP, GCP HCP) a way to create clusters whose data plane runs no platform-owned
router workload. The Ingress capability itself is unchanged; customers can still
create their own IngressControllers whenever they need routes.

## Motivation

HyperShift today always deploys a default catch-all IngressController in every
hosted cluster's data plane. Its only real consumer is the OpenShift console route.

Console decoupling unblocks removing it. The console-operator runs without ingress
([openshift/console-operator#1182](https://github.com/openshift/console-operator/pull/1182)),
and HyperShift is removing the Ingress-Console capability coupling
([openshift/hypershift#8933](https://github.com/openshift/hypershift/pull/8933)).
A related enhancement proposes running the console on the control-plane side
([openshift/enhancements#2188](https://github.com/openshift/enhancements/pull/2188)),
for the same SLO-ownership and zero-worker reasons. The default router no longer
serves a platform need, and its value is likely to shrink further as Gateway API
adoption grows.

### Managed platform support rationale

In managed HostedCluster offerings (ROSA HCP, ARO HCP, GCP HCP), the default
IngressController is a workload that runs on the customer side, with both cloud
resources and Kubernetes resources. The customer can tamper with those resources and
thereby impact the support level of the cluster.

Managed platform SREs aim at having zero access to the customer side, which makes
supporting a customer-side, platform-owned workload hard in practice. The platform
cannot inspect or fix the router's environment without crossing into the customer's
account and cluster, which is exactly the access the operating model tries to avoid.

The default serving certificate is the sharpest example. The platform manages it, but
cert-manager on the platform side has no access to each customer-side DNS zone. It
answers the Let's Encrypt DNS-01 challenge on a central platform zone instead, which
requires a CNAME record in the customer-side zone redirecting the ACME challenge
record. That CNAME and the zone around it are both tamperable by the customer, and
when they break, certificate issuance fails in ways that end up as support cases.

With `None`, the platform stops deploying and SLO-ing the default router workload in
the customer's data plane. This removes the default router specifically; other
platform-deployed workloads (for example, platform monitoring or the image registry on
worker nodes in some managed offerings) are unaffected by this policy. The support
responsibility boundary for ingress traffic is crisp, and the platform no longer
carries an SLO for a workload whose traffic it does not control.

### Cost rationale

Per hosted cluster, the default router costs router replicas (pods on worker nodes)
plus a cloud load balancer with its hourly cost, multiplied across the fleet. Clusters
that only need cluster-internal or control-plane-side entry points (console, OAuth via
the control plane) pay for nothing they use. `None` removes both. The reduction in
cloud load balancer count also lowers quota pressure in shared infrastructure accounts.

### Customer impact

There is no loss of capability. With the Ingress capability enabled (the default),
customers create their own IngressControllers whenever they need routes. On GCP,
`*.apps` Cloud DNS records are published by the guest ingress operator for any
IngressController using the ingress service account, so DNS publishing is independent
of the default router.

### User Stories

* As a managed-offering operator (ROSA HCP, ARO HCP, GCP HCP), I want to create
  HostedClusters without a platform-deployed default router so that the support
  boundary between platform and customer is crisp.
* As a managed-offering operator, I want to stop paying for router replicas and a
  cloud load balancer per cluster so that fleet-wide cost and load balancer quota
  pressure drop.
* As a hosted-cluster customer, I want to create my own IngressControllers when I
  need routes so that opting out of the default router does not reduce what I can do.
* As an SRE, I want the creation-time decision enforced at the API server so that a
  cluster cannot silently lose an already-deployed default router.
* As a platform engineer, I want the default ingress decision lifecycled like any
  other HostedCluster configuration so that it is visible in the management-plane API
  and auditable.

### Goals

* Allow managed offerings to create HostedClusters with no default IngressController.
* Keep the default behavior (`Deployed`) unchanged for existing and new clusters that
  do not opt out.
* Enforce the one-way transition (Deployed/Unset to None rejected, None to Deployed
  allowed) at the API server with CEL.
* Keep customer route capability intact: the Ingress capability is untouched.

### Non-Goals

* Removing or changing the Ingress capability itself.
* Changing how customers create their own IngressControllers.
* Changing DNS publishing behavior on any platform.
* Automatically migrating existing clusters that already run a default IngressController.
* Deprecating the default IngressController for standalone (non-HyperShift) clusters.

## Proposal

Add a new field to the HyperShift HostedCluster and HostedControlPlane APIs:

```yaml
spec:
  operatorConfiguration:
    ingressOperator:
      defaultIngressControllerPolicy: Deployed # or None
```

`defaultIngressControllerPolicy` is a string enum:

* `Deployed` (default): the default catch-all IngressController is created and
  reconciled, exactly as today.
* `None`: no default IngressController is created. The guest ingress operator still
  runs if the Ingress capability is enabled, and customers can create their own
  IngressControllers.

Semantics:

* The field is a creation-time decision for the platform creating the HostedCluster.
* The transition is one-way and enforced by CEL. Deployed/Unset to `None` is rejected
  at the API server, because the default IngressController may already accept customer
  routes. `None` to `Deployed` is allowed; the default IngressController is created if
  it does not exist yet.
* The field is deliberately not coupled to the Console capability, since the
  console-operator runs without ingress and the coupling is being removed.

### Workflow Description

Actors:

* **managed offering operator**: the platform (ROSA HCP, ARO HCP, GCP HCP) that
  creates HostedClusters on behalf of customers.
* **customer**: the tenant consuming the hosted cluster.

Starting state: a managed offering wants to create a hosted cluster that exposes no
platform-owned routes.

1. The managed offering operator creates a HostedCluster with
   `spec.operatorConfiguration.ingressOperator.defaultIngressControllerPolicy: None`
   and the Ingress capability enabled (the default).
2. HyperShift reconciles the HostedControlPlane. The ingress operator configuration
   propagates from HostedCluster to HostedControlPlane through the existing deep copy
   of `OperatorConfiguration`.
3. The Hosted Control Plane Operator (via HCCO) skips creating the default
   IngressController (`openshift-ingress-operator/default`). It also skips the
   default-cert sync and the KubeVirt passthrough service/route, which only serve the
   default IngressController.
4. No router pods and no cloud load balancer are created for the default controller.
   The customer sees a cluster with working console (via the control plane) and OAuth,
   and no platform-owned route endpoints. This step depends on the console decoupling:
   the console-operator runs without ingress (openshift/console-operator#1182, landed)
   and HyperShift removes the Ingress↔Console capability coupling
   (openshift/hypershift#8933, open at the time of writing). Managed offerings must
   only select `None` on releases that include both changes.
5. If the customer needs routes, they create their own IngressController. On GCP,
   `*.apps` Cloud DNS records are published for any IngressController using the
   ingress service account, independent of the default router. Data flows are the
   same as today's ROSA-style managed ingress (DNS delegation to a customer-side
   zone, ACME redirect CNAME for the serving cert, customer-side kube and cloud
   resources); the difference is that no control-plane-side support is expected
   for a workload running on the customer side. Customers who prefer it can use
   Gateway API instead of the Ingress API; that is a customer-side decision.

Transition attempts:

* Setting `defaultIngressControllerPolicy: None` on an existing cluster whose value is
  `Deployed` or unset is rejected by the API server (CEL transition rule).
* Setting `defaultIngressControllerPolicy: Deployed` on a cluster whose value is
  `None` is allowed; the default IngressController is deployed.

### API Extensions

This enhancement modifies the HyperShift HostedCluster and HostedControlPlane APIs by
adding `spec.operatorConfiguration.ingressOperator.defaultIngressControllerPolicy`
(string enum, `Deployed` or `None`, default `Deployed`). A CEL transition rule on
HostedClusterSpec and HostedControlPlaneSpec enforces the one-way transition:

```go
// +kubebuilder:validation:XValidation:rule="self.?operatorConfiguration.?ingressOperator.?defaultIngressControllerPolicy.orValue('Deployed') != 'None' || oldSelf.?operatorConfiguration.?ingressOperator.?defaultIngressControllerPolicy.orValue('Deployed') == 'None'",message="defaultIngressControllerPolicy cannot change to None once Deployed; it may only change from None to Deployed"
type HostedClusterSpec struct { ... }
```

The rule is scoped to `spec`, not to the optional field. On updates `oldSelf` is the
old spec object, which is required and therefore always present; a missing policy in
either spec is read as `Deployed` through `orValue`. Because the rule is scoped to the
always-present `spec` (not the optional field), it is evaluated on every update
without `optionalOldSelf`, and it is not evaluated on create, so creating a cluster
with `None` is allowed while an unset-to-`None` update is rejected. This is covered by
envtest cases for create-with-None, unset/Deployed-to-None (rejected), and
None-to-Deployed.

No new CRDs, webhooks, aggregated apiservers, or finalizers are added. The CEL rule is
a schema-level validation enforced by the API server, consistent with existing
transition rules on these types.

For small API changes, the Go type (in `api/hypershift/v1beta1/operator.go`) is roughly:

```go
// DefaultIngressControllerPolicy controls whether HyperShift deploys the
// default catch-all IngressController in the hosted cluster.
// +kubebuilder:validation:Enum=Deployed;None
// +kubebuilder:default=Deployed
type DefaultIngressControllerPolicy string

const (
    DefaultIngressControllerPolicyDeployed DefaultIngressControllerPolicy = "Deployed"
    DefaultIngressControllerPolicyNone     DefaultIngressControllerPolicy = "None"
)

type IngressOperatorSpec struct {
    // ...
    // DefaultIngressControllerPolicy controls whether the default
    // catch-all IngressController is deployed.
    // +optional
    DefaultIngressControllerPolicy *DefaultIngressControllerPolicy `json:"defaultIngressControllerPolicy,omitempty"`
}
```

### Topology Considerations

#### Hypershift / Hosted Control Planes

This enhancement is HyperShift-specific. It affects:

* the management cluster: the HostedCluster and HostedControlPlane APIs gain the new
  field; the Hosted Control Plane Operator and HCCO read it to decide whether to
  reconcile the default IngressController;
* the guest cluster: no default IngressController, no router pods, no cloud load
  balancer for the default route set; the guest ingress operator and any
  customer-created IngressControllers are unaffected.

Split between management and guest: API and decision logic live in the management
cluster; the effect (absence of the default router) is realized in the guest cluster.

#### Standalone Clusters

Not applicable. Standalone clusters have their own default IngressController managed
by the ingress operator; this enhancement does not change standalone behavior.

#### Single-node Deployments or MicroShift

No effect. The field exists only on HyperShift HostedCluster/HostedControlPlane APIs.
SNO and MicroShift do not run hosted control planes.

#### OpenShift Kubernetes Engine

No effect. This does not depend on any feature excluded from OKE, and OKE does not
consume the HyperShift HostedCluster API.

### Implementation Details/Notes/Constraints

* Reference implementation: [openshift/hypershift#10554](https://github.com/openshift/hypershift/pull/10554)
  (open). The PR implements this proposal's enum,
  `defaultIngressControllerPolicy` (`Deployed`/`None`, default `Deployed`), on
  `IngressOperatorSpec`, with the semantics described here (creation-time
  decision, one-way CEL transition, server-side defaulting). An earlier
  revision of the PR used a boolean `disableDefaultIngressController`; it was
  replaced with the enum during review (see Alternatives).
* Design spike: [GCP-1577](https://redhat.atlassian.net/browse/GCP-1577).
* The field lives on `IngressOperatorSpec` and propagates HostedCluster to
  HostedControlPlane via the existing deep copy of `OperatorConfiguration`. No extra
  plumbing.
* One condition change in HCCO (`reconcileRegistryAndIngress`): the existing
  `IsIngressCapabilityEnabled` gate also checks the policy. Skipping the default
  IngressController also skips the default-cert sync and the KubeVirt passthrough
  service/route, which only serve the default IngressController.
* Generated output: CRD manifests (feature-gated and install assets), applyconfiguration
  client, vendored API copy, API reference docs.
* The default (`Deployed`) keeps today's behavior; unset is treated as `Deployed`.
* Disabling the default IngressController does not remove an existing one: the CEL
  rule rejects Deployed/Unset to None at the API server.

### Risks and Mitigations

* **Customers on managed offerings lose the default console route.** Mitigation: the
  console is served via the control plane and does not need the default router
  (console-operator#1182, hypershift#8933). Both changes must have landed in the
  target release before a managed offering sets `None`; the managed-offering test
  plan keeps console and OAuth access on a `None` cluster as a release gate. The
  policy is opt-in at cluster creation; managed offerings choose it deliberately.
* **Customer routes silently stop working on transition.** Mitigation: the one-way
  CEL rule makes Deployed/Unset to None impossible at the API server.
* **Confusion between capability and policy.** Mitigation: the policy only governs the
  default IngressController; the Ingress capability remains the gate for whether
  IngressControllers can exist at all. Documentation and API comments must say so.
* **Load balancer orphaning.** Mitigation: skipping creation also skips the resources
  that only serve the default IngressController; existing clusters are unaffected.

UX review: managed-offering UX (cluster creation flows in ROSA/ARO/GCP consoles and
CLIs) is owned by the respective offering teams; they are expected reviewers.

Security review: no new privilege or credential is introduced; the change removes a
workload. Security review can ride the normal HyperShift API review.

### Drawbacks

* Introduces a second axis of ingress configuration (capability vs policy). Operators
  must understand both. Mitigated by clear API docs and the fact that the policy has
  only two values with a safe default.
* One-way transitions can surprise users who want to turn the default router off on an
  existing cluster. That is the intended trade-off: removing an IngressController that
  may carry customer routes is unsafe to do implicitly.
* Managed offerings must thread the field through their cluster-creation flows.

## Alternatives (Not Implemented)

* **Boolean `disableDefaultIngressController`.** The reference implementation was
  initially written this way. It is minimal, but a string enum (`Deployed`/`None`)
  generalizes better: future policies (for example, a platform-managed non-default
  router) can be added without another field, and the default is explicit. The PR was
  aligned to the enum during review.
* **Reuse the Ingress capability (disable Ingress entirely).** Rejected: that removes
  the customer's ability to create IngressControllers and DNS publishing, which is not
  the goal. The console also needs the capability decoupled from ingress.
* **Per-cluster annotation or feature gate instead of an API field.** Rejected: this
  is a durable, user-facing configuration decision; it belongs in the API with CEL
  validation, not in an annotation.
* **Allow two-way transition.** Rejected: silently removing a default IngressController
  that may carry customer routes is unsafe; the API server must reject it.
* **Do nothing and keep the default router.** Rejected: managed offerings keep paying
  for and SLO-ing a workload whose traffic they do not control.

## Open Questions

1. Should the API ship as the `defaultIngressControllerPolicy` enum proposed here, or
   as the boolean `disableDefaultIngressController` currently in hypershift#10554?
   A boolean risks becoming permanent API cruft once a third mode is plausible; a
   string enum avoids that, at the cost of more design up front. @ironcladlou suggested
   considering a `HostedIngressPolicy={Managed,Unmanaged,...}`-style shape during the
   upstream discussion; the two-valued enum here is the minimal form of that idea.
   Naming (`Deployed`/`None` vs `Managed`/`Unmanaged`) is open for review.
2. Should `None` require the Ingress capability to be enabled, or be allowed with the
   capability disabled (a fully ingress-less cluster)? The current design allows both.
3. Do managed offerings want a fleet-level default (for example, a fleet-wide
   `None`), or is per-cluster creation-time configuration sufficient? Each platform
   chooses its own default; plausible cases are default-off, default-on, and
   default-customer-choice.
4. Should the KubeVirt passthrough route behavior be configurable independently of the
   default IngressController policy? There are known couplings to the default
   controller in tests and in KubeVirt behavior.
5. What is HyperShift's contract and behavior when running with a `None` policy on
   each supported platform, and is running indefinitely with no default controller a
   valid steady state? How do hosted cluster availability semantics change (for
   example, does the Available condition stop taking hosted ingress into account)?
6. Which interactions with the existing ingress and console capabilities APIs, the
   publishing strategy, and DNS APIs need to be specified? Several related fields are
   already immutable; the exact conditions under which a currently-'managed' default
   ingress may transition to `None`, and what the behavior is, need to be spelled out.
7. If a policy value such as `Unmanaged` is ever added for customer-supplied ingress,
   does HyperShift still promise a managed ingress domain setup and serving cert, and
   how is that expressed in hosted cluster status? (Not proposed now; noted so the
   enum shape does not preclude it.)

## Test Plan

Section not required until targeted at a release, but the general strategy:

* Unit tests in HCCO: policy unset/`Deployed` creates the default IngressController;
  `None` does not; reconciliation reports no errors.
* Envtest cases for the CEL transition rule on HostedCluster and HostedControlPlane:
  create-with-`None` allowed; `Deployed`/unset to `None` rejected; `None` to
  `Deployed` allowed.
* E2E: create a hosted cluster with `None` and the Ingress capability enabled; verify
  no default IngressController, no router pods, no cloud load balancer; create a
  customer IngressController and verify routes work and, on GCP, that `*.apps` DNS
  records are published.
* Managed-offering testing: ROSA HCP, ARO HCP, and GCP HCP cluster-creation paths with
  the policy set to `None`, including console and OAuth access via the control plane.

## Graduation Criteria

Section not required until targeted at a release. Initial direction:

### Dev Preview -> Tech Preview

* Field available behind a feature gate or in the tech-preview API channel.
* End-to-end test coverage for create, transition rules, and customer-created
  IngressControllers.
* Managed offering (at least one of ROSA HCP, ARO HCP, GCP HCP) exercises the policy
  in a pre-production environment.

### Tech Preview -> GA

* All three managed offerings exercise the policy.
* Documentation in openshift-docs for the field and its semantics.
* No unresolved escalations attributable to the policy default.

### Removing a deprecated feature

Not applicable. This enhancement adds a new opt-in policy; it does not deprecate an
existing feature. If the `None` policy were ever deprecated in the future, removal
would follow the standard deprecation policy: announce the deprecation and support
policy, then remove the field after the announced window, with `Deployed` remaining
the default throughout.

## Upgrade / Downgrade Strategy

* Upgrade: existing clusters have the field unset, which is treated as `Deployed`;
  behavior is unchanged. No migration is required.
* Downgrade: if the field is removed in a downgrade, clusters created with `None`
  would revert to reconciling a default IngressController. Downgrades must be
  coordinated so that `None` clusters are understood before the field disappears;
  CVO does not delete resources that no longer exist in the target version, so the
  absence of the default IngressController persists until reconciliation re-creates it.
* The one-way CEL rule is NOT enforced on the downgrade path: the older CRD schema
  contains neither the field nor the rule. Any write through the older schema prunes
  `defaultIngressControllerPolicy` (structural schema pruning of unknown fields), so a
  `None` cluster silently reverts to unset (i.e. `Deployed`) on the next full write.
  After re-upgrading, the transition rule rejects setting the policy back to `None`,
  and HCCO reconciles a default IngressController again. The only way back to `None`
  is recreating the HostedCluster. Managed offerings must gate rollback for `None`
  clusters accordingly and treat a downgrade as a one-way loss of the policy.

## Version Skew Strategy

* The field is additive and optional; older HyperShift operators that do not know the
  field ignore it. During skew, a `None` cluster reconciled by an older HCCO would get
  a default IngressController created, which is the safe direction (capability
  preserved) but not the desired one. Managed offerings must not set `None` until the
  HCCO version that reconciles the cluster — the component that creates the default
  IngressController — supports the policy; gating on the management-cluster operator
  version alone is not sufficient.
* Recovery from this skew: once a policy-aware HCCO reconciles the cluster (policy
  `None`), the stale default IngressController created during the skew can be deleted
  (day-2, e.g. by offering automation); HCCO does not recreate it, because the whole
  default-IngressController reconciliation is skipped when the policy is `None`. The
  policy itself never removes an existing controller.
* No node-side or kubelet changes are involved.

## Operational Aspects of API Extensions

* The CEL transition rule runs in the API server on write; it adds negligible latency
  and no new dependency. Failure mode is identical to existing CEL validation: invalid
  writes are rejected with a validation error.
* No new SLIs are required. The relevant existing signals are HCCO reconciliation
  errors and IngressController status in the guest cluster.
* The field is namespaced to the HyperShift management API; it does not affect the
  guest cluster's API surface.
* Escalation path: HyperShift team; managed-offering teams for offering-specific
  behavior.

## Support Procedures

* Detect: verify `spec.operatorConfiguration.ingressOperator.defaultIngressControllerPolicy`
  on the HostedCluster; check HCCO logs for skipped default IngressController
  reconciliation; check for absence of the `openshift-ingress-operator/default`
  IngressController and router pods.
* Disable: set the policy back to `Deployed` (allowed from `None`); the default
  IngressController is created. Setting `None` on a `Deployed`/unset cluster is
  rejected by the API server by design.
* Consequences of `None`: no platform-owned route endpoints; console and OAuth remain
  available via the control plane; customer-created IngressControllers are unaffected.
* Consequences of disabling the feature entirely (reverting the field): see Upgrade /
  Downgrade Strategy.

## Infrastructure Needed

None beyond the existing HyperShift and enhancements repositories and CI.
