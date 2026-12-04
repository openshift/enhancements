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
last-updated: 2026-12-04
status: provisional
tracking-link: # link to the tracking ticket (for example, Jira Feature or Epic ticket) that corresponds to this enhancement
  - https://issues.redhat.com/browse/GCP-1352
see-also:
  - "/enhancements/hypershift/hypershift-gcp-platform-support.md"
  - "/enhancements/hypershift/support-disabling-image-registry-via-capability.md"
---

# Run the OpenShift Console on the Hosted Control Plane

## Summary

Today the web console of a HyperShift hosted cluster runs on the guest's
worker nodes, behind the guest's ingress. That is what makes it unavailable
on a cluster with no workers, and what ties it to customer-side ingress,
DNS and certificates. This proposal moves the console into the hosted
control plane (HCP) namespace on the management cluster, as one more
control-plane operand: reached through the same exposure as the API server,
served by a platform-provided certificate, configured by the same guest
custom resources as before, and strictly opt-in per hosted cluster. Guests
keep their `ClusterOperator/console` status and OAuth client registration;
clusters that do not opt in see no change at all.

## Motivation

On GCP hosted control planes the guest data plane is worker-only, and
the `console` and `ingress` capabilities are disabled for guests today
(a guest-side console is possible in principle, but not the direction).
The direction comes from the platform maintainers (GCP, ROSA and ARO
agree): all of them want the console on the control-plane side, in
order to:

* **Manage the SLO of a critical platform component.** The console is how
  customers reach their cluster. Running it on the management-cluster
  side keeps it out of reach of the customer-side changes — ingress
  misconfiguration, DNS edits, workload churn on workers — that would
  otherwise take it down.
* **Avoid ACME certificate redirects through the customer's ingress
  zone.** A guest-side console certificate is issued for the customer's
  `*.apps` zone, which lives in the customer's DNS; the ACME challenge
  needs a redirect into a zone the platform controls, and that redirect
  is itself customer-side and breakable. Handling the console on the
  control-plane side lets the platform run the certificate challenge
  directly in its own zone.
* **Serve the console on zero-worker clusters.** A control-plane-side
  console needs no NodePools, so a hosted cluster has a console from the
  moment its control plane exists.

The move also simplifies the console's dependencies. The guest
kube-apiserver is an ordinary ClusterIP Service in the same namespace as
the console pod, so the core console needs no tunnel at all. Exposure,
DNS and the serving certificate all reuse the machinery the API server
already has.

What the GCP-1202 prototype validated end to end is the console
*deployment*: a live browser session against a control-plane-side console
on a zero-node guest cluster, including resource browsing, the pod
terminal, monitoring, dynamic plugins and per-user OIDC login. The
console-operator move — running the console-operator itself as a
control-plane
component — was not part of the prototype; it is the ongoing work under
GCP-1352 that this enhancement proposes.

### User Stories

* As a platform engineer operating GCP hosted control planes, I want the
  web console served from the hosted control plane, so that my customers
  get a console without worker nodes or a guest ingress stack.
* As a platform engineer, I want the console exposed through the same
  network path (private router, PSC) as the hosted cluster API, so that
  private clusters reach the console with no new connectivity work.
* As a cluster administrator of a hosted cluster, I want to configure the
  console exactly as before — branding, plugins, custom hostname — so that
  opting into placement changes nothing about how I manage it.
* As a cluster administrator of a hosted cluster, I get the console on a
  platform-provided hostname (`console.<cluster-domain>`) by default, and
  I can set up my own hostname if my company's DNS and TLS standards
  require it — in which case I own the DNS record and the certificate for
  that name.
* As a support engineer, I want the guest `ClusterOperator/console` status
  to keep reporting console health, so that existing support tooling works
  unchanged.
* As a platform engineer, I want console placement to be strictly opt-in
  and gated, so that existing hosted clusters and other platforms are
  unaffected until I enable it.

### Goals

* Run the console-operator and its operands in the HCP namespace, with the
  guest as the source of configuration and status.
* Expose the console per the hosted cluster's publishing scope through the
  platform's existing router and DNS automation.
* Keep every guest-facing surface continuous: `ClusterOperator/console`,
  `OAuthClient/console`, OIDC client registration, `public-console-config`.
* Support custom console hostnames with user-managed certificates.
* Make the feature opt-in, feature-gated, platform-scoped and
  version-floored, so existing clusters see no change.

### Non-Goals

* Changing standalone (non-HyperShift) OpenShift console behavior; the
  console-operator changes are gated behind flags that default to today's
  behavior.
* Serving more than one hosted cluster from one console instance
  (multi-tenant console) — recorded as a possible future direction.
* Platforms other than GCP-HCP in the first iteration (ROSA and ARO are
  follow-ups).
* Zero-touch OIDC client provisioning: identity providers without a
  client-creation API (e.g. Google) still need a one-time manual client
  registration by the customer.

## Proposal

The console becomes a control-plane component. Concretely:

* **console-operator** gains a *dual-API mode* (read config from one
  cluster, apply operands to another), an *operand-namespace*
  parameterization, and a *control-plane placement mode* that emits the
  off-cluster configuration for the *bridge* — the console's server
  container (the `bridge` binary in openshift/console that serves the web
  UI and its API) — mounts platform TLS and CA bundles,
  adds the konnectivity and token-minter sidecars, applies an
  operator-side scheduling template, and creates and owns the console and
  downloads Routes.
* **HyperShift** gains a `spec.console` field on `HostedCluster`
  (propagated to `HostedControlPlane`), a `console-operator` control-plane
  component, a gated CVO payload omit of the guest console-operator, and
  the exposure wiring around the console-operator-created Routes: the
  platform labels CPO stamps onto them, the router-list entries, and the
  Private-scope DNS record (an external-dns-annotated ExternalName
  Service pointing at the PSC endpoint; public-scope records need no
  wiring — external-dns registers the Routes directly). CPO creates no
  Routes itself.
* A single **placement gate** decides, identically everywhere, whether the
  console runs guest-side or control-plane-side.

The rest of this section states the gate first, then each focus area.
Implementation-level detail — exact flags, code seams, commit-level
plans — lives in the accompanying console-operator placement and dual-API
implementation plans and in the GCP-1202 prototype report; this document
stays at design level.

### The placement gate

**The console runs guest-side by default. Nothing changes for any existing
cluster.** The console runs control-plane-side only when *all* of the
following hold:

1. **`Console` capability** — the hosted cluster has the `Console`
   capability enabled. The GCP-HCP platform provider (gecko) disables it
   for guests today; a cluster opting into placement has the platform
   enable it.
2. **Feature gate** — the hypershift-operator runs with the
   `ConsolePlacement` feature gate enabled (TechPreviewNoUpgrade feature
   set), propagated to the control plane operator (CPO).
