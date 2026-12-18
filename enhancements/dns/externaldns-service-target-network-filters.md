---
title: externaldns-service-target-network-filters
authors:
  - "@bentito"
reviewers:
  - "@Miciah" # DNS records and Service source behavior
approvers:
  - "@gcs278" # ExternalDNS Operator
api-approvers:
  - "@JoelSpeed" # Requested for API review. Assignment is pending.
creation-date: 2026-12-15
last-updated: 2026-12-18
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/NE-1860
  - https://redhat.atlassian.net/browse/OCPSTRAT-1724
see-also:
  - "/enhancements/dns/externaldns-operator.md"
---

# Filter the IP targets that ExternalDNS publishes for Services

## Summary

Add two optional CIDR lists to the Service source options in the ExternalDNS custom resource.
Administrators can use these lists to select which discovered IPv4 and IPv6 targets the operand publishes.
This proposal requests API review of the field names and their placement under `spec.source.service` in both served versions.

## Motivation

A Service can expose addresses from multiple networks while its DNS consumers can reach only one of them.
For example, an administrator using a headless Service may want to publish only addresses on a secondary network.
Filtering operates on the addresses the Service source already discovers. The secondary address must first appear among those targets.

### User Stories

- As a cluster administrator, I want a Service hostname to resolve to addresses in the CIDRs reachable by my clients.
- As an operator developer, I want to exercise the same resource on a standalone Kubernetes cluster such as Kind.

### Goals

- Express include and exclude networks as typed configuration for the Service source.
- Validate IPv4 and IPv6 CIDRs and identify a malformed entry by field and index.
- Make the preview explicit on OpenShift and standalone Kubernetes.

### Non-Goals

Route target filtering, secondary-network address discovery, and a general-purpose operand argument API are outside the scope of this proposal.

## Proposal

### Workflow Description

On OpenShift, the administrator uses an operator and operand that provide the preview on a cluster with
`ExternalDNSTargetNetFilter` enabled in `TechPreviewNoUpgrade`. On standalone Kubernetes, a developer opts in
with one documented `kubectl apply -k` command. The development overlay installs the preview schema, enables the
corresponding admission and reconciliation behavior, and selects the release-qualified operand by default.
A Kind developer can also select a locally built operand by immutable digest in the overlay. Once that build
passes qualification against the disposable DNS provider, the operator deploys it with the Service filters.
On OpenShift the cluster feature gate controls access.

The following fragment would publish targets within `192.0.2.0/24` except for addresses in its upper half.

```yaml
spec:
  source:
    type: Service
    service:
      serviceType:
        - ClusterIP
      targetNetFilter:
        - 192.0.2.0/24
      excludeTargetNet:
        - 192.0.2.128/25
```

### API Extensions

Extend `ExternalDNSServiceSourceOptions` in `externaldns.olm.openshift.io/v1alpha1` and `v1beta1`.
Each field is an optional JSON array of IPv4 or IPv6 CIDR strings.

| Field | Meaning |
| --- | --- |
| `spec.source.service.targetNetFilter` | When populated, retain an address only if at least one entry contains it. |
| `spec.source.service.excludeTargetNet` | Remove addresses that match any entry, including addresses that passed the include filter. |

Omitting a list or supplying an empty list emits no flag for that list. If both lists are empty, filtering is inactive.
Admission rejects malformed entries anywhere in either list. The field path follows the existing `serviceType` option
and associates the choice with the source that can use it. On create or update, if `spec.source.type` is `OpenShiftRoute`,
admission rejects each non-empty Service filter and reports its full field path. If both lists contain entries,
the response identifies both fields. Empty or omitted lists do not trigger this rule.

### Topology Considerations

#### Hypershift / Hosted Control Planes

The inputs are the Service targets visible to the operator-managed operand. Verify the source of the guest cluster's feature state before advertising the preview for hosted control planes.

#### Standalone Clusters

Ordinary Kubernetes installations start with the preview disabled. For a local build on Kind, make the image
available to the nodes by digest and apply the standalone Kustomize overlay for the test instance. The overlay
runs a qualification Job against a disposable provider with credentials scoped to its test zone. Before the
operator starts the managed writer, the Job exercises the candidate image and checks the provider records for
A and AAAA filtering, non-address record preservation, and cleanup of owned records.

