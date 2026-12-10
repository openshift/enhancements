---
title: console-control-plane-placement
authors:
  - patjlm
reviewers:
  - devguyio # HyperShift: Ahmed Abdalla
  - muraee # HyperShift: Mulham Raee
  - celebdor # HyperShift: Toni Segura Puimedon
  - Nirshal # HyperShift: Alessandro Rossi
  - csrwng # HyperShift: Cesar Wong
  - spadgett # Console: Sam Padgett
  - jhadvig # Console: Jakub Hadvig
approvers:
  - csrwng # HyperShift: Cesar Wong
  - spadgett # Console: Sam Padgett
api-approvers: # HostedCluster and HostedControlPlane spec.console
  - deads2k
  - joelspeed
creation-date: 2026-12-02
last-updated: 2026-12-07
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/GCP-1352
see-also:
  - "/enhancements/hypershift/hypershift-gcp-platform-support.md"
  - "/enhancements/hypershift/support-disabling-image-registry-via-capability.md"
---

# Run the OpenShift Console on the Hosted Control Plane

## Summary

HyperShift can run the web console, command-line interface (CLI) downloads,
and console-operator in the hosted control plane (HCP) namespace. The
platform router serves both endpoints. Configuration and status live in the
guest cluster. Placement is opt-in, initially on Google Cloud Platform (GCP).
Placement reuses the same console-operator codebase and reconcile logic as
guest placement; only its deployment-side inputs move, under the documented
placement contract — the config clamps, platform-owned Routes, the
scheduling template, and fail-soft startup.

## Motivation

Guest placement needs workers and guest ingress. It ties console availability to
the guest's DNS and certificate configuration. Hosting the console alongside the
API server lets the platform serve both endpoints in its own DNS zone.
Customers can still use their own hostnames and provide credentials directly
through the guest API.

### User Stories

* As a platform engineer, I can opt a hosted cluster into placement so users
  can open the console and download tools before workers join.
* As a guest administrator, I can configure branding, plugins, and custom
  names through the guest API so users retain their console experience.
* As a guest administrator, I can supply credentials through the guest API
  so users can sign in through our identity provider.
* As a support engineer, I can read guest `ClusterOperator/console` status to
  diagnose failures from the guest API.
* As a fleet operator, I can identify failed placements and roll back affected
  clusters so I can restore console access.

### Goals

* Serve the console and CLI downloads with zero guest workers and without
  guest ingress. Support browser sign-in when the configured authentication
  flow can reach its required endpoints.
* Preserve guest configuration, status, and login registration.
* Keep customer credential material out of managed provisioning services.

### Non-Goals

* Changing the standalone console or sharing one console across hosted clusters.
* Automating client registration with an external identity provider.
* Making guest-network plugin and monitoring backends reachable without guest
  network connectivity.

## Proposal

The control plane operator (CPO) deploys console-operator in the HCP
namespace. Console-operator reads configuration and writes status through
the guest API. It manages the workloads, Services, and custom Routes
through the management API. CPO owns the default Routes.

### The placement gate

