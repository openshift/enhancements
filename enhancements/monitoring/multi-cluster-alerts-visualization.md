---
title: multi-cluster-alerts-visualization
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
last-updated: 2026-04-09
tracking-link:
  - "https://issues.redhat.com/browse/CNV-46597"
  - "https://issues.redhat.com/browse/CNV-62972"
see-also:
  - "/enhancements/monitoring/multi-cluster-alerts-ui-management.md"
  - "/enhancements/monitoring/multi-cluster-alert-effective-metric.md"
  - "https://github.com/openshift/enhancements/pull/1822"
  - "https://github.com/openshift/enhancements/pull/1917"
---
# Multi-Cluster Alert Visualization (Read Path)

This proposal covers the read path for multi-cluster alert visualization: displaying spoke and hub alerts in a unified, enriched view on the hub console. It is Part 1 of the [Multi-Cluster Alerts UI Management](multi-cluster-alerts-ui-management.md) umbrella proposal.

For shared context on the existing alert forwarding infrastructure, alert data storage lifecycle, and the ACM alerting developer preview, see the [Current State](multi-cluster-alerts-ui-management.md#current-state) section of the parent proposal.

## Summary

The hub monitoring-plugin reuses the **same single-cluster Alerting API** (`GET /alerting/alerts`). On the hub, the monitoring-plugin is configured to point to the hub Alertmanager as its backend, which receives both spoke-forwarded alerts (with `managed_cluster` label) and ThanosRuler alerts.

The `GET /alerting/alerts` endpoint on the hub assembles a complete, post-relabel view of all alerts across the fleet. It uses hub Alertmanager as the primary real-time data source, classifies alerts locally using the hub-side classifier (`matcher.go`), enriches with spoke rule metadata from the Rule Metadata Cache, and returns a unified view with classification, scope (hub vs spoke), and silence state — through the same API surface used on single clusters.

For live health, enumerate caller-visible ManagedClusters from the registry. With no visible health-impacting alerts, show green only after a successful current hub Alertmanager read and a fresh delivery heartbeat from that spoke.
The proposed signal is a designated heartbeat alert refreshed through the same authenticated forwarding path as ordinary alerts. Measure freshness from its last verified receipt at the hub, not the time the API last read it. Exclude the heartbeat itself from health counts.
Treat coverage as unknown once two expected delivery intervals have elapsed since that receipt. If the deployment cannot verify receipt time, sender, or delivery interval, or has no heartbeat, zero alerts means unknown. Fresh metrics alone do not prove coverage.

## Motivation

Real-time alerts from spoke clusters arrive at the hub Alertmanager but lack classification metadata (component, layer), rule metadata (source, managedBy), and consistent silence state. Without a dedicated enrichment pipeline, the hub console cannot display a unified, classified view of fleet alerts — users would need to check each cluster individually to see the full context of each alert.

### User Stories

1. As a fleet admin, I want to see all firing and silenced alerts across all managed clusters in a single view with classification and scope, so I can identify issues without switching between cluster consoles.
2. As an SRE, I want alerts on the hub to show component and layer classification and rule metadata (source, managedBy) even for alerts from spokes, so I can prioritize and route issues effectively.
3. As a namespace owner, I want to filter hub alerts by namespace across all clusters, so I can focus on alerts affecting my workloads.
4. As a Red Hat observability developer, I need alerts on the hub to carry full rule metadata (alertRuleId, source, managedBy, prometheusRuleName) so the console can correctly enable management actions (edit, disable, silence) on the originating spoke clusters.

### Goals

1. Provide `GET /alerting/alerts` on the hub that assembles a unified, enriched view of all fleet alerts from hub Alertmanager — reusing the same single-cluster API.
2. Classify all alerts (hub and spoke) using the hub-side classifier (`matcher.go`) without fan-out to spokes.
3. Enrich alerts with rule metadata (alertRuleId, source, managedBy) via the Rule Metadata Cache.
4. Reflect silence state on the hub alerts page — hub AM silences are natively reflected (MVP); spoke silence visibility via the silence controller is Phase 2 (a future `SilenceRule` CRD).

### Non-Goals

- Historical alert queries (see [Alert Effective Metric](multi-cluster-alert-effective-metric.md)).
- Silence management details — hub AM silence CRUD is already implemented; a future `SilenceRule` CRD would add spoke propagation and declarative management.
- Write operations on alert rules (see [Hub Rule Management](multi-cluster-hub-rule-management.md)).
- UI wireframes and feature prioritization (see [UI Design](multi-cluster-alerts-ui-design.md)).

## Proposal

### Alerts Enrichment Pipeline

On the hub, `GET /alerting/alerts` must assemble a complete, post-relabel view of all alerts across the fleet from multiple data sources. No single source has all the information needed.

#### Data sources

**Hub Alertmanager** (near real-time, ~30s-1min latency) is the primary data source for `GET /alerting/alerts` on the hub and the Fleet Health Heatmap. Spoke Prometheus sends alerts to hub Alertmanager via `additionalAlertmanagerConfigs` (injected by the MCOA endpoint operator). These alerts carry:
- `managed_cluster` label (cluster name, from spoke `external_labels`)
- ARC-applied labels (`openshift_io_alert_rule_id`, component, layer, severity overrides) on alerts whose rules have an associated AlertRelabelConfig (created via the Alerting API). Note: ARCs do not change the alerting rules evaluated by Prometheus — they only modify the alert labels sent to Alertmanager.
- ARC-dropped (disabled) alerts never reach hub Alertmanager — correct behavior (they still fire in Prometheus and appear in the `ALERTS` metric; ARCs only affect dispatch to Alertmanager)
- Silences created on hub AM are already natively reflected in the hub AM response. In the future, spoke-local silences could be replicated to hub AM by the silence controller (from a `SilenceRule` CRD with `managed_cluster` matcher scoping), so hub AM would also suppress spoke-silenced alerts

#### Classification and caches

**Hub-side classifier**: The monitoring-plugin applies the single-cluster classifier to the `alertname` and labels delivered to hub Alertmanager. For non-OCP spokes, these inputs do not include annotations stored only on a `PrometheusRule` or a mapping maintained only on the spoke.
The MVP uses the delivered classification labels when present and otherwise runs the classifier on the delivered alert. If neither identifies a component or layer, leave that field unclassified. The result need not match a spoke that uses additional inputs.
See [Alert Rule Classification Mapping](https://github.com/openshift/enhancements/blob/46c6c1a82b6a3b7a192b93f6095d9a7f6bd05fe5/enhancements/monitoring/alert-rule-classification-mapping.md) for the single-cluster classifier.

The hub console backend maintains two caches for metadata that the classifier cannot compute locally:

- **Rule Metadata Cache** (per cluster, TTL 5 min): read `PrometheusRule` resources through ManagedClusterProxy. If present, the spoke Alerting API supplies additional metadata. Index by rule ID; omit fields whose identity or visibility cannot be established. Read hub `PrometheusRule` resources locally and warm the cache on startup.
- **Cluster Registry Cache** (watch-based): populated from ManagedCluster resources on the hub. Provides cluster names, labels, status, and proxy endpoints.

#### Enrichment steps

1. **Fetch alert instances** from hub Alertmanager (`GET /api/v2/alerts`). Each alert carries `alertname`, `severity`, `namespace`, `managed_cluster` (for spoke alerts), and ARC-applied labels (for alerts with an associated ARC). Hub-scoped alerts from ThanosRuler have no `managed_cluster` label.

2. **Establish origin and affected cluster**: at the forwarding boundary, stamp or validate `managed_cluster` against the authenticated sender. Reject conflicting or unverifiable spoke provenance; absence of a label is not proof of hub origin. ACM Observability still needs to confirm the supported integration point.
   This check must occur while the forwarding receiver still has the authenticated connection, before it submits alerts to hub Alertmanager. Reading Alertmanager later cannot recover the sender identity. Until that boundary is verified for a path, exclude its alerts from cluster-scoped results and health.
   A trusted hub rule remains hub-originated. Attribute it to a ManagedCluster only when its rule metadata explicitly declares per-cluster scope and its `cluster` value resolves in the registry. Otherwise retain it at hub scope. A fleet-wide rule with a coincidental `cluster` label does not affect a spoke's health.
   On each request, enforce cluster and namespace access before returning alerts, enriching with cluster labels, or computing counts and health. Unscoped hub data requires hub access. Separately authorize reads of rule objects, including cached ones. Filters only narrow these results.
   Alertmanager's `status.silencedBy` distinguishes a silence from inhibition (`status.inhibitedBy`); both can appear as suppressed.

3. **Classify alerts** from the delivered inputs described in [Classification and caches](#classification-and-caches), without querying a spoke during the request.

4. **Enrich with rule metadata** from the Rule Metadata Cache:
   - For spoke alerts require a unique emitted ID and name match in the authenticated spoke's rule inventory before checking visibility. If unstamped, stale, ambiguous, or unreadable, return the authorized alert without rule metadata or a write target. Name and label similarity do not establish identity.
   - For hub alerts, set `source=hub` independently of rule identity. Return `alertRuleId`, `prometheusRuleName` and `managedBy` only when the emitted `openshift_io_alert_rule_id` and `alertname` match exactly one discovered hub rule entry. Count matches across resources and groups before filtering by ownership or caller visibility; expose metadata only if the caller can read that entry.
     If the ID is missing, stale or ambiguous, omit those fields and offer no rule action from the alert. Never fall back to name or label similarity, even if only one visible rule has that name. The alert remains visible and authorized users can still silence its notifications.
   - Cache miss: return alert with classification (from the classifier) but without rule metadata; trigger async cache refresh.

5. **Enrich with cluster metadata**: use the authorized affected cluster from step 2 to look up allowlisted registry labels for filtering and grouping. Notification routing requires labels on forwarded alerts themselves.

6. **Silence state**: for MVP, silences created on hub AM are natively reflected — alerts suppressed by hub AM silences appear as `state=suppressed` (mapped to `silenced`). Spoke-local silences are not visible on hub AM in MVP. In Phase 2, the silence controller reconciles `SilenceRule` CRDs to hub AM with `managed_cluster` matcher scoping, making spoke-silenced alerts visible as suppressed on the hub.

7. **Filter, sort, paginate** based on query parameters (state, severity, cluster, namespace, component, source, alertname, cluster_labels, arbitrary label filters).

#### Prerequisites

- **Spoke Alerting API (optional)**: basic rule reads and hub-side classification do not require the monitoring-plugin on the spoke. A reachable spoke with the CRD still supplies rule metadata without the plugin. Distinguish missing capabilities from denied requests and unreachable spokes.
- **ManagedClusterProxy**: Required for the hub console backend to reach spoke Alerting APIs and spoke Alertmanagers. Must be enabled on all managed clusters.
- **MCOA endpoint operator**: Must be configured to inject `additionalAlertmanagerConfigs` on spokes (existing behavior) for alerts to reach hub Alertmanager.

#### Historical alert views

Hub Alertmanager is a transient, point-in-time store — it can only answer "what is firing right now?" For historical or over-time alert views, the UI queries metrics stored in hub Thanos. For MVP, the UI focuses on the real-time alerts page (hub AM). See [Alert Effective Metric — Historical Alert Views](multi-cluster-alert-effective-metric.md#historical-alert-views) for the full data source mapping.

### API Endpoints — Unified Single-Cluster API

Base path: `/api/v1`

> Note: GET endpoints should remain compatible with upstream Thanos/Prometheus (query parameters and response schemas) wherever applicable to enable native Perses integration.

The hub monitoring-plugin reuses the **same Alerting API** used on single clusters. There are no separate `/hub/*` endpoints. Instead, the monitoring-plugin on the hub is configured to point to the hub Alertmanager as its backend.

- Alerts (instances)
  - `GET    /alerting/alerts`        — On the hub, returns alert instances from hub Alertmanager — which includes both spoke-forwarded alerts (with `managed_cluster` label) and hub ThanosRuler alerts. The enrichment pipeline (classifier + Rule Metadata Cache) adds classification and spoke rule metadata. See [Alerts Enrichment Pipeline](#alerts-enrichment-pipeline) for the full data flow.

- Semantics:
  - Request/response schemas are identical to the single-cluster Alerting API and include `ruleId`, `labels`, `annotations`, `mapping` (component/impactGroup), `source` (`platform`|`user`|`hub`), `managedBy` (`operator`|`gitops`|`""`), and `disabled` flags.
  - Filters mirror the single-cluster API (`name`, `group`, `component`, `severity`, `state`, `source`, `triggered_since`, arbitrary label filters) plus multi-cluster filters (`cluster`, `cluster_labels`).
  - The `cluster` filter selects forwarded alerts from that cluster and hub-originated alerts explicitly about it. Omitting it returns only caller-visible alerts.
  - Read paths keep Prometheus/Thanos compatibility where applicable.

#### Implementation impact
- Current behavior: managed clusters forward alerts to hub Alertmanager (via `additionalAlertmanagerConfigs`). The metrics-collector federates the `ALERTS` metric to hub Thanos.
- Required changes:
  - Deploy the hub monitoring-plugin with the same Alerting API code, configured to point to hub Alertmanager as its backend (`--alertmanager` flag or `UIPlugin` CR). The enrichment pipeline (classifier + Rule Metadata Cache) runs on the hub instance, adding spoke rule metadata via ManagedClusterProxy. See [Enrichment steps](#enrichment-steps).

### Data Model

#### Label topology across the stack

Understanding which labels are available at Hub Alertmanager is critical for the enrichment pipeline on the hub's `GET /alerting/alerts`.

| Label | Spoke Alertmanager | Hub Alertmanager |
|-------|--------------------|-----------------|
| `managed_cluster` | YES (via external_labels) | YES (via additionalAlertmanagerConfigs) |
| `cluster` | NO | NO |
| `clusterID` | NO | NO |
| `openshift_io_alert_rule_id` | YES (for rules with ARC id stamp) | YES (for rules with ARC id stamp) |
| `openshift_io_alert_rule_component` | YES (for rules with ARC override or explicit label in rule definition) | YES (for rules with ARC override or explicit label in rule definition) |
| `openshift_io_alert_rule_layer` | YES (for rules with ARC override or explicit label in rule definition) | YES (for rules with ARC override or explicit label in rule definition) |
| Disabled alerts | absent (ARC Drop) | absent (ARC Drop) |
| Silenced alerts | suppressed state | suppressed (hub AM silences in MVP; + spoke silences via silence controller in Phase 2) |

Key implications:
- **Hub Alertmanager** has `managed_cluster` for cluster identification, ARC-applied labels for classification, and receives alerts in near real-time. For MVP, hub AM silences are natively reflected. In Phase 2, spoke silences are reconciled to hub AM by the silence controller (from `SilenceRule` CRDs) with `managed_cluster` matcher scoping, so hub AM also reflects spoke silence state.
- **ARC-applied labels** are only present on alerts with an ARC override or explicit rule labels. The majority of platform alerts lack them. The hub-side classifier computes classification for ALL alerts locally (see [Classification and caches](#classification-and-caches)).

### Workflow Description

### API Extensions

### Topology Considerations

#### Hypershift / Hosted Control Planes

#### Standalone Clusters

#### Single-node Deployments or MicroShift

#### OpenShift Kubernetes Engine

### Implementation Details/Notes/Constraints

### Risks and Mitigations

See Risks & Mitigations below.

### Drawbacks

## Risks & Mitigations

- **Aggregation freshness at scale**: fleet caches can become stale. Define SLAs and TTLs. Provide on‑demand refresh for critical views, and progressively load details. Fall back to sampled or approximate aggregates for heatmaps when needed.
- **Connectivity or proxy reliability**: outages or high latency in the ManagedClusterProxy on the hub may disrupt reads. Use retries with jitter, per‑cluster backoff, circuit breakers, and a degraded read mode backed by cached data.
- **Cache refresh fan-out at scale**: refreshing 1000 cluster entries every 5 min averages about 3.3 cluster refreshes/sec. Use bounded concurrency, stagger refreshes and prioritize clusters with recent changes. Monitor refresh latency and spoke request errors. Hub-side classification does not require fan-out.

## Alternatives (Not Implemented)

## Test Plan

- Give a caller access only to namespace X on A, and seed alerts and rules in X, another namespace on A, and cluster B. Neither unfiltered reads nor explicit filters may reveal the latter two through alerts, rules, metadata, counts, or tile colors. A denied write to B must leave B unchanged.
- Stop forwarding while metrics continue and let the last delivery evidence expire: zero alerts must give unknown. Restore forwarding and verify fresh zero-alert coverage can give green. Check that a spoke-only silence does not suppress the hub's view.
- Verify an alert claiming another sender's identity is rejected. Filter by A: include authorized hub alerts explicitly about A, not fleet-wide rules with a matching label. Unstamped or duplicate spoke rule matches must not produce management actions.

## Graduation Criteria

### Dev Preview -> Tech Preview

### Tech Preview -> GA

### Removing a deprecated feature

## Upgrade / Downgrade Strategy

## Version Skew Strategy

## Operational Aspects of API Extensions

## Support Procedures

