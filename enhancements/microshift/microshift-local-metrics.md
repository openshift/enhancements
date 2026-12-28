---
title: microshift-local-metrics
authors:
  - "@eggfoobar"
reviewers: # Proposed reviewers; confirm participation during enhancement review.
  - "@pacevedom" # MicroShift lifecycle and observability integration.
  - "@pmtk" # Certificate lifecycle, configuration, and implementation scope.
  - "@copejon" # MicroShift architecture and operational behavior.
approvers:
  - "@pacevedom" # Proposed approver; not a record of approval.
api-approvers:
  - None
creation-date: 2026-10-30
last-updated: 2026-12-16
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-2899
see-also:
  - /enhancements/microshift/microshift-certificate-rotation.md
---

# MicroShift Local Metrics and Certificate Observability

## Summary

Add an optional, loopback-only, mTLS-authenticated metrics endpoint directly to
the MicroShift process, with certificate health as its first collector. The
endpoint exposes Prometheus-format metrics over HTTPS that a host-local
OpenTelemetry Collector can scrape; it is not an OTLP receiver. The certificate
collector reuses the managed inventory and existing status calculation. Its
observations are read-only and do not perform renewal or recovery. The listener
and initial certificate collector do not depend on kube-apiserver readiness,
verifying client certificates locally against MicroShift's managed CA, but share
MicroShift's process lifetime. Future collectors may have their own API
dependencies. An isolated registry allows them to use the same endpoint without
modifying Kubernetes vendor code.

## Motivation

Controlled renewal lets an administrator prepare certificates while MicroShift
is running and activate them during a later maintenance restart. Administrators
can also disable the automatic restart at `ExpirationImminent`. These workflows
need a way to monitor certificate health across a fleet without repeatedly
invoking a privileged CLI on every node.

The existing `certs status` command remains the detailed, on-demand diagnostic
interface. Metrics provide periodic observations for customer dashboards, daily
summaries, and alerts. The customer chooses the collection pipeline, retention,
and notification policy; MicroShift does not install an alerting backend or
transmit these metrics externally by itself.

The tracking link identifies the originating certificate-renewal work. A
dedicated observability epic, release target, and ownership remain to be agreed;
this proposal does not add observability to that strategy's original acceptance
criteria implicitly.

### User Stories

- As a MicroShift developer, I want to add future bounded collectors to one
  owned endpoint without adding another listener or patching kube-apiserver.
- As an observability integrator, I want a local, mTLS-authenticated scrape
  target usable with an existing OTel Collector using MicroShift's managed
  observability client certificate, without Kubernetes API authentication.
- As a fleet administrator, I want to identify certificates approaching expiry
  and schedule renewal and activation before services are affected.
- As an administrator, I want pending renewal to be visible without making
  expiring active certificates appear healthy before activation.
- As an operator, I want to distinguish certificate health from failed
  collection, stale observations, and an unavailable MicroShift process.

### Goals

- Provide one MicroShift-owned, loopback-only, mTLS-authenticated endpoint for
  MicroShift-specific metrics, with certificate health as its first collector.
- Reuse the existing managed certificate inventory and status calculation to
  periodically expose active certificate dates, the five statuses, and
  pending-renewal state without changing certificate state or reading private
  keys.
- Serve cached observations independently of kube-apiserver readiness after
  certificate initialization, while the MicroShift process remains running.
- Make collection failures and observation freshness explicit for active
  inventory and pending metadata independently.
- Keep dependencies, configuration, labels, and extension points small.

### Non-Goals

- Changes to certificate renewal, activation, recovery, or certificate-driven
  restart policy.
- An endpoint that survives MicroShift exit or early initialization failure.
- Reusing the API-server `/metrics` handler or the global Prometheus registry.
- Exposing this metrics endpoint on non-loopback interfaces, through a
  Kubernetes Service/Route, or with Kubernetes API/RBAC authentication.
- An embedded OTel SDK, OTLP receiver, exporter process, or systemd unit.
- Certificate events, live TLS probing, or monitoring arbitrary workload and
  customer-supplied certificates outside the managed inventory.