3. **Platform scope** — the hosted control plane runs on a platform in
   scope (GCP initially; other platforms keep the guest-side console).
4. **Per-cluster opt-in** — the cluster sets `spec.console.placement:
   control-plane` on the `HostedCluster`, and its user release (the
   data-plane release, `spec.release`) is at or above the release
   floor.

One shared predicate evaluates all four, and every consumer — the
control-plane component, the CVO payload omit, and the exposure wiring —
consults the same predicate, so they can never disagree. A cluster that
requests control-plane placement but fails a condition is reported
through a
`ValidConsoleConfiguration` condition on the `HostedControlPlane` (reason
and message: gate disabled, platform unsupported, capability disabled,
release too old, hostname not derivable). Placement degrades, never errors
the reconciliation. Setting `placement` back to `guest` (or clearing
`spec.console` entirely) returns the console to the guest side.

### Workflow Description

**platform engineer** operates the management cluster and hosted control
planes. **cluster administrator** administers one hosted (guest) cluster.

1. The platform engineer enables the `ConsolePlacement` feature gate on
   the hypershift-operator.
2. The platform engineer creates or updates a GCP `HostedCluster` with
   `spec.console.placement: control-plane` and the `Console` capability
   enabled, on a supported release.
3. The hypershift-operator propagates `spec.console` to the
   `HostedControlPlane`. CPO evaluates the gate. If
   it passes, it deploys the console-operator component in the HCP
   namespace, omits the guest console-operator from the CVO payload, and
   removes the guest's orphaned console operands (see Guest-side impact).
   If it fails, it surfaces `ValidConsoleConfiguration` and changes
   nothing else.
4. The control-plane console-operator reads Console/config custom
   resources from the guest and applies the console and downloads
   operands to the HCP namespace. It creates the `console` and `downloads`
   Routes on the resolved hostnames.
5. The Routes carry the platform labels that admit them to the platform's
   routers, and a DNS record is created in every publishing scope:
   public scopes from the Route via external-dns, Private from the
   annotated ExternalName Service (see Network traffic and DNS). The
   cluster administrator reaches `https://<console-hostname>` and logs in
   with the cluster's configured identity provider.
6. The cluster administrator configures the console as before — branding,
   plugins and, optionally, a custom hostname with a user-managed
   certificate. Guest-side console configuration that must not steer a
   management-side workload (unsupported overrides, route and URL fields,
   `managementState`) is ignored and surfaced as a `ConfigClamped`
   condition on the guest `Console` CR, so the guest admin sees what was
   ignored rather than wondering why it had no effect.

**Opt-out:** setting `placement: guest` (or clearing `spec.console`)
disables the gate; the control-plane operands are explicitly removed
and the guest CVO re-applies the in-guest console-operator. See
Upgrade / Downgrade Strategy for the full rollback semantics.

### API Extensions

* `hypershift.openshift.io/v1beta1` `HostedCluster.spec.console` and
  `HostedControlPlane.spec.console` — a new, opt-in `ConsoleConfig`
  object (`MinProperties=1`):

```yaml
spec:
  console:
    placement: control-plane            # the opt-in intent marker; the only
                                         # required field. Absent object (or
                                         # placement: guest) = guest-side
                                         # console, the default
    hostname: console.example.com        # optional; derived from the API
                                         # hostname (api. -> console.) when
                                         # unset
    servingCertSecretName: my-console-cert  # optional; kubernetes.io/tls
                                         # secret in the HCP namespace,
                                         # covering the console hostname only
    downloadsHostname: downloads.example.com  # optional; derived from the
                                         # console hostname when unset
    downloadsCertSecretName: my-downloads-cert  # optional; kubernetes.io/tls
                                         # secret in the HCP namespace,
                                         # covering the downloads hostname only
```

  `placement` carries the intent (`control-plane` or `guest`; `guest` is
  the effective default whenever the object is absent), so opting in is
  an explicit statement rather than a side effect of setting a value
  field. A CEL rule requires `placement: control-plane` whenever any of
  the other fields is set — a hostname or certificate name alone does
  not opt a cluster in. The hostname values are CEL-validated as strict
  lowercase DNS names (no scheme, port or path), and a CEL rule rejects
  `servingCertSecretName == downloadsCertSecretName` — the console and
  downloads hostnames must not share a serving certificate (see DNS and
  certificate management for why). The field is feature-gated behind
  `ConsolePlacement`; without the gate it is rejected at admission.

* A `ValidConsoleConfiguration` condition type on `HostedControlPlane`
  (propagated to `HostedCluster`) reports why a requested placement is
  not enabled.
* A new HyperShift feature gate `ConsolePlacement`
  (TechPreviewNoUpgrade), registered in the hypershift-operator
  and propagated to CPO.
* No OCP core API changes. Guest-side `Console`, `Ingress` and
  `Authentication` resources are consumed as they are today; the
  console-operator adds a `ConfigClamped` condition to the guest `Console` CR
  (a status write, not an API change).

Custom hostnames use the Console operator configuration surface users
already know — the guest `Console` CR's `spec.ingress.consoleURL` and
`spec.ingress.clientDownloadsURL` (see Custom hostnames).

### Topology Considerations

#### Hypershift / Hosted Control Planes

This enhancement is HyperShift-only in effect. Per hosted control plane,
the management cluster gains one operator Deployment, two operand
Deployments (console and downloads) and two Services. Measured prototype
requests, at two replicas: about 100m CPU, 520Mi memory and 12Gi
ephemeral storage per hosted cluster — the ephemeral storage is almost
entirely the downloads server generating CLI archives on startup, and
halves at one replica. Operand pods carry the
`hypershift.openshift.io/request-serving-component` label (admitting
router egress) and the `hypershift-control-plane` priority class; the
operator Deployment carries the priority class but not the label. Guest
impact: the console-operator and its operands leave the CVO payload; the
console has no guest worker footprint. Exposure adds two Routes
(console and downloads), plus one ExternalName Service per hostname on
Private clusters, on the existing router and DNS machinery.

#### Standalone Clusters

Not applicable: the console-operator changes are flag-gated and default
to today's single-cluster behavior.

#### Single-node Deployments or MicroShift

Not applicable. Hosted control planes are not SNO/MicroShift topologies,
and the per-HCP footprint is a fixed, small cost independent of guest
size.

#### OpenShift Kubernetes Engine

Not applicable; the console is an OCP capability and this proposal does
not change OKE packaging.

### Implementation Details/Notes/Constraints

Each focus area below states the design. Where a piece is deliberately
open, it says so.

#### Feature gating

