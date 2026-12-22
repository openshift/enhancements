---
title: route-http-retry
authors:
  - "@bobbymehra"
reviewers: # Network Edge / Ingress reviewers for Route + HAProxy retry semantics
  - "@gcs278"
  - "@Miciah"
  - "@frobware"
  - "@rfredette"
  - "@candita"
  - "@jcmoraisjr"
approvers: # Single approver preferred; Network Edge lead/staff for IngressController/Route API ownership
  - "@Miciah"
api-approvers: # Route API and IngressController API field additions
  - TBD
creation-date: 2025-12-22
last-updated: 2025-12-22
status: provisional
tracking-link:
  - "https://redhat.atlassian.net/browse/RFE-3876"
see-also:
  - "https://github.com/openshift/router/pull/839"
  - "/enhancements/ingress/request-timeout-configuration.md"
  - "/enhancements/ingress/set-delete-http-headers.md"
replaces:
superseded-by:
---

# Route HTTP Retry Configuration

## Summary

This enhancement adds first-class API fields on the OpenShift Route (and optional
IngressController defaults) so applications can configure HAProxy `retry-on` and
`retries` behavior for intermittent backend failures (connection resets, empty
responses, HTTP 503, and related conditions) without requiring every client to
implement its own retry logic.

New configuration is exposed as validated API fields rather than route
annotations, following current Network Edge guidance that new router knobs must
be API-backed and gated through an enhancement.

## Motivation