- New certificate statuses or configurable status thresholds; the collector uses
  the existing certificate statuses and thresholds. No Kubernetes certificate
  status resource or persistent local observation store is added. Existing
  certificate lifetime configuration remains supported.
- Backend alert evaluation, daily report generation, or remote export by
  MicroShift.

## Proposal

### Workflow Description

1. The administrator enables the endpoint in the existing MicroShift
   configuration file or a configuration drop-in, then restarts MicroShift:

   ```yaml
   metrics:
     status: Enabled
     port: 9090
   ```

2. After certificate initialization, MicroShift starts the loopback mTLS
   listener before services whose startup waits for etcd or kube-apiserver
   readiness. The certificate collector runs immediately in the background and
   then once per minute.
3. A host-local collector scrapes `https://localhost:9090/metrics` using mTLS
   with MicroShift's managed observability client certificate and localhost CA.
   An administrator can also inspect it with:

   ```sh
   curl --noproxy '*' --fail --max-time 5 \
     --cacert /var/lib/microshift/certs/kube-apiserver-localhost-signer/ca.crt \
     --cert /var/lib/microshift/certs/admin-kubeconfig-signer/openshift-observability-client/client.crt \
     --key /var/lib/microshift/certs/admin-kubeconfig-signer/openshift-observability-client/client.key \
     https://localhost:9090/metrics
   ```

4. Preparing renewal with `microshift certs renew --serving` or `--ca` leaves
   active certificate dates and statuses unchanged. A subsequent successful
   observation reports pending renewal separately.
5. The administrator restarts MicroShift during the maintenance window. Existing
   startup code validates and activates or rejects the pending generation. The
   new process loads the resulting active serving and client CA certificates and
   observes the active files; the metrics collector does not participate in
   activation.

Setting `metrics.status: Disabled` and restarting disables the listener and
excludes `microshift-metrics-serving` from the active managed certificate chains
and rotation schedule. These settings use the normal startup-loaded
configuration; this proposal introduces no hot reload. Enabling metrics does not
change `certificates.forceRestartOnExpirationImminent` or any certificate
lifetime; it adds `microshift-metrics-serving` to the managed serving
certificates only while metrics are enabled.

### API Extensions

There are no Kubernetes API extensions, CRDs, webhooks, or API-server endpoints.
The external interfaces are a MicroShift configuration section and metric names,
types, and labels. They require compatibility review even though they are not
Kubernetes API objects.

| Configuration field | Default    | Validation and application                                 |
| ------------------- | ---------- | ---------------------------------------------------------- |
| `metrics.status`    | `Disabled` | Exactly `Enabled` or `Disabled`; applied at service start. |
| `metrics.port`      | `9090`     | Integer port 1–65535; applied at service start.            |

The listener binds strictly to loopback (`127.0.0.1:<port>` on IPv4 and
dual-stack nodes; `[::1]:<port>` on IPv6-only nodes). Exposing only the port in
configuration makes binding to non-loopback or wildcard interfaces impossible.
TLS with mutual client-certificate authentication (mTLS) is mandatory; there is
no plain-HTTP or unauthenticated mode. Invalid settings follow normal
configuration validation and prevent startup. When metrics are enabled, failure
to bind the configured port or load the required TLS credentials also prevents
MicroShift from starting.

Configuration defaults, generated schema, packaged configuration, and user
documentation must remain consistent.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Not applicable. This endpoint runs in the MicroShift host process, not a hosted
control plane or a management-cluster operator.

#### Standalone Clusters

This proposal does not change OpenShift Container Platform standalone cluster
monitoring, component metrics, or cluster-monitoring-operator configuration.

#### Single-node Deployments or MicroShift

MicroShift is the target. Collection requires no additional pod and works
without an installed OTel Collector. Disconnected deployments can scrape
locally; remote delivery is the collector's responsibility when connectivity is
available. Validate both supported MicroShift CPU architectures and RPM/bootc
installations, including SELinux enforcing mode.

#### OpenShift Kubernetes Engine