The gate is the one stated under [The placement gate](#the-placement-gate):
`Console` capability, `ConsolePlacement` feature gate, GCP platform
scope, per-cluster `spec.console.placement`, and a release floor —
settled. One predicate, four consumers, refusal-by-condition.

#### Network traffic, per cluster kind

The console follows the platform's endpoint access configuration — on
GCP, the platform's `EndpointAccess` field (`Private` or
`PublicAndPrivate`; the GCP platform API has no `Public` value) — on the
platform path the API already uses. The hostname is
`spec.console.hostname`, or derived from the API endpoint
hostname by replacing the leading `api` label with `console`
(`api.example.com` → `console.example.com`). Endpoints that do not start
with `api` (load balancer names, IPs) cannot derive; placement is
disabled with a surfaced condition asking for an explicit hostname.

* **Private (full path).** Two objects, one hostname. The console Route
  is labeled `route-visibility=private`, so external-dns ignores it; it
  carries the traffic: browser → PSC endpoint in the customer VPC →
  private load balancer → HCP private router (HAProxy, SNI passthrough,
  never terminates TLS) → console Service ClusterIP:8443 → the bridge
  pod, which terminates TLS. The DNS record comes from a PSC
  ExternalName Service for the console, annotated with the hostname;
  external-dns (service source) publishes an A record pointing at the PSC
  endpoint inside the customer VPC.
* **PublicAndPrivate (full path).** One public console Route; external-dns
  (openshift-route source, label filter `route-visibility!=private`)
  registers its hostname to the public load balancer, and the HCP router
  forwards it to the console Service exactly as above. Only the public
  record is published — the same as `api` and `oauth` on these clusters.
* **Public (full path).** Not a GCP-HCP shape — the generic HyperShift
  case, listed for completeness. Same Route mechanics as the public leg
  of PublicAndPrivate, with only the labeling and exposure varying by
  how the platform publishes the API server: when the API is
  Route-published,
  the console Route is labeled for the HCP public router, which serves it
  alongside the public API and OAuth routes; when the API is published
  through a management-cluster load balancer, no public HCP router is
  stood up and the console Route is left unlabeled, so the management
  cluster's own ingress router serves it — the same treatment OAuth gets
  on such clusters. external-dns registers the non-private Route
  automatically, pointing the console hostname at the public load
  balancer.
* **Router kinds.** On GCP-HCP the HCP private router (HAProxy, SNI
  passthrough) serves Routes labeled for the hosted control plane,
  including the console and downloads Routes. On management clusters with
  a standard OpenShift router, the same Routes are served by the
  management cluster's router directly; nothing is platform-specific in
  the Route itself.
* **Router → console NetworkPolicy.** The router's existing egress
  NetworkPolicy admits traffic only to pods labeled
  `hypershift.openshift.io/request-serving-component: "true"`. The
  placement-mode operator always applies that label to the console and
  downloads pods. No new NetworkPolicies are created.
