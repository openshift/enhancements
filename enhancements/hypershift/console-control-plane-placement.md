---
title: console-control-plane-placement
authors:
  - patjlm
reviewers: # console-operator and console team reviewers still to be confirmed; hypershift reviewers from enhancements/hypershift/OWNERS
  - enxebre # hypershift: control plane operator, CVO payload handling
  - csrwng # hypershift: control-plane operator component shape
  - sjenning # hypershift: private router, external-dns, scheduling/podspec framework
approvers: # This should be a single approver. The role of the approver is to raise important questions, ensure the enhancement receives reviews from all applicable areas/SMEs, and determine when consensus is achieved such that the EP can move forward to implementation.  Having multiple approvers makes it difficult to determine who is responsible for the actual approval. Team leads and staff engineers often make good approvers.
  - sjenning
api-approvers: # spec.console is a HostedCluster/HostedControlPlane CRD change (hypershift repo), following the precedent of enhancements/hypershift/support-disabling-image-registry-via-capability.md
  - deads2k
  - sjenning
creation-date: 2026-12-02
last-updated: 2026-12-05
status: provisional
tracking-link: # link to the tracking ticket (for example, Jira Feature or Epic ticket) that corresponds to this enhancement
  - https://issues.redhat.com/browse/GCP-1352
see-also:
  - "/enhancements/hypershift/hypershift-gcp-platform-support.md"
  - "/enhancements/hypershift/support-disabling-image-registry-via-capability.md"
---

# Run the OpenShift Console on the Hosted Control Plane

## Summary

Run the web console, CLI downloads and console-operator in the hosted
control plane (HCP) namespace. The console uses the platform router and
works without guest workers or guest ingress. The guest remains the source
of console configuration and status. Placement is opt-in. GCP is the first
platform to enable it.

## Motivation

A guest-side console needs workers and guest ingress. It also depends on
customer DNS and certificates, which makes console availability sensitive
to changes outside the platform's control. Hosting it alongside the API
server lets the platform operate both endpoints and issue the default
console certificate in its own DNS zone.

### User Stories

* A platform engineer wants a console on a zero-worker hosted cluster
  using the existing public or private API exposure.
* A guest administrator wants to use the existing Console API for branding,
  plugins and custom hostnames. They manage the custom DNS record and TLS
  certificate in their own environment.
* A support engineer wants the guest `ClusterOperator/console` to keep reporting
  console health.

### Goals

* Run and expose the console through the hosted control plane.
* Preserve guest-side configuration, status and login registration.
* Keep customer credentials out of managed platform services.

### Non-Goals

* Changing the standalone console.
* Sharing one console across hosted clusters.
* Automating client registration with an external identity provider.

## Proposal

HyperShift's control plane operator (CPO) deploys console-operator in the
HCP namespace. Console-operator uses two APIs. It reads configuration and
writes status on the guest API, and manages workloads and Routes on the
management API. The console and downloads terminate TLS in their own pods.

### The placement gate