Not applicable; this does not introduce a feature into OKE installations.

### Implementation Details/Notes/Constraints

#### Shared read-only observations

Move the existing managed-chain definition from `pkg/cmd` into
`pkg/admin/certificates.NewChains`. Startup, CLI operations, and observation use
the same builder. This is an extraction, not a second hierarchy or a change to
issuance, configured validity, signing relationships, or renewal selection.

`certificates.Observe` accepts the running process's startup configuration, data
directory, operation-lock path, and observation time. It returns the public
certificate inventory, pending-record presence, and separate inventory and
pending errors. It uses the supplied time at UTC second precision, matching the
CLI's status evaluation. Certificate status remains based on encoded
`NotBefore`/`NotAfter` and inventory rotation policy, not a newly edited config
file or the requested lifetime for a future renewal.

The observation path:

1. Opens the existing certificate operation lock without creating it and takes a
   non-blocking shared lock. Contention or a missing lock produces an
   unavailable observation, not a healthy or empty inventory.
2. Checks for an interrupted activation. If recovery is needed, both inventory
   and pending state are unavailable; observation never performs recovery.
3. Calls the existing builder's `LoadInventory` to read active public
   certificates.
4. Reads and validates the bounded pending JSON record, independently of the
   active inventory. It does not traverse the staged PKI tree, read keys,
   compute activation hashes, or validate staged certificate expiration.
5. Releases the operation lock after reading. Startup and CLI writers retain
   their existing exclusive-lock behavior.

The pending reader reuses the renewal metadata format and parser. The existing
administrative `LoadPending` path must retain its stronger staged-tree checks,
including classifying a missing stage as invalid metadata. Splitting out a
metadata-only reader must not weaken startup's rejection or recovery behavior.

A structurally valid record means **renewal preparation was recorded**, not that
activation is currently possible. Its stage may have been removed, become
expired, or no longer match configuration or active files. These checks remain
the responsibility of startup and administration. Malformed records, unsupported
versions, or read failures are unknown pending state, not pending zero.

#### Certificate metric contract

All eight families are gauges. Per-certificate labels are `name`, `service`,
`role`, and `rotation_policy`, sourced from the managed inventory definition.
`status` adds a fifth label only to the status family. Node and fleet identity
belong in the collection pipeline, not in certificate-derived labels.

| Metric                                                            | Labels                        | Meaning                                                                                                                                             |
| ----------------------------------------------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `microshift_certificate_not_before_timestamp_seconds`             | Per-certificate               | Active certificate validity start, Unix seconds.                                                                                                    |
| `microshift_certificate_not_after_timestamp_seconds`              | Per-certificate               | Active certificate expiry, Unix seconds.                                                                                                            |
| `microshift_certificate_status`                                   | Per-certificate plus `status` | Five zero/one series: `Healthy`, `ExpiresSoon`, `ExpirationImminent`, `Expired`, `NotYetValid`; exactly one is 1 per observed certificate.          |
| `microshift_certificate_renewal_pending`                          | None                          | 1 when a structurally valid pending renewal metadata file exists on disk (serving or CA renewal); 0 when none exists; omitted if state is unknown.  |
| `microshift_certificate_inventory_collection_success`             | None                          | 1 when the latest active-inventory observation succeeded; otherwise 0.                                                                              |
| `microshift_certificate_inventory_last_success_timestamp_seconds` | None                          | Observation time of the last successful active-inventory observation; 0 until the first success in this process.                                    |
| `microshift_certificate_pending_collection_success`               | None                          | 1 when the latest pending-metadata observation succeeded; otherwise 0.                                                                              |
| `microshift_certificate_pending_last_success_timestamp_seconds`   | None                          | Observation time of the last successful pending-metadata observation; 0 until the first success in this process.                                    |

`microshift_certificate_renewal_pending` aggregates both `serving` and `ca`
renewal modes into a single 0/1 gauge. The on-disk pending renewal metadata file
written by `microshift certs renew` records the renewal mode and details, which
`microshift certs status` displays on demand; no separate metric is exposed for
that file's contents in this first pass.