* **Traffic from the console pod.** The bridge's off-cluster egress is
  governed by `NO_PROXY`, which the console-operator maintains:
  everything not on it goes through the konnectivity socks5 tunnel,
  and the entries on it dial directly from the management cluster:
  1. the guest API endpoint — CPO renders the *external* endpoint
     (`ControlPlaneEndpoint`) for the bridge; the in-namespace
     kube-apiserver Service is the operator's fallback default when
     nothing is rendered;
  2. the cloud-API domain suffixes, mirroring the sidecar's cloud-API
     list (including `.googleapis.com`, which the pre-#10441 sidecar
     base lacks);
  3. the public OIDC issuer host, so discovery requests dial directly
     for any public identity provider. Token and JWKS endpoints dial
     directly when they are cloud-hosted under the cloud-API suffixes
     or served from the issuer host itself (validated with Google).

  Everything else rides the tunnel. That is the intent for
  guest-internal destinations — plugin backends, Thanos and
  Alertmanager service DNS reached through the guest-side agent's
  reverse tunnel (the agent dials out; the control plane never
  initiates a connection into the customer VPC) — and it is what
  makes the console work on zero-worker control planes, where there
  are no guest nodes to tunnel through and the public-internet
  hairpin through guest nodes is removed for traffic that was never
  guest-side in the first place. The known limitation is the mirror
  image of the rule: an identity provider whose discovered token or
  JWKS endpoints live on other, non-cloud hosts is not on
  `NO_PROXY`, so those dials also ride the tunnel — and a
  zero-worker cluster has no agents to answer them. Extending the
  direct-dial set to discovered endpoints is the open question
  below. The platform-aligned long-term shape is the sidecar's own
  cloud-API allowlist with its `--connect-directly-to-cloud-apis`
  flag (openshift/hypershift#10441); until the component rebases onto
  a main containing that PR, the operator-maintained `NO_PROXY` is
  the implemented design.

#### DNS and certificate management

**DNS.** No new DNS machinery: both public and private records come from
the external-dns setup the platform already runs for `api` and `oauth`,
via its two existing sources (`openshift-route` for Routes, `service`
for annotated Services, with a `route-visibility!=private` label
filter). Public and PublicAndPrivate consoles get their record from
the Route; Private consoles from the annotated ExternalName Service,
which points the hostname at the PSC endpoint inside the customer VPC.
One invariant is load-bearing for custom hostnames: **the platform
default hostname's DNS record remains published and stable regardless
of any custom hostname being active** — it is the CNAME target
customer names point at. The mechanism keeps the two concerns apart:
the custom hostname is served by the console Route's host, while the
platform-hostname record is sourced by CPO from its own hostname
resolution (`spec.console.hostname` explicit or derived) — on Private
clusters from the ExternalName Service annotation, on public scopes
from a platform-hostname Route or annotated Service — never from the
console Route's host, so a hostname override cannot withdraw the
platform record. Hostnames are derived (`api` → `console`, `console`
→ `downloads`) or set explicitly. The console and downloads hostnames
carry separate serving certificates — never a shared wildcard (see
below).

**Serving certificates — one per hostname, never shared.** The console
and downloads hostnames each get their own certificate:

* `spec.console.servingCertSecretName` — a `kubernetes.io/tls` secret in
  the HCP namespace covering the console hostname; fallback when unset:
  a CPO-signed `cpo-console-serving-cert` (control-plane root CA, not
  browser-trusted, development and internal use).
* `spec.console.downloadsCertSecretName` — the same shape for the
  downloads hostname; fallback: `cpo-downloads-serving-cert`.

Both references are optional and name-only. Separation is enforced in
three layers, because it rests on a hard design principle learned from
a live failure: **behind an SNI-routed passthrough router, no two
user-facing hostnames may share a serving certificate.** Browsers
HTTP/2-coalesce connections when one certificate validates both
origins — the browser reuses its console connection for downloads,
the router never sees a new SNI, and the request lands on the wrong
backend (observed live: download clicks reaching the console bridge
and looping on an auth error). The layers:

1. **Admission** — a CEL rule rejects `servingCertSecretName ==
   downloadsCertSecretName`.
2. **Carry time** — before a guest-supplied custom certificate is
   written into the effective (mounted) secret, the operator validates
   its SANs against *both* hostnames; a certificate that would cover
   both endpoints is refused and never activated, so the untrusted
   path cannot introduce an overlap in the first place.
3. **Rotation** — the platform-path secrets can rotate into overlap
   (two differently-named secrets acquiring the same wildcard
   material); the operator **watches the effective certificate
   Secrets** (reconcile triggers on their resourceVersion, the same
   watch discipline as the Routes) and re-evaluates every effective
   certificate against both hostnames the moment the material
   changes. Remediation is a **mount swap**: the operator switches
   the offending endpoint back to the platform certificate Secret and
   rolls that pod — the terminators hot-reload whatever is mounted,
   so a warning alone does not retract material. The exposure window
   for a rotated-in overlap is therefore bounded by the
   watch-triggered reconcile plus the rollout, not by a periodic
   requeue.

On GCP-HCP the platform supplies the two certificates itself;
production platforms always set both fields, mirroring the API
server's named-certificate pattern. For custom hostnames, a
valid guest-supplied certificate takes precedence over both — see
Custom hostnames. Rotation of a *valid* certificate is hot-reload for
both TLS terminators — the bridge reloads its key pair on every
handshake, and the downloads oauth-proxy reloads in place through
the same class of machinery — so renewals need no pod rollout.

**Certificate-reference pattern.** All HostedCluster certificate
references in this proposal follow the same shape: optional, name-only,
with a platform-defaulted fallback. Guest-consumed certificates sync
from the HC namespace into the guest; the console and downloads
certificates are consumed directly in the HCP namespace, next to the
pods that serve them.

**Trust for guest services** is separate and explicit, flag and volume
together exactly as the operator emits them: the bridge trusts the
control-plane root CA for the guest kube-apiserver (`-ca-file`, pointing
at the mounted `root-ca` bundle) and the guest service CA for
Thanos/Alertmanager/plugin backends (`-service-ca-file`, pointing at the
`/var/service-ca` volume, which placement mode re-sources to the guest
`service-serving-ca` ConfigMap in the HCP namespace). Both bundles
already exist as ConfigMaps in the HCP namespace — the service CA is
the *guest's*, covering the service-signed certificates of the
monitoring and plugin endpoints the bridge dials through the tunnel.
The guest service-CA machinery is not used on the management side at
all.

#### OIDC secret management — same as ARO

The console's browser login uses the cluster's configured external OIDC
provider. The console is a confidential client: it needs a client ID and
a client secret, and the guest kube-apiserver must accept the client ID
as an OIDC audience. The model is the one ARO HCP already ships
(`externalAuths` carries the same client ID in both `issuer.audiences`
and `clients`), transferred to the GCP-HCP API:

* **Day 0, platform, in `HostedCluster.spec`:** the platform adds the
  console client ID to `oidcProviders[].issuer.audiences` and a console
  entry to `oidcProviders[].oidcClients[]` referencing a secret **by
  name only**. Both fields are required — nothing derives one from the
  other. The referenced secret is created in the HC namespace **empty**,
  annotated `hypershift.openshift.io/hosted-cluster-sourced: "true"`
  (the hypershift-operator rejects it if it carries data).
* **Day 2, customer, entirely guest-side:** the customer creates the
  secret with the real value under the same name in the guest cluster's
  `openshift-config` namespace (the ARO naming convention:
  `<external-auth-name>-console-openshift-console`) and registers the
  console redirect URI on their identity provider's client.

The end-user has no management-cluster access, and the credential path
never asks for one — the customer authors the value only in the guest.
This is the **`hosted-cluster-sourced` mechanism ARO HCP already ships,
extended beyond the ARO-only gate to GCP-HCP** (part of this proposal):
the annotation marks the guest-side secret as the source of truth, and
HCCO writes the guest `Authentication` CR entry referencing the secret
name **without copying any material** — the normal flow, which copies
OIDC client secrets from the HC namespace into the guest, is skipped
for annotated secrets. The HC-namespace object stays an empty
placeholder forever, and the value is authored only where the customer
wrote it.

To be precise about the boundary: credential material *does* land in
the HCP namespace on the management cluster — necessarily, because the
bridge pod runs there and mounts it. The console-operator assembles the
bridge's runtime secret from the guest `Authentication` configuration
it already reads, fail-soft until the registration exists (the console
serves `authType: disabled`) and rolled through a resource-version
annotation when the value changes. The guarantee is narrower and
stronger where it matters: **zero credential material transits the
managed platform** (gecko/ARM/seaplane) — the operator carries it
guest→HCP namespace directly, and no platform layer ever holds or
handles it. The console-operator also writes the
`Authentication.status.oidcClients` entry the guest API's CEL rule
requires before the spec entry can exist.

#### Operator changes (openshift/console-operator)

The console-operator gains the following stacked capabilities; with all
flags unset, behavior is byte-identical to today.

* **Dual kubeconfig APIs** (`--config-kubeconfig`,
  `--deployment-kubeconfig`): custom resources, cluster config and status
  are read from and written to the *config API* — the guest, via a token
  minted for the guest `openshift-console-operator/console-operator`
  service account — while operand workloads apply to the *deployment
  API* — the management cluster, via the console-operator pod's own
  service account. Events follow their object: config-anchored events
  (Console CR clamps, `ClusterOperator/console` status,
  `OAuthClient/console`) are emitted through the config identity into
  the guest, visible to the guest admin; deployment-anchored events go
  through the in-cluster identity on the management cluster. In dual mode
  the console-operator manages no Routes through
  its legacy controller, disables its route and health-check controllers,
  and omits owner references (the Console CR does not exist on the
  management cluster). A cross-API sync copies config-side ConfigMaps and
  Secrets (for example `oauth-serving-cert`) into the operand namespace.
* **Operand-namespace parameterization:** operand objects land in the
  operator's own HCP namespace (downward API, no flag needed), while the
  bridge's *identity* stays pinned to `openshift-console` on the guest —
  OIDC client lookups, `Authentication.status.oidcClients` writes and the
  minted guest service account all use the constant.
* **Control-plane placement mode** (`--placement=control-plane` plus
  `--serving-cert-secret`, `--console-url`, `--downloads-url`,
  `--console-route-hostname`): fail-fast validation requires dual mode;
  the Service becomes ClusterIP 8443→8443 (the router dials the
  ClusterIP); the console-config is emitted in off-cluster bridge mode,
  dialing the guest API endpoint CPO renders (the external
  `ControlPlaneEndpoint`; the in-namespace kube-apiserver Service is the
  operator's fallback default); downloads gains an
  oauth-proxy TLS sidecar (:8443 → 127.0.0.1:8080), the cli-artifacts
  image, a non-root UID and an explicit ephemeral-storage request.
* **Guardrail clamps:** the guest `Console` and `Ingress` CRs are
  user-facing configuration for a management-side workload. One
  sanitizing lister wrapper makes every controller observe a clamped
  copy: `managementState` reported as `Managed`, legacy `spec.route`
  cleared (except its `secret`, honored as the custom-certificate
  source — see Custom hostnames), `componentRoutes` stripped,
  `spec.unsupportedConfigOverrides`
  cleared, the managed `console-config` layer ignored. The
  `spec.ingress.consoleURL` / `clientDownloadsURL` fields are the
  honored custom-hostname override (see Custom hostnames for the
  precedence rule). Clamps surface as a `ConfigClamped` condition on
  the guest Console CR, with clamp events emitted into the guest where
  the guest admin sees them.
* **Mandatory konnectivity sidecar:** the bridge's plugin, Thanos and
  Alertmanager proxy URLs are guest-administered values; without the
  socks5 tunnel they would resolve in the management cluster's DNS — an
  SSRF-shaped hole into management-side services. The scheduling
  template therefore requires the konnectivity sidecar; a missing
  template or one without the sidecar is an error that degrades the
  deployment, never a silently exposed pod. Monitoring URLs are served
  off-cluster through the tunnel; the pod terminal does not use it — it
  rides the direct guest API path.
* **Scheduling template:** a `console-scheduling` ConfigMap in the HCP
  namespace, rendered by CPO per hosted cluster,
  replaces guest-Infrastructure-derived scheduling: replicas (pinned
  to 1 until the session limitation is resolved; HA control planes
  would otherwise render 2), priority class
  (`hypershift-control-plane`), node selector,
  tolerations, pod labels (the `request-serving-component` label is
  always applied), the guest API endpoint (CPO renders the external
  endpoint; the in-namespace Service is the fallback default), and the two
  sidecars (konnectivity, token-minter) with their images, audiences and
  kubeconfig references. The console-operator emits the sidecars itself —
  the framework injection available to CPO applies only to Deployments
  CPO creates, and the bridge Deployment is console-operator-owned.
* **Name-scoped informers and RBAC, honestly:** the console-operator's
  deployment-side informers are scoped to the fixed object names it
  manages, so unrelated HCP secrets are not cached. Limits, stated
  plainly: the Role granted to the console-operator still allows
  namespace-wide
  secret access, and Kubernetes RBAC cannot restrict `list`/`watch` to
  specific resource names, so listing informers cannot be fully narrowed
  by RBAC alone. The final Role shape needs console-team sign-off.

#### Custom hostnames and Route ownership

Customers ask for the console on their own name —
`console.acmecorp.com` — with their own certificate. Custom hostnames are
in scope, and they drive the Route ownership design.

**Hostname precedence — settled.** Two sources, one winner. The
*platform default* comes from HyperShift: `spec.console.hostname`,
explicit or derived (`api` → `console`). The *custom-hostname override*
uses the standard console configuration surface users already know: the
guest `Console` CR's `spec.ingress.consoleURL` (and
`spec.ingress.clientDownloadsURL` for the downloads hostname). **The
user override wins over the platform default.** The console-operator
arbitrates — it reads the Console CR through its config-side (guest)
informers, the same read path as today, and emits the *effective*
hostname everywhere: the Route host and the bridge's base address. (The
serving certificate is whatever the platform pointed at; it must cover
the effective hostname — see below.) Only an empty or malformed user
value, or an override whose custom hostname lacks a covering
certificate, is replaced by the operator-side one — and the
replacement counts as a clamp. CPO never arbitrates; it follows the
console-operator-created Routes.

