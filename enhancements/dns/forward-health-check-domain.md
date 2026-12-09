---
title: forward-health-check-domain
authors:
  - "@bentito"
reviewers:
  - "@Miciah" # DNS Operator API and Corefile reconciliation
  - "@davidesalerno" # DNS forwarding behavior and rollout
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

OpenShift cluster administrators can choose the DNS name that CoreDNS sends in
upstream forwarding health probes. The DNS Operator API exposes the setting
for the default forwarder and separately for each configured group of forwarding
zones. This proposal targets OpenShift 5.2 Technology Preview on self-managed
clusters using the `TechPreviewNoUpgrade` feature set.

## Motivation

CoreDNS forwards lookups outside the cluster's service-discovery domain. The
default forwarding block uses the node's resolvers unless an administrator
configures other upstreams. A DNS server entry can direct one or more private
zones to a different group of resolvers. Within each block, the `forward`
plugin uses the block's policy to choose an upstream and tracks its health
independently of the other upstreams.

After a forwarding transport error, the plugin sends a recursive `. IN NS`
probe to the affected upstream. Failed probes repeat until it receives a DNS
response. Repeated failures can cause CoreDNS to skip the resolver while another
upstream is healthy. A resolver can answer ordinary internal lookups and still
drop root queries, for example when an internal DNS firewall permits only
private zones. In that case a transient forwarding error can cause persistent
failover to a resolver that cannot answer the private names. A DNS response
with `SERVFAIL` or `REFUSED` still counts as reachability for the probe. A
reproduction needs a missing or timed-out probe response.
[RFE-4776](https://redhat.atlassian.net/browse/RFE-4776),
[CoreDNS forward plugin](https://github.com/openshift/coredns/blob/main/plugin/forward/README.md),
[CoreDNS probe implementation](https://github.com/openshift/coredns/blob/main/plugin/pkg/proxy/health.go)

CoreDNS already lets operators choose the probe name. In OpenShift, that
setting currently requires taking the DNS Operator out of `Managed` and
editing its ConfigMap. That leaves administrators responsible for maintaining
the full Corefile, including unrelated cluster DNS settings. Exposing the name
through the DNS resource lets the operator reconcile the workaround alongside
ordinary cluster configuration. [CoreDNS PR 5281](https://github.com/coredns/coredns/pull/5281)

### User Stories

- As a cluster administrator in a disconnected environment, I want to use an
  internal DNS name for the default upstream probe so that CoreDNS can check my
  internal resolvers without requiring them to answer root queries.
- As a cluster administrator with several private DNS zones, I want to select
  a probe name for each group of forwarders so that a zone's upstreams are
  checked using a name they can answer.
- As the administrator of several clusters, I want to deploy and remove the
  setting through the same DNS resource I use for upstreams and routing so
  that I can recover from a bad probe name while keeping the operator in
  `Managed` mode.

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
`forward` block. In `openshift/api`, register the proposed
`DNSForwardHealthCheckDomain` feature gate and deliver the generated schema
variants through the release payload. In `cluster-dns-operator`, read the
gate and render a `health_check 500ms domain <fqdn>` directive for each
configured block. The CoreDNS forward plugin already supports the directive.

### Workflow Description

1. Use an OpenShift 5.2 cluster installed with `TechPreviewNoUpgrade`. Verify
   that the gate is enabled for the installed release and that `oc explain`
   shows the new fields.
2. Choose a name whose `IN NS` query receives a DNS response from every
   upstream in the affected block. Check from the cluster network using
   the block's configured transport. If a block mixes internal and external
   resolvers, consider what name those upstreams will receive.
3. Edit the cluster-scoped `dns.operator.openshift.io/default` resource
   through its existing cluster-administrator permissions. For the
   following configuration, the default block uses every resolver loaded
   from `/etc/resolv.conf`, and the private block uses two explicit upstreams.

```yaml
apiVersion: operator.openshift.io/v1
kind: DNS
metadata:
  name: default
spec:
  upstreamResolvers:
    healthCheckDomain: Resolver-Check.corp.example
  servers:
    - name: private
      zones:
        - private.example
        - partner.example
      forwardPlugin:
        policy: Sequential
        healthCheckDomain: resolver-check.private.example.
        upstreams:
          - 192.0.2.53
          - 192.0.2.54
```

The operator produces the following forwarding stanzas. The example shows
only the affected parts of the Corefile.

```text
private.example:5353 partner.example:5353 {
    forward . 192.0.2.53 192.0.2.54 {
        policy sequential
        health_check 500ms domain resolver-check.private.example.
    }
}
.:5353 {
    forward . /etc/resolv.conf {
        policy sequential
        health_check 500ms domain resolver-check.corp.example.
    }
}
```

Each CoreDNS instance uses the new name on probes triggered after it reloads
the Corefile. A query routed to either private zone uses the private block,
whose probe name can be inside or outside those zones. The health checker
sends that question directly to the selected upstream. It does not resolve
it through the local block-selection rules or consult the pod's search list.
An unrelated private forwarding block without a configured probe name still
uses the root name.

To change the name, update the field through the same API. To restore the root
probe, remove the field from the affected block. The operator will remove the
directive and CoreDNS will reload that configuration. Leave `spec.servers`
entries and unrelated forwarding options in place when making the edit.

For the default block, this merge patch sets only the probe name. A merge
patch with `healthCheckDomain` set to `null` removes it.

```sh
oc patch dns.operator.openshift.io default --type=merge \
  -p '{"spec":{"upstreamResolvers":{"healthCheckDomain":"resolver-check.corp.example"}}}'
```

To change a per-zone block, edit the entry with the intended server name in
`oc edit dns.operator.openshift.io default`. A merge patch containing a
partial `spec.servers` list would replace the list.

### API Extensions

Add the same optional string field to `UpstreamResolvers` and `ForwardPlugin`
on the `operator.openshift.io/v1` DNS resource.

| Field | Scope | Omitted behavior |
| --- | --- | --- |
| `spec.upstreamResolvers.healthCheckDomain` | All explicit or system upstreams in the default forwarding block | Use the root probe. |
| `spec.servers[].forwardPlugin.healthCheckDomain` | All upstreams for that server entry, including when the entry specifies multiple zones | Use the root probe independently of the default forwarder's setting. |

#### Field validation and representation

The proposed Go API and CRD markers are below. Existing fields are
elided. The string's zero value serializes as omission, and the schema
rejects an explicit empty string sent on the wire. An optional scalar can
use `omitempty` because the renderer only needs to distinguish a valid
configured name from an unset field. The schema has no default and stores
the valid spelling as submitted.
[OpenShift API conventions for optional fields](https://github.com/openshift/enhancements/blob/master/dev-guide/api-conventions.md#pointers)

```go
// ForwardHealthCheckDomain is the DNS question name used to probe a forwarding upstream.
// +kubebuilder:validation:MinLength=1
// +kubebuilder:validation:MaxLength=254
// +kubebuilder:validation:Pattern=`^[A-Za-z0-9]([A-Za-z0-9-]{0,61}[A-Za-z0-9])?(\.[A-Za-z0-9]([A-Za-z0-9-]{0,61}[A-Za-z0-9])?)*\.?$`
// +kubebuilder:validation:XValidation:rule="size(self) <= 253 || self.endsWith('.')",message="must be at most 253 characters excluding the trailing dot"
type ForwardHealthCheckDomain string

type UpstreamResolvers struct {
    // healthCheckDomain specifies the absolute name used in NS health probes
    // for the default forwarding block. A trailing dot is optional.
    // The name must contain one or more dot-separated labels. Each label must
    // have 1 to 63 ASCII letters, digits, or hyphens and must start and end
    // with a letter or digit. The name can contain at most 253 characters
    // excluding the trailing dot. When omitted, CoreDNS probes the DNS root (.).
    // +optional
    // +openshift:enable:FeatureGate=DNSForwardHealthCheckDomain
    HealthCheckDomain ForwardHealthCheckDomain `json:"healthCheckDomain,omitempty"`
}

type ForwardPlugin struct {
    // healthCheckDomain specifies the absolute name used in NS health probes
    // for this server entry's upstreams. A trailing dot is optional.
    // The name must contain one or more dot-separated labels. Each label must
    // have 1 to 63 ASCII letters, digits, or hyphens and must start and end
    // with a letter or digit. The name can contain at most 253 characters
    // excluding the trailing dot. When omitted, CoreDNS probes the DNS root (.).
    // +optional
    // +openshift:enable:FeatureGate=DNSForwardHealthCheckDomain
    HealthCheckDomain ForwardHealthCheckDomain `json:"healthCheckDomain,omitempty"`
}
```

The CRD validates a name containing one or more ASCII labels separated by
dots, with at most one terminal dot. A label contains 1 to 63 characters
drawn from letters, digits, and interior hyphens. The length excluding the
terminal dot is at most 253 characters. The length bound plus the CEL rule
allow a 254-character value only when its last character is the terminal
dot. The operator validates the same syntax and renders a lowercase absolute
name with one terminal dot. This confines the rendered Corefile argument to
a single token and makes equivalent spellings produce identical output.

| Input | Result |
| --- | --- |
| Omitted field | No `health_check` directive. CoreDNS uses `. IN NS`. |
| `Resolver-Check.corp.example` or `resolver-check.corp.example.` | The API stores the supplied spelling. The operator renders `resolver-check.corp.example.`. |
| `resolver-check` | Render the absolute single-label name `resolver-check.`. |
| `""`, `.`, `a..example`, `*.example`, or `-a.example` | Admission rejects the value. Remove the field to use the root probe. |
| Whitespace, literal Unicode, an overlong label, or a name exceeding the total-length limit | Admission rejects the value. An internationalized name can use its ASCII encoding if it satisfies the same rule. |

The API validates syntax. It does not look up the name or require an NS
record to exist, because CoreDNS uses the reply as a reachability signal.
The probe name is independent of TLS certificate identity, upstream
addresses, and forwarding zones.

#### Feature gate and CRD packaging

Enable the gate for the `SelfManaged` profile in `TechPreviewNoUpgrade` for the
initial release. The API generator produces separate schema variants when
the property differs by feature set or profile. The operator uses the gate
state reported for its payload version, including when a schema permits the
field and the runtime gate is disabled.

| Cluster and feature set | DNS schema | Operator behavior |
| --- | --- | --- |
| Standalone, `Default` | Field absent. Strict server-side validation rejects it as unknown. | Use the root probe. |
| Standalone, `TechPreviewNoUpgrade` | Field present with the validation above. | Render the custom name for each block with a value. |
| Hosted, `TechPreviewNoUpgrade` | Guest schema delivery is outside the initial 5.2 scope. | Gate remains disabled. Use the root probe. |
| `CustomNoUpgrade` | The generator can include gated fields in its broader schema. | Render a configured name only if the runtime gate is enabled. |

[OpenShift API feature-gated schemas](https://github.com/openshift/api#adding-new-fields),
[OpenShift API manifest merge](https://github.com/openshift/api#manifest-merge)

#### Release payload ownership

The payload handoff in [openshift/api#3189](https://github.com/openshift/api/pull/3189)
adds the DNS and DNSNameResolver manifests from `openshift/api` to
`payload-manifests/crds`. The paired
[operator cleanup](https://github.com/openshift/cluster-dns-operator/pull/512)
removes the copies in the DNS Operator image after verifying the replacement
CRDs on install and upgrade. The 5.2 design depends on that handoff. A copied
ungated DNS CRD from the operator could otherwise compete with the gated CRD
from the API payload.

1. Verify the baseline handoff in a built payload. DNS and DNSNameResolver
   must remain available after the operator image stops contributing its
   CRD files, with existing custom resources retained.
2. Add the field to the canonical `dnses.operator.openshift.io` CRD in
   `openshift/api/operator/v1`. Regenerate the feature-gate payload files
   first, then generate and merge the CRD schemas. The CRD merger reads
   `payload-manifests/featuregates`; stale gate files can yield a Tech
   Preview CRD with neither field even when the gated partial exists.
   The API payload script copies `0000_70_dns_00_dnses*.crd.yaml` and
   preserves the annotations used for release selection.
3. Verify a feature payload contains the API-owned variants and no
   operator-owned copy. After selection, each tested feature set installs
   one schema for `dnses.operator.openshift.io`. Check the two paths in
   discovery on both a `Default` and a `TechPreviewNoUpgrade` cluster before
   using either one in an end-to-end test.

Update the existing CRD in place. Adding the field does not change the CRD
name, resource scope, or storage version. A local-development bundle must
include the same canonical variant as its intended feature set if it is
used to test admission for these fields.
[API payload copy script](https://github.com/openshift/api/blob/release-5.2/hack/update-payload-crds.sh)

Generate the artifacts from the API repository in this order when adding
the source gate and fields:

```sh
make update-payload-featuregates
API_GROUP_VERSIONS=operator.openshift.io/v1 make update-codegen-crds
```

Compare the DNS resource schemas down to the two property paths, not
just the filename or feature-set annotation. Check the corresponding release
gate manifest enables `DNSForwardHealthCheckDomain` for the self-managed
Tech Preview profile. Both files are inputs to the payload verification.

An API generation prototype on the 5.2 branch produced these manifests
under `payload-manifests/crds`:

| Generated manifest | `healthCheckDomain` in both paths |
| --- | --- |
| `0000_70_dns_00_dnses-SelfManagedHA-TechPreviewNoUpgrade.crd.yaml` | Present with the shared validation rules |
| `0000_70_dns_00_dnses-SelfManagedHA-Default.crd.yaml` | Absent |
| `0000_70_dns_00_dnses-Hypershift-TechPreviewNoUpgrade.crd.yaml` | Absent |

These are generated artifacts. Installed-cluster tests still need to verify
that the payload selects the expected CRD and that the operator observes
the corresponding gate.

### Topology Considerations

#### Hypershift / Hosted Control Planes

The applicable paths for a hosted cluster are the DNS resource in the guest
API and forwarding from CoreDNS on guest workers. Management-plane access to
an upstream does not establish that the guest workers can reach it or receive
an answer for the probe name. The proposal leaves the `Hypershift` profile
disabled in 5.2 pending confirmation that its payload installs the matching
CRD, the operator observes the gate in the guest, and the intended
administrator can update the DNS resource. Validate all three against a
hosted test cluster before proposing enablement.

#### Standalone Clusters

The change applies on connected and disconnected clusters that use
`TechPreviewNoUpgrade`. For default forwarding with `SystemResolvConf`, the
name must be usable with the upstreams inherited by CoreDNS on every node
that serves DNS. Nodes can inherit different resolver lists. With an
explicit list, use the same addresses, ports, and policy already required by
that block. The field changes the probe name equally for IPv4 and IPv6
upstreams. Managed product availability depends on the Service Delivery
review and the provider's permissions and feature-set policy.

#### Single-node Deployments or MicroShift

Single-node OpenShift uses the same operator-managed CoreDNS configuration.
The same one-probe-in-flight behavior applies per upstream. A single DNS
pod makes startup failures more visible, so the validation and restart tests
must demonstrate that the ConfigMap can be used by a newly started process.
MicroShift has a separate packaging and configuration path outside the
proposed OpenShift 5.2 scope.

#### OpenShift Kubernetes Engine

The change uses the existing cluster DNS stack and adds no product-specific
dependency. Availability follows support for the 5.2 feature set for the
deployment.

### Implementation Details/Notes/Constraints

#### Operator reconciliation

The API server validates the requested state, the operator owns the
ConfigMap, and each CoreDNS pod reads and reloads the projected Corefile.
Upstream reachability remains runtime state in CoreDNS.

```mermaid
flowchart LR
    DNS["DNS resource"] -->|reconcile| Operator["DNS Operator"]
    Gate["FeatureGate status"] --> Operator
    Operator -->|validated Corefile| ConfigMap["dns-default ConfigMap"]
    ConfigMap -->|projection and reload| CoreDNS["CoreDNS pod"]
    CoreDNS -->|recursive NS probe after a forwarding error| Upstream["Configured upstream"]
```

The operator reads the release-aware gate through the same feature-gate
accessor it uses for `DNSNameResolver`. The managed reconciliation path
builds the desired Corefile and compares it with the current ConfigMap in
`openshift-dns`. Extend the renderer to carry the normalized probe name
through both paths. The default path constructs its own `UpstreamResolvers`
value, so preserve the field when applying the existing default policy and
`SystemResolvConf` fallback. The per-zone path uses each server's forwarding
configuration. Treat the cached DNS object as read-only and keep normalization
local to rendering.
[Feature-gate accessor usage](https://github.com/openshift/cluster-dns-operator/blob/main/pkg/operator/operator.go),
[Corefile renderer](https://github.com/openshift/cluster-dns-operator/blob/main/pkg/operator/controller/controller_dns_configmap.go)

Render `health_check 500ms domain <absolute-name>` only for blocks with a configured
value. CoreDNS requires a duration before the domain option. The constant
`500ms` preserves the present interval between probe attempts after a
failure. The duration does not set the exchange timeout or a recovery
deadline. The existing Corefile paths for `policy`, `force_tcp`,
`tls_servername`, and `tls` keep their current behavior. In particular,
plaintext TCP follows `protocolStrategy: TCP`, and DNS over TLS uses its
configured trust and server name for probes. The probe name can differ from
the TLS server name.
[CoreDNS forward configuration](https://github.com/openshift/coredns/blob/main/plugin/forward/setup.go)

Validate all configured probe names before writing the ConfigMap. If an
invalid value bypasses admission, report the field path and reason through
the existing reconciliation error path and leave the entire current
Corefile available to running pods and pods that restart. If there is no
current ConfigMap, return the error before creating one and reconcile again
after the configuration is corrected. Applying only the valid blocks would
publish a configuration that differs from the administrator's request.

When the desired Corefile changes, update `openshift-dns/dns-default` in place.
CoreDNS pods consume the projected file through the existing `reload` plugin.
Propagating the ConfigMap to all pods and reloading it are asynchronous, so
there is a period when pods can use different probe names. A field-only edit
does not require changing the DaemonSet pod template. A subsequent restart
reads the persisted Corefile. Verify both transitions in CI.
[CoreDNS reload behavior](https://github.com/openshift/coredns/blob/main/plugin/reload/README.md)

#### Probe lifecycle and failure semantics

Each proxy has at most one health check in flight. A successful probe
resets that proxy's failure count and stops its probe loop. Changing the name
does not alter the failure threshold or the forwarder's all-unhealthy
fallback behavior. Existing readiness and liveness endpoints remain
independent of this upstream health state.
[CoreDNS forwarding](https://github.com/openshift/coredns/blob/main/plugin/forward/forward.go),
[CoreDNS probe scheduling](https://github.com/openshift/coredns/blob/main/plugin/pkg/up/up.go)

#### Delivery sequence

1. Complete the API payload handoff and verify the operator copy has been
   removed before shipping a gated DNS schema.
   [NE-2978](https://redhat.atlassian.net/browse/NE-2978)
2. Merge the gate, API fields, validation tests, and generated payload
   schemas in `openshift/api`. [API story](https://redhat.atlassian.net/browse/NE-3015)
3. Vendor that API in the DNS Operator and add gated rendering and
   reconciliation tests. Test the generated Corefile with the CoreDNS
   image actually shipped in the 5.2 payload.
   [Operator story](https://redhat.atlassian.net/browse/NE-3016)
4. Run the probe and recovery tests in the 5.2 Tech Preview suite and publish
   instructions for choosing a probe name and reverting the field.
   [CI story](https://redhat.atlassian.net/browse/NE-1768),
   [Documentation story](https://redhat.atlassian.net/browse/OSDOCS-12474)

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| A syntactically valid name is dropped by one or more upstreams. | Choose a name that every upstream can answer from the DNS pods' network. Keep removal a single-field operation. Verify failover and recovery in the cluster test. |
| Invalid input reaches the operator and could break CoreDNS on reload or startup. | Admit only DNS-label syntax and render only normalized names. Return an error before updating the shared ConfigMap if validation fails. |
| The payload advertises a field the operator will ignore, or omits a field the operator is ready to use. | Ship generated CRD variants with the matching gate registration, and verify both feature sets on installed clusters. |
| Different blocks share an upstream address. Metrics for that address can combine probe failures for different names. | Diagnose using the affected Corefile block, DNS instance, and upstream observations. Keep names out of metric labels. |
| The selected name exposes private naming information to an external upstream in the list. | Treat probe names as visible to all upstreams in the affected block, and document this when choosing the name. |

### Drawbacks

Administrators must keep the probe name usable as upstream resolvers or their
policies change. Adding the same field to the two existing types requires
keeping the schema rules, rendering, and examples consistent. The gate also
introduces multiple DNS CRD artifacts where the operator currently ships one.

## Alternatives (Not Implemented)

- Ask administrators to allow root queries on their resolvers. This depends
  on upstream policies that the cluster administrator may be unable to change.
- Expose the setting only for default forwarding. That leaves private zones
  with different upstreams tied to the root probe.
- Inherit the default block's name in every per-zone forwarder. This saves a
  field assignment, but a default-block edit could immediately affect
  unrelated forwarding zones or send the name to a different set of
  resolvers.
- Expose a structured set of health-check knobs. A single optional field fits the
  agreed scope and avoids committing to new defaults or failure semantics for
  interval, timeout, recursion, and response codes.
- Change CoreDNS to infer the probe name from the forwarded query or zone.
  The default block has no private zone to use. Forwarded query names also
  vary by request and could be inappropriate to repeat as probes.
- Continue editing the Corefile in `Unmanaged` mode. This takes the cluster's
  DNS configuration outside the operator's management.

## Open Questions

- Confirm with DNS and API reviewers the proposed field and gate names and
  the literal validation contract above.
- Confirm with Service Delivery whether ROSA Classic, ROSA HCP, OSD, and ARO
  can offer the feature. For each proposed service, confirm who can write the
  DNS resource, whether the service can run this feature set, and who owns
  validation of resolver reachability from the cluster.

## Test Plan

### API and payload verification

The generation prototype exercised each emitted Tech Preview property
with the Kubernetes OpenAPI and CEL validators. Both fields accepted
valid dotted and undotted names at the length boundaries and rejected the
empty value, root, malformed labels, and overlong names. The API and payload
tests below cover full resource requests and release selection.

- Add create and update cases for both paths in the DNS API test suite. Cover
  omitted fields, removal, mixed case, single-label names, a terminal dot,
  and the 63-character label and 253-character name boundaries. Reject an
  explicit empty value, root, invalid label syntax, and a name one character
  beyond each limit. Verify the CRD preserves the submitted valid spelling.
- Test the actual installed schema in the `Default` and
  `TechPreviewNoUpgrade` payloads. With the gate enabled, both fields should
  appear in discovery and survive a read after a write. With the default
  feature set, strict validation should flag either path as unknown. Existing
  DNS specs must still round-trip in both payloads.

### Operator verification

- Extend the Corefile tests with default-only, per-zone-only, and combined
  configuration, including two server entries with different names and a
  server entry that covers multiple zones. Check that only the appropriate
  `forward` stanzas gain the directive. Test implicit `SystemResolvConf`,
  explicit addresses, and gate-disabled rendering with a field supplied.
- Check the full Corefile for equal output when the feature is unused.
  Exercise equivalent spellings, repeated reconciliation, removal of one
  field while the other is present, and invalid input after a valid
  configuration. Verify that invalid input does not update the ConfigMap.
- Test with cleartext UDP, forced TCP, and DNS over TLS. Extend the existing
  forwarding and TLS test fixtures where appropriate. For TLS, use different
  values for the TLS server name and the probe QNAME and verify that the
  connection still validates the expected certificate.
  [Existing DNS forwarding tests](https://github.com/openshift/cluster-dns-operator/blob/main/test/e2e/operator_test.go)

### Cluster reproduction and recovery

Run a serial test because it updates the singleton DNS resource. Configure two
test upstreams with `Sequential` policy and distinct answers that identify the
serving resolver. The preferred upstream can selectively drop an uncached
trigger query, drop `. IN NS`, and answer ordinary internal lookups. It can
also answer a chosen private `IN NS` question and record the questions it
receives. Keep the backup healthy. Use queries with unique names and observe
one CoreDNS instance so that caches and replica selection cannot hide which
upstream answered.

For example, borrow the addresses below for returned DNS records. The
resolver endpoints themselves are the fixture's cluster-reachable addresses.
The fixture exposes counts for each QNAME and QTYPE and can change responses
without changing the DNS resource or restarting CoreDNS.

| Input | Preferred resolver | Backup resolver |
| --- | --- | --- |
| Fresh `<nonce>.apps.test.example. IN A` | Return `192.0.2.10`. | Return `192.0.2.20`. |
| One-shot `trigger-<nonce>.apps.test.example. IN A` | Drop this application exchange to start a probe. | Return `192.0.2.20`. |
| `. IN NS` | Drop and count the probe. | Reply to the probe. |
| `probe.apps.test.example. IN NS` | Reply to the probe and record flags and transport. | Reply to the probe. |

1. With the field omitted, verify a fresh application lookup returns
   `192.0.2.10`. Send the one-shot trigger and wait until the preferred
   upstream has received enough unanswered root probes to cross CoreDNS's
   existing failure threshold. A fresh application lookup then returns
   `192.0.2.20`, and the preferred upstream sees no request for that query.
   Confirm it still answers an application lookup addressed directly to it.
2. Configure the custom name and wait for the selected CoreDNS instance to
   apply it. Induce another forwarding error and verify that the preferred
   upstream receives the exact configured `IN NS` question with recursion
   desired. Confirm that it recovers and resumes answering uncached queries.
   Require evidence of that probe after the trigger and before asserting the
   answer `192.0.2.10`. Reloading alone can reset upstream state.
3. Make the preferred upstream unavailable for both probes and queries.
   Verify failover to the backup. Restore the preferred upstream without
   changing the DNS resource. Verify that a successful custom probe lets
   it resume serving queries.
4. Repeat for the other API path, with a second block configured to use
   another probe name or the default root name. Confirm that changing or
   removing one field affects only that block and that service discovery
   still resolves `kubernetes.default.svc` through CoreDNS.
5. Exercise live reload and restart using the generated ConfigMap. Restore
   the original DNS spec and wait for reconciliation before tearing down the
   upstream fixtures.

Check observed queries and failover with bounded waits. Run the feature scenario
in the existing 5.2 `e2e-aws-ovn-techpreview` job or an equivalent Tech Preview
suite that runs the serial test, and retain the default-path check in
default-feature-set CI. Confirm the new test runs with the configured gate
instead of passing through an unintended skip.
[5.2 DNS Operator CI configuration](https://github.com/openshift/release/blob/master/ci-operator/config/openshift/cluster-dns-operator/openshift-cluster-dns-operator-release-5.2.yaml),
[QE story](https://redhat.atlassian.net/browse/NE-1767)

## Graduation Criteria

### Dev Preview -> Tech Preview

Target OpenShift 5.2 as the first publication in `TechPreviewNoUpgrade`.
Before delivery, obtain DNS and API approval for this proposal and the
field contract. Verify the packaged CRD and operator agree in both the
Tech Preview and default payloads. Require a passing cluster run that observes
the configured probe at the upstream and shows failover, recovery, and field
removal. Publish examples for both API paths with troubleshooting and the
feature set's upgrade limitations.

### Tech Preview -> GA

Use Tech Preview results to confirm that administrators at affected sites
can keep DNS managed and recover from an unsuitable probe name. Confirm the
final API contract, platform scope, and steady-state CI coverage. Tag QE
cases with `[OCPFeatureGate:DNSForwardHealthCheckDomain]` and meet the OpenShift
feature-gate promotion criteria before enabling the gate by default. Cover
default forwarding, per-zone isolation, update and removal, upstream
recovery, and DNS over TLS in those cases. Demonstrate the supported update
path on an upgradeable configuration and resolve the skew cases below.
Track default enablement in a separate release decision after 5.2.
[OpenShift feature-gate promotion criteria](https://github.com/openshift/api/blob/release-5.2/README.md#defining-featuregate-e2e-tests)

### Removing a deprecated feature

This proposal introduces fields and has no deprecated feature to remove.

## Upgrade / Downgrade Strategy

Enabling `TechPreviewNoUpgrade` is irreversible and prevents cluster upgrades.
The 5.2 workflow targets a Tech Preview cluster and provides operational
rollback by removing the field from the DNS resource. This restores the root
probe in the affected block once CoreDNS reloads. A cluster with the default
feature set takes no action on upgrade to preserve existing DNS behavior.
[Feature set API contract](https://github.com/openshift/api/blob/master/config/v1/types_feature.go)

Before GA, verify an ordinary upgrade with the field absent, and the
configurable feature once the destination schema and operator are both ready.
An older schema may reject or prune the new field, and an older operator
cannot render it. A supported rollback to an operator without this field may
require removing the field first and reapplying it after returning to a
supporting release. Document and test that path before GA.

## Version Skew Strategy

The desired state spans the schema that stores the DNS resource, the operator
that generates the Corefile, and the operand that parses the directive.
Ship all three in the 5.2 payload. Review the following combinations before
publishing an upgradeable release.

| Combination | Expected behavior or release constraint |
| --- | --- |
| New schema and older operator | The API may store the field, but the older operator renders the root probe. Verify that reconciliation leaves existing DNS service available and that the supported workflow waits for the new operator before relying on the field. |
| New operator and older schema | Existing objects use the root probe. The new operator tolerates omission. The field cannot be relied on until the new schema is installed. |
| New Corefile and mixed CoreDNS replicas | Verify every operand version allowed by the rollout accepts the directive before permitting a configured name in a mixed-version deployment. During an ordinary ConfigMap reload on 5.2, replicas may temporarily probe different names. |

## Operational Aspects of API Extensions

The API extends the existing cluster-scoped DNS resource and uses structural
schema validation in the API server. The same DNS resource permissions apply.
An invalid request rejected at admission has no forwarding side effects.
A valid name that the network does not answer can still affect queries that
reach the configured forward block. Diagnose the API write, Corefile
publication, and upstream DNS exchange separately.

Existing forwarding metrics include
`coredns_proxy_healthcheck_failures_total{proxy_name="forward",to="..."}` and
`coredns_forward_healthcheck_broken_total`. The first counts failed checks
by upstream and the second counts all-unhealthy selection events. Neither
reports the probe name. Compare forwarding errors and latency for affected
lookups and check reload logs for the DNS instances involved. Pod liveness
and readiness report CoreDNS process health, which can look healthy during
an upstream forwarding incident. DNS QE verifies the upstream observations,
reload, and default-configuration behavior in release CI.
[CoreDNS probe metrics](https://github.com/openshift/coredns/blob/main/plugin/pkg/proxy/metrics.go),
[CoreDNS forward metrics](https://github.com/openshift/coredns/blob/main/plugin/forward/metrics.go)

## Support Procedures

1. Check `oc describe featuregate cluster` and the DNS API schema.
   With `oc explain --api-version=operator.openshift.io/v1`, inspect
   `dns.spec.upstreamResolvers.healthCheckDomain` and
   `dns.spec.servers.forwardPlugin.healthCheckDomain`. A missing field or an
   unknown-field validation error points to the feature set or payload schema.
2. Compare `oc get dns.operator.openshift.io default -o yaml` with the
   affected `forward` stanza from
   `oc -n openshift-dns get configmap dns-default -o jsonpath='{.data.Corefile}'`.
   If the API value is present and the ConfigMap did not update, check the
   `dns-operator` deployment's logs for reconciliation errors and confirm the
   operator is in `Managed` mode. If the ConfigMap is correct, check reload
   logs on the affected DNS pods.
3. Test a recursive `IN NS` query for the configured name against each
   upstream from the CoreDNS network path, using its configured UDP, TCP,
   or TLS transport and certificate settings. For system upstreams, inspect
   the resolver list on the affected pods. Use a separate application
   lookup to verify that the resolver serves the names the workload needs.
4. If the probe name is unsuitable, edit the DNS resource to choose a name
   reachable from those pods or remove the relevant field. Verify the new
   Corefile and recovery on affected pods. Escalate reconciliation or
   forwarding issues to Network Ingress and DNS with the affected server
   block, endpoint and probe observations, and relevant logs and metrics.