Call the existing `CertificateInventoryEntry.StatusAt` rather than duplicating
threshold calculations. Re-evaluate on every refresh even if files did not
change, including when the clock moves. Expired or not-yet-valid certificates
are successful observations of unhealthy certificates, not collection failures.

For an inventory of N certificates, a complete snapshot contains `7*N + 5`
series. Serial numbers, fingerprints, paths, subjects, SANs, PEM contents,
credentials, arbitrary errors, and raw configuration are not labels or values.
Replacing a certificate does not create a new identity label. A replacement
snapshot removes identities no longer in the inventory.

These metrics describe **active files on disk**, consistently with the CLI; they
do not attest to certificates cached by every running component or presented on
a live TLS connection. A pending generation cannot improve active certificate
health before activation.

#### Refresh, partial results, and freshness

One background worker refreshes the snapshot immediately and every minute.
Scrapes read an immutable snapshot protected by a short mutex; they do not read
files, acquire certificate locks, generate keys, or invoke CLI commands.

Active-inventory health and pending-metadata health are tracked independently.
Each has a 0/1 collection-success gauge and a last-success timestamp recording
the observation time of its last successful read. These describe observation
health, not certificate health or process uptime. The listener can serve before
the first observation completes, and successful startup does not guarantee later
reads. The table describes the existing metric families, not separate error
metrics.

| Latest observation                                      | Certificate series | Inventory success | Inventory last success | Pending gauge | Pending success | Pending last success |
| ------------------------------------------------------- | ------------------ | ----------------- | ---------------------- | ------------- | --------------- | -------------------- |
| Before the first observation                            | Omitted            | 0                 | 0                      | Omitted       | 0               | 0                    |
| Inventory and pending state readable                    | Current snapshot   | 1                 | Updated                | 0 or 1        | 1               | Updated              |
| Inventory unreadable or not evaluable; pending readable | Omitted            | 0                 | Unchanged              | 0 or 1        | 1               | Updated              |
| Inventory readable; pending metadata invalid/unreadable | Current snapshot   | 1                 | Updated                | Omitted       | 0               | Unchanged            |
| Lock unavailable or activation requires recovery        | Omitted            | 0                 | Unchanged              | Omitted       | 0               | Unchanged            |

- If an active-inventory read fails, the completed refresh removes certificate
  series and reports `microshift_certificate_inventory_collection_success` as 0
  without updating `microshift_certificate_inventory_last_success_timestamp_seconds`.
  Previous backend samples remain historical data and must not be interpreted as
  current certificate health. If pending metadata was still readable, the
  pending metrics update independently.
- If only pending metadata fails or is corrupted, active certificate series
  continue to reflect the current successful inventory read, with
  `microshift_certificate_inventory_collection_success` at 1 and
  `microshift_certificate_inventory_last_success_timestamp_seconds` advancing.
  Pending state is omitted as unknown,
  `microshift_certificate_pending_collection_success` is 0, and
  `microshift_certificate_pending_last_success_timestamp_seconds` stays
  unchanged.
- If a refresh stalls, it has not published a new snapshot. Scrapes continue to
  return the previous snapshot, which may still report collection success as 1.

For example, an observation succeeds at 12:00 and the next read stalls. HTTPS
scrapes still succeed, but both last-success timestamps remain at 12:00.
Repeated scrapes do not establish that collection is progressing; consumers must
check the age of each last-success timestamp as well as its corresponding
success gauge.

Both last-success timestamps are retained across failed refreshes and reset to
zero on process restart. Wall-clock changes can affect both freshness and
certificate status and must be considered when diagnosing alerts.

#### Listener ownership and lifecycle

Use the already vendored Prometheus client, `net/http`, `crypto/tls`, and
MicroShift's service manager. `pkg/metrics.Service` owns an isolated registry
and accepts a variadic list of collectors through
`NewService(cfg, collectors...)`. The `Collector` interface embeds
`prometheus.Collector` and adds `Run(context.Context)` for background
collection. The service registers and starts each collector independently and
cancels their contexts on shutdown. Do not register the global Go/process or
Kubernetes registries implicitly. Collectors must publish cached, bounded
observations rather than doing blocking I/O in `Collect`.