**DNS is the customer's; the platform hostname is the stable target.**
Platform DNS is platform-managed — customers cannot create records in
the platform's zone — so custom-hostname DNS is entirely customer-side:
the customer points their name at the console with a CNAME to the
platform hostname (or an A record to the PSC endpoint on Private
clusters). That CNAME is what the platform-hostname retention
mechanism exists for (see DNS and certificate management): the
platform default hostname's record stays published and stable while a
custom hostname is active.

**The certificate comes from the guest, separately per hostname.** The
customer provides the console certificate through the guest `Console`
CR's `spec.route.secret` — the field upstream console users already
know — and the downloads certificate through a fixed-name guest secret.
Placement mode honors them as the custom-certificate sources: the
console-operator carries each secret from the guest config API into the
HCP namespace under a fixed name — operator-assembled operand
configuration, the same channel as the OIDC client secret, with zero
platform involvement. **One certificate covering both hostnames is
rejected, per the coalescing rule** — the guest path gets the same
per-hostname separation the platform path enforces. Certificate
precedence, in full: **validated guest certificate (per hostname) >
`spec.console.servingCertSecretName` / `downloadsCertSecretName` (the
platform path) > CPO-signed fallback.**

**Hostname and certificate switch together, per endpoint.** A custom
hostname applies only when a covering certificate is available for it;
otherwise the endpoint stays on the platform hostname and platform
certificate, and the attempted override is recorded as a clamp. The
ordering is certificate-first, always: the operator propagates the
covering certificate Secret, waits for the deployment rollout that
mounts it (the existing resourceVersion-annotation pattern), and only
then flips the Route host — never host-first. The guarantee this buys:
**the incoming hostname is never served a certificate that does not
cover it.** The cost, accepted by design: during the rollout the
outgoing hostname is served by a pod already mounting the new
certificate, so it can mismatch for the rollout duration of a
deliberate, customer-initiated switch — a transient the old name is
about to be retired anyway. The HCP router is SNI passthrough and
terminates nothing, so whichever certificate wins is served by the
console pod itself; rotation of the *effective* certificate is
hot-reload for both terminators (see DNS and certificate management),
so certificate expiry — not switching — is the failure mode that
becomes a platform-visible outage and needs a monitoring condition. A
guard rejects custom hostnames whose first label is platform-reserved
(`api.`, `oauth.`, `kas.`, …), preventing a custom name from hijacking
the platform routes' SNI matching. Unlike upstream, placement mode
creates **no redirect** from the old `console.<domain>` to the custom
name — the custom hostname replaces it outright.

The custom TLS private key rides the same security boundary as the
OIDC client secret (see OIDC secret management): carried guest→HCP by
the operator, zero platform involvement.

