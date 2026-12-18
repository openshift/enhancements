---
title: test-suites
authors:
  - "@kenzhang"
reviewers:
  - "@dgoodwin"
  - "@jogeo"
  - "@miyadav"
approvers:
  - "@dgoodwin"
api-approvers:
  - None
creation-date: 2026-07-31
last-updated: 2026-11-04
tracking-link:
  - https://redhat.atlassian.net/browse/OCPQUAL-1
status: provisional
---

# Test Suites

## Summary

OpenShift test suites today are a flat model: suite membership is encoded
as `[Suite:...]` strings in test names, conformance is very large, and
each test separately declares whether its failures block (OTE's
`Informing()` / `Blocking()` lifecycle).

This enhancement replaces that with four ordered suites — `candidate`,
`active`, `stable`, and `minimal` — and makes **suite membership the only
lifecycle concept**. Each test declares the suites it belongs to directly
in its metadata. Whether a failure matters is a property of *where a
suite runs* (which jobs, whether Component Readiness covers it, whether
it gates payloads), not a per-test flag. New tests start in `candidate`,
and a scheduled lifecycle agent promotes them forward on measured
evidence by opening pull requests. Tests are never demoted.

## Motivation

- **Conformance is too large and too slow**, and payload and presubmit
  signal is diluted by tests that have no established track record.
- **Informing tests languish.** Promoting a test requires a human to
  notice it is eligible and open a PR. In practice this rarely happens:
  informing tests sit indefinitely, whether long since stable or
  chronically broken.
- **Two overlapping concepts.** Today a test has both a suite (in its
  name) and a lifecycle (`Informing()` / `Blocking()`), and the two
  interact implicitly. Changing a suite means renaming the test, which
  breaks its history.
- **Sharding is implicit**, which makes scheduling unpredictable in
  constrained environments such as vSphere.

### User Stories

- As a test author, I want to add a test without risk to release signal,
  and have it promoted automatically once it proves itself.
- As a test author, I want to see which suites my test runs in by reading
  its definition.
- As a release engineer, I want payloads gated only by tests with a
  proven record of stability across releases.
- As a developer, I want presubmits to run a small, fast, reliable set of
  core tests.
- As a CI infrastructure engineer, I want explicitly sharded suites with
  balanced runtimes so jobs schedule predictably.

### Goals

1. Make explicit, per-test suite membership the single mechanism for both
   organizing tests and expressing their maturity.
2. Define four suites with clear run locations and graduation criteria.
3. Shrink what runs on presubmits (`minimal`) and payloads (`stable` +
   `minimal`) to tests with proven stability.
4. Drive promotion and shard balancing with a scheduled agent that opens
   PRs, so promotion happens without manual toil.
5. Provide explicit, balanced shards.

### Non-Goals