Only in this explicitly enabled standalone installation may the operator use a successful result from the
overlay's qualification Job. The result must match the candidate digest, node platform, and the test instance's
provider and zone. The operator pins that digest in the operand Deployment and uses the scoped test credentials.
A changed digest, platform, or provider scope requires a matching qualification run. An absent or failed result
holds the candidate back and is reported in the test instance's status.

#### Single-node Deployments or MicroShift

Filtering depends on the addresses discovered for a Service and is independent of node count. The preview test matrix and applicable operator distributions need confirmation before release.

#### OpenShift Kubernetes Engine

Confirm operator availability and feature-gate behavior for this distribution as part of defining the release test matrix.

### Implementation Details/Notes/Constraints

The Service filtering work depends on completion of the ExternalDNS operand rebase targeted for OpenShift 5.2
and publication of the rebased image for the operator to consume. The rebase must preserve non-address records
when CIDR filters are active. Record the downstream source revision, image pullspec by digest, and passing
record-type tests on the rebase epic. [Operand rebase (NE-2830)](https://redhat.atlassian.net/browse/NE-2830)

Emit one `--target-net-filter=<CIDR>` or `--exclude-target-net=<CIDR>` argument per configured entry for a Service
source. The controller should regenerate the Deployment arguments on each configuration change, including clearing a list.
The operand filters A and AAAA endpoints. If every target is removed, it omits that endpoint from its desired records.
Non-address endpoints, including a Service whose target is a hostname, must pass through the filter.

The operator uses the `sync` policy and TXT registry. If no desired address remains for a DNS name and record type,
the operand deletes the existing record it owns on successful provider reconciliation. A and AAAA records are
reconciled independently. Records owned by another ExternalDNS instance retain their targets.
DNS resolvers can continue serving a cached answer until its TTL expires.

### Risks and Mitigations

An operand that skips malformed include values can broaden DNS publication. Validate before reconciliation.

Admission saves a valid request to add or tighten filters. The operator applies it asynchronously. During handover,
the old writer can still publish a newly excluded address, and a provider request already in flight can still
take effect. Treat the requested generation as pending during this interval, including when status still describes
an earlier generation.

On reconciliation, keep the existing writer only if its verified image and effective filters respect the new
restriction, including for addresses discovered later. A temporary feature-gate read failure leaves such a writer
running while the operator retries. Otherwise stop the old writer from submitting changes, even if a compatible
replacement is already available. Keep the generation pending until any earlier requests that could publish
excluded addresses have settled or can no longer take effect. If their outcome is unknown, report that reason.

Report the generation as applied when that boundary has been reached and a verified writer is enforcing the
requested filters. If the boundary has been reached and the instance has stopped all writes because no compatible
writer is available, report it as paused. Other instances continue operating. Resume automatically once a
qualified writer can enforce the request. Records already at the provider can remain until a subsequent successful
reconciliation or another provider change.

### Drawbacks

Maintainers must keep two served schemas, admission, and deployment argument generation aligned across OpenShift and standalone Kubernetes.

## Alternatives (Not Implemented)

The original API story placed the lists directly on `spec.source`. That placement could suit a future feature for all
sources that produce address records. It would also let a Route configuration express filters even though the preview is scoped to Services.
A Route normally targets its router hostname and can also carry an explicit IP target annotation.

## Open Questions

- How will OLM install and update the gate-specific CRD schema on Default and TechPreviewNoUpgrade clusters?
- Which operator catalog build will first consume the verified image from NE-2830?

## Test Plan

Test both served versions with valid IPv4 and IPv6 ranges, a mixed list containing a malformed entry, and empty lists.
On an OpenShiftRoute source, test each misplaced filter separately and together, checking the full field paths on create and update.
Exercise include-only, exclude-only, overlapping ranges, and changing or clearing the lists on an existing Deployment.
On Kind and OpenShift, use a Service with known targets and observe the DNS answers. Cover a headless Service.
Verify that a Service with a hostname target and a Route with a CNAME continue to publish correctly.

Against the published NE-2830 image, publish a Service address record and establish a second record with a different
TXT owner ID in the same managed zone, within the first instance's scope. Verify both records exist before changing
the filters. Exclude the last desired address for the first name and record type, then poll provider state or
authoritative DNS until the owned record disappears. Verify the other owner's record still has its original targets.
Exercise both A and AAAA records and record the operand image digest with the result.

Install the candidate bundle and run the preview tests for each platform to be qualified. Record the bundle digest,
the operand digest selected by the bundle, the platform tested, and the passing CI run. Exercise a digest-preserving
mirror and a different image selected through `RELATED_IMAGE_EXTERNAL_DNS`. Verify that the mirror can publish
filtered records and that the unqualified replacement makes no provider writes for the filtered instance.

On Kind, qualify a local digest through the overlay, apply a Service filter, and verify the operator-managed
Deployment uses the pinned digest and expected arguments. Check the allowed and excluded targets at the test
provider. Repeat with a failed Job, a changed digest, and a different provider scope. In each case verify the
operator withholds the unqualified replacement. Verify the OpenShift installation ignores a standalone Job
result for the same image, including when the cluster feature gate cannot be read.

Start with an operand enforcing the requested filters. Interrupt feature-gate reads and verify that it can still
publish an allowed Service address. Use a controlled provider to hold an old writer's request for an address the
next generation excludes. Tighten the filter and verify admission succeeds while the request is outstanding.
Verify that status identifies the new generation as pending while the old request can still take effect. Let the
request complete. With a qualified replacement, verify the new generation becomes applied only when the verified
writer is enforcing it and the old writer and its outstanding requests can no longer publish an excluded address.

Repeat with no compatible replacement, covering both a known broader writer and one whose filters cannot be
verified. Once the instance reports paused, introduce a newly excluded address and verify it never reaches the
provider. An existing owned record can remain during the pause and another instance can still publish. Restore
the compatible configuration and verify automatic recovery, publication of allowed targets, and reconciliation of
the stale owned record. Cover replacement Pods, an operator restart, and an incompatible operand image override.

## Graduation Criteria

### Dev Preview -> Tech Preview

Complete API review. Verify Default and preview admission, the development overlay, and the full operator-to-operand path
against the selected operand build, including deletion of the owned record and preservation of the other owner's record.
Document prerequisites, unsupported configurations, and all-targets-filtered behavior.

### Tech Preview -> GA

Review test results, upgrade and operand compatibility, user feedback, diagnostics, and product documentation with Network Edge, QE and release owners before proposing promotion to Default.

### Removing a deprecated feature

Consider removal of the preview gate separately after promotion and after supported versions agree on its behavior.

## Upgrade / Downgrade Strategy

Existing resources omit the new fields. Test an existing resource before and after a catalog upgrade, and test preserving
configured lists across served API versions. Before enabling the preview, define the supported catalog and operand upgrade order
and how to diagnose a downgrade to a version unable to honor the filters.

## Version Skew Strategy

For OpenShift 5.2, qualify the operator and operand together in the release bundle. Before enabling the preview
in the catalog and the standalone overlay, preview CI must demonstrate that the selected operand filters A and
AAAA records and preserves non-address records. The bundle's release metadata identifies the tested operand
by digest and platform. For a multi-architecture image, record how the image index maps to the tested platform manifest.

On OpenShift, before passing filter arguments or allowing an operand to write for a filtered instance, the
operator must verify the effective image against that release-owned identity. Changing `RELATED_IMAGE_EXTERNAL_DNS`
must not change the expected identity used for this check. The same qualified content can be pulled from a mirror.
A different production operand, including a hotfix, requires a newly tested bundle, which can reuse the operator
binary. Until qualification succeeds, apply the per-instance handover or pause behavior in Risks and Mitigations.
The standalone Job result authorizes only the opted-in standalone test instance. An OpenShift installation
always requires bundle qualification, including during feature-gate read failures.

## Operational Aspects of API Extensions

Validation is local to each ExternalDNS request and examines the two lists. The operator must distinguish invalid input,
unavailable feature state, and an incompatible operand. An unavailable admission webhook can prevent updates to ExternalDNS resources.

Report the requested and last fully applied generations, the reason a change is pending, and whether the affected
writer is still active. A verified writer with stricter filters can keep operating while the requested generation
is pending. Apply the same checks across restarts and Pod replacement. Report cleanup of authoritative records
separately from enforcement of new writes. Resolvers can still serve cached answers after provider cleanup.

## Support Procedures

Check the source type, selected Service types, and the addresses discovered for the Service. Inspect the stored ExternalDNS
resource, the managed Deployment arguments, and its operand image. Compare the surviving targets with provider records and DNS answers.
For a headless Service, verify that the expected address is available to the source before investigating CIDR matching.