**The console Route is owned by the console-operator** — and so is the
downloads Route (see Downloads). The console-operator already watches
the guest configuration, so reconciling the Routes on the effective
hostnames is natural to it: it creates and continuously
reconciles TLS-passthrough `console` (and `downloads`) Routes in the HCP
namespace, host = the effective hostname (custom or derived), targeting
the operand Services. This requires Route create/update in its
management-side Role. The Route host changing to a custom name never
touches the platform default hostname's DNS record — retention is
CPO's, sourced from its own hostname resolution, not from the Route
(see DNS and certificate management).

**Platform admission, router-list entries and Private DNS — CPO's
remaining exposure duties.** The platform routers only admit and serve
Routes labeled for the hosted control plane (the `hosted-control-plane`
label, plus `route-visibility=private` on private-only clusters), and CPO
adds the console and downloads Routes to the HCP router's route list. CPO
stamps the platform labels onto the console-operator-created Routes. For
the Private DNS records, CPO reconciles the annotated ExternalName
Services from its own hostname resolution. The split: the
console-operator owns the Route's content, CPO owns its labels, its
router-list entry, and the DNS records — the custom-hostname records
follow the Route host, the platform-hostname record follows CPO's
resolution.

One customer-side step remains inherent to any hostname change: the
OAuth redirect URI on the customer's identity provider must be
re-registered when the hostname changes.

#### Guest-side impact

* **CVO payload omit:** the guest console-operator deployment manifest is
  omitted from the rendered payload exactly when the placement gate
  passes. Namespaces, RBAC, CRDs and the guest service accounts stay.
* **Orphaned operand cleanup:** the payload's cleanup manifest removes
  the guest objects the omitted operator can no longer manage — the
  console-operator deployment, the console and downloads deployments,
  their Services and the guest console Route.
* **Capabilities:** placement requires the `Console` capability (disabled
  by default on GCP-HCP guests; a cluster opting into placement has the
  platform enable it — an intentional divergence). The `Ingress`
  capability stays independent: the console no longer depends on guest
  ingress.
* **Status continuity:** the console-operator writes the same
  guest-facing objects as before, through the config API:
  `ClusterOperator/console` status, `OAuthClient/console`,
  `Authentication.status.oidcClients`, `public-console-config`. Guest
  support tooling sees no difference.

#### Versioning and image sourcing

The split is decided and follows registry-operator precedent:

* **Console-operator image:** from the *control-plane* release payload,
  via the standard `replaceContainersImageFromPayload` mechanism every
  control-plane component uses. This requires a one-time ART image-list
  addition.
* **Operand images** — console, cli-artifacts, oauth-proxy — from the
  *user* release (the data-plane release, `spec.release`), through the
  user-release image provider, the same pattern as the registry
  operator's operand image: they are workloads serving the guest's
  users at the guest's version. For development, the existing
  `hypershift.openshift.io/image-overrides` annotation overrides them
  without new code.

The placement gate enforces the release floor on the **user release**:
`5.1.0-ec.3`, the first release whose console bridge carries the
off-cluster support this needs (openshift/console#17185); it is not
backported to 5.0.x. That bridge support — the off-cluster CA trust
(guest KAS and service-serving CAs) and the proxy management PR #17185
added — is exactly what the floor validates, nothing more. The
operator image needs no floor of its own: it follows the control-plane
payload, which the platform rolls out and versions in lockstep with
the hypershift-operator that defines `spec.console` (see Version Skew
Strategy), so a placement request cannot exist on a control plane whose
payload predates it. One deliberate skip: when the console operand is
overridden via image-overrides (a `console=` override), the floor check
is skipped — the floor protects the payload console, not a
developer-supplied image. (Semver parsing of the `ec` suffix needs care
at PR time.) The console-operator also needs its
release version known to the guest's FeatureGate status at startup; the
control-plane release and the hosted cluster's release must stay within
supported skew, as with any control-plane component reading guest
config.

#### Downloads

Downloads is supported, with the same mechanism as the console. The
operator owns the `downloads` Route in the HCP namespace — TLS
passthrough, host = the effective downloads hostname (custom or derived
`console` → `downloads`), targeting the downloads Service — and CPO
treats it exactly like the console Route: platform labels, router
route-list entry, Private-scope DNS, public record via external-dns.

**Certificate.** The downloads oauth-proxy sidecar terminates TLS with
the *downloads* certificate — its own, never the console's, per the
coalescing rule — following the same precedence as the console
certificate (see Custom hostnames): the fixed-name guest secret when a
custom hostname provides one, otherwise
`spec.console.downloadsCertSecretName`, otherwise the CPO-signed
`cpo-downloads-serving-cert` fallback.

**Renewal is confirmed hot-reload; no operator re-roll is needed.** The
oauth-proxy uses the k8s dynamiccertificates machinery — fsnotify on
`tls.crt`/`tls.key` with a one-minute fallback re-read, applied per TLS
handshake — and the certificate is a full volume mount (no subPath), so
the kubelet's atomic symlink updates propagate renewals to the sidecar.
This was verified in the payload image actually in use — the
release-payload oauth-proxy pinned by the test cluster
(`quay.io/openshift-release-dev/ocp-v5.0-art-dev@sha256:80739ef5e8110328a2cdd13af25febd4d89fb4995263cc25b7385418f56296e0`),
whose running container was confirmed to execute the
dynamiccertificates path — and the minimum supported console release
(5.1.0-ec.3) ships an oauth-proxy carrying the same mechanism.

Additional download extensions served from the guest data plane are the
exception: they keep their own guest-side ingress dependency and are out
of scope here.

#### Multi-replica sessions (known limitation)

The bridge keeps browser sessions in an in-memory store, so **the
replica count must stay at 1 until shared session state lands** — the
multi-replica open question blocks enabling two replicas, it does not
merely complicate them. Placement mode carries the session keys in the
operand's session secret (shared by every replica that mounts it, and
carried across rotations), which is exactly enough to *decrypt and
validate the session cookie* on any replica — and no more: the session
*store* is in-memory per pod, so a surviving replica still cannot
*resume* a session another replica held, and a pod restart loses its
sessions, forcing those users to re-login. The real fix is upstream
session resilience (openshift/console#17420) or router affinity (see
Open Questions); HA control planes would otherwise render two
replicas, so resolving this is a prerequisite for console HA.

### Risks and Mitigations

* **On-by-default regression** (an existing HCP losing its in-guest
  console on upgrade): mitigated by the single shared gate — default is
  "not requested", which is a no-op everywhere, and refusals are
  conditions, never errors.
* **Migration window** between guest teardown and control-plane
  readiness (see Upgrade / Downgrade Strategy); accepted for an opt-in
  feature, ordering is an open question.
* **Upstream review burden across three repos** (console-operator,
  hypershift, console): mitigated by the PR policy — small, contained,
  non-breaking changes; the console-operator stages are independently
  mergeable and default to no behavior change.
