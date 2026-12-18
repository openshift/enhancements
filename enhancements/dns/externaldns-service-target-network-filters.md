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
- As an SRE investigating a missing DNS answer, I want to tell whether the source discovered the address,
  the requested filter excluded it, or a provider change is outstanding, so I can recover the record safely.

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

#### Schema delivery and stored resources

On a fresh Default installation the two fields must be absent from the served schemas and OpenAPI. On a preview
installation both versions must expose them. Today the OLM bundle contains one ExternalDNS CRD with both versions.
A feature-gate marker can generate schema variants. CVO selects manifests in the release payload. The current
OLM bundle has no equivalent selector when the cluster gate changes. An administrator selecting a catalog
channel is a separate action. [CVO manifest selection](https://github.com/openshift/cluster-version-operator/pull/1273)
and [ExternalDNS bundle](https://github.com/openshift/external-dns-operator/tree/75086d5481d5e25d14455a3f6cc99d91496be1a5/bundle/manifests)

API and OLM reviewers must agree on a single owner for the installed CRD and a delivery mechanism before this
proposal becomes implementable. NE-3033 owns a disposable two-version CRD and bundle prototype. Capture the
installed CRD and OpenAPI on fresh installs in both modes, after a Default cluster enables the gate without
changing its Subscription, and after upgrading the catalog bundle with populated filters. A schema visible on
Default with gate-aware admission would change the proposed API contract and requires a separate decision.
[Schema delivery proof](https://redhat.atlassian.net/browse/NE-3033)

OpenShift's supported feature-set transition is one-way. Bundle rollback, reinstall, and restore can still
put an existing filtered CR beside an incompatible schema or a disabled gate. A narrower schema can prune a
stored restriction on a later read/write round trip. The proposed recovery contract requires a compatible
schema before restoring CRs and blocks a schema change that would lose populated fields. Test unrelated edits
and round trips through both served versions. Never infer an administrator's intent to clear a filter from a
field that disappeared during conversion or restore.
[OpenShift feature sets](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/nodes/working-with-clusters)
and [Kubernetes field pruning](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#field-pruning)

If the gate is confirmed disabled while populated fields are still present, the proposed policy preserves the
values, rejects a new or changed non-empty restriction, and allows unrelated updates and an intentional clear
of both lists. Stop further writes for the affected CR and account for outstanding requests before reporting a
pause. Resume after the gate and a qualified writer are available, or reconcile an explicit clear through the
normal handover. Unfiltered CRs continue operating. A temporary failure to read the gate follows the distinct
verified-writer rule in Risks and Mitigations.

### Topology Considerations

#### Hypershift / Hosted Control Planes

The External DNS Operator has deployed operands on hosted control planes since its 1.3.0 HCP fix.
The administrator configures the hosted cluster's feature set on its `HostedCluster`. The EDO instance
must use the resolved feature state and Service targets of that guest. A hosting cluster's gate cannot
authorize guest writes. An HCP qualification run must exercise that split with the guest's installed bundle.
[Operator release notes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html-single/networking_operators/networking_operators)
and [hosted cluster feature gates](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/hosted_control_planes/hcp-using-feature-gates)

#### Standalone Clusters

The baseline product qualification target is a standalone OpenShift cluster using the catalog bundle and
cluster feature gate. Each advertised platform and topology needs release evidence in NE-1863. Kind is a
development target. Ordinary Kubernetes installations start with the preview disabled. For a local build on Kind, make the image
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

On single-node OpenShift, the same operator and operand process the same Service targets. Filtering adds
no per-node workload. Eviction or reboot can interrupt the sole writer, so a single-node qualification run
must cover restart with an outstanding change. No such 5.2 run is recorded.

MicroShift offers optional OLM and requires users to supply catalogs. No supported 5.2 EDO bundle and
feature-gate delivery path for MicroShift has been identified. The Kind overlay supplies no product
qualification for MicroShift. [MicroShift Operator installation](https://docs.redhat.com/en/documentation/red_hat_build_of_microshift/4.21/html/running_applications/operators)

#### OpenShift Kubernetes Engine

The filter itself needs the Service API. Product delivery also requires the External DNS Operator catalog
bundle, a resolved cluster gate and qualified operand. No OKE-specific bundle qualification is recorded.
Product and QE own confirmation of the advertised 5.2 matrix against the passing runs.
[Preview qualification](https://redhat.atlassian.net/browse/NE-1863)

### Implementation Details/Notes/Constraints

The Service filtering work depends on completion of the ExternalDNS operand rebase targeted for OpenShift 5.2
and publication of the rebased image for the operator to consume. The pinned upstream source is
`v0.24.0` at `c40894ac060e0920b2b49035df18005954f83a7a`, which includes the A/AAAA guard from upstream #6366.
The downstream image must demonstrate that it preserves non-address records
when CIDR filters are active. Record the downstream source revision, image pullspec by digest, and passing
record-type tests on the rebase epic. [Operand rebase (NE-2830)](https://redhat.atlassian.net/browse/NE-2830)
and [upstream record-type check](https://github.com/kubernetes-sigs/external-dns/blob/c40894ac060e0920b2b49035df18005954f83a7a/source/wrappers/targetfiltersource.go#L55-L61)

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

A writer can terminate after submitting a provider operation and before recording its result. A Pod exit,
a timeout, and one read of the expected DNS value all leave open the possibility of a delayed commit. Preserve
this uncertainty across controller restart. The affected instance can remain pending indefinitely if the
provider cannot establish whether an earlier change can still commit. Advance only on provider evidence
that covers all outstanding changes, such as terminal change IDs or a documented ordering guarantee. Then
read back the owned records and resume scoped reconciliation. Provider-specific evidence and how the operand
exposes it to the operator are qualification requirements for any provider advertised for this preview.

### Drawbacks

- Maintainers must align the two served schemas, bundle upgrades, admission, and argument generation. A webhook
  outage can interrupt otherwise valid writes to ExternalDNS resources.
- A valid but overly narrow CIDR can remove every desired address. Under `sync`, the next successful reconciliation
  deletes the owned record. Readers may discover the error only after their cached answer expires.
- Filter semantics depend on the operand revision. Each offered image and platform needs qualification.
  A provider that cannot settle a lost acknowledgement can leave the affected writer unavailable.

## Alternatives (Not Implemented)

The original API story placed the lists directly on `spec.source`. That placement could suit a future feature for all
sources that produce address records. It would also let a Route configuration express filters even though the preview is scoped to Services.
A Route normally targets its router hostname and can also carry an explicit IP target annotation.

## Open Questions

- Which schema owner and installation/update path do the API and OLM reviewers accept after the NE-3033 prototype?
- Which release bundle, providers and topologies have evidence for both the record-type behavior and recovery
  from an uncertain provider write? NE-2830 and NE-1863 track the build and qualification results.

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

Terminate the operand after a controlled provider has accepted a write but before replying. Restart the operator.
Run once with a delayed commit and once with a rejected write. Withhold the final outcome and verify the requested
generation remains unknown, the last applied generation does not advance, and another instance still reconciles.
Release the terminal result, check TXT ownership and authoritative records, then verify recovery and cleanup.
Repeat the schema installation, gate-transition, catalog upgrade and restore cases in Schema delivery and
stored resources, including an unrelated edit and an intentional clear of a previously populated CR.

## Graduation Criteria

### Dev Preview -> Tech Preview

Complete API review. Verify Default and preview admission, the development overlay, and the full operator-to-operand path
against the selected operand build, including deletion of the owned record and preservation of the other owner's record.
Document prerequisites, unsupported configurations, and all-targets-filtered behavior.

### Tech Preview -> GA

Proposed for Product and QE review: require all mandatory cases to pass with zero skips on each advertised
platform and topology, including upgrade, lost provider acknowledgement, CNAME preservation and record ownership.
Run the suite daily for seven consecutive days with no incorrect publication or cross-owner deletion.
Obtain one documented customer or field-team validation of the headless Service reachability use case,
including the addresses discovered before filtering. Network Edge and QE review the results and outstanding
defects with Product before requesting promotion to Default.

### Removing a deprecated feature

Consider removal of the preview gate separately after promotion and after supported versions agree on its behavior.

## Upgrade / Downgrade Strategy

Existing operator-managed CRs without filters continue to emit neither flag. A deployment that already supplied
an include filter to an older operand by another means can start publishing hostname targets, including CNAMEs,
when it upgrades to the guarded image. Inventory those deployments, compare desired names and TXT ownership in
a test zone before rollout, and check authoritative answers afterwards. The proposed API rejects filters on
Routes and emits no filter flags for Route writers.

Install the compatible CRD and qualified bundle before enabling filtered writes. Retain a compatible schema and
writer when recovering a filtered CR. Block an incompatible rollback while populated filters remain. If the
administrator intends to remove the restriction, clear it explicitly using a compatible version, verify the
applied generation and check the resulting DNS records before proceeding.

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

Both served versions already expose `status.conditions` and `status.observedGeneration`. The latter records
controller observation. The following status additions are proposed for API review. On a CR that uses or
explicitly clears filters, each condition's `observedGeneration` identifies the request it assesses. A
condition for an older generation leaves the current request pending. The optional
`status.lastAppliedFilterGeneration` advances only when a writer enforces the requested configuration,
including a verified explicit clear. Leave it unset until the first such generation.

| Condition | Status and reason | Operator observation |
| --- | --- | --- |
| `TargetFiltersApplied` | True / `AsExpected` or `FiltersCleared` | A verified writer enforces this generation and older conflicting writes are settled. |
| `TargetFiltersApplied` | False / `HandoverPending` | The operator is switching writers or awaiting a known operation. |
| `TargetFiltersApplied` | False / `WritesPaused` or `FeatureGateDisabled` | All writes for this CR have stopped at the provider boundary. The message explains the missing qualification or the confirmed disabled gate. |
| `TargetFiltersApplied` | Unknown / `ProviderWriteUnknown` | An earlier conflicting operation might still commit. |
| `TargetFiltersApplied` | Unknown / `FeatureGateUnknown` | The gate read failed and enforcement of this generation cannot be established. A verified safe writer may continue. |
| `TargetFilterRecordsReconciled` | Unknown / `ReconciliationPending` or `ProviderWriteUnknown` | The outcome for the owned records has yet to be confirmed. |
| `TargetFilterRecordsReconciled` | True / `ProviderConfirmed` | Successful scoped reconciliation and provider readback confirm the desired owned records for this generation. |

On each transition, identify the writer as active, stopping, or stopped in the condition message. Emit an
event and a structured log with CR name/UID, requested and applied generations, gate state, writer state,
effective image digest, and reason. Include the provider change ID when available. Exclude credentials.
Expose an aggregate count of instances by bounded condition/reason through the existing operator metrics
ServiceMonitor. Support can use a sustained `ProviderWriteUnknown` count as a warning and identify the
affected instance from its condition. Review the alert interval with QE against observed provider latency.

## Support Procedures

1. Run `oc get externaldns <name> -o yaml`. Compare `metadata.generation` with both condition generations
   and the last applied generation. Inspect events with `oc describe externaldns <name>`.
2. Check the selected Service types, Service ingress or headless endpoint addresses seen by this operand, and
   include/exclude lists. A secondary-network address must actually appear in the discovered targets. Apply
   exclusion last when determining whether the suspect address survives.
3. Inspect the managed Deployment args and running image digest. Compare the digest and platform with the
   qualified bundle. Check operator events/logs and operand logs for the same instance and transition.
4. Check the DNS name, record type, zone and TXT owner at the provider. Compare provider audit/change state
   and the authoritative answer with the recursive answer and TTL. If the last address was intentionally
   filtered and the change has succeeded, disappearance of the owned record is expected.
5. For a suspected incorrect deletion, capture those observations before changing filters. Network Edge
   triages operator, admission and operand behavior. If a write is unresolved, involve the DNS provider
   owner with its change ID and timestamps. Recover through a qualified writer after the outstanding change
   has a known outcome. Correct a mistaken CIDR and confirm both conditions for the new generation.