Guest placement is the default. To opt in, enable the `Console` capability
and set `spec.console.placement: control-plane` on a supported platform.
The HyperShift operator and CPO must have the `ConsolePlacement` feature gate
enabled through `TechPreviewNoUpgrade`. The user release must satisfy the
[release floor](#version-skew-strategy).

Platform enablement is one input to the placement gate. The initial check
enables GCP. Each additional platform extends that check after providing
the required hostname, exposure and egress paths.

Placement also requires distinct platform hostnames for the console and
downloads. If the console hostname is unset, placement waits for the API
endpoint. If the endpoint has no leading `api.` label, set
`spec.console.hostname` explicitly. When PKI reconciliation is disabled,
both serving certificate Secret names are required.

CPO uses the same placement result for the component, guest payload changes
and exposure. A refused request leaves guest placement in effect. Check
`ValidConsoleConfiguration` on the HostedCluster or HostedControlPlane for the
reason.

#### Enabling an additional platform

* Resolve the platform hostnames for the console and downloads in CPO.
* Admit both Routes to the shared SNI router for public access. Reuse the
  common ExternalName Services and external-dns filter described under
  [Router and DNS](#router-and-dns).
* For private access, publish the resolved platform hostnames from the
  platform's private-link controller. AWS and Azure already use ExternalName
  Services for private endpoint DNS.
* List the platform's `NO_PROXY` entries. Include the guest API server
  host, the configured issuer host and the relevant cloud API domain suffixes.
* Use the common control-plane payload and HCP Role rendering for
  console-operator.

### Workflow Description

1. The platform engineer enables the feature gate and sets
   `spec.console.placement: control-plane` on a supported HostedCluster.
2. HyperShift copies `spec.console` to the HostedControlPlane. Once the gate
   passes, CPO deploys console-operator and renders the guest payload without
   the guest console-operator Deployment. The cleanup manifest removes the
   old operator and its console and downloads Deployments, Services and
   console Route. Guest namespaces, RBAC and service accounts stay in place.
3. Console-operator rolls out both endpoints in the HCP namespace, creates
   their Routes and continues writing guest status and login registration.
   CPO wires the Routes into the platform router and DNS.
4. A guest administrator opens the platform console URL and signs in through the
   configured identity provider. They can add a [custom hostname](#custom-hostnames)
   using the guest Console resource.

### API Extensions

`hypershift.openshift.io/v1beta1` adds a feature-gated `spec.console` object
on HostedCluster and HostedControlPlane.

```yaml
spec:
  console:
    placement: control-plane
    hostname: console.example.com
    servingCertSecretName: my-console-cert
    downloadsHostname: downloads.example.com
    downloadsCertSecretName: my-downloads-cert
```

* `placement` accepts `guest` or `control-plane`. The optional hostname and
  certificate fields require `control-plane`.
* `hostname` defaults to the API endpoint hostname with its first `api` label
  replaced by `console`. `downloadsHostname` defaults to the resolved platform
  console hostname with its first label replaced by `downloads`.
* The two Secret name fields reference separate `kubernetes.io/tls` Secrets in
  the HCP namespace. When a field is unset, CPO uses `cpo-console-serving-cert`
  or `cpo-downloads-serving-cert` if PKI reconciliation is enabled.
  These fallbacks use the control-plane root CA and require clients to trust it.
* CEL validates lowercase DNS names and rejects equal explicit hostnames or
  equal Secret references. The gate also rejects collisions after hostname
  derivation.

The guest Console, Ingress and Authentication resources keep their existing
schema. Placement adds `ValidConsoleConfiguration` to HyperShift status and
reports ignored guest settings through `ConfigClamped` on the guest Console.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Each opted-in HCP gains an operator Deployment, two operand Deployments,
two ClusterIP Services and two Routes. Private access adds an ExternalName
Service per endpoint. The console depends on management-cluster capacity
and router availability.

#### Standalone Clusters

Placement mode is opt-in through console-operator flags. Standalone clusters
continue to use the existing single-API mode.

#### Single-node Deployments or MicroShift

The placement API applies to HyperShift hosted control planes.

#### OpenShift Kubernetes Engine

The proposal leaves OKE packaging as it is.

### Implementation Details/Notes/Constraints

#### Router and DNS

Console-operator owns the `console` and `downloads` TLS passthrough Routes.
Each Route uses the effective hostname and targets its operand Service on
port 8443. CPO labels the Routes for router admission and adds them to the
router's route list. The router selects the backend by SNI and forwards
TLS to the pod. The existing router NetworkPolicy admits operands labeled
`hypershift.openshift.io/request-serving-component: "true"`.

The proposed value `custom` on `hypershift.openshift.io/route-visibility`
marks a customer-owned hostname. The external-dns selector
`hypershift.openshift.io/route-visibility notin (private,custom)` excludes
both private Routes and Routes with customer-owned names.

Console-operator owns `spec.host` across access modes. A new custom
hostname waits for the [certificate-bearing rollout](#custom-hostnames).
The access mode determines the single writer of the visibility label.

* **Private-only (`Private` on GCP).** CPO owns the visibility label and sets
  `private` for both platform and customer hostnames. This excludes the
  whole Route from external-dns. The private-link ExternalName Service for
  each endpoint publishes only the platform hostname. On GCP, traffic passes
  through the customer VPC's PSC endpoint and the private load balancer.
* **Public access (`PublicAndPrivate` on GCP).** The console endpoints use
  the public router and public DNS. Console-operator owns the visibility
  label. It sets `custom` and the customer `spec.host` in one Route update.
  While `custom` is present, CPO reconciles the annotated
  `console-platform-external` or `downloads-platform-external` ExternalName
  Service for the platform hostname. Once `custom` clears, the Route publishes
  the platform hostname again and CPO deletes the Service. Both sources
  publish the same CNAME to the admitting router's canonical hostname.

When the Route gains `custom`, the platform hostname can lose its DNS source
for a few seconds before CPO creates the Service. An external-dns sync in
that interval can delete the platform record under the `sync` policy. The
next sync restores it once the Service exists. The proposal accepts this
one-time gap when activating a custom hostname.

To revert a public Route, console-operator restores the platform `spec.host`
immediately and holds `custom`. The router status writer reconciles the
admitted hostname. An eligible ingress has `RouteAdmitted=True`, a canonical
router hostname and a nonempty host. Console-operator waits for at least one
eligible ingress. It clears `custom` when every eligible `status.ingress[].host`
reports the platform hostname. If admission stalls, the label keeps the
customer hostname out of external-dns and the Service keeps publishing.

The platform publishes only hostnames resolved from `spec.console` and the
API endpoint. The platform hostname remains the stable CNAME target. The
customer owns the custom DNS record and points it to that target. On
GCP `Private` clusters, the customer can also use an A record to the PSC endpoint.

Switching between private-only and public access is unsupported while
console placement is active.

#### Custom hostnames

The guest Console resource supplies optional overrides in
`spec.ingress.consoleURL` and `spec.ingress.clientDownloadsURL`. A valid
override takes precedence for that endpoint. Console-operator uses the
effective URL for the Route and the corresponding console configuration.

Custom hostnames must be outside the platform base domain. Console-operator
derives it from the guest Infrastructure resource's `status.apiServerURL`.
For `api.example.com`, the platform reserves `example.com` and its subdomains.
The operator clamps in-domain overrides to the platform values when reading
the guest Console resource. It reports `ConfigClamped` and an event. The Route
controller's reserved-first-label check and the router's SNI collision check
remain backstops.

Create a separate `kubernetes.io/tls` Secret for each custom hostname.

| Endpoint | Guest Secret | Guest namespace |
| --- | --- | --- |
| Console | Name referenced by Console `spec.route.secret` | `openshift-config` |
| Downloads | `console-downloads-custom-cert` | `openshift-config` |

The console source follows the standard console Route. Standard downloads
configuration uses a guest-chosen `servingCertKeyPairSecret` in Ingress
`spec.componentRoutes`. Placement uses a fixed name in the same namespace.
[Console Route configuration](https://github.com/openshift/console-operator/blob/cba57d576b94774eb07247cbedec8f8d1f16147f/pkg/console/subresource/route/route.go#L96-L104)
· [Console Secret lookup](https://github.com/openshift/console-operator/blob/cba57d576b94774eb07247cbedec8f8d1f16147f/pkg/console/controllers/route/controller.go#L278-L286)
· [Ingress custom Route configuration](https://github.com/openshift/enhancements/blob/f1b4e4c93079a4b6950e9f59b9a1db6e3860d5c8/enhancements/ingress/custom-route-configuration.md#L105-L113)

Console-operator stages each certificate in the HCP namespace. Before copying
it to the workload Secret, the operator checks the key pair and overlapping
hostname coverage. The two endpoints must resolve to distinct hostnames.
An invalid override or one without a covering certificate leaves the platform
hostname and certificate in use. Console-operator reports the override through
`ConfigClamped`.

The Deployment's current template must mount the selected certificate Secret.
The Route waits for an available replica of that template before claiming a
new custom hostname. Changing the mounted Secret name changes the template.
Fallback restores the Route's platform host and follows the
[DNS admission check](#router-and-dns) on public clusters.
Temporary TLS failures on the outgoing name are accepted during a deliberate
switch. The customer updates the identity provider's redirect URI for a
console hostname change.

#### Serving certificates and rotation

Each user-facing hostname behind the SNI passthrough router requires a
separate serving certificate. If one certificate covers both origins,
a browser can reuse its HTTP/2 console connection for downloads. The
router sees no second SNI and the request reaches the wrong backend.

The protection has three layers.

1. CEL rejects equal platform certificate Secret names.
2. Before carrying a guest certificate, console-operator rejects coverage
   of another endpoint's hostname. Platform certificates cover platform names,
   and guest certificates cover their out-of-domain custom names.
3. Console-operator watches effective certificate Secrets and rechecks coverage
   when they change. If a platform rotation introduces overlap, it reports a
   guest `ClusterOperator/console` Degraded condition with a reason identifying
   the overlap. The platform owner corrects the certificates. Detection can
   follow activation because the terminators reload the mounted Secret
   independently. The operator takes no automatic remediation action.

Renewal within the same Secret takes effect without a pod rollout. The bridge
reads its key pair on each handshake. The downloads oauth-proxy watches the
mounted files through Kubernetes `dynamiccertificates` and retries a failed
watch every minute. The full volume mount lets kubelet updates reach the proxy.

The downloads TLS proxy uses the only supported provider, `-provider=openshift`,
and bypasses authentication on every path. The `oauth-serving-cert` informer can
log periodic HTTP 403 errors when it lacks access. TLS serving continues.
[Provider selection](https://github.com/openshift/oauth-proxy/blob/2c9e613ae807baecb5bbeeb47b567b2e6c47a088/main.go#L149-L155)
· [Informer setup](https://github.com/openshift/oauth-proxy/blob/2c9e613ae807baecb5bbeeb47b567b2e6c47a088/providers/openshift/provider.go#L333-L355)

The GCP test cluster logged execution of that reload path with the pinned
oauth-proxy image
`quay.io/openshift-release-dev/ocp-v5.0-art-dev@sha256:80739ef5e8110328a2cdd13af25febd4d89fb4995263cc25b7385418f56296e0`.
[Live image verification](https://github.com/openshift/enhancements/pull/2188#discussion_r4800250345)

The `5.1.0-ec.3` x86_64 payload resolves oauth-proxy to
`quay.io/openshift-release-dev/ocp-v5.0-art-dev@sha256:0ca896b3832d809de32a34157ba8f9b0fe4c5bf0a58677ff79e193d921cb5ec2`.
That image's source uses the same reload path.
[TLS setup](https://github.com/openshift/oauth-proxy/blob/2c9e613ae807baecb5bbeeb47b567b2e6c47a088/http.go#L86-L103)
· [Certificate watcher](https://github.com/openshift/oauth-proxy/blob/2c9e613ae807baecb5bbeeb47b567b2e6c47a088/vendor/k8s.io/apiserver/pkg/server/dynamiccertificates/dynamic_serving_content.go#L130-L179)

#### Credential handling and OIDC login

Guest administrators have no management-cluster access. Console-operator
carries OIDC client secrets and custom TLS private keys directly from the
guest API to the HCP namespace. Zero credential material transits managed
platform services, including gecko, ARM and seaplane.

The console uses the cluster's external OIDC provider as a confidential
client. In `HostedCluster.spec.configuration.authentication.oidcProviders`,
the platform adds the console client ID to `issuer.audiences` and
references a Secret by name in `oidcClients`. The Secret in the HostedCluster
namespace carries the `hypershift.openshift.io/hosted-cluster-sourced: "true"`
annotation and must stay empty.

The customer writes the value to the same-named Secret in the guest's
`openshift-config` namespace and registers the redirect URI with the identity
provider. The hosted-cluster config operator (HCCO) mirrors the authentication
configuration and keeps the guest Secret as the credential source.
Console-operator writes `Authentication.status.oidcClients` for that
registration, and assembles the bridge runtime Secret from the guest value.
Console-operator renders authentication as disabled until a usable client
credential exists, so the bridge can start while registration is incomplete.
Client secret changes roll the bridge through a Secret version annotation.

#### Console egress

CPO renders the guest API endpoint and the full user authentication issuer URL
into the `console-scheduling` ConfigMap. The top-level `oidcIssuerURL` comes
from `HostedControlPlane.spec.configuration.authentication.oidcProviders[0].issuer.issuerURL`.
HyperShift copies this configuration from the HostedCluster. CPO omits the
issuer field when no provider is configured. The same configuration supplies
the guest API server and the Authentication resource mirrored by HCCO.
`HostedControlPlane.spec.issuerURL` is the separate service-account token issuer.

Console-operator sets `NO_PROXY` for the guest API endpoint, the platform-configured
user authentication issuer host, cloud API suffixes such as `googleapis.com`
and loopback. A missing or unusable template URL leaves the issuer entry unset.
Guest Authentication edits cannot add a bypass. An issuer mismatch can break
sign-in. Requests to hosts outside the direct set use the konnectivity SOCKS5
tunnel.

Token and JWKS requests also dial directly when their hosts are already
in that set. Discovery can return endpoints on other domains. Those
requests use the tunnel and may fail on zero-worker clusters, which
have no guest agents to carry them. See [Open Questions](#open-questions).

Plugin and monitoring requests use the same tunnel for guest service DNS.
The bridge trusts the control-plane root CA for the guest API (`-ca-file`)
and the guest service CA for monitoring and plugin services
(`-service-ca-file`). The service CA comes from the `service-serving-ca`
ConfigMap in the HCP namespace. The pod terminal uses the guest API.

#### Operator configuration and permissions

The operator uses a minted guest service-account token for the config API.
Its in-cluster identity manages operands in the HCP namespace. Configuration,
status and events follow the API of the associated object. This preserves
`ClusterOperator/console`, `OAuthClient/console`, OIDC registration and
`public-console-config` in the guest.

CPO supplies scheduling parameters, the priority class and the sidecar
configuration through `console-scheduling`. Console-operator adds the
token-minter and konnectivity sidecars to the bridge Deployment. It
rejects deployments without the template or the konnectivity sidecar.
The sidecar keeps guest service lookups on the guest network.

The operator clamps guest settings that could control the management
workload. These include `managementState`, `unsupportedConfigOverrides`,
Ingress `componentRoutes` and legacy Route settings other than the custom
certificate reference. It ignores the managed `console-config` layer.
Clamps surface as a guest `ConfigClamped` condition and event.

Console-operator creates copies of guest logos, OIDC CA bundles and
certificates at unused names. It marks them with
`console.operator.openshift.io/managed-copy: "true"`. An unmarked destination
with identical content gains only the annotation. The operator refuses the
copy if the unmarked destination differs. Subsequent updates and deletes
require the ownership mark.

Deployment-side Secret informers select fixed names, with ordinary
namespace informers for other kinds. The HCP Role grants
namespace-wide Secret reads and creation. It scopes Secret updates,
patches and deletes to managed names, including the four fixed staged
and effective custom certificate Secret names. It grants ReplicaSet reads
for the rollout gate and `routes/custom-host` writes for native OpenShift
Route admission.

#### Sessions

CPO pins the operand scheduling template to one replica on all control
planes until the bridge has shared session state. The pod-local store loses
its entries when the pod exits. Some sessions can recover using an encrypted
refresh-token cookie.
The mounted keys let the bridge decode cookies. Server-side state stays
with its pod. Placement seeds missing previous keys from the current keys.
Session recovery depends on the cookie and key material after a rollout.

A rolling update can create a surge pod even with one desired replica.
Requests can reach either pod while both are serving. The proposal accepts
transient session loss during that overlap until shared session state is
available. [Related refresh-token work](https://github.com/openshift/console/pull/17420)

### Risks and Mitigations

* Guest configuration can trigger HCP operand rollouts. The operator
  clamps settings that grant control over workload placement or routing.
* A certificate signed by the control-plane root CA requires client
  trust. The platform supplies browser-trusted certificates for production.
* Upgrades can expose version skew between the operator and its operands.
  See [Version Skew Strategy](#version-skew-strategy).

### Drawbacks

* Management-cluster or router outages affect the consoles they serve.
* Each opted-in HCP consumes management-cluster compute and storage.
  The CLI downloads server needs ephemeral storage for unpacked artifacts.

## Alternatives (Not Implemented)

* **Keep the console in the guest.** It requires workers and guest ingress.
* **Route custom names through guest ingress.** This adds a guest proxy
  dependency to the control-plane console.
* **Have CPO own the operand Routes.** That would split hostname and certificate
  selection across CPO and console-operator.
* **Deploy the bridge directly from CPO.** CPO would have to replicate
  console configuration, login registration and status logic.
* **Keep a permanent ExternalName Service for each public platform record.**
  This adds permanent DNS configuration to avoid a brief gap during a rare
  transition. The proposal uses a Service while the Route carries `custom`.

## Open Questions

* Should the console extend direct egress to token and JWKS hosts
  discovered outside the [existing direct set](#console-egress)?
* Should CPO render the in-namespace API Service address instead of the
  external guest API endpoint?
* How should CPO and guest CVO order the
  [migration and rollback](#upgrade--downgrade-strategy)?
* What final Secret permissions does the console team require for placement?

## Test Plan

* Unit-test the placement gate, including incompatible releases, `console=`
  overrides, hostname derivation, collision rejection and the PKI-disabled path.
* Verify guest payload omit and cleanup, HCP operand cleanup, Route
  ownership and rollback.
* Test DNS in both access modes for the initial GCP rollout. Verify that
  Private Routes retain `private` during a hostname switch. On PublicAndPrivate,
  verify atomic forward changes and platform record recovery after the DNS
  sync. On reversion, hold `custom` until admitted status reports the platform
  hostname. Verify external-dns excludes the customer hostname throughout both
  transitions.
* Test per-endpoint TLS selection, missing or noncovering certificates,
  domain clamps, certificate-first switching and overlap detection after
  platform rotation. Verify in-place renewal at both terminators.
* Test login on a zero-worker cluster, including missing client credentials
  and an issuer mismatch. Verify guest credential carry, direct cloud API
  requests and access to guest service backends. Verify one desired console
  replica on an HA control plane.
* Test collisions with unowned copy destinations. Verify opt-out preserves
  unowned objects and removes owned certificate copies.

## Graduation Criteria

### Dev Preview -> Tech Preview

* Verify console and downloads in both access modes for the initial GCP rollout.
* Demonstrate login and status reporting on a zero-worker cluster.
* Document placement, certificates and the custom hostname workflow.

### Tech Preview -> GA

* Cover opt-in, upgrades and rollback in CI.
* Complete the console-operator payload integration and validate supported skew.
* Review Secret permissions and measure management-cluster resource use.
* Document the single-replica constraint and validate support procedures.

### Removing a deprecated feature

If placement is withdrawn, follow the rollback procedure below.

## Upgrade / Downgrade Strategy

Deploy the HyperShift operator build with the `notin (private,custom)`
external-dns selector before deploying any control-plane payload whose
console-operator writes `custom`. The HyperShift operator installation and
the control-plane payload roll out independently. Verify external-dns uses
the updated selector before the payload rollout. The older `!=private`
selector leaves Routes labeled `custom` eligible for publication.

A CPO that reads `custom` requires an operator that writes it. For clusters
already running preview placement, opt out and wait for cleanup before
upgrading the [compatible pair](#version-skew-strategy). Cleanup removes
public Routes that carry a legacy `private` label. Opt back in after both
components are upgraded. Console-operator adopts matching unmarked certificate
Secrets from older previews by adding the ownership mark. A conflicting Secret
triggers a clamp. The platform owner removes a conflicting leftover Secret
after verifying that it is a copy from the older preview.

Clusters keep guest placement until they opt in. During opt-in, guest CVO
cleanup and control-plane operand rollout can overlap, causing temporary
console unavailability. The transition changes no guest configuration schema.

Set `spec.console.placement: guest` or clear `spec.console` to roll back.
CPO removes the control-plane operator and its operands. Cleanup of carried
and component-managed certificates checks Secret ownership. Guest CVO
restores the guest console-operator at its next payload reconciliation if the
`Console` capability is still enabled. The guest console needs worker nodes
and its usual guest ingress.

## Version Skew Strategy

The console-operator image comes from the control-plane payload. The bridge,
CLI artifacts and oauth-proxy images come from the user payload
(`HostedCluster.spec.release`). The operator also requires its release
version in the guest FeatureGate status when it starts.

The placement gate checks the user release against `5.1.0-ec.3`, which
supplies the bridge's off-cluster CA and proxy support. An explicitly
overridden console operand image skips this check.
[Bridge changes](https://github.com/openshift/console/pull/17185)

Placement also requires a tested CPO and control-plane payload pair. The
payload's console-operator must support the placement flags, scheduling
template and Route visibility contract emitted by that CPO. The platform
validates the pair before opting in. The placement gate's version check
covers the user payload's bridge.

## Operational Aspects of API Extensions

HyperShift validates `spec.console` through CEL. At runtime,
`ValidConsoleConfiguration=False` reports a placement refusal, and
`ConfigClamped` reports an ignored guest setting. Deployment failures and
certificate overlap use the existing guest `ClusterOperator/console`
conditions. The proposal adds no metrics endpoints.

## Support Procedures

* For a placement refusal, check `ValidConsoleConfiguration` on the HostedCluster
  or HostedControlPlane. Check guest `ClusterOperator/console` for operand
  rollout failures.
* For missing DNS, check the platform record and external-dns source. For a
  custom hostname, also check the customer record and the admitted Route.
* For a certificate warning, check the serving certificate, its expiry and client
  trust. For an unapplied custom hostname, check `ConfigClamped` and SAN coverage.
* For a login failure, check the issuer, redirect URI and guest client Secret
  registration. Check direct egress for the issuer, token endpoint and JWKS host.