Customers report intermittent client-visible failures when backends briefly reset
connections or return retryable HTTP errors. HAProxy already supports
[`retry-on`](https://www.haproxy.com/documentation/hapee/latest/onepage/#4-retry-on)
and `retries`, and [RFE-3876](https://redhat.atlassian.net/browse/RFE-3876)
requested exposing that capability on OpenShift Routes.

An earlier implementation attempt
([openshift/router#839](https://github.com/openshift/router/pull/839)) proposed
route annotations (`haproxy.router.openshift.io/retry-on` and
`haproxy.router.openshift.io/retries`). Review feedback rejected that approach
because:

1. New router configuration must be proper API fields (validated, documented,
   discoverable), not new annotations.
2. Features tied to RFEs require an enhancement proposal before implementation.

This enhancement incorporates that recommendation.

### User Stories

* As a route owner, I want to configure when the router retries failed requests
  for my route, so that intermittent backend failures are absorbed before they
  reach clients.
* As a route owner, I want to bound the number of retries for my route, so that
  I can trade resilience against added latency and backend load.
* As a cluster administrator, I want optional IngressController-wide defaults
  for retry behavior, so that I can set a baseline without annotating every
  route.
* As a support engineer, I want retry settings to appear as first-class API
  fields, so that I can validate and diagnose configuration without inspecting
  undocumented annotations.

### Goals

1. Allow route owners to configure HAProxy `retry-on` conditions and `retries`
   count via Route API fields.
2. Allow cluster administrators to configure optional IngressController defaults
   that apply when a route does not set its own values.
3. Validate values against the HAProxy retry vocabulary supported by the router
   image so invalid configuration cannot be written into `haproxy.config`.
4. Keep passthrough routes from accepting Layer-7 `retry-on` settings while still
   allowing connection-level `retries` where applicable.
5. Gate the feature appropriately and start disabled by default per OpenShift
   feature process.

### Non-Goals

1. Adding new HAProxy annotations for retry behavior.
2. Exposing every HAProxy retry-related knob (for example custom `option
   redispatch` policy beyond existing router defaults, or arbitrary Lua retry
   logic).
3. Changing default retry behavior for existing routes when the feature is
   disabled or unset.
4. Guaranteeing exactly-once semantics for non-idempotent methods; operators and
   app owners remain responsible for safe retry policy selection.
5. Implementing Gateway API retry policy in this enhancement (may be considered
   separately for Gateway API / Istio-based ingress).

## Proposal

Extend the Route API with an optional HTTP retry configuration block that maps
to HAProxy backend `retry-on` and `retries`. Optionally extend the
IngressController API with matching defaults used when a route omits those
fields.

Implementation spans:

* `openshift/api` — Route (+ optional IngressController) API fields and
  feature-gate markers
* route admission / library-go validation — reject unsupported values and
  incompatible combinations (for example L7 retry-on on passthrough)
* `openshift/router` — render validated values into the HAProxy template for
  HTTP backends; apply `retries` for passthrough backends as appropriate
* `cluster-ingress-operator` — plumb IngressController defaults into router
  environment/config when provided
* `openshift/origin` / docs — e2e coverage and user-facing documentation

### Workflow Description

**Route owner** is a human or controller that creates/updates Routes for an
application.

**Cluster administrator** manages IngressControllers.

1. Feature gate for route HTTP retry is enabled in a non-Default feature set
   (DevPreview/TechPreview initially).
2. Route owner edits a Route (edge / reencrypt / cleartext HTTP) and sets retry
   fields, for example:

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: example
spec:
  host: example.apps.example.com
  to:
    kind: Service
    name: example
  tls:
    termination: edge
  httpRetry:
    retryOn:
      - ConnFailure
      - EmptyResponse
      - StatusCode503
    retries: 3
```

3. Route admission validates the fields.
4. Router observes the Route and emits HAProxy backend settings equivalent to:

```text
retries 3
retry-on conn-failure empty-response 503
```

5. Optionally, a cluster administrator sets IngressController defaults used when
   a route leaves `httpRetry` unset:

```yaml
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: default
  namespace: openshift-ingress-operator
spec:
  tuningOptions:
    defaultRouteHTTPRetry:
      retryOn:
        - ConnFailure
        - StatusCode503
      retries: 2
```

6. Route-level settings override IngressController defaults for that route.

### API Extensions

#### Route API

Add an optional field on `RouteSpec`:

```go
// HTTPRetry configures HAProxy retry behavior for this route.
// +openshift:enable:FeatureGate=RouteHTTPRetry
// +optional
HTTPRetry *RouteHTTPRetry `json:"httpRetry,omitempty"`
```

```go
// RouteHTTPRetry configures when and how many times the router retries a failed
// request for a route backend.
type RouteHTTPRetry struct {
    // retryOn is the list of retry conditions. Empty means no opinion for
    // retry-on (HAProxy / router defaults apply, subject to change).
    //
    // Supported values map to HAProxy retry-on tokens supported by the shipped
    // router HAProxy version. Exact enum set is finalized against that version
    // during API review (examples: ConnFailure, EmptyResponse, JunkResponse,
    // ResponseTimeout, ZeroRTTRejected, AllRetryableErrors, and selected HTTP
    // status codes such as 502/503/504).
    //
    // +listType=set
    // +optional
    RetryOn []RouteHTTPRetryOn `json:"retryOn,omitempty"`

    // retries is the maximum number of retries. When unset, IngressController
    // defaults (if any) or router defaults apply.
    //
    // +kubebuilder:validation:Minimum=0
    // +kubebuilder:validation:Maximum=99
    // +optional
    Retries *int32 `json:"retries,omitempty"`
}
```

`retryOn` is modeled as a typed enum/status-code list rather than a free-form
string so the API can validate inputs. During implementation, the enum must be
aligned to the HAProxy version shipped in the router image (today expected to be
HAProxy 2.8+/3.x vocabulary; tokens such as `all-4xx` / `all-5xx` are not assumed
to be portable and should only be included if supported by the shipped binary).

#### IngressController API (optional defaults)

Add optional defaults under `IngressControllerTuningOptions`:

```go
// defaultRouteHTTPRetry defines default HTTP retry settings applied to routes
// that do not set spec.httpRetry.
// +openshift:enable:FeatureGate=RouteHTTPRetry
// +optional
DefaultRouteHTTPRetry *RouteHTTPRetry `json:"defaultRouteHTTPRetry,omitempty"`
```

#### Compatibility rules

* Edge / reencrypt / unterminated HTTP routes: both `retryOn` and `retries` apply.
* Passthrough routes: `retryOn` is rejected or ignored (no L7 visibility);
  `retries` may still apply for connection establishment failures.
* Invalid or unsupported tokens are rejected at admission time rather than
  silently dropped at render time whenever the feature gate is enabled.

### Topology Considerations

#### Hypershift / Hosted Control Planes

No unique control-plane coupling is expected. Retry fields are rendered by the
guest-cluster router dataplane. Hosted control planes that consume the same Route
and IngressController APIs inherit the feature when the corresponding operand
versions include support.

#### Standalone Clusters

Fully applicable.

#### Single-node Deployments or MicroShift

Applicable wherever the OpenShift router serves Routes. Resource impact is
negligible for API surface; enabling aggressive retries can increase backend
load and should be documented. MicroShift should honor the same Route fields if
it ships the OpenShift router with this feature enabled; otherwise document as
unsupported until parity exists.

#### OpenShift Kubernetes Engine

Applicable if OKE includes the OpenShift router / Route API. No dependency on
excluded OKE-only features is expected.

### Implementation Details/Notes/Constraints

1. **Feature gate:** introduce `RouteHTTPRetry` (name TBD during API review),
   initially enabled only in DevPreviewNoUpgrade or TechPreviewNoUpgrade.
2. **Rendering:** router template emits `retry-on` / `retries` only for backends
   where values are set (route override > IngressController default > unset).
3. **Precedence:** route `spec.httpRetry` overrides IngressController
   `defaultRouteHTTPRetry` field-by-field or as a whole object (final precedence
   rule fixed during API review; whole-object override is the simpler default).
4. **Safety for non-idempotent requests:** documentation must warn that retrying
   POST/PATCH/etc. can duplicate side effects. A follow-up may add method
   guards; not required for the initial EP if documented clearly.
5. **Redispatch:** existing router `option redispatch` behavior remains; this EP
   does not invent a separate redispatch API.
6. **Annotation prototype:** [openshift/router#839](https://github.com/openshift/router/pull/839)
   is treated as a design spike only. Its annotation keys will not ship.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Retrying non-idempotent requests causes duplicate writes | Document clearly; consider future method restrictions; keep feature opt-in |
| Aggressive retries amplify load during outages | Cap `retries` (0–99, with docs recommending small values); defaults remain unset |
| Invalid HAProxy tokens break reload | Enum/status validation at API admission aligned to shipped HAProxy |
| Annotation-based forks confuse users | Explicitly reject new annotations; point docs at API fields |
| Behavior differs for passthrough vs edge | Admission + docs spell out L7 vs L4 applicability |

### Drawbacks

* Adds API/feature-gate/admission/docs surface for a dataplane concern that some
  platforms leave to service meshes.
* Retry policy is inherently application-sensitive; a cluster-wide default can be
  foot-gunny if mis-set (mitigated by leaving defaults unset).
* Users who expected the annotation proposed in RFE-3876 must migrate to API
  fields.

## Alternatives (Not Implemented)

1. **Route annotations only** (as in openshift/router#839): rejected by Network
   Edge review because new configuration must be API fields and RFE-driven work
   requires an enhancement.
2. **IngressController-only global setting with no per-route API:** insufficient
   for the RFE, which needs per-service control for heterogeneous apps.
3. **Require application-level retries only:** valid architecturally, but does not
   address the customer request to absorb common transient failures at the
   shared proxy.
4. **Gateway API retry policy only:** valuable long-term for Gateway API users,
   but does not help classic Route users who filed RFE-3876.

## Open Questions

1. Should `retryOn` be a typed enum list, a structured status-code list, or both?
2. Whole-object vs field-level override when both route and IngressController
   defaults are set?
3. Should the initial implementation include IngressController defaults, or only
   Route fields (with controller defaults deferred)?
4. Exact feature-gate name and initial feature set
   (DevPreviewNoUpgrade vs TechPreviewNoUpgrade)?
5. Should passthrough `retries` be supported in v1 of the API, or deferred?

## Test Plan

* Unit tests in `openshift/router` for template rendering: valid values, invalid
  values rejected before render, passthrough behavior, precedence over defaults.
* API validation tests in `openshift/api` / library-go for enum bounds and
  passthrough incompatibilities.
* Origin e2e: create a route with retry settings, verify HAProxy config contains
  expected `retry-on` / `retries`, and verify a controlled backend failure is
  retried (where practical in CI).
* Upgrade jobs with feature gate enabled in TechPreview/DevPreview lanes once
  graduation begins.

## Graduation Criteria

### Dev Preview -> Tech Preview

* End-to-end usable with feature gate enabled
* API fields relatively stable
* Unit + e2e coverage in CI
* Draft docs published

### Tech Preview -> GA

* Sufficient soak time and feedback
* Promotion requirements for the feature gate met (platform coverage / Component
  Readiness expectations current at time of promotion)
* User-facing docs in openshift-docs
* No unresolved upgrade/downgrade issues

### Removing a deprecated feature

N/A for the initial introduction. If any temporary annotation compatibility
shim were ever considered (not proposed here), deprecation would be announced
with standard policy.

## Upgrade / Downgrade Strategy

* **Upgrade:** existing routes omit `httpRetry`; behavior unchanged until users
  opt in. Feature remains off in Default until promotion.
* **Downgrade:** newer API fields are ignored by older apiserver/router builds;
  HAProxy falls back to prior defaults. Users must clear fields before downgrade
  if an older apiserver rejects unknown fields (standard CRD/ocp skew handling).

## Version Skew Strategy

All of Route API, admission, router, and (if used) ingress operator must
understand the fields for full behavior.

* API without router support: fields may persist but have no dataplane effect
  until router is upgraded.
* Router without API/admission: fields cannot be set.
* Operator without defaults support: IngressController default fields ignored;
  per-route fields still work once API+router are present.

## Operational Aspects of API Extensions

* Adds optional fields to existing Route and IngressController APIs; no new
  webhook or aggregated API requirement beyond existing route admission.
* Failure mode is primarily misconfiguration (too many retries) rather than
  control-plane unavailability.
* No new finalizers.
* Expected cardinality equals existing Route count; negligible API throughput
  impact.

## Support Procedures

* Confirm feature gate state on the cluster.
* Inspect Route `spec.httpRetry` and IngressController
  `spec.tuningOptions.defaultRouteHTTPRetry`.
* Compare rendered HAProxy backend stanza for the route (`retries`, `retry-on`).
* If HAProxy fails to reload, collect router logs around config generation /
  reload; validation should prevent unsupported tokens from reaching HAProxy when
  the feature is enabled.
* To disable: clear the fields and/or disable the feature gate (subject to
  feature-set constraints). Existing connections follow normal reload behavior.