The listener binds strictly to loopback (`127.0.0.1:<port>` on IPv4 and
dual-stack nodes; `[::1]:<port>` on IPv6-only nodes) over HTTPS and enforces
mutual TLS (`tls.RequireAndVerifyClientCert`). It serves a dedicated managed
localhost certificate (`microshift-metrics-serving`, signed by
`kube-apiserver-localhost-signer` with SANs `localhost`, `127.0.0.1`, and `::1`)
and verifies client certificates statically against MicroShift's
`admin-kubeconfig-signer` CA. This authorizes MicroShift's existing
`openshift-observability-client` and `admin-kubeconfig-client` certificates
without depending on kube-apiserver or Kubernetes RBAC, while rejecting
unauthenticated local users and workloads. `microshift-metrics-serving` is
included in `NewChains` and initialized only when `metrics.status` is `Enabled`:
when enabled, it is initialized before the listener starts, observed by the
certificate collector, and renewed by the existing controlled renewal and
rotation workflow; when disabled, it is neither created nor included in the
managed inventory or forced-restart schedule.

Each collector owns its data dependencies and unavailable-data behavior. A
future collector needing API access must wait or retry in its background work
without blocking the listener or other collectors. This proposal does not
implement an API-dependent collector.

The listener has no etcd/API readiness dependency. It starts after startup
certificate recovery, activation, and initialization have completed and the
operation lock has been released. A failure before this phase means no metrics
endpoint. A later fatal core-service failure can still stop MicroShift and the
listener; this proposal does not change that policy. This shared process
lifetime is intentional. Operators must monitor scrape failure or missing nodes
separately; core-service failure policy is not relaxed to keep metrics
available.

First-pass HTTP limits are two concurrent scrapes, a five-second metrics-handler
timeout, five-second header-read timeout, ten-second read/write timeouts,
thirty-second idle timeout, and 16 KiB request headers. Gather errors may still
expose successful families from other registered collectors. Invalid
configuration, failure to load the TLS serving certificate or client CA, or
failure to bind an enabled endpoint returns an error through the service manager
and fails startup without reporting metrics readiness. Once the listener has
started, a serving failure is logged without stopping the control plane. There
is no automatic listener retry; an administrator fixes the problem and restarts.
Operators must configure scrape-failure or missing-data alerts in their
monitoring backend; MicroShift does not install alert rules.

Service cancellation closes the listener and stops scheduling observations. The
first pass uses ordinary filesystem reads: the non-blocking operation lock does
not impose a hard timeout on an already-running filesystem read. HTTP serving
and service shutdown must not wait for that read. Do not claim arbitrary
collector code or a stuck filesystem can always be forcibly canceled.

#### OpenTelemetry integration

The selected wire format is Prometheus exposition over HTTPS with mTLS, consumed
by an OTel Prometheus receiver. It is not necessary to introduce a new metrics
SDK or an OTLP endpoint in MicroShift. Scraping reuses MicroShift's existing
`openshift-observability-client` certificate and key (signed by
`admin-kubeconfig-signer`) and verifies the server against
`kube-apiserver-localhost-signer/ca.crt`, matching the static client-certificate
authentication pattern already used by `microshift-observability` for
`node-exporter` and `kube-state-metrics` with no Kubernetes API or RBAC
dependency.

The MicroShift local metrics scrape target will be included in the
`microshift-observability` **medium** and **large** profiles, leaving the
`small` profile unchanged. That integration preserves customer-owned
configuration, attaches stable node identity, and does not automatically enable
`metrics.status` or restart MicroShift. This proposal's first implementation
slice covers the observation API, localhost mTLS listener, and certificate
metrics; the `microshift-observability` profile integration can be delivered in
a follow-up PR. Customer-managed host collectors can configure an equivalent
mTLS Prometheus scrape target. When renewed certificates are activated on a
MicroShift restart, the listener loads the new serving certificate and client CA
at startup, while the collector reloads updated TLS files from disk or restarts
through its existing systemd dependency on `microshift.service`.

