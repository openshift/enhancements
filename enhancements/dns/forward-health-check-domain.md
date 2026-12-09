---
title: forward-health-check-domain
authors:
  - "@bentito"
reviewers:
  - "@gcs278" # DNS Operator API and Corefile reconciliation
  - "@melvinjoseph86" # DNS test coverage
approvers:
  - "@Miciah"
api-approvers:
  - "@JoelSpeed" # Proposed for API review
creation-date: 2026-12-09
last-updated: 2026-12-09
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-1485
  - https://redhat.atlassian.net/browse/NE-1765
  - https://redhat.atlassian.net/browse/NE-3014
see-also:
  - "/enhancements/dns/plugins.md"
  - "/enhancements/dns/forward-dns-over-tls.md"
---

# Configurable CoreDNS forward health-check domains

## Summary

Allow OpenShift cluster administrators to choose the DNS name used for CoreDNS
upstream forwarding health checks in the DNS Operator API. Target OpenShift 5.2
with the `TechPreviewNoUpgrade` feature set.

## Motivation

After an upstream forwarding transport error, the CoreDNS `forward` plugin
issues a recursive `. IN NS` health probe. Some upstream resolvers in corporate
or disconnected networks answer internal names but drop or time out on
requests for the DNS root. Failed probes can keep a resolver marked unhealthy
even though it can answer the queries it serves. CoreDNS treats DNS responses
such as `SERVFAIL` as evidence that the upstream is reachable. A DNS error
response alone does not reproduce this problem. See
[RFE-4776](https://redhat.atlassian.net/browse/RFE-4776) and the
[CoreDNS forward plugin](https://github.com/openshift/coredns/blob/main/plugin/forward/README.md).

Administrators can work around this behavior by putting the DNS Operator in
`Unmanaged` mode and editing the Corefile. CoreDNS already implements the
underlying domain option, so the DNS Operator can expose that option while
continuing to manage the configuration. See [CoreDNS PR 5281](https://github.com/coredns/coredns/pull/5281).

### User Stories

- As a cluster administrator in a disconnected environment, I want to use an
  internal DNS name for the default upstream probe so that CoreDNS can check my
  internal resolvers without requiring them to answer root queries.
- As a cluster administrator with several private DNS zones, I want to select
  a probe name for each group of forwarders so that a zone's upstreams are
  checked using a name they can answer.

### Goals

- Configure the probe name for default upstream resolvers and for per-zone
  forwarders through the operator-managed DNS resource.
- Preserve existing behavior for configurations that omit the setting.
- Validate the domain before applying a Corefile and cover the probe name and
  upstream recovery in automated tests.

### Non-Goals

- Exposing probe intervals, timeouts, query types, or a way to disable checks.
- Changing forwarding policies, DNS response handling, or CoreDNS metrics.
- Supporting raw Corefile edits or configuring the separate node DNS managed by
  the Machine Config Operator.
- Promoting the feature to GA in OpenShift 5.2.

## Proposal

Add an optional `healthCheckDomain` field to each API type that configures a
`forward` block. Gate the field and its reconciliation with the proposed
`DNSForwardHealthCheckDomain` feature gate. The operator renders a
`health_check 500ms domain <fqdn>` directive for each configured block.

### Workflow Description

On a cluster using `TechPreviewNoUpgrade`, an administrator chooses a name
reachable through every upstream in the relevant block and updates the
cluster-scoped DNS resource named `default`. For example:

```yaml
apiVersion: operator.openshift.io/v1
kind: DNS
metadata:
  name: default
spec:
  upstreamResolvers:
    healthCheckDomain: resolver-check.corp.example
    upstreams:
      - type: SystemResolvConf
  servers:
    - name: private
      zones:
        - private.example
      forwardPlugin:
        healthCheckDomain: resolver-check.private.example.
        upstreams:
          - 192.0.2.53
```

The operator reconciles the Corefile and CoreDNS reloads it. The default forward
block probes `resolver-check.corp.example. IN NS` after a forwarding transport
error. The private block uses its own probe name. Removing either field
restores the root-name probe for that block. These changes use the existing
operator reconciliation path.

### API Extensions

Add the same optional string field to `UpstreamResolvers` and `ForwardPlugin`
on the `operator.openshift.io/v1` DNS resource. Its serialized paths are
`spec.upstreamResolvers.healthCheckDomain` and
`spec.servers[].forwardPlugin.healthCheckDomain`. Each value applies to every
upstream of its own block. A per-zone block with no value uses the root probe
even when a custom name is configured for the default block.

Use the same validation contract for both fields. Accept ASCII DNS labels
with letters, digits, and interior hyphens, with one optional terminal dot.
Require 1 to 63 characters per label and at most 253 characters excluding the
terminal dot. Reject an empty string, the root label by itself, empty labels,
wildcards, whitespace, and other characters outside this syntax. Omission
selects the existing root behavior. The operator renders a lowercase absolute
name ending in a single dot. The name is used as a DNS question, so the
operator does not resolve it during admission or reconciliation.

With the gate disabled, the field is absent from the feature-gated CRD schema
and has no effect on rendering. An unsupported field is subject to the
existing Kubernetes unknown-field handling for that request.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Hosted clusters use upstream resolvers reachable from CoreDNS pods in the guest
cluster. Guest feature-gate delivery, permissions for the DNS resource, and
the supported hosted topologies need review before enabling the HyperShift
profile. The initial proposal targets self-managed standalone clusters.

#### Standalone Clusters

The change applies on connected and disconnected clusters that use
`TechPreviewNoUpgrade`. For default forwarding with `SystemResolvConf`, the
name must be suitable for the upstreams inherited from the node resolvers. The
existing TLS requirements for explicit upstream addresses and server names
still apply.

#### Single-node Deployments or MicroShift

Single-node OpenShift uses the same operator-managed CoreDNS configuration.
Changing one name does not add a listener, workload, or probe. MicroShift
availability is outside the proposed OpenShift 5.2 scope.

#### OpenShift Kubernetes Engine

The change uses the existing cluster DNS stack and adds no product-specific
dependency. Availability follows support for the 5.2 feature set for the
deployment.

### Implementation Details/Notes/Constraints

1. Register the gate and add the fields and validation in `openshift/api`.
   Generate the CRD, OpenAPI, and feature-set artifacts and cover both fields
   through API create and update tests.
2. In `cluster-dns-operator`, read the gate through the existing feature-gate
   accessor. Validate and normalize enabled values before updating the
   ConfigMap. Preserve the last working ConfigMap and surface an actionable
   reconciliation error if an invalid value reaches the renderer.
3. Omit the directive when no domain is configured. For a configured domain,
   render the duration required by the CoreDNS parser using the current
   500 ms interval. Keep the existing recursion flag, transport selection,
   upstream lists, and forwarding policy. The CoreDNS operand already
   supports the directive.

### Risks and Mitigations

- A valid name that the upstream silently drops can still keep that upstream
  unhealthy. Document how to check the name against all affected upstreams
  and how to remove the setting.
- A domain that could alter the Corefile syntax is rejected by schema and
  operator validation before it reaches the template.
- Probes expose the configured name to every upstream in the chosen block.
  Administrators should choose a name appropriate for all of those resolvers.

### Drawbacks

Administrators must keep the probe name usable as upstream resolvers or their
policies change. The API adds two locations to document and test because
default and per-zone upstreams are configured separately.

## Alternatives (Not Implemented)

- Ask administrators to allow root queries on their resolvers. This depends
  on upstream policies that the cluster administrator may be unable to change.
- Expose the setting only for default forwarding. That leaves private zones
  with different upstreams tied to the root probe.
- Expose a structured set of health-check knobs. A single optional field fits the
  agreed scope. Additional probe parameters can be evaluated when needed.
- Continue editing the Corefile in `Unmanaged` mode. This takes the cluster's
  DNS configuration outside the operator's management.

## Open Questions

- Confirm the field name and validation contract with DNS and API reviewers.
- Confirm with Service Delivery whether and how to offer the feature on ROSA
  Classic, ROSA HCP, OSD, and ARO. Review guest access to the DNS resource
  and the ability to test the feature on those platforms.

## Test Plan

- API tests cover both paths on create and update, omission and removal,
  dotted and undotted names, mixed case, label and total-length boundaries,
  invalid input, and the field's availability with the gate enabled or
  disabled.
- Operator tests cover the default and per-zone blocks independently and
  together, omission, removal, gate-disabled rendering, system resolvers,
  TCP, and DNS over TLS. Check that rejected input preserves the last working
  configuration and that existing transport directives are preserved.
- In cluster tests, trigger a query transport error against a controlled
  upstream that drops root probes but answers the custom-name probe and
  regular internal lookups. Observe the `IN NS` question at the upstream and
  check that successful custom probes let the upstream recover. With a
  sequential policy and a second resolver, check that requests fail over
  when the preferred upstream is unreachable and use it again once healthy.
- Exercise add, change, and removal through Corefile reload and pod restart.
  Check that unrelated forward blocks and Kubernetes service discovery
  continue working. Integrate the tests into Tech Preview CI, with unchanged
  behavior exercised in default-feature-set coverage.

## Graduation Criteria

### Dev Preview -> Tech Preview

Target OpenShift 5.2 as the first publication in `TechPreviewNoUpgrade`.
Before delivery, complete DNS and API review, pass API and operator tests,
verify the recovery scenario in Tech Preview CI, and publish the configuration
and troubleshooting documentation.

### Tech Preview -> GA

Use Tech Preview results to confirm the API and readiness for default
enablement. Before GA, verify support for the enabled deployment profiles,
validated upgrade and mixed-version behavior on an upgradeable configuration,
and regular CI coverage. Track GA promotion separately from 5.2.

### Removing a deprecated feature

This proposal introduces fields and has no deprecated feature to remove.

## Upgrade / Downgrade Strategy

Enabling `TechPreviewNoUpgrade` is irreversible and prevents cluster upgrades.
Existing upgradeable clusters that omit the fields retain their DNS behavior.
Within a 5.2 Tech Preview cluster, removing the fields restores the default
probes without changing the feature set. Define and verify upgrade and rollback
behavior for a future upgradeable release before promoting the gate.

## Version Skew Strategy

Ship the feature-gated CRD, operator, and compatible CoreDNS operand in the
same release payload. Configurations without the fields continue to work
with older components. An older operator does not understand the new fields,
so a mixed-version rollout with a configured domain needs validation before
GA. The 5.2 test plan covers reconciliation and restart within one release.

## Operational Aspects of API Extensions

The fields modify the existing cluster-scoped DNS resource. They require no
new resource, admission webhook, or RBAC permission. Reconciliation updates
the existing DNS ConfigMap. CoreDNS surfaces upstream health failures through
its existing forwarding metrics and logs.

## Support Procedures

Check that the feature gate is enabled and inspect the configured names on
the DNS resource. Compare those values with the affected `forward` block of
the generated `dns-default` ConfigMap. Check CoreDNS reload logs and existing
forward health-check failure metrics. Test an `IN NS` query for the configured
name against each affected upstream using the applicable transport. If the
name is unsuitable, choose a reachable name or remove the field to restore
root probes.