* **Skew surface** (operator image from the control-plane release,
  operands from the user release, FeatureGate coupling): mitigated by the
  user-release floor and gate degradation instead of crash-loops.
* **Guest-driven churn of a control-plane workload:** guest-side
  ConfigMaps and custom resources can roll the console Deployment; the
  scheduling template and rate-limited reconciliation bound the churn,
  and the concern (raised in review) is tracked as a design constraint.

### Drawbacks

* The console-operator accrues a placement mode with clamps, sidecar
  emission and a scheduling template — real complexity in an otherwise
  cluster-agnostic component; the hypershift-specific pieces are confined
  to flags and template consumption.
* Console availability now depends on the management cluster and the HCP
  router; a management-cluster or router outage takes out consoles for
  every hosted control plane it serves.
* The per-HCP footprint (notably ~12Gi ephemeral storage for downloads at
  two replicas) is a real management-cluster cost.
* Two release inputs feed one component (operator image from the
  control-plane payload, operands from the user release) — a skew
  dimension to test.

## Alternatives (Not Implemented)

### Keep the console in the guest (status quo)

Requires the `console` and `ingress` capabilities, worker nodes and guest
router capacity; on GCP-HCP that means provisioning exactly what the
platform removes. Remains the default everywhere the placement gate is
off.

### Serve the console through a guest-side ingress (custom hostnames)

Route the custom name through the customer's own IngressController with
a reencrypt Route, so the private key never leaves the guest cluster.
Rejected for the first iteration: the obvious implementation does not
work against the HCP router (ExternalName Services and SNI-less reencrypt
backends are rejected), so it reduces to a purpose-built guest-side
proxy — new machinery that reintroduces the guest ingress dependency the
move removes. The direct path (custom name straight to the platform
router) is chosen instead; the guest-side path stays available to
customers who run their own ingress anyway.

### CPO-owned console Route

Let CPO create and own the console Route, as it
does for `api` and `oauth`, leaving the console-operator Route-read-only.
Rejected: with custom hostnames the hostname and certificate arrive
through guest-side configuration the *console-operator* already watches
and syncs; routing the hostname through CPO as well would split one
reconciliation across two components and add a platform API to carry
user-side values. The console-operator owns the Route; CPO keeps only
admission/labeling and Private DNS.

### CPO-owned exposure only (router SNI backend, no Route)

Have the HCP router SNI-match the console hostname and dial the console
Service directly, with no Route object at all. Dropped: external-dns only
registers Routes and annotated Services, so there is no DNS path, no
admission through the router's Route filter, and the router grows a hard
dependency on a Service it does not own.

### Off-cluster bridge without config/credential sync

Run the console bridge as a plain CPO-managed deployment with
hand-rendered configuration. Rejected: it duplicates the
console-operator's
config assembly (console-config emission, plugin discovery, OAuth client
setup, status reporting) inside hypershift and forfeits
`ClusterOperator/console` continuity. The dual-API operator keeps
hypershift free of console logic.

### Operator image from the user release

Resolving the console-operator image from the user release instead of
the control-plane payload was considered and rejected: no v2
control-plane component sources its own Deployment image from the user
release — the registry operator's user-release image pattern is for
operands it stamps guest-side, not its own Deployment — and it would
couple the component's availability to the user release's image set.

## Open Questions