Guest placement is the default. Control-plane placement requires an explicit
request, the `Console` capability, a supported platform, and the
[version prerequisites](#version-skew-strategy).

CPO also needs distinct platform hostnames for the console and downloads.
For a derived console hostname, placement waits for the API endpoint. Set
`spec.console.hostname` explicitly if the endpoint lacks a leading `api.`
label. Supply both serving Secret names when public key infrastructure (PKI)
reconciliation is disabled.

CPO uses the same placement result for the component, guest payload, and
exposure. An unsatisfied input leaves placement in the guest. HyperShift
reports the reason in `ValidConsoleConfiguration`.

#### Enabling an additional platform

Platform enablement is one input to the placement gate. An additional
platform extends that check after supplying these inputs.

* Resolve the platform console and downloads hostnames in CPO.
* Admit the console Routes to the shared Server Name Indication (SNI) router.
  For public access, reuse the existing external-dns filter.
* For private access, have the private-link controller publish the platform
  hostnames. AWS and Azure already use ExternalName Services for private
  endpoint DNS.
* Specify the guest API host, user issuer host, and cloud API domain suffixes
  for `NO_PROXY`. Support the guest-sourced credential path for external login.
* Reuse the common control-plane payload and namespace Role rendering.

### Workflow Description

#### Opt in and sign in

1. A platform engineer starts with a hosted cluster with the `Console`
   capability. They meet the [version prerequisites](#version-skew-strategy)
   and set `spec.console.placement: ControlPlane` on the HostedCluster.
2. CPO deploys console-operator and omits its guest Deployment from the
   payload. The guest Cluster Version Operator (CVO) removes the
   `console-operator` Deployment in `openshift-console-operator`.
   In `openshift-console`, it removes the `console` and `downloads`
   Deployments, Services, Routes, and PodDisruptionBudgets, plus the
   `console-redirect` Service. The guest namespaces, access rules, and
   service accounts persist for guest configuration and restoration.
   Guest cleanup can precede control-plane readiness.
3. The platform engineer checks `ValidConsoleConfiguration` and guest
   `ClusterOperator/console`. They verify DNS, trusted Transport Layer Security
   (TLS), and successful responses for both platform URLs from the intended
   network. A valid configuration alone cannot confirm reachability.
4. For external OpenID Connect (OIDC), the guest administrator supplies
   `clientSecret` in the referenced guest Secret after the
   [client configuration](#credential-handling-and-oidc-login) is in place.
   The administrator opens the console URL and signs in through the
   configured identity provider. If the runtime credential is missing,
   the bridge can start with sign-in disabled.

#### Choose public or private access

On GCP, the platform engineer selects `PublicAndPrivate` to publish the
platform names on the public router. `Private` publishes them in private DNS
through Private Service Connect (PSC). Switching modes moves the platform
records to the new exposure. Verify the URLs after DNS converges.

#### Use a custom hostname or revert

The guest administrator adds an out-of-domain hostname and its certificate
to the guest Console configuration. The customer publishes the DNS record
and updates the identity provider's redirect URI for a console name change.
The custom Route becomes available after the certificate-bearing rollout.
If the override is invalid or lacks a covering certificate, the platform
hostname remains selected and `ConfigClamped` explains why.

While a custom-only certificate serves, the platform hostname still resolves
and routes, but fails TLS verification. Users use the custom URL. Clearing
the override removes the custom Route and restores platform-host TLS after
the operand converges.

#### Handle refusal or opt out

When the placement gate refuses the request, the platform engineer uses
`ValidConsoleConfiguration` to identify and correct the failed prerequisite.
The cluster uses guest placement, subject to the `Console` capability.

To opt out, set `spec.console.placement: Guest` or clear `spec.console`.
CPO removes the control-plane deployment and exposure. Guest CVO restores
the guest console-operator on a payload reconciliation when `Console` is
enabled. Users regain access once the guest console and ingress are ready.
Workers and guest ingress are required for this recovery.

### API Extensions

`hypershift.openshift.io/v1beta1` adds a feature-gated `spec.console` object
to HostedCluster and HostedControlPlane.

```yaml
spec:
  console:
    placement: ControlPlane
    hostname: console.example.com
    servingCertSecret:
      name: my-console-cert
    downloadsHostname: downloads.example.com
    downloadsCertSecret:
      name: my-downloads-cert
```

* `placement` accepts `Guest` or `ControlPlane`. The optional hostname and
  certificate fields require `ControlPlane`.
* `hostname` defaults to the API endpoint hostname with the leading `api`
  label replaced by `console`. `downloadsHostname` defaults to the resolved
  console hostname with the leading label replaced by `downloads`.
* `servingCertSecret` and `downloadsCertSecret` are object references
  (`name` only, matching the `LocalObjectReference` shape used elsewhere
  in the HostedCluster spec) to separate `kubernetes.io/tls` Secrets in
  the HCP namespace. The Secret type pins `tls.crt` and `tls.key`, so no
  key selector exists. When a field is unset, CPO generates a fallback
  certificate if PKI reconciliation is enabled. Clients must trust the
  control-plane root certificate authority (CA) to use that fallback.
* Common Expression Language (CEL) validates the hostname syntax and
  rejects equal explicit hostnames or equal certificate Secret references.
  The runtime gate also rejects collisions after hostname derivation.

The guest Console, Ingress, and Authentication resources use their existing
schemas. `ValidConsoleConfiguration` reports the placement decision on the
HostedControlPlane and HostedCluster. The guest Console condition
`ConfigClamped` means the operator ignored a guest setting and reports why.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Each opted-in cluster adds an operator and two operands to the management
cluster. Their availability depends on management-cluster capacity and the
platform router. GCP initially supports the two exposure modes in
[Workflow Description](#workflow-description). Zero-worker access covers
the console, downloads, and eligible login. Guest service destinations
still require guest network connectivity.

#### Standalone Clusters

Standalone clusters use their existing single-API console-operator.
The placement flags are for a platform deploying the operator against
separate guest and management APIs.

#### Single-node Deployments or MicroShift

Single Node OpenShift (SNO) follows standalone placement. MicroShift
has no HyperShift HostedCluster placement API.

#### OpenShift Kubernetes Engine

OpenShift Kubernetes Engine (OKE) has no new packaging or support
requirements from this proposal. Placement is enabled through HyperShift
on the supported hosted platform.

### Implementation Details/Notes/Constraints

#### Router and DNS

CPO owns the default `console` and `downloads` Routes and the platform
records. It uses the same hostname resolution for the Routes and the operator
configuration. It reconciles the Route labels as exposure changes, following
the existing pattern of CPO-owned platform Routes for OAuth and ignition.
[OAuth Routes](https://github.com/openshift/hypershift/blob/b7f32410c01cef68102b73d9a8bac3036edc63b5/control-plane-operator/controllers/hostedcontrolplane/infra/infra.go#L497-L517)
· [Ignition Route](https://github.com/openshift/hypershift/blob/b7f32410c01cef68102b73d9a8bac3036edc63b5/control-plane-operator/controllers/hostedcontrolplane/v2/ignitionserver/component.go#L41-L56)

Console-operator owns the optional `console-custom` and `downloads-custom`
Routes, following its existing two-Route model. CPO renders the `customRoutes`
contract in `console-scheduling`. It supplies `name`, `downloadsName`,
`tlsTermination: passthrough`, and `labels` for the current exposure mode.
An absent or invalid contract blocks custom Route creation. CPO includes both
Route names in router admission and collision checks.
[Upstream custom Route reconciliation](https://github.com/openshift/console-operator/blob/cba57d576b94774eb07247cbedec8f8d1f16147f/pkg/console/controllers/route/controller.go#L237-L276)

HyperShift reuses the existing external-dns selector
`hypershift.openshift.io/route-visibility!=private`. The custom Routes carry
`route-visibility=private` for DNS exclusion in either exposure mode.
Separate labels select the serving router. The customer owns the custom
record and can point a CNAME at the stable platform hostname. In GCP
`Private` mode, the customer can also use an A record to the PSC address.
[External-dns configuration](https://github.com/openshift/hypershift/blob/b7f32410c01cef68102b73d9a8bac3036edc63b5/cmd/install/assets/hypershift_operator.go#L332-L339)

In `PublicAndPrivate`, external-dns publishes each platform hostname from
its default Route. In `Private`, CPO excludes those Routes from external-dns
and the private controller publishes those hostnames using ExternalName
Services targeting the PSC address. A custom Route can come and go while
the platform records retain their sources.

Both Routes for an endpoint pass TLS to the same operand Service. Placement
omits `console-redirect` because the upstream redirect uses an
edge-terminated Route. Serving valid TLS on both names concurrently is
tracked in [GCP-1598](https://redhat.atlassian.net/browse/GCP-1598).

#### Custom hostnames

Guest administrators set `spec.ingress.consoleURL` or
`spec.ingress.clientDownloadsURL` on the Console resource. The operator
uses a valid override for that endpoint's effective URL. Both URLs must
resolve to distinct hostnames.

Custom names must stay out of the platform's per-cluster domain. With a
guest Infrastructure `status.apiServerURL` of
`https://api.example.com:6443`, the operator reserves `example.com` and
its direct children, such as `api.example.com`. A custom hostname equal
to the domain or one label under it is clamped to the platform value
and reported through `ConfigClamped`. Anything deeper is customer
territory, including delegated zones such as the guest ingress domain —
preserved guest-side console URLs live there and are valid custom
hostnames. The one-label scope matches what the platform can serve: the
router's SNI ACLs match exact hostnames, and platform wildcard
certificates cover exactly one label, so deeper subdomains cannot
collide with platform serving names.

Use a separate `kubernetes.io/tls` Secret for each endpoint.

| Endpoint | Guest Secret | Guest namespace |
| --- | --- | --- |
| Console | Name in Console `spec.route.secret` | `openshift-config` |
| Downloads | `console-downloads-custom-cert` | `openshift-config` |

The console uses the existing Console Secret reference. For downloads,
placement uses a fixed name in the namespace where standard OpenShift
custom Routes reference serving certificates.
[Console Secret lookup](https://github.com/openshift/console-operator/blob/cba57d576b94774eb07247cbedec8f8d1f16147f/pkg/console/controllers/route/controller.go#L278-L286)
· [Ingress custom Route configuration](https://github.com/openshift/enhancements/blob/f1b4e4c93079a4b6950e9f59b9a1db6e3860d5c8/enhancements/ingress/custom-route-configuration.md#L105-L113)

Console-operator validates the key pair and hostname coverage before
promoting a guest certificate for use. A validated guest certificate
covering the effective hostname takes precedence over the platform Secret.
A guest certificate covering the platform hostname can serve on the default
Route alone. The operator falls back to the platform hostname when an
override is invalid or has no covering certificate.

The operator creates a custom Route only after a replica of the current
Deployment template is available with the selected certificate mounted.
The active custom Route survives a later rollout delay. Retracting the
hostname removes the custom Route without waiting for a rollout.

#### Serving certificates and rotation

Each user-facing hostname needs independent certificate coverage behind the
SNI passthrough router. If a certificate covers both endpoints, a browser
can reuse an HTTP/2 connection across them. The router receives no second
SNI and sends the request to the original backend.

The API rejects the same platform Secret reference for both endpoints.
Before promoting a guest certificate, the operator verifies that its
private key matches its certificate and that its subject alternative
names (SANs) do not cover both endpoints' hostnames. Failures are
rejected before anything is mounted and reported through
`ConfigClamped`.

One shape the admission checks cannot catch remains: a certificate
whose SANs deliberately name the other endpoint's platform hostname —
there is no accidental path, since customer certificates cover their
own domains and never the platform's — combined with a later retraction
of that endpoint's custom hostname. Until the certificate is corrected,
browsers may coalesce downloads requests onto the console connection.

Same-Secret renewals reload without a rollout. Renaming a mounted Secret
requires a rollout. The downloads TLS proxy permits unauthenticated
downloads. Its OpenShift provider can log periodic HTTP 403 errors from
the serving-certificate informer while continuing to serve TLS.
[Proxy provider setup](https://github.com/openshift/oauth-proxy/blob/2c9e613ae807baecb5bbeeb47b567b2e6c47a088/providers/openshift/provider.go#L333-L355)

#### Credential handling and OIDC login

Customers submit OIDC client credentials and custom TLS keys through the
guest API. Console-operator copies them directly into the HCP namespace
for runtime use. Managed provisioning services carry configuration and
credential references only. Guest administrators have no management-cluster
access.

For external OIDC, the customer registers a confidential client with the
identity provider. The platform adds its client ID to `issuer.audiences` and configures
`oidcClients` under `HostedCluster.spec.configuration.authentication.oidcProviders`.
The client entry names an empty Secret in the HostedCluster namespace with
`hypershift.openshift.io/hosted-cluster-sourced: "true"`.

The HyperShift operator validates the empty Secret and syncs it to the HCP
namespace. The hosted cluster configuration operator (HCCO) mirrors the
Authentication configuration and skips the annotated Secret. The guest
administrator creates the same-named Secret in `openshift-config`, adds
`clientSecret`, and registers the console redirect URI with the provider.

Console-operator copies the guest value to `console-oauth-config` in the
operand namespace. It writes registration status to
`Authentication.status.oidcClients` without credential material. The bridge
rolls when the runtime credential changes.

#### Console egress

The bridge connects directly to the guest API and the platform-configured
user issuer. `NO_PROXY` also includes loopback and cloud API suffixes such
as `googleapis.com`. Other HTTP destinations use the Konnectivity SOCKS5
tunnel.

CPO renders the external API endpoint and `oidcIssuerURL` in
`console-scheduling`. The bridge uses the in-namespace API Service address
when the endpoint is absent.
The issuer comes from
`HostedControlPlane.spec.configuration.authentication.oidcProviders[0].issuer.issuerURL`.
That user authentication configuration also drives guest API authentication.
`HostedControlPlane.spec.issuerURL` identifies the separate service-account
token issuer.

An absent or unusable template issuer leaves the issuer bypass unset.
Guest Authentication edits cannot add a bypass and an issuer mismatch can
break sign-in. Discovered token and JSON Web Key Set (JWKS) endpoints use
the tunnel when their hosts fall outside `NO_PROXY`. This can prevent login
with zero workers. See [Open Questions](#open-questions).

Plugins and monitoring use the tunnel to reach guest service names. The
bridge trusts the control-plane root CA for the API (`-ca-file`) and the
guest service CA for those services (`-service-ca-file`). The pod terminal
uses the guest API.

#### Operator configuration and permissions

Console-operator uses a minted guest service-account token for guest
configuration and status. Its management identity operates in the HCP
namespace. The guest keeps `ClusterOperator/console`, `public-console-config`,
OIDC registration, and `OAuthClient/console` for integrated OAuth.
If placement has no downloads URL, the operator removes the guest CLI
download link it manages.

CPO supplies the scheduling template, including the token-minter and
Konnectivity sidecars. The operator requires the template and the tunnel
sidecar. It ignores guest overrides for workload management, unsupported
config, and Route settings outside the supported inputs.

In placement mode, guest logo and OIDC CA copies land under fixed
operator-owned names in the operand namespace (`console-custom-logo-*`,
`console-oidc-provider-ca`) as plain creates and updates. Custom
certificate carries are written under fixed names, marked
`console.operator.openshift.io/managed-copy: "true"` on every write, and
deleted only when marked — the mark is what the platform's opt-out
cleanup keys on. Cluster mode is unchanged from upstream.

#### Sessions

One desired replica limits pod-local session state to one bridge during
steady operation, including on highly available (HA) control planes.
A rolling update can briefly serve an additional replica. Some sessions
recover through an encrypted refresh-token cookie. Users may need to sign
in again during rollouts until the bridge supports shared session state.
[Related refresh-token work](https://github.com/openshift/console/pull/17420)

### Risks and Mitigations

* Guest changes can roll operands. The operator ignores settings that would
  give guests control over management workloads or platform routing.
* Browsers must trust the selected CA. The platform supplies browser-trusted
  certificates for production endpoints.
* Incompatible components can leave the placement path unavailable. Apply
  the [version prerequisites](#version-skew-strategy) before activation.

The listed HyperShift reviewers cover the component, guest payload,
routing, DNS, and router integration; the Console reviewers cover guest
API behavior, rollout, and sign-in experience. API review for
`spec.console` is listed in the header for confirmation.

### Drawbacks

* Management-cluster or shared router outages affect the consoles they serve.
  Each placement adds compute and ephemeral storage demand.
* Users may lose access during placement changes and may need to sign in
  again after rollouts.
* While the custom endpoint serves a custom-only certificate, the platform
  name remains a DNS target and fails TLS verification.

## Alternatives (Not Implemented)

* **Keep the console in the guest.** Access still requires guest workers and ingress.
* **Route custom names through guest ingress.** The control-plane console
  would depend on a guest proxy.
* **Have CPO own custom Routes.** CPO and console-operator would need to
  coordinate guest hostname validation and certificate readiness across APIs.
  One operator can choose the certificate and gate Route creation on its rollout.
* **Deploy the bridge directly from CPO.** CPO would have to replicate
  console configuration, login registration, and status logic.

## Open Questions

* Should the console extend direct egress to token and JWKS hosts discovered
  outside [`NO_PROXY`](#console-egress)?
* Should the in-namespace API Service address become the primary endpoint?
* How should CPO and guest CVO order
  [migration and rollback](#upgrade--downgrade-strategy) to reduce downtime?
* What final Secret permissions does the Console team require?

## Test Plan

* **Unit tests.** HyperShift covers placement decisions, API validation,
  hostname derivation, and release overrides. Console covers TLS selection,
  copy ownership, OIDC startup, and custom Route lifecycle.
* **Integration tests.** HyperShift and Console cover the scheduling
  contract, Route admission, guest payload rendering and cleanup, permission
  boundaries, and upgrade and opt-out behavior with the supported pair.
* **Managed GCP end-to-end tests.** The platform team verifies both access
  modes and transitions, DNS ownership, certificate renewal and overlap,
  guest credential upload, and zero-worker console, downloads, and login.
  It also verifies guest backends with workers, migration recovery, and
  the single-replica behavior on HA control planes.

The GCP development deployment exercised the two-Route and DNS model in
both access modes. The draft PR records the development downloads TLS
reload verification. [Development evidence](https://github.com/openshift/enhancements/pull/2188#discussion_r4800250345)

## Graduation Criteria

### Dev Preview -> Tech Preview

* Pass the integration and managed GCP scenarios for both exposure modes.
* Demonstrate zero-worker access, eligible sign-in, and guest status.
* Publish activation, credential, certificate, and rollback instructions
  in [openshift-docs](https://github.com/openshift/openshift-docs/).

### Tech Preview -> GA

The general availability (GA) release target is open.

* Run initial-platform opt-in, supported upgrades, and recovery in continuous
  integration. Record which CPO and payload pairs passed.
* Complete the permissions review and measure per-HCP resource use and
  console availability during transitions.
* Document supported topologies, the single-replica session trade-off,
  and support and escalation procedures in openshift-docs.

### Removing a deprecated feature

Restore guest placement using the opt-out workflow before removing support.

## Upgrade / Downgrade Strategy

Existing clusters use guest placement until they opt in. For a supported
upgrade with placement active, use a tested CPO and control-plane payload
pair. CPO reconciles its default Routes in place. Console-operator
writes its certificate carries marked
`console.operator.openshift.io/managed-copy: "true"` on every write, and
cleanup on downgrade or opt-out deletes only marked copies. Resolve
conflicts through [Support Procedures](#support-procedures).

Guest CVO cleanup and control-plane readiness reconcile independently.
An opt-in or opt-out can temporarily interrupt access. Before opting out,
verify guest workers and guest ingress can serve the fallback. Check guest
availability before re-enabling placement or downgrading binaries.
Clearing placement removes the HCP operands and exposure. Certificate
cleanup checks ownership before deleting copied or generated Secrets.

Binary downgrade with placement active is unsupported. Opt out and verify
guest recovery before a downgrade on the platform's supported release path.
Follow the [workflow](#handle-refusal-or-opt-out) for the placement change.

## Version Skew Strategy

Make the complete exposure implementation available before enabling the
gate or allowing guest cleanup to run. The supported activation order is:

1. Install a HyperShift operator that supports `ConsolePlacement`.
2. Deploy a tested CPO and control-plane payload pair with the complete
   public or private exposure path and guest-sourced credential support. The payload's
   console-operator must consume the placement flags and scheduling contract,
   including the custom Routes. [Dual API prerequisite](https://github.com/openshift/console-operator/pull/1261)
3. Use a compatible release in `HostedCluster.spec.release`. This payload
   supplies the console bridge, CLI artifacts, and downloads TLS proxy.
   The gate checks for `5.1.0-ec.3` or newer and skips the floor when the
   console operand image is explicitly overridden.
   [Bridge prerequisite](https://github.com/openshift/console/pull/17185)
4. Enable `ConsolePlacement` through `TechPreviewNoUpgrade` in the HyperShift
   operator and CPO, then opt in on the HostedCluster.

The release floor checks the guest bridge's support for off-cluster CA
trust and proxying. Control-plane payload compatibility is established
by testing the pair, including any mixed versions encountered during upgrades.
Keep placement in the guest if the rollout would cross an unvalidated pair.

## Operational Aspects of API Extensions

API admission rejects malformed `spec.console` without changing the stored
cluster configuration. Runtime refusal and ignored guest settings surface in
`ValidConsoleConfiguration` and `ConfigClamped`. Operand and certificate
failures surface through the guest `ClusterOperator/console`.

Placement adds workloads to the management cluster and uses the shared
router. A failure can affect one endpoint, one cluster, or many clusters
sharing the same management infrastructure. The placement change targets
console and downloads availability. Track guest API availability separately
to detect effects from shared capacity or router failures.

HyperShift owners measure per-HCP resource use and transition recovery time.
The platform team measures console, download, and sign-in success in both
access modes and correlates failures with router and API availability.

## Support Procedures

* **Placement refused or rollout stuck.** Check `ValidConsoleConfiguration`
  and guest `ClusterOperator/console`. Correct the prerequisite or restore
  [guest placement](#handle-refusal-or-opt-out). Escalate transition or
  capacity failures to HyperShift and the management platform owner.
* **URL unavailable.** Verify the platform DNS record, admitted Route, and
  router path from the intended network. Check the customer's DNS record for
  a custom name. Escalate platform DNS or admission failures to networking.
* **Certificate warning or ignored override.** Check hostname coverage,
  expiry, the trusted chain, and `ConfigClamped`. The platform owner
  corrects the certificate or removes a confirmed stale platform copy.
  The guest administrator fixes the custom name, certificate, or copy collision.
* **Sign-in unavailable.** Check the issuer, redirect URI, guest Secret, and
  registration status. Check direct reachability of the issuer and discovered
  endpoints. Route remaining failures to Console or Authentication based on
  the reported condition.
* **Recover and re-enable.** Verify guest access after opting out. Correct
  the cause, confirm the supported pair, and repeat
  [opt-in verification](#opt-in-and-sign-in) before directing users to the
  control-plane URL.