1. Fully autonomous merging. The agent opens PRs; humans approve them.
2. Demotion. Neither the agent nor humans move a test to a lower suite
   (see [No Demotion](#no-demotion)).
3. Changing how individual tests are written (Ginkgo, etc.).
4. Defining every CI job; those live in `openshift/release`.

## Proposal

### The Suites

```text
candidate --(3 weeks, >=95%)--> active --(2 releases, >=98%)--> stable --(designated core)--> minimal
```

| Suite | Contains | Runs on | Component Readiness | Promotion out |
|-------|----------|---------|---------------------|---------------|
| `candidate` | New and recently-added tests, plus today's informing tests | Dedicated periodic jobs only | No | Agent: at least 3 weeks in `candidate` (one full sprint), `>= 95%` pass rate |
| `active` | Tests graduated from `candidate`; existing flaky tests | Periodic jobs only | Yes | Agent: `>= 98%` pass rate, and at least 2 OCP releases since the test first appeared (added at any point in 5.0, eligible in 5.2) |
| `stable` | Tests with proven stability | Payloads and periodics | Yes | Human or agent designates the test as critical product functionality |
| `minimal` | Core cluster functionality; logically part of `stable` | Presubmits, payloads, periodics, and every `stable-01` run | Yes | — |

Each suite is split into parallel and serial forms, and `candidate`,
`active`, and `stable` carry their shard in the suite name, for example
`openshift/conformance/parallel/active-02` or
`openshift/conformance/serial/stable-01`. Every sharded suite starts with
a single `01` shard; the agent adds shards only when a suite's runtime
demands it (see [Shards](#shards)).

`minimal` exists in both modes (`openshift/conformance/parallel/minimal`
and `openshift/conformance/serial/minimal`) and is never sharded. It is
part of `stable`: each mode's `minimal` declares that mode's `stable-01` as
its parent, so a `stable-01` run includes all of `minimal`, and `minimal`
runs once per stable run rather than once per shard. A test promoted to
`minimal` *moves* out of its stable shard instead of being listed in both,
so core tests are never run twice and never dropped from a stable run.
Presubmits run `minimal` directly.

**Gating is per job, not per test.** A `candidate` failure cannot block a
payload or presubmit because `candidate` is not run there — the guarantee
comes from *where the suite runs*, not from any per-test flag. The agent
is effectively the only consumer of `candidate` results: it looks for
tests to promote and for new tests that are broken and whose owners
should be told.

OTE's native per-test lifecycle (`Informing()` / `Blocking()`) is **not**
replaced by this model; other systems still consume it, so a test keeps
whatever it already declares. The executor reads that field to decide
whether a failure is fatal, and it **defaults to blocking** when absent.
Suite membership and this field are tied together by a single agent
action: **when the agent promotes a test out of `candidate` (into
`active`), it removes any `Informing()` the test carries, and it never
adds `Informing()` or `Blocking()` anywhere.** The consequences:

- `candidate` tests keep whatever native lifecycle they already have;
  their failures are harmless regardless, because `candidate` runs only in
  dedicated periodic jobs.
- `active`, `stable`, and `minimal` tests therefore never carry
  `Informing()`, so they are natively blocking. `active` runs periodics
  only, so a failure reddens its periodic (and is seen by Component
  Readiness) without gating a payload; `stable`/`minimal` run on payloads
  and gate them. No per-test flag is needed to express this — it falls out
  of job placement plus the single removal rule.

These suites are changed only by the agent; CodeRabbit flags
inconsistencies (for example an `active` test still carrying
`Informing()`) in review rather than a build-time check enforcing it.

### Workflow Description

**test author** writes a test in their component repository.
**lifecycle agent** is a scheduled automation — expected to run as a
chai scheduled task — that promotes tests and
rebalances shards by opening PRs.
**approver** is a QSE engineer, or after a response window, an architect
or staff engineer, who approves agent PRs.

#### Adding a test

The author writes the test with no suite metadata:

```go
g.It("should do the thing", func() { ... })
```

If the test is selected by today's conformance qualifier (and is not
already in another suite), the agent picks it up on its next run and opens
a PR that assigns it a candidate shard, so a test's suites can always be
read from its definition (see [Shards](#shards)). A test that does not run
as conformance today is not swept in. The author writes no suite metadata;
the agent is what makes membership explicit:

```go
g.It("should do the thing",
    ote.Suites("openshift/conformance/parallel/candidate-03"),
    func() { ... },
)
```

#### Promotion

On each run, the agent evaluates every test against the criteria for its
current suite and opens a PR for each eligible test that rewrites its
suite list. Over its life, the test above changes like this:

```go
// candidate -> active (agent): the suite is rewritten, and any
// ote.Informing() the test carried is removed in the same PR, so the test
// becomes natively blocking (see "Gating is per job, not per test").
g.It("should do the thing",
    ote.Suites("openshift/conformance/parallel/active-02"),
    func() { ... },
)

// active -> stable (agent)
g.It("should do the thing",
    ote.Suites("openshift/conformance/parallel/stable-05"),
    func() { ... },
)

// stable -> minimal (human or agent designates it as core)
g.It("should do the thing",
    ote.Suites("openshift/conformance/parallel/minimal"),
    func() { ... },
)
```

Every transition is a single edit to a single test. Sibling tests for the
same feature are unaffected.

#### Override: straight to stable

A human may decide a new test should skip `candidate` and `active` and
opt into payload gating and regression coverage immediately, by authoring
it directly into a `stable` (or `minimal`) suite:

```go
g.It("should never lose etcd quorum during upgrade",
    ote.Suites("openshift/conformance/parallel/stable-03"),
    func() { ... },
)
```

This requires explicit approval (approver set TBD, see
[Open Questions](#open-questions-optional)). The agent reports any test
that first appears in a lifecycle suite other than `candidate` without an
approved override; dedicated suites (see
[Dedicated suites](#dedicated-suites)) are not managed by the agent and
are exempt.

Because the agent never demotes (see [No Demotion](#no-demotion)), an
override is a deliberate, one-way commitment: the test gates payloads from
its first run with no automatic rollback if it proves flaky. A flaky
overridden test can only be corrected by a human PR. This is why the
override is gated on explicit approval and is expected to be rare.

#### No Demotion

Tests only move forward. If a test that was passing starts failing, that
is a regression. It is caught by Component Readiness (`active`,
`stable`, `minimal`) and, for `stable` and `minimal`, treated as a release
blocker under the existing process. It is not grounds to move the test
back to a lower suite. Neither the agent nor humans demote tests. An
escape hatch for exceptional cases may be needed someday; if it is added,
it will require heavy approvals and is out of scope here.

#### Tests stuck in candidate

Tests that never meet the bar to leave `candidate` are the same problem
as tests stuck in informing today, and the agent is the solution. It
identifies `candidate` tests that are failing, or that have stalled below
the promotion bar, and notifies the owning team. The notification
mechanism is an open question.

#### Dedicated suites

Some tests must run only in their own job, because their setup
reconfigures the shared cluster or they need an uncommon configuration
(etcd scaling, realtime nodes, external OIDC). They simply declare that
suite:

```go
g.It("should scale etcd from three to five members [Serial]",
    ote.Suites("openshift/etcd-scaling"),
    func() { ... },
)
```

A test in a dedicated suite is not in the lifecycle suites, and the agent
does not manage it. The owning team chooses the job's cadence and tier;
Component Readiness monitors it like any other job. Jobs that run too
rarely for normal regression analysis (roughly less than daily) are
marked as spot-check in the Sippy variant registry by developers.

Existing dedicated suites that select tests by their own `[Suite:...]` name
strings (for example `openshift/etcd/scaling`) are unchanged. Their name
strings are not deprecated, and their owning teams may move them to
`ote.Suites` at any time. New dedicated suites use `ote.Suites`.

### API Extensions

None. This enhancement adds no CRDs, webhooks, or API changes.

### Topology Considerations

#### Hypershift / Hosted Control Planes

No unique considerations; the suites apply regardless of topology.

#### Standalone Clusters

The suites are fully applicable to standalone clusters.

#### Single-node Deployments or MicroShift

No additional resource consumption.

#### OpenShift Kubernetes Engine

No dependency on features excluded from OKE.

### Implementation Details/Notes/Constraints

#### Declaring suites

A small, backward-compatible OTE addition: an `ote.Suites(names...)`
decorator that emits one reserved-prefix Ginkgo label per suite. Ginkgo
labels are not part of the test name, so changing a test's suites never
changes its name or breaks its history, unlike today's `[Suite:...]` name
strings. OTE also provides `ote.SuiteQualifier(name)`, which builds the
suite's selection expression from the plain suite name; the label
encoding (required because Ginkgo labels cannot contain `/`) is entirely
encapsulated in OTE and never written by hand.

Origin defines the lifecycle suites in its static suite table. Because
membership is declared on the test, each suite's qualifier is a trivial
lookup that can be generated rather than hand-written:

```go
ginkgo.TestSuite{
    Name: "openshift/conformance/parallel/stable-05",
    Qualifiers: []string{
        withStandardEarlyOrLateTests(ote.SuiteQualifier("openshift/conformance/parallel/stable-05")),
    },
}
```

Static suite qualifiers apply across all extension binaries, so tests
from any repository can join any registered suite. The
`withStandardEarlyOrLateTests` wrapper adds the standard `[Early]`/`[Late]`
tests to every lifecycle suite (see
[`[Early]` and `[Late]` tests](#early-and-late-tests)).

Each mode's `minimal` is registered the same way, with that mode's
`stable-01` as its parent so that `stable-01` includes it:

```go
ginkgo.TestSuite{
    Name:    "openshift/conformance/parallel/minimal",
    Parents: []string{"openshift/conformance/parallel/stable-01"},
    Qualifiers: []string{
        withStandardEarlyOrLateTests(ote.SuiteQualifier("openshift/conformance/parallel/minimal")),
    },
}
```

**Result attribution.** Because a test's suite never appears in its name,
the suite a run executed is reported as a JUnit property on the testsuite
element rather than by changing the suite name —
`openshift-tests:selected-suite`, carrying the full suite name (e.g.
`openshift/conformance/parallel/active-02`, which already encodes the
stage and shard). Downstream consumers (Sippy, Component Readiness)
attribute results from this property, so a test's result history is
unaffected by promotion or shard rebalancing, which would change the
suite but never the test's name.

#### Validation

Membership consistency is a property of a test's own source — its
`ote.Suites(...)` declarations and its name are in the same file — so
CodeRabbit checks it in PR review:

- **Membership consistency:** a test should be in exactly one lifecycle
  suite/shard, not in both a lifecycle and a dedicated suite, and its
  suite's mode should match its name (`[Serial]` in a serial suite,
  parallel otherwise). Standard `[Early]`/`[Late]` tests are the exception
  and carry no lifecycle suite (see
  [`[Early]` and `[Late]` tests](#early-and-late-tests)).

#### Shards

- **`active` and `stable`**: the agent writes the shard explicitly as part
  of the suite name, and rebalances by rewriting it. Target: every shard
  within 10% of mean runtime, using per-test runtimes from Sippy. Every
  sharded suite (`candidate`, `active`, `stable` — `minimal` is never
  sharded) starts with a single `01` shard; the agent adds shards only
  when a suite's runtime demands it, so suites that stay short (likely
  `active`) may never be sharded further. `minimal` runs as part of
  `stable-01`, so its runtime counts toward `stable-01` when balancing.
- **`candidate`**: the agent assigns the shard explicitly, the same way it
  does for `active` and `stable` — by writing `ote.Suites(candidate-NN)`
  into the test's source and rebalancing by rewriting it. A test becomes a
  candidate only if it (a) is selected by today's conformance qualifier —
  the same positive membership rule the existing
  `openshift/conformance/parallel` / `.../serial` suites use — and (b) is
  not already placed in another registered suite. This deliberately uses
  the *current conformance selection*, not "any unclaimed test": a test
  that does not run as conformance today (for example a disabled,
  niche-job-only, or dedicated-suite test) is **not** swept into
  `candidate`, matching current behavior. Standard `[Early]`/`[Late]` tests
  are never assigned a shard (see
  [`[Early]` and `[Late]` tests](#early-and-late-tests)). A new conformance
  test starts running in `candidate` once the agent adds its suite.
- **Registry**: a shard exists only when both its static suite in origin
  and its CI job in `openshift/release` have merged. The agent never
  assigns a test to an unregistered shard; it registers new shards first.
  The one exception is migration seeding during the transition (see
  [Migration](#migration)). A configurable per-suite maximum bounds the
  number of shards. When
  that maximum is reached and shards still exceed the runtime target,
  the agent flags the suite for human attention.

#### `[Early]` and `[Late]` tests

`[Early]` and `[Late]` tests check cluster invariants before and after the
rest of a run. Today, `openshift-tests` runs them in every invocation of a
suite that includes them, including every shard of a sharded job, and a
*standard* `[Early]`/`[Late]` test — one tagged
`[Suite:openshift/conformance/parallel]` — is included in both conformance
suites and in 16 dedicated suites through `withStandardEarlyOrLateTests`.
The new suites keep that behavior:

- **Standard `[Early]`/`[Late]` tests run in every lifecycle job.** Every
  lifecycle suite's qualifier — each shard in both modes, and `minimal` —
  includes them: `withStandardEarlyOrLateTests(ote.SuiteQualifier(name))`.
  They therefore carry no lifecycle suite of their own, are excepted from
  the one-lifecycle-suite rule, and are never assigned a shard, seeded, or
  promoted. As with any test, gating follows the job: they gate payloads in
  `stable` and `minimal` jobs, and fail only their own periodic in
  `candidate` and `active` jobs.
- **The dedicated suites that include them today are unchanged.**
- **Other `[Early]`/`[Late]` tests are ordinary tests.** A `[Serial]` one
  runs only in serial conformance today, and is placed in a serial
  lifecycle suite like any other test. One already tagged for another suite
  (for example `[Suite:upgrade]`) is not conformance and is out of scope.

During the transition this relies on the legacy
`[Suite:openshift/conformance/parallel]` name tag, which stays until the old
suites are removed (see
[Removing a deprecated feature](#removing-a-deprecated-feature)).

#### Promotion criteria

- **Measurement**: completed runs only. Aborted and infrastructure-failed
  runs are excluded, and flake attribution follows existing Sippy and
  Component Readiness definitions. A minimum sample count applies before
  any promotion.
- **`candidate` → `active`**: at least 3 weeks in `candidate` and a
  `>= 95%` pass rate.
- **`active` → `stable`**: a `>= 98%` pass rate, at least 2 OCP releases
  since first appearance (from CI result history, not stored metadata), and
  no per-variant regressions. "2 OCP releases" means two main-line releases
  have gone GA after the test first appeared; releases without a GA date,
  such as a parallel stream, do not count. A test added at any point during
  5.0 development therefore sees the 5.0 and 5.1 GAs and becomes eligible
  during 5.2. Promotion uses Component
  Readiness's per-variant analysis so a test that passes on one platform
  but fails on another is not promoted. "No per-variant regressions" means
  no *open* regression for the test in the current release's main
  Component Readiness view (for example `5.1-main`), where the current
  release is the oldest main-line release that has not yet gone GA; a
  regression that has since
  closed does not block. Using the main view means the same jobs count:
  `blocking`, `informing`, and `standard` job tiers, plus spot-check jobs
  over their longer window. Jobs in other tiers, such as `hidden` and the
  `candidate` job tier (unrelated to the `candidate` suite), do not count.
  Seeding applies the same definition.
- **Renamed tests**: a renamed test keeps its history when ci-test-mapping
  links its old and new names under the same test ID. Otherwise it is
  treated as a new test. This applies to promotion and to seeding.
- **`stable` → `minimal`**: a human or the agent designates the test as
  critical product functionality. A repeatable rule for this is an open
  question.

#### The lifecycle agent

A scheduled automation — expected to run as a chai scheduled task —
that works from source. Every static OTE extension
registers itself in origin, so origin holds the authoritative list of
test-producing repositories. The agent starts from that list and walks
each repository's test source to determine, per test, its current suites
(`ote.Suites(...)`) and whether it is conformance-selected. On each run it:

1. Reads the list of registered OTE repositories from origin and walks
   each repo's source to build the current test-to-suite picture.
2. Opens PRs assigning a candidate shard to conformance-selected tests
   that have none yet (daily or weekly; the other tasks can run less
   often).
3. Opens promotion PRs for eligible tests, using pass-rate and age data
   from Sippy and Component Readiness.
4. Opens shard rebalancing PRs, registering new shards first if needed.
5. Notifies owning teams about broken or stalled `candidate` tests.

The agent never merges. Promotion and rebalancing PRs follow a
response-window policy: the owning team has a defined number of days to
respond, after which an architect or staff engineer may approve. Walking
the registered repositories gives both the repository list and each test's
source location, which the agent needs to edit the test in place.

#### Upstream Kubernetes tests

In-tree Kubernetes e2e tests, run through the `k8s-tests-ext` extension in
openshift/kubernetes, are the only large test set whose source we do not
edit. Every other extension binary is OpenShift-authored and declares
suites inline. For upstream tests, `k8s-tests-ext` assigns suites
centrally from a rules table instead of inline. Tests carrying the
upstream `[Conformance]` label reach `minimal` without the rules table:
`k8s-tests-ext` already registers `kubernetes/conformance/parallel/minimal`
and `kubernetes/conformance/serial/minimal`, which select those tests and
declare `openshift/conformance/{parallel,serial}/minimal` as their parents,
so once origin registers the `minimal` suites they include those tests.
This graft into `minimal` is reserved for upstream tests; downstream tests
join `minimal` only through `ote.Suites`. Other upstream tests are placed by
history (see [Migration](#migration)) and then follow the normal
lifecycle.

#### Job plan

| Suite | Presubmits | Payloads | Periodics |
|-------|-----------|----------|-----------|
| `candidate` | | | Dedicated candidate jobs |
| `active` | | | Yes |
| `stable` | | Yes | Yes |
| `minimal` | Yes | Yes (through `stable-01`) | Yes (through `stable-01`) |

Existing jobs keep their names. Because payload jobs run only tests that
have graduated on sustained pass-rate evidence, there is an opportunity
to reduce or eliminate aggregation for some payload jobs. That will be
evaluated during validation.

A possible follow-up: component-scoped presubmits that run `minimal` plus
the tests owned by the component under test. Each repository's component
is read from its root `OWNERS` file and matched against a `Component`
tag on tests. This is separable from this enhancement.

#### Migration

Existing tests are seeded from history instead of restarting everyone in
`candidate`:

- Tests marked `Informing()` today go to `candidate`.
- Recently-added tests go to `candidate` as well: they have not yet
  proven themselves, so they follow the normal path rather than starting
  in `active`. A test is recently added if it first appeared during the
  current release's development, that is, after the most recent GA.
- Tests that meet the `stable` bar historically — a `>= 98%` pass rate,
  at least 2 OCP releases since first appearance, and no per-variant
  regressions — go to `stable`. Today's gating conformance tests are
  expected to be most of them, but gating today does not qualify a test on
  its own.
- Upstream `[Conformance]` tests are already in `minimal` through
  `k8s-tests-ext` (see [Upstream Kubernetes tests](#upstream-kubernetes-tests))
  and need no seeding. Downstream tests are designated core afterward, case
  by case.
- Standard `[Early]`/`[Late]` tests are not seeded; every lifecycle suite
  includes them (see [`[Early]` and `[Late]` tests](#early-and-late-tests)).
- Everything else goes to `active`.

Seeding must complete before the agent begins assigning candidate shards.
The agent's candidate assignment is scoped to today's conformance
selection, so only conformance tests are affected — but a mature test not
yet seeded would be assigned `candidate` and start over, so history-based
seeding must run first.

While the old suites still run, they select every conformance test by its
`[Suite:...]` name tag, so seeding cannot remove a test from any run. During
this period, seeding may reference shards whose static suite is registered
in origin before their `openshift/release` jobs exist. The registry rule (see
[Shards](#shards)) applies without exception to rebalancing, to new shards,
and to everything after the old suites are removed.

The conformance name strings (`[Suite:openshift/conformance/...]`) are
deprecated along with the old conformance suites. Dedicated suites that
select their tests by their own `[Suite:...]` name strings keep doing so;
see [Dedicated suites](#dedicated-suites). The
per-test `Informing()` / `Blocking()` lifecycle is kept: other systems
still consume it, and the agent still removes `Informing()` when
promoting a test out of `candidate` (see
[The Suites](#the-suites)).

### Risks and Mitigations

**Risk**: Agent PRs stall waiting for review, recreating the backlog.
**Mitigation**: A response-window policy after which an architect or
staff engineer may approve.

**Risk**: A test passes in `candidate` jobs but fails on variants those
jobs do not cover.
**Mitigation**: `active` is covered by Component Readiness, so these
failures surface there before the test reaches payloads. `active` →
`stable` promotion uses per-variant analysis.

**Risk**: Tests accumulate in `candidate` indefinitely.
**Mitigation**: The agent notifies owners about broken and stalled
candidates. This is the same problem informing tests have today, now with
an owner.

**Risk**: Component teams resist losing payload and presubmit coverage
for their tests while the tests mature.
**Mitigation**: The straight-to-`stable` override, and history-based
migration seeding so existing stable tests keep gating from day one.

### Drawbacks

- New tests take at least two releases to gate payloads unless a human
  uses the override.
- Shard rebalancing creates a steady stream of PRs to review.
- Migration requires coordination across many component teams.

## Alternatives (Not Implemented)

1. **A `Lifecycle` tag with suites derived from tags** (the previous
   revision of this enhancement). Tests carried a four-value
   `Lifecycle` tag plus `Shard` and `Criticality` tags, and CEL
   qualifiers derived membership from them. Rejected because it kept two
   lifecycle concepts (the tag and OTE's native `Informing()`) that had
   to be kept in sync, and it encoded each test's single suite as several
   coordinates.
2. **Auto-sharding.** Less maintenance, but it does not give the
   scheduling control constrained environments such as vSphere need.
3. **Suites defined only in CI job configuration.** This separates test
   organization from test definition and makes it harder for component
   teams to manage their tests.

## Open Questions [optional]

1. How the agent notifies teams about broken or stalled `candidate`
   tests.
2. A repeatable rule for designating `minimal` (core) tests.
3. Pass-rate sample minimums and measurement windows, to be confirmed
   with TRT.
4. Who approves the straight-to-`stable` override, and where approved
   overrides are recorded so the agent can distinguish them from
   unapproved ones when reporting.
5. Which variants the `candidate` jobs cover, and how often they run.
6. Whether payload jobs running `stable` + `minimal` can drop
   aggregation.
7. Naming for new `candidate` and `active` periodic jobs.
8. Whether a new standard `[Early]`/`[Late]` test needs a way to mature
   before it gates payloads. Because every lifecycle suite includes these
   tests, a new one gates payloads from its first run, as it does today.

## Test Plan

- Verify origin's aggregation produces the expected membership for each
  suite, and that CodeRabbit flags membership-consistency violations in
  review.
- Run the new suites in non-gating jobs alongside existing jobs to
  compare coverage and runtime before cutover.
- Dry-run the agent against historical Sippy data and review its
  promotion and rebalancing decisions before it opens real PRs.

## Graduation Criteria

### Dev Preview -> Tech Preview

- `ote.Suites`, the static suite registrations in origin, and the new
  suites are available.
- Non-gating validation jobs run alongside existing jobs.
- The agent runs in dry-run mode.
- At least one component team has migrated.

### Tech Preview -> GA

- All component teams have migrated, and upstream tests are assigned
  centrally.
- The agent is live and opening promotion and rebalancing PRs.
- Payload and presubmit jobs run `stable` + `minimal` and `minimal`
  respectively.

### Removing a deprecated feature

- Announce deprecation of the conformance name strings
  (`[Suite:openshift/conformance/...]`) and the old conformance suites.
- Before removing them, change `withStandardEarlyOrLateTests` to identify
  standard `[Early]`/`[Late]` tests without the
  `[Suite:openshift/conformance/parallel]` name tag, so the lifecycle suites
  and the dedicated suites that use it keep including those tests.
- Remove them one full release after GA.

## Upgrade / Downgrade Strategy

Not applicable; CI test infrastructure only.

## Version Skew Strategy

Not applicable; CI test infrastructure only.

## Operational Aspects of API Extensions

Not applicable; no API extensions.

## Support Procedures

Not applicable; does not affect production clusters.

## Infrastructure Needed [optional]

| Dependency | Owner | Needed by |
|------------|-------|-----------|
| `ote.Suites` decorator | TBD (QSE + Test Platform) | Tech Preview |
| Origin static suite registrations | TBD (QSE + Test Platform) | Tech Preview |
| `candidate` periodic jobs and non-gating validation jobs | TBD (QSE + Test Platform) | Tech Preview |
| Pass-rate, per-variant, first-appearance, runtime, and release-date queries (Sippy and BigQuery) | TBD (TRT) | Before the agent leaves dry-run |
| Registered OTE repository list in origin, and walking it to map tests to source | TBD (QSE + Test Platform) | Full agent coverage |
| Lifecycle agent scheduled task | TBD (QSE) | GA |