1. **Multi-replica sessions.** Sessions live in the bridge's in-memory
   store; placement mode shares the session keys across replicas, but a
   pod restart still loses its sessions. Candidates beyond the upstream
   fix (openshift/console#17420, draft — the real one): *source-IP
   affinity* — the HCP router is HAProxy doing SNI passthrough, so
   `balance source`/stick tables are a small change with no
   re-encryption, but the affinity breaks when client IPs change (NAT,
   IPv6 rotation); *TLS re-encrypt at the router* — enables cookie-based
   stickiness but moves the console serving certificate and its private
   key into the router, changing the certificate ownership model this
   proposal keeps out of the router.
2. **Guest API endpoint: external or in-namespace.** The bridge dials the
   external API endpoint (`ControlPlaneEndpoint`) as rendered by CPO,
   with the in-namespace kube-apiserver Service as the operator's
   fallback default. External costs a load-balancer hop but matches what
   every off-cluster client sees; in-namespace is direct but is a
   service-network detail. Which should be the rendered default?
3. **Guest-sourced secret mechanism.** Extending the ARO-only
   `hosted-cluster-sourced` property to GCP-HCP is part of this proposal;
   the open refinement is whether to reuse the ARO annotation verbatim or
   define a distinct guest-sourced mode.
4. **Migration window ordering.** The ordering of guest CVO teardown
   versus control-plane rollout during the opt-in flip, and whether
   rollback needs an explicit CVO payload re-render trigger.
5. **ROSA and ARO.** Extending placement beyond GCP-HCP: ROSA's and
   ARO's platform details (ARO's private router has its own enumerated
   route list; ROSA's exposure and certificate story needs its own pass)
   are follow-ups.
6. **Name-scoped informers and RBAC.** The final Role shape (and the
   honest RBAC limits stated under Operator changes) needs console-team
   sign-off.
7. **Arbitrary identity providers.** The implemented NO_PROXY covers
   the OIDC issuer host and the cloud-API domains; a provider whose
   discovered token/JWKS endpoints live on other non-cloud hosts still
   tunnels those. Extend the direct-dial set to discovered endpoints?

## Test Plan

* **Unit (console-operator):** flag-validation matrix; placement Service
  shape; clamps observed through the lister wrapper (including the
  honored `spec.ingress.consoleURL` override and the empty/malformed
  replacement counting as a clamp); scheduling-template application;
  deployment shape with sidecars; custom-hostname configuration flowing
  to the Route; default mode byte-identical.
* **Unit (hypershift):** placement-gate matrix (each condition refusing,
  with condition surfaced; including the floor skip on a `console=`
  image-overrides entry); `spec.console` CEL validation (including the
  reject-equal certificate-name rule); CVO omit and cleanup gating;
  Route labeling, router-list entries and ExternalName reconciliation
  from the console-operator-created console and downloads Routes.
* **Isolated-cluster integration:** dual-API and placement scenarios on a
  local cluster pair, with stand-ins for the platform deliverables
  (connectivity sidecar, serving-cert secret, CA bundles), asserting
  operator mechanics and a real bridge + downloads serving, including an
  OIDC login round-trip through the tunnel.
* **Development cluster (GCP-HCP):** a hosted cluster with
  `spec.console.placement: control-plane`; assert component rollout,
  operands in the HCP namespace, guest CVO omit, Route admitted and
  labeled, DNS record created, console reachable and login working,
  across publishing scopes.
* **E2E (product CI):** hosted cluster creation with
  `spec.console.placement: control-plane`;
  upgrade of an existing guest-side-console cluster into placement (the
  migration window); custom hostname with a guest-supplied certificate
  (`spec.route.secret`), including the fail-soft path;
  capability-disable and `placement: guest` rollback paths.

## Graduation Criteria

### Dev Preview -> Tech Preview

* End-to-end usability on GCP-HCP (Private, PublicAndPrivate and Public scopes)
  via `spec.console` under the `ConsolePlacement` gate.
* Unit, isolated-cluster and development-cluster coverage as above; SLIs
  through the existing `ClusterOperator/console` conditions.
* User-facing documentation of the field, the gate and the certificate
  expectations.

### Tech Preview -> GA

* Upgrade and rollback testing (including the migration window) in CI.
* Multi-replica story resolved (upstream session work, router affinity,
  or a documented single-replica constraint).
* ART payload addition landed; version floor pinned to a real release.
* Security review of the final RBAC/informer shape; load testing on a
  many-HCP management cluster.
* Documentation in openshift-docs; support procedures validated.

### Removing a deprecated feature

Not applicable in the initial iterations. If placement is ever withdrawn,
clearing the gate restores the guest-side console-operator via the same
CVO payload path.

## Upgrade / Downgrade Strategy

**Existing clusters see nothing until they opt in.** The CVO omit, the
cleanup entries, the component and the exposure wiring all evaluate the
same shared gate, whose default — no `spec.console`, hence
`placement: guest` — preserves today's
behavior exactly. Rolling out a CPO that contains the
console-operator component changes nothing for clusters that have not
opted in.

**Opting in** is a one-time flip, applied as part of control-plane
reconciliation and the next guest CVO payload apply:

1. CPO deploys the console-operator component; the
   operator rolls out the console and downloads.
2. The guest CVO payload omits the console-operator deployment and, via
   the cleanup manifest, removes the guest operator and its orphaned
   operands.

There is a **transient window** in which the in-guest console is being
torn down while the control-plane console comes up; the console is
unavailable during it, and the guest `ClusterOperator/console` reports
the transition. The window is inherent to moving a serving workload
between clusters and is accepted for an opt-in feature; its exact
ordering is an open question.

**Downgrade / rollback:** setting `placement: guest` (or clearing
`spec.console`) disables the gate; the console-operator Deployment and
the operand workloads it created are explicitly removed from the HCP
namespace (the namespace itself lives until HostedCluster deletion —
the removal is deliberate, not namespace garbage collection), and the
guest CVO re-applies the in-guest console-operator on its next payload
reconciliation. No data migration is involved; the guest CRs never
changed shape.

**Micro/minor upgrades after placement is active:** the console-operator
image
follows the control-plane payload and the operand images follow the user
release, each through its existing mechanism; the release floor keeps
incompatible skews at "placement disabled" rather than a crash-loop.

## Version Skew Strategy

* **Control-plane release vs the hosted cluster's release:** the
  console-operator image follows the control-plane payload, the operands
  follow the user release, and no API validation ties the two payloads
  together — the gate's floor validates `spec.release` (the user
  payload) only. The mitigation is structural rather than validated:
  the `spec.console` field, the `ConsolePlacement` feature gate, the
  console-operator component and its image all arrive together in one
  platform-controlled rollout (the hypershift-operator renders the
  control-plane operator and the component images from its own
  payload), so a hosted cluster cannot request placement on a control
  plane whose payload predates it — the field and the gate simply are
  not there yet. User-release skew beyond the floor degrades to
  "placement disabled" with a surfaced condition, never a crash-loop.
* **Control-plane operator rollout vs existing clusters:** an upgraded
  operator with the component but no `spec.console` anywhere is a no-op.
* **Guest FeatureGate coupling:** the console-operator requires its
  release version in the guest's FeatureGate status at startup; within
  supported skew this holds, and outside it the console-operator exits
  after one minute —
  a documented failure mode.
* **Console image vs operator:** the bridge requires off-cluster support
  merged upstream (openshift/console#17185); any current build from
  upstream main carries it, and the release floor covers released
  images.

## Operational Aspects of API Extensions

* The only API surface change is `spec.console` on the HyperShift
  `HostedCluster`/`HostedControlPlane` CRDs (feature-gated), plus a
  condition type. No webhooks, aggregated API servers or finalizers.
  Validation is CEL at admission; cardinality is one field set per hosted
  cluster, with no measurable API-throughput impact.
* Failure modes surface as: `ValidConsoleConfiguration=False` on the
  HostedControlPlane/HostedCluster (placement requested but not enabled,
  with reason and message), `ConfigClamped` on the guest `Console` CR
  (clamped guest-side configuration), and the standard
  `ClusterOperator/console` conditions in the guest (Degraded with
  reasons such as `FailedGetSchedulingConfig`). These are the SLIs; no
  new metrics endpoints are introduced.
* A misbehaving extension (invalid `spec.console`) is rejected at
  admission and cannot affect cluster health; a failing placement after
  admission degrades only the console, never the hosted control plane's
  reconciliation.
* Teams likely to be engaged on escalation: HyperShift (control-plane
  operator, router, external-dns), the console-operator team, the
  console team — all are reviewers of this enhancement.

## Support Procedures

* **Detecting failures:** check `ValidConsoleConfiguration` on the
  HostedCluster/HostedControlPlane for gate refusals; check the guest
  `ClusterOperator/console` conditions; check the console-operator pod
  in the
  HCP namespace for flag-validation failures; check `ConfigClamped` on
  the guest `Console` CR for ignored guest configuration.
* **Disabling the feature:** set `spec.console.placement: guest` (or
  remove `spec.console` from the HostedCluster), or disable the feature
  gate. The control-plane component and the operand workloads it created
  are removed from the HCP namespace, and the guest-side console-operator
  returns on the next CVO payload reconciliation. Consequences: the console is
  served guest-side again — on GCP-HCP, where the guest capabilities are
  disabled, removing `spec.console` removes the console entirely, by
  design.
* **Re-enabling:** functionality resumes with no consistency risk — the
  operator reconciles from the guest CRs and re-applies the operands; no
  state outlives the HCP namespace.
* **Common symptoms:** console Route/DNS missing → check external-dns
  and, on Private clusters, the annotated ExternalName Service; login
  redirect failures → check the guest OIDC client registration and the
  bridge runtime secret; browser certificate warnings →
  the resolved serving certificate is the root-CA fallback; set
  `spec.console.servingCertSecretName`; custom hostname not served →
  check the guest `Console` CR's `spec.ingress.consoleURL` and the
  SAN coverage of the guest certificate (`spec.route.secret`), which
  otherwise fails soft to the platform certificate.