See the existing [scrape-drop-in
integration](https://github.com/openshift/microshift/blob/main/docs/contributor/observability_metric_exporters.md)
and [certificate administration
guide](https://github.com/openshift/microshift/blob/main/docs/user/howto_certificates.md).

### Risks and Mitigations

- **Local access and credential expiry:** Loopback binding plus mTLS restricts
  access to local processes authorized to read an `admin-kubeconfig-signer`
  client certificate (such as `microshift-observability` or a root
  administrator), protecting certificate metadata and future internal metrics
  from unprivileged local users or host-network workloads. Keep the endpoint
  disabled by default, restrict output to approved metadata, and obtain security
  review. Because scraping relies on managed TLS credentials, allowing the
  metrics serving certificate or `openshift-observability-client` certificate to
  expire will break mTLS handshakes; mitigate this by alerting on `ExpiresSoon`,
  `ExpirationImminent`, and scrape failures, while keeping
  `microshift certs status` available locally without TLS.
- **False confidence:** pending is not activation readiness, scrape success is
  not collection success, and on-disk health is not live TLS health. Document
  these distinctions and make failures/freshness explicit.
- **PKI interference:** reuse the operation lock and public-certificate loader;
  keep mutation, private-key reads, full-tree hashing, and recovery out of the
  observer. Preserve stronger validation in administrative paths.
- **Resource pressure:** refresh once per minute, bound labels and requests,
  replace snapshots, and keep scrape work memory-only. Measure overhead on
  supported edge hardware before settling resource budgets.
- **Platform policy:** verify binding, TLS credential reads, and public-PKI
  reads on SELinux-enforcing RPM and bootc hosts. No policy change is assumed
  necessary or approved here; add only a demonstrated, narrowly scoped
  permission if testing requires it.

### Drawbacks

An additional listener and periodic reader add resource usage and a local
information surface. Cached observations can lag changes by a refresh interval.
Enforcing mTLS adds a managed localhost serving certificate and requires local
scrape clients (such as a customer-managed host collector or manual `curl`) to
hold authorized client credentials and trust the localhost CA; already-expired
credentials can also interrupt scraping. Starting after certificate
initialization deliberately leaves early startup failures outside the endpoint's
availability. A dedicated listener does not solve monitoring during a complete
MicroShift process outage.

## Alternatives (Not Implemented)

- **API-server metrics:** shares existing infrastructure but couples access to
  API startup/authentication and risks vendor modifications. The team selected a
  MicroShift-owned endpoint instead.
- **Separate exporter/systemd watcher:** can survive MicroShift exit, but adds
  another lifecycle, packaging, privilege, and compatibility boundary. That
  availability guarantee is outside the selected first scope.
- **Scheduled CLI/textfile collection:** useful for ad hoc automation, but CLI
  preparation can include recovery and is not the read-only observation API
  needed by an in-process collector.
- **OTLP push or an embedded OTel SDK:** adds pipeline configuration and remote
  dependencies to MicroShift despite an existing collector that can scrape.
- **Kubernetes events only:** useful supplementary context, but not a durable,
  periodic inventory and unavailable when the API cannot accept events.

## Open Questions

- Confirm security and observability reviewers for the endpoint and metric
  contract defined in this enhancement.
- Agree on an observability tracking epic, release target, and owners for
  collector packaging, QE, and product documentation.
- Set measured CPU, incremental memory, and scrape-latency budgets for minimum
  supported hardware. Request/time/series bounds above are implementation
  limits, not evidence that a performance budget has been met.
- Confirm metadata-only pending presence is sufficient for the first release;
  pending expiry or rejection-reason metrics would be a separate scope decision.
- Finalize the node-identity convention and migration guidance for custom
  collector configurations and upgrades alongside the medium and large profile
  integration. No remote backend is mandated.

## Test Plan

Reuse existing status, renewal, recovery, and configuration tests to verify that
extracting the chain definition and metadata parser preserves merged behavior.
The observability-specific coverage should focus on these boundaries:

- At a supplied time, metrics match `StatusAt` for all five statuses, both
  rotation policies, short/custom encoded lifetimes, and clock movement without
  certificate replacement. Check metric types, labels, zero/one encoding, and
  removal of obsolete identities.
- Observation reads public certificates even with invalid private-key contents,
  leaves files unchanged, never creates a missing operation lock, never repairs
  an interrupted activation, and does not access staged trees for metadata-only
  pending reporting. Administrative readers still reject a missing stage.
- Malformed/unsupported pending records, missing certificates, lock contention,
  and partial failures follow the table above, including verifying that
  pending-only failures keep active certificate series fresh and advance
  `microshift_certificate_inventory_last_success_timestamp_seconds` while
  reporting `microshift_certificate_pending_collection_success` as 0. A
  subsequent successful refresh restores current data and advances both
  last-success timestamps.
- Exercise concurrent scrapes and refreshes with the race detector. Demonstrate
  that a slow observation does not block a second cached collector or listener
  shutdown; distinguish cancellation of scheduling from in-flight filesystem
  I/O.
- Validate defaults, configuration drop-ins, port validation, loopback-only
  binding on IPv4/dual-stack and IPv6-only hosts, disabled operation (confirming
  `microshift-metrics-serving` is not created on upgrade and is excluded from
  the managed inventory and forced-restart schedule whenever `metrics.status` is
  `Disabled`), mTLS enforcement (rejecting plain HTTP, missing client
  certificates, and untrusted client certificates; accepting
  `openshift-observability-client` and `admin-kubeconfig-client`), startup
  failure on an occupied port or missing TLS credentials, and operation without
  API readiness or an installed OTel Collector.
- On a real MicroShift host, compare inventory identities and dates to CLI
  output; prepare renewal while running and verify active series do not change;
  restart and verify activated/rejected pending state and continued mTLS
  scraping on the next observation. Include custom validity and warn-only
  restart policy.
- Run RPM/bootc and architecture coverage with SELinux enforcing. Verify no
  non-loopback listener, unauthenticated access, secret-bearing output, new
  unsolicited outbound traffic, or change to certificate
  startup/renewal/recovery semantics.
- In the later integration slice, verify the medium and large bundled presets
  (confirming the small preset remains unchanged) and a customer-managed host
  collector, stable fleet identity, customized config preservation,
  scrape/collection failures, and resource overhead.

Unit tests and a listener smoke test are not substitutes for host lifecycle,
SELinux, full renewal, or end-to-end OTel validation.

## Graduation Criteria

The feature targets GA directly, following the certificate-renewal enhancement.
The criteria below define release readiness, not a separate preview rollout. The
endpoint remains opt-in and disabled by default.

### Dev Preview -> Tech Preview

N/A. This feature is targeted for GA directly.

### Tech Preview -> GA

- Shared read-only certificate observations, the local metrics service, and
  certificate metrics are implemented with the configuration and metric contract
  defined here.
- Automated unit and end-to-end coverage runs in CI on supported RPM/bootc
  deployments and architectures with SELinux enforcing. Coverage includes
  renewal, activation/recovery, custom validity, restart policy, API-server
  unavailability, and upgrade/rollback behavior without changing the existing
  certificate lifecycle.
- End-to-end scraping through an OTel Collector is validated. The separate
  integration slice covers the medium and large bundled presets and
  customer-managed collectors, preserves customized configuration, and provides
  stable node identity.
- ProdSec review is completed, including loopback-only binding, mTLS
  client-certificate authentication, and the absence of private keys or
  sensitive configuration in output.
- CPU, incremental memory, and scrape latency are measured on minimum supported
  hardware and meet budgets agreed with the MicroShift team.
- Metric names, types, labels, and status values are documented and validated in
  CI, including partial failures, freshness, and active-versus-pending state.
- End-user documentation is published in `openshift-docs`, covering enablement,
  collector setup, upgrade/rollback, troubleshooting, and alerting examples that
  distinguish unhealthy certificates from missing or stale observations.

### Removing a deprecated feature

Not applicable to this addition. A future removal or incompatible metric change
requires a separately documented deprecation and consumer migration plan.

## Upgrade / Downgrade Strategy

The endpoint is disabled by default and requires no new persistent observation
state. Existing certificate files and renewal records keep their formats and
owners; metrics do not write them. Upgrading with the default
`metrics.status: Disabled` does not create `microshift-metrics-serving` or alter
the managed certificate inventory or forced-restart schedule. The
`microshift-metrics-serving` certificate is initialized on startup and included
in managed rotation only when an administrator explicitly sets
`metrics.status: Enabled`; setting `metrics.status: Disabled` on a later restart
excludes it from the active chains and restart schedule again. Existing
administrators therefore retain their exact renewal and restart behavior unless
they explicitly enable metrics.

Preserve user configuration during package upgrades. Downgrading to a version
without this feature removes the endpoint; remove its configuration section and
scrape target as appropriate for that version. Do not promise older binaries
recognize the new settings. With bootc/OSTree, deployment rollback is not a PKI
rollback: certificate material in persistent data remains subject to the
existing certificate lifecycle.

Collector packaging changes for the medium and large profiles must preserve
customized presets/drop-ins and document how operators opt into the scrape
target. They are not part of the initial endpoint-only implementation.

## Version Skew Strategy

There is no cross-node protocol: each collector scrapes its local MicroShift
instance. Older MicroShift versions will have no target or certificate families;
fleet queries must handle missing nodes and mixed rollout versions. Metric
names, types, labels, and status values follow the contract defined here. Once
released, incompatible changes require a compatibility/deprecation plan.

Shared parsing avoids a second interpretation of renewal metadata. An unknown
pending version makes that signal unavailable without changing or quarantining
the record. A readable active inventory can still be exported independently.

## Operational Aspects of API Extensions

No Kubernetes API objects or API availability guarantees are added. Configure
the listener through host configuration and restart MicroShift to apply changes.
Kubernetes RBAC and API-server audit requests are not part of this local
endpoint; transport security and local access control use loopback mTLS with
MicroShift's managed certificates. Existing CLI structured-output contracts are
unchanged.

Endpoint availability, active-inventory collection success and freshness,
pending-metadata collection success and freshness, certificate status, and
pending presence are distinct signals. Backends must not treat an absent metric
as zero or a successful HTTPS response as proof of healthy certificates.

## Support Procedures

1. Confirm the running MicroShift version, startup-loaded metrics configuration,
   and whether the process is alive. Editing configuration alone does not change
   the active listener.
2. Check the journal for listener startup, bind, or TLS credential load errors
   and inspect the loopback listener. If startup failed before certificate
   initialization completed, diagnose that failure through the existing logs and
   certificate CLI.
3. Scrape locally over HTTPS with mTLS and without a proxy using the localhost
   CA and an `admin-kubeconfig-signer` client certificate. Check both inventory
   and pending collection success and last-success ages before interpreting
   certificate metrics; account for system clock changes. If TLS handshakes fail
   because local certificates have already expired, use `microshift certs status`
   locally to inspect the PKI.
4. Use `microshift certs status` to investigate collection failures and inspect
   active and pending information. The collector does not log individual
   observation errors. Lock contention can temporarily make collection
   unavailable during a renewal; allow a subsequent refresh after that operation
   finishes.
5. Do not delete or repair certificate transaction files to restore metrics. Use
   documented certificate administration and startup recovery procedures.
6. If local scraping works but fleet data is missing, investigate the optional
   collector's target, process, identity, and export pipeline separately.

Support bundles should include relevant configuration and service diagnostics
using existing redaction rules, never private keys or raw credential-bearing
configuration added specifically for this collector.

## Infrastructure Needed

No new production service or hosted infrastructure is required. Use existing
MicroShift host/bootc CI for lifecycle and SELinux coverage, plus the existing
observability test infrastructure for the later collector-integration slice.
