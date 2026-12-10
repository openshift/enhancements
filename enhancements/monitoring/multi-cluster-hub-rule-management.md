---
title: multi-cluster-hub-rule-management
authors:
  - "@sradco"
reviewers:
  - "@jacobbaungard"
  - "@jgbernalp"
  - "@simonpasquier"
approvers:
  - "@jacobbaungard"
  - "@jgbernalp"
api-approvers:
  - "@jacobbaungard"
  - "@jgbernalp"
creation-date: 2026-03-18
last-updated: 2026-11-10
tracking-link:
  - "https://issues.redhat.com/browse/CNV-46597"
  - "https://issues.redhat.com/browse/CNV-62972"
see-also:
  - "/enhancements/monitoring/multi-cluster-alerts-ui-management.md"
  - "https://github.com/openshift/enhancements/pull/1822"
  - "https://github.com/openshift/enhancements/pull/1917"
---
# Multi-Cluster Hub Rule Management

This proposal covers creating, updating, and deleting rules evaluated by ThanosRuler on the hub over federated metrics, and enabling and disabling the resulting alerts.
It is Part 2 of the [Multi-Cluster Alerts UI Management](multi-cluster-alerts-ui-management.md) umbrella proposal.

For shared context on the existing alert forwarding infrastructure, alert data storage lifecycle, and the ACM alerting developer preview, see the [Current State](multi-cluster-alerts-ui-management.md#current-state) section of the parent proposal.

## Summary

Hub alerting rules are evaluated by MCOA ThanosRuler over federated data from hub Thanos.
They produce alerts that are sent to the hub Alertmanager alongside spoke-forwarded alerts.
This proposal uses only `monitoring.coreos.com/v1` `PrometheusRule` resources for hub rule definitions.
It targets MCOA's Thanos Operator stack, whose `monitoring.thanos.io/v1alpha1` `ThanosRuler` selects rules using `spec.ruleConfigSelector`.
It does not require adoption of prometheus-operator's `ThanosRuler` CR.
Hub enable/disable is an intended capability, including for ACM predefined rules.
ACM observability has been asked to provide the supporting management mechanism; AlertRelabelConfig or an alternative is still under discussion.

The hub monitoring-plugin reuses the **same single-cluster Alerting API** (`/api/v1/alerting/*`) — there are no separate hub-specific endpoints. On the hub, the monitoring-plugin is configured to point to the hub Alertmanager, which receives both spoke-forwarded alerts and ThanosRuler alerts. The enrichment pipeline adds spoke rule metadata to produce a unified, classified fleet view through the same API surface.

The hub manages spoke rules via **direct Kubernetes API** through ManagedClusterProxy as the primary path — working on any managed cluster (OCP or non-OCP) with the PrometheusRule CRD. When the spoke Alerting API is available, it is used as an optimization for enriched operations. See the [parent proposal](multi-cluster-alerts-ui-management.md#hub-centric-spoke-management-via-direct-kube-api) for details.

> **Deployment prerequisite:** The hub must use MCOA's Thanos Operator stack with PrometheusRule discovery enabled.
> The legacy Observatorium-based ruler with ConfigMap-authored rules is not a supported target for hub rule management.
> Enabling and delivering the supported ACM observability stack is an ACM responsibility, not a controller migration implemented by this feature.

## Motivation

Fleet administrators need to define alerting rules that evaluate over federated data from multiple clusters on the hub's ThanosRuler.
Legacy hub deployments use ConfigMap-authored rules.
MCOA's Thanos Operator stack already supports PrometheusRule discovery; this proposal adds the API and UI management experience for those resources.

### User Stories

1. As an SRE, I want to create a global alerting rule on the hub that evaluates over federated metrics from all clusters, so I can detect fleet-wide conditions (e.g., more than N clusters have storage filling up).
2. As an admin, I want to view, update, and delete custom hub alerting rules via the same API and UI used for single-cluster rules, so I have a consistent management experience.
3. As an admin, I want hub alerting rules to be managed as `PrometheusRule` CRDs — the same resource type used on spoke clusters — so the management model is consistent across hub and spokes.
4. As an admin, I want to disable and re-enable individual hub alerts, including ACM predefined alerts, without deleting or directly editing operator-owned rule definitions.

### Goals

1. Provide a CRUD API for hub alerting rules using `PrometheusRule` CRDs — consistent with the single-cluster Alerting API.
2. Define a clear ownership model: operator-managed default definitions (read-only), user-created custom rules, and GitOps-managed rules.
3. Support hub alert classification labels for UI grouping and filtering.
4. Provide hub alert enable/disable through the API and UI, integrating with the management mechanism agreed with ACM observability.

### Non-Goals

- Detailed spoke rule management implementation (this document covers hub rules; spoke rules are managed via direct kube API through ManagedClusterProxy, or via the spoke Alerting API when available — see the [parent proposal](multi-cluster-alerts-ui-management.md#hub-centric-spoke-management-via-direct-kube-api) for the hub-centric spoke management architecture).
- Reading, creating, updating, or deleting ConfigMap-authored alert rules, including a compatibility API or conversion of legacy rules to PrometheusRules.
- Implementing the ACM-owned evaluator-side management mechanism in the monitoring-plugin.
  Integration with that mechanism is in scope; choosing AlertRelabelConfig or an alternative remains an open design discussion with ACM observability.
- Notification routing configuration for hub Alertmanager.

## Proposal

### Hub Rule Management

The supported hub evaluator is Thanos Operator's `ThanosRuler`, not prometheus-operator's similarly named resource.
MCOA creates a ruler named `mcoa` in `open-cluster-management-observability`.
The relevant ruler configuration is:

```yaml
apiVersion: monitoring.thanos.io/v1alpha1
kind: ThanosRuler
metadata:
  name: mcoa
  namespace: open-cluster-management-observability
spec:
  ruleConfigSelector:
    matchLabels:
      app.kubernetes.io/part-of: multicluster-observability-addon
```

This is a configuration excerpt, not a complete ruler manifest. The Alerting API does not create or modify the ruler.
In the current MCOA implementation, this stack is enabled by the `mcoa-thanos-operator: "true"` annotation on the applicable `AddOnDeploymentConfig`.
MCOA deploys Thanos Operator with `--enable-feature=prometheus-rule`.
These are deployment prerequisites, not evidence that every ACM installation already runs this stack.

#### PrometheusRule discovery contract

The hub API creates and manages `monitoring.coreos.com/v1` `PrometheusRule` resources in the ruler's namespace,
normally `open-cluster-management-observability`. The current controller does not discover rules across namespaces.
Each managed hub PrometheusRule must carry both of these **resource metadata labels**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: example-hub-alerts
  namespace: open-cluster-management-observability
  labels:
    app.kubernetes.io/part-of: multicluster-observability-addon
    operator.thanos.io/prometheus-rule: "true"
```

This excerpt shows the resource identity and discovery metadata; alert groups are supplied in `spec.groups`.
The first label matches MCOA's `spec.ruleConfigSelector`; the second is a required label added to the effective selector by Thanos Operator.
These are not labels on individual alert definitions.

- Create operations add both metadata labels. Updates preserve them and reject changes that would remove the rule from the supported ruler's selection.
- Hub rule listing uses the same API group, namespace, and effective selector so it does not present unrelated PrometheusRules as hub-evaluated rules.
- API validation and ownership checks apply before writes. CRUD success alone does not establish that the ruler has loaded or evaluated a rule.
- If the required stack or discovery capability is unavailable, hub rule management reports that it is unsupported rather than falling back to ConfigMap writes.

Thanos Operator converts selected PrometheusRules into operator-managed ConfigMaps containing rule files for the evaluator.
Those generated ConfigMaps are an internal implementation detail, not an API source of truth.
The Alerting API neither parses nor edits them, and it does not support legacy ConfigMap-authored rules.
This restriction concerns rule management; alerts already delivered to hub Alertmanager remain visible through the alert read path regardless of their rule storage.

Implementation references:
- [MCOA ruler construction and selector](https://github.com/stolostron/multicluster-observability-addon/blob/cfdf4ae9234f50c6a07f6cccf1955e599282eb79/internal/metrics/thanos/objects.go)
- [MCOA operator feature flags](https://github.com/stolostron/multicluster-observability-addon/blob/cfdf4ae9234f50c6a07f6cccf1955e599282eb79/internal/addon/manifests/charts/mcoa/charts/metrics/templates/thanos-operator/operator/thanos-operator-deployment.yaml)
- [PrometheusRule discovery in MCOA's pinned Thanos Operator](https://github.com/thanos-community/thanos-operator/blob/1a9a0ab18a9f/internal/controller/thanosruler_controller.go)

#### Default hub alerts: cluster not reporting

The legacy hub default rules include two related alerts that use `acm_managed_cluster_labels` as the authoritative cluster inventory:

- **`ManagedClusterMetricsMissing`** — detects managed clusters whose observability addon is available but no metrics are being received. Per-cluster alert (has `cluster` label), appears in the Fleet Health Heatmap.
- **`ObservabilityHubInventoryMissing`** — detects when `acm_managed_cluster_labels` itself is absent, indicating MCE's metrics pipeline is broken.

These predefined rules are exposed in the rule-management API only when ACM observability supplies them as PrometheusRules selected by the supported hub ruler.
The feature does not convert their existing ConfigMap definitions or assume that such conversion has already happened.
Providing predefined rules as PrometheusRules is owned by ACM observability.

#### Hub rule ownership model

The API uses `PrometheusRule` CRDs — the same CRD used on spoke clusters. This reuses the same API code and CRD patterns as the single-cluster Alerting API and provides per-rule ownership, GitOps annotations, and optimistic concurrency.

- ACM-provided default PrometheusRule definitions are read-only and identified through operator ownership metadata (`managedBy: operator` and ownerReferences).
  Enable/disable is a separate management operation through the agreed ACM mechanism, not a direct edit of these definitions.
- `POST /alerting/rules` creates a PrometheusRule in `open-cluster-management-observability` with both discovery labels for custom hub rules.
- `GET /alerting/rules` lists hub PrometheusRules matching the discovery contract (ACM-provided defaults, where available, and custom rules).
  The Rule Metadata Cache adds spoke rule metadata to the unified fleet view. ConfigMap-authored rules are not included in this rule-management view.
- `PATCH /alerting/rules` updates only the selected writable hub rule entry.
- `DELETE /alerting/rules` removes only the selected alert entry from a writable resource. Preserve sibling alerting and recording rules across all groups. Delete the object only when no entries remain, using UID and `resourceVersion` preconditions; reject conflicts without retrying against a different entry.
- Hub rules use the single-cluster [rule ID computation](https://github.com/openshift/enhancements/blob/46c6c1a82b6a3b7a192b93f6095d9a7f6bd05fe5/enhancements/monitoring/alert-rule-classification-mapping.md#rule-id-computation-and-stability).
  The canonical payload is `kind + name + expr + for + labels_block`, where the sorted business labels exclude `openshift_io_*` and `alertname`. The ID is `rid_<base64url(SHA256(canonical_payload))>`. Annotations do not affect it.
- On creation, record verifiable evidence that a user created the specific entry through the Alerting API. Discovery labels, a matching rule ID, or an empty `managedBy` field alone do not establish this.
- Before each update or deletion, verify API creation and current ownership. Check controller owner references and GitOps tracking metadata, including Argo CD and Flux. If GitOps or an operator has taken over, or either check is inconclusive, leave the rule unchanged.
- Per-rule optimistic concurrency: each `PrometheusRule` CRD has its own `resourceVersion`.
- On create or update, the API computes the canonical ID and writes it to the custom rule's `openshift_io_alert_rule_id` label so the ruler emits it on alert instances. The API does not trust a client-supplied ID label or modify predefined or legacy definitions to add one.
- A content hash is not a Kubernetes object identity: identical entries in different groups or resources have the same ID. For an edit or delete initiated from an alert, recheck the ID against current discovered hub rules. Require one matching entry, caller authorization, writable ownership and the expected object UID and `resourceVersion`; reject a stale or ambiguous target without writing.
- Per-rule GitOps: individual `PrometheusRule` CRDs can have ArgoCD annotations.

#### Hub rule tiers in the API

This table describes rule-definition CRUD. Enable/disable is a separate operation whose mechanism and ownership contract are discussed below.

| Tier | Source | `managedBy` | Create | Update | Delete |
|------|--------|-------------|--------|--------|--------|
| Default hub rules | `PrometheusRule` CRD (operator-owned) | `operator` | N/A (operator creates) | Blocked | Blocked |
| User-created through this API, no GitOps or operator owner | `PrometheusRule` CRD | `""` | `POST /alerting/rules` | `PATCH /alerting/rules` | `DELETE /alerting/rules` |
| Created outside this API, or creation or ownership unverified | `PrometheusRule` CRD | Varies | N/A | Blocked | Blocked |
| Custom hub rules (GitOps) | `PrometheusRule` CRD with ArgoCD annotations | `gitops` | N/A | Blocked — guidance to edit in Git | Blocked |

#### Hub rule disable mechanism

Hub alert enable/disable remains part of the intended management experience, including for ACM predefined PrometheusRules.
ACM observability has been asked to support these resources and their management.
The supporting mechanism is still under discussion: it may use AlertRelabelConfig or another ACM-supported option.
This proposal does not assume that hub ARC support exists today or select the spoke-side `action: Drop` mechanism for hub rules.

Creating a custom rule does not replace a default rule. To silence only the default's notifications, give the custom alert a distinct `alertname` and match the silence to the default's exact name and intended scope. If the matchers select both alerts, both lose notifications; both rules still evaluate.

The agreed design must provide a persistent, reversible disabled state that the API and UI can read and change without deleting the rule
or directly modifying an operator-owned definition. Re-enabling must remove that disable state and restore normal alert handling.
GitOps ownership and RBAC must be respected for any management resource used by the mechanism.
The precise API operation, state representation, and whether disabling suppresses alert delivery or rule evaluation must be agreed with ACM observability.
An ARC-style delivery drop would not stop rule evaluation.

Delivery of hub enable/disable depends on the agreed ACM support and monitoring-plugin integration.
Until that capability is available, the API must explicitly report it as unsupported and the UI must not offer an executable enable/disable action.
This capability gate does not remove enable/disable from the intended feature scope or block otherwise-supported rule CRUD.

Hub Alertmanager silences remain available to suppress notifications without changing the rule definition.
Neither silencing nor deletion is a substitute for the requested reversible enable/disable operation.

#### Hub alert classification labels

Classification labels (`openshift_io_alert_rule_component`, `openshift_io_alert_rule_layer`) exist primarily for **UI grouping and filtering** — they enable the console to organize alerts by component and impact layer across the fleet. They are not consumed by Alertmanager for routing or notification purposes.

On spokes, classification works at two levels (see [Alert Rule Classification Mapping](https://github.com/openshift/enhancements/blob/46c6c1a82b6a3b7a192b93f6095d9a7f6bd05fe5/enhancements/monitoring/alert-rule-classification-mapping.md)):
1. **ARC-stamped labels on alerts**: When a classification override or severity change is applied via the Alerting API, an `AlertRelabelConfig` CR is created. ARCs do not change the alerting rules evaluated by Prometheus — they modify the alert labels sent to Alertmanager. Prometheus applies ARC relabel configs globally before dispatching alerts to any Alertmanager, so these labels (`openshift_io_alert_rule_id`, `openshift_io_alert_rule_component`, `openshift_io_alert_rule_layer`) are present on alerts sent to hub AM via `additionalAlertmanagerConfigs`. Only alerts with an associated ARC (or explicit classification labels in their rule definition) have these labels.
2. **Server-side classifier enrichment**: The monitoring-plugin backend computes `alertComponent` and `alertLayer` as additive enrichment fields for ALL rules using classifier matchers, rule-scoped default labels, and ARC overrides. These fields are returned by the Alerting API (`GET /alerting/rules`, `GET /alerting/alerts`) but are not labels on the alert itself.

The hub-side classifier (`matcher.go`) computes classification for hub alerts locally using the same logic as spokes.
MVP hub classification is read-time enrichment. It does not create or update ARCs. Whether a future hub management mechanism uses ARC is undecided.

**ACM predefined rules exposed as PrometheusRules:**

ACM observability owns these definitions. The Alerting API treats them as read-only and does not modify their labels.
For MVP, the console backend uses its classifier mapping of known default rule alertnames to compute component and layer metadata.
This is API enrichment and does not add labels to alerts delivered to Alertmanager.

The ACM management discussion must also clarify whether its mechanism supports classification or severity overrides for predefined rules.
The classifier enrichment described here does not depend on that decision.

**User-created custom PrometheusRules:**

When users create hub rules via `POST /alerting/rules`, the API accepts `component` and `layer` as optional metadata and writes them as labels in the `PrometheusRule` CRD's rule definition — the same convention used for single-cluster user-defined rules. ThanosRuler evaluates the rule and the resulting alert carries these labels natively to hub AM. Users are expected to include classification labels in their rule definitions, consistent with how it is done on single-cluster.

### API Endpoints — Unified Single-Cluster API

Base path: `/api/v1`

> Note: GET endpoints should remain compatible with upstream Thanos/Prometheus (query parameters and response schemas) wherever applicable to enable native Perses integration.

The hub monitoring-plugin reuses the **same Alerting API** used on single clusters. The monitoring-plugin on the hub is configured to point to the hub Alertmanager as its Alertmanager backend. This means:

- **`GET /alerting/alerts`** returns alerts from hub Alertmanager — which includes both spoke-forwarded alerts (with `managed_cluster` label) and hub ThanosRuler alerts. The enrichment pipeline (classifier + Rule Metadata Cache) adds classification and rule metadata from spoke clusters, exactly as described in the [Alert Visualization](multi-cluster-alerts-visualization.md) proposal.
- **`GET /alerting/rules`** returns hub PrometheusRules matching the discovery contract, including ACM-provided defaults where available and custom rules.
  The Rule Metadata Cache adds spoke metadata, using the spoke Alerting API through ManagedClusterProxy where available, or direct PrometheusRule reads otherwise.
  Both paths feed the unified rule view; ConfigMap-authored hub rules are excluded.
- **`POST /alerting/rules`** creates a hub PrometheusRule in the supported ruler's namespace with both required metadata labels.
- **`PATCH /alerting/rules`** and **`DELETE /alerting/rules`** update or remove only entries that pass the [hub rule ownership checks](#hub-rule-ownership-model).

For reads, apply caller-specific cluster, namespace and rule permissions to cached and live entries. A cluster filter narrows the authorized result to alerts originating on or explicitly about the cluster. For writes with a spoke target, use the [spoke write contract](multi-cluster-alerts-ui-management.md#hub-centric-spoke-management-via-direct-kube-api).

- Semantics:
  - Request/response schemas are identical to the single-cluster Alerting API and include `ruleId`, `labels`, `annotations`, `mapping` (component/impactGroup), `source` (`platform`|`user`|`hub`), `managedBy` (`operator`|`gitops`|`""`), and `disabled` flags.
  - Hub enable/disable is an intended operation whose write contract and disabled-state representation depend on the agreed ACM mechanism.
    Keep it distinct from direct edits to operator-owned definitions. The `disabled` field alone does not establish support;
    the API and UI must check the deployed management capability and permissions rather than infer them from PrometheusRule discovery.
  - For spoke alerts, the enrichment pipeline adds rule metadata (`alertRuleId`, `source`, `managedBy`, `prometheusRuleName`) from the Rule Metadata Cache — populated by calling each spoke's Alerting API via ManagedClusterProxy.
  - Read paths keep Prometheus/Thanos compatibility where applicable.

This approach has several advantages:
1. **No separate API surface** — the same endpoints, schemas, and client code work for single-cluster and multi-cluster. The console frontend calls the same API regardless of scope.
2. **Consistency** — the hub monitoring-plugin behaves like any spoke monitoring-plugin, just backed by hub AM which aggregates all alerts.
3. **Natural enrichment** — the hub instance adds spoke rule metadata as additive enrichment fields on the same response schema.

#### Implementation impact (ACM observability integration)

Use MCOA's existing Thanos Operator stack and its PrometheusRule discovery contract.
ACM observability owns enabling that stack and supplying predefined rules as PrometheusRules where they should appear in rule management.
ACM observability also owns the supporting evaluator-side management mechanism, with AlertRelabelConfig or an alternative still under discussion.
The monitoring-plugin integrates that mechanism for hub enable/disable once its contract is agreed.
Rule definitions remain PrometheusRules; the Alerting API does not migrate legacy rules or manage ConfigMap rule files.

#### Implementation impact (monitoring-plugin on hub)

The hub monitoring-plugin is deployed with the same Alerting API code as on spokes, configured to use hub Alertmanager as its backend. The key differences in the hub deployment:

1. **Alertmanager backend**: points to hub AM (via the `--alertmanager` flag or `UIPlugin` CR), which receives spoke-forwarded alerts and ThanosRuler alerts.
2. **PrometheusRule target**: operates on `monitoring.coreos.com/v1` PrometheusRules in `open-cluster-management-observability`,
   using both discovery labels described above for hub rule CRUD.
3. **Spoke rule management**: manages spoke `PrometheusRule` CRDs via direct kube API through ManagedClusterProxy (primary path, works on all cluster types). Uses spoke Alerting API when available for validated writes and classification cache.
4. **Rule Metadata Cache**: fetches rule metadata from spoke clusters via ManagedClusterProxy — using the spoke Alerting API where available, falling back to direct `PrometheusRule` CRD reads for older OCP and non-OCP spokes.
5. **Classifier**: the hub-side classifier (`matcher.go`) computes classification for all alerts locally — same logic as spokes, no fan-out needed.
6. **Multi-cluster filters**: use the affected cluster and its allowlisted metadata, without widening the caller's scope.
7. **Cluster capability detection**: check the spoke rule CRD, selecting evaluator, monitoring namespace, and optional spoke Alerting API.
8. **Post-MVP hub enable/disable**: integration depends on a future ACM mechanism and is not required for hub rule CRUD or notification silences.

### GitOps / Argo CD Compliance

- Hub rule definitions are declarative PrometheusRules suitable for committing to Git.
  Any hub enable/disable management resources must also be declarative and respect GitOps ownership; their type depends on the agreed ACM mechanism.
  Spoke ARC resources continue to follow the single-cluster model.
- Custom hub rules are `PrometheusRule` CRDs, so per-rule ArgoCD annotations are supported for fine-grained GitOps ownership — consistent with how spoke rules are managed. GitOps-managed `PrometheusRule` CRDs are treated as read-only by the API.

### Workflow Description

TBD.

### API Extensions

TBD.

### Topology Considerations

#### Hypershift / Hosted Control Planes

TBD.

#### Standalone Clusters

TBD.

#### Single-node Deployments or MicroShift

TBD.

#### OpenShift Kubernetes Engine

TBD.

### Implementation Details/Notes/Constraints

TBD.

### Risks and Mitigations

See Risks & Mitigations below.

### Drawbacks

TBD.

## Risks & Mitigations

- **Scope and precedence complexity**: hub vs cluster rule precedence must be deterministic. Provide clear scope indicators and UI guardrails. Document and enforce a single precedence policy in the API.
- **RBAC and ownership across clusters**: enforce hub and per-cluster RBAC. Treat GitOps-owned resources as read-only.
- **Deployment and discovery mismatch**: hub rule management requires the supported MCOA Thanos Operator stack and both discovery labels.
  Detect unsupported deployments explicitly and verify that created PrometheusRules are loaded and evaluated in end-to-end tests.
- **Legacy rule visibility**: ConfigMap-authored rules are outside rule-management scope. Do not imply that the PrometheusRule list includes every legacy hub rule.
  ACM observability owns providing predefined rules as PrometheusRules.
- **Hub management dependency**: enable/disable requires an agreed ACM mechanism and monitoring-plugin integration.
  Track that design and delivery explicitly; capability-gate unavailable operations without removing the intended feature requirement.

## Open Questions

- **Hub enable/disable mechanism and API contract:** Will ACM observability provide AlertRelabelConfig support or another management mechanism?
  Agree rule targeting, persisted state and readback, permissions and ownership, reconciliation behavior, and whether disabling affects delivery or evaluation.
  Define the Alerting API write contract and supported ACM release/configuration before claiming enable/disable is available.

- **Supported ACM versions and deployment readiness:** Which ACM release/configuration provides the Thanos Operator stack and PrometheusRule discovery contract required here?
  Confirm with ACM observability, including availability of predefined rules as PrometheusRules. No prometheus-operator ThanosRuler migration is required by this proposal.

- **Non-OCP spoke classification persistence:** Non-OCP clusters lack the AlertRelabelConfig CRD. When the hub creates or updates classification labels on spoke rules, options are: (a) embed labels directly in PrometheusRule annotations, (b) maintain a hub-side ConfigMap mapping, (c) write labels into the PrometheusRule `labels` field. Need to decide the universal approach and whether it should also replace ARC on OCP for consistency.

- **Monitoring namespace per spoke:** Non-OCP clusters don't use `openshift-monitoring`. The hub needs to know where each spoke's monitoring stack lives. Options: ManagedCluster annotation, auto-detection via kube API, or hub-side per-cluster configuration.

- **`management.Client` backend abstraction:** The hub needs two spoke management backends: "direct kube API" (works everywhere) and "via spoke Alerting API" (optimization when available). Need to define the interface boundary and whether maintaining two backends is justified long-term.

## Alternatives (Not Implemented)

TBD.

## Test Plan

Test hub rule management against MCOA's supported Thanos Operator deployment:

- Create a hub PrometheusRule through the API and verify its API group, namespace, both discovery labels, and eventual loading and evaluation by the ruler.
- Update and delete a user-created entry from the Alerting API; verify the ruler applies the changes. Reject updates that remove required discovery labels.
- Verify update and delete leave an otherwise identical entry created outside the API unchanged. Repeat after GitOps or an operator takes over an API-created rule, and when ownership cannot be verified. Authorized users can still view the alerts and silence hub notifications in each case.
- Create two hub rules with the same name but different expressions. Verify each firing alert carries its own canonical ID and an edit from one alert changes only its rule. Repeat with identical entries in different resources: neither alert supplies rule metadata or a write target, even if only one resource is writable.
- Verify an unstamped legacy alert sharing a custom rule's name and an alert carrying a superseded ID remain visible and silenceable without linking to that rule. Change the target between lookup and delete; verify the stale request is rejected and neither rule is deleted.
- Verify that rules in other namespaces or without the effective selector labels are not listed as managed hub rules.
- Verify operator-owned and GitOps-owned PrometheusRule definitions remain read-only.
- With no ARC CRD on the hub, verify that the MVP still supports alert visibility, notification silences, and custom rule CRUD on a ruler that selects PrometheusRules.
- Delete one entry from a group containing two alerts and a recording rule. Verify both siblings and other groups remain unchanged, and a concurrent change causes a conflict rather than data loss. Include non-Argo and unknown ownership in rejected writes.
- Once the ACM mechanism is agreed and delivered, verify disable and re-enable for custom and ACM predefined hub alerts, persisted-state readback,
  and the agreed delivery/evaluation semantics. Verify operator reconciliation does not undo the management state and GitOps ownership and RBAC are enforced.
- Verify legacy rule ConfigMaps and operator-generated rule-file ConfigMaps are never parsed or modified by rule-management operations.
- Verify an unsupported hub deployment produces an explicit unsupported-capability response rather than a successful-looking write or a ConfigMap fallback.
- Verify custom rule CRUD, baseline classification enrichment, and hub silences work without the hub enable/disable mechanism.
  When that capability is unavailable, verify enable/disable reports unsupported explicitly and the UI gates the action rather than substituting a silence or deletion.

## Graduation Criteria

TBD.

### Dev Preview -> Tech Preview

TBD.

### Tech Preview -> GA

TBD.

### Removing a deprecated feature

TBD.

## Upgrade / Downgrade Strategy

TBD.

## Version Skew Strategy

TBD.

## Operational Aspects of API Extensions

TBD.

## Support Procedures

TBD.
