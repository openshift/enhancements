---
title: pki-state-observability
authors:
  - "@csrwng"
reviewers:
  - "@everettraven" # author of the pki.openshift.io API, standalone design
  - "@benluddy" # kube-apiserver, reviewer of the pki.openshift.io API
approvers:
  - "@everettraven"
api-approvers:
  - "@everettraven"
creation-date: 2026-12-15
last-updated: 2026-12-15
status: provisional
tracking-link:
  - https://issues.redhat.com/browse/OCPSTRAT-4060
see-also:
  - "/enhancements/security/tls-artifacts-registry.md"
  - "/enhancements/security/internal-pki-config.md"
---

# PKI State Observability

## Summary

Make the PKI of an OpenShift cluster observable through the API: which
signers, leaf certificates, and CA bundles exist, who issued what, and which
bundles trust which signers. Standalone clusters get one custom resource per
certificate and bundle in a new `pki.openshift.io/v1` group
([openshift/api#3233](https://github.com/openshift/api/pull/3233)). That shape
does not carry over to hosted control planes, where hundreds of control
planes share one management cluster. This document outlines the standalone
design and lays out the options for HyperShift. It does not pick one.

## Motivation

On-demand rotation of PKI material, needed for the move to post-quantum
algorithms, requires knowing the current state of every certificate and trust
bundle and how they relate. Today that state is only implicit in Secrets and
ConfigMaps.

### User Stories

* As a cluster administrator, I want to list every signer, leaf certificate,
  and CA bundle with its algorithm and issuer, so that I can tell whether my
  cluster still uses a given algorithm or signer.
* As an OpenShift engineer, I want a machine-readable graph of signers,
  leaves, and bundles, so that rotation controllers can tell when it is safe
  to switch signers or drop trust.
* As a hosted control plane service provider, I want the same visibility for
  every hosted control plane, so that I can monitor and remediate PKI across a
  fleet without overloading the management cluster.
* As a hosted cluster administrator, I want to see the PKI my cluster trusts
  and presents with standard OpenShift tooling, without seeing
  management-cluster internals.

### Goals

* PKI state is readable through the API on standalone clusters.
* Hosted control planes offer equivalent visibility to the service provider
  and to the hosted cluster administrator.
* The cost on a management cluster API server stays small and does not grow
  with the number of certificates per hosted control plane.

### Non-Goals

* Triggering or orchestrating rotation. This is the observability foundation
  only.
* Consumer tracking (which workload uses which certificate or bundle).
* Choosing the HyperShift design. The options are listed for discussion.

## Proposal

The standalone design below summarizes openshift/api#3233 and its design
note.

Six cluster-scoped kinds in `pki.openshift.io/v1`, behind the
`ClusterWideCertRotation` feature gate (TechPreviewNoUpgrade and
DevPreviewNoUpgrade):

```mermaid
flowchart TB
  subgraph inst["Instances: immutable snapshots, named definition-N"]
    LC["LeafCertificate<br/>thumbprint, algorithm, issuer"]
    SC["SigningCertificate<br/>thumbprint, algorithm, issuer"]
    CB["CABundle<br/>member thumbprints, bundle digest"]
  end
  subgraph def["Definitions: what should exist"]
    LCD[LeafCertificateDefinition]
    SCD[SigningCertificateDefinition]
    CBD[CABundleDefinition]
  end
  subgraph data["Existing PKI material"]
    S2[(Leaf Secret)]
    S1[(Signer Secret)]
    CM[(Bundle ConfigMap)]
  end
  LC -. snapshot of .-> LCD
  SC -. snapshot of .-> SCD
  CB -. snapshot of .-> CBD
  LC -- issuer --> SC
  CB -- member --> SC
  LCD -- issued by --> SCD
  CBD -- source --> SCD
  LCD --> S2
  SCD --> S1
  CBD --> CM
```

| Component | Change |
| --- | --- |
| openshift/api | The six kinds and the feature gate (merged). |
| cluster-kube-apiserver-operator | A new inspection controller binary that observes certificates for all operators and writes instances. Definitions are primed from the kube-apiserver, kube-controller-manager, and etcd operator rotation lists. |
| library-go | Test helpers for PKI content that is valid but not known in advance. |
| oc | A command that renders definitions as documentation, like `openshift/api/tls/docs`. |

### Workflow Description

```mermaid
sequenceDiagram
  participant Op as Owning operator
  participant S as Secret or ConfigMap
  participant Insp as Inspection controller
  participant API as pki.openshift.io
  actor Admin as Cluster administrator
  Op->>S: issue or rotate
  S-->>Insp: watch event
  Insp->>Insp: compute SHA-256 thumbprint
  alt differs from latest instance
    Insp->>API: create instance definition-N
    Insp->>API: bump next ordinal in definition status
  end
  Admin->>API: oc get signingcertificates, leafcertificates, cabundles
```

### API Extensions

Six new CRDs in `pki.openshift.io/v1`, all cluster-scoped, written by
controllers and read by users: `SigningCertificateDefinition`,
`SigningCertificate`, `LeafCertificateDefinition`, `LeafCertificate`,
`CABundleDefinition`, and `CABundle`. No webhooks, aggregated API servers, or
finalizers. No existing resource changes behaviour.

Some HyperShift options below add a HyperShift-owned kind or an aggregated
API server on the management cluster.

### Topology Considerations

#### Hypershift / Hosted Control Planes

A hosted cluster's PKI is split across two API servers:

```mermaid
flowchart LR
  subgraph mgmt["Management cluster"]
    subgraph ns["Control plane namespace, one per hosted cluster"]
      I["Control-plane-internal<br/>etcd, konnectivity server, metrics certs"]
      Bd["Boundary<br/>root CA, KAS serving cert, client CAs, kubelet CAs"]
    end
  end
  subgraph guest["Hosted cluster"]
    P["Published trust bundles<br/>ConfigMaps, public certificates only"]
    G["Guest-resident<br/>service-ca, ingress, kubelet, OVN"]
  end
  Bd -- public part synced --> P
```

Measured on one AWS hosted cluster (the bundle count is approximate):

```mermaid
pie showData title PKI in one control plane namespace
  "Leaf certificates" : 53
  "Signing certificates" : 20
  "CA bundles" : 12
```

A definition plus an instance for each is about 170 objects per hosted
control plane, and instances accumulate with every rotation.

Constraints that apply to every option:

* The kinds are cluster-scoped, and on the management cluster the group
  describes the management cluster's own PKI.
* The control-plane-operator has namespace-scoped access on the management
  cluster.
* Definitions are identical for every hosted control plane of the same release
  and platform. Only observed values differ.
* The CRDs are installed in hosted clusters (they carry the
  `ibm-cloud-managed` profile annotation), but the inspection controller is
  part of cluster-kube-apiserver-operator, which HyperShift does not run.
* `SecretReference` requires a namespace and name. For control-plane
  certificates that Secret does not exist in the hosted cluster.
* A hosted cluster has no awareness of its management cluster, and must not
  expose resources that let users manipulate HyperShift-owned features.

##### Options

```mermaid
flowchart LR
  subgraph mgmt["Management cluster API server"]
    subgraph ns["Control plane namespace"]
      S[("73 certificate Secrets<br/>12 bundle ConfigMaps")]
      A["A: about 170 per-certificate CRs"]
      C["C: 1 summary CR"]
      D["D: annotations on the Secrets and ConfigMaps"]
    end
    E["E: aggregated API, computed, nothing stored"]
  end
  subgraph guest["Hosted cluster API server"]
    B["B: all pki.openshift.io CRs"]
    F["F: pki.openshift.io CRs for guest-resident<br/>and already-published PKI only"]
  end
  S -.-> A
  S -.-> C
  S -.-> D
  S -.-> E
  S -.-> B
  S -.-> F
```

| Option | What it is |
| --- | --- |
| **A** | HyperShift-owned namespaced copies of the six kinds on the management cluster. |
| **B** | The upstream kinds, complete, in each hosted cluster's API server. |
| **C** | One namespaced, status-only object per hosted control plane listing every signer, leaf, and bundle with its observed values. Definitions live in a registry compiled into the control-plane-operator. |
| **D** | No new objects. Thumbprint, issuer, algorithm, and expiry are annotations on the existing Secrets and ConfigMaps. Definitions live in a compiled-in registry. |
| **E** | An aggregated API server on the management cluster serving a read-only, namespaced PKI API computed from the Secrets. |
| **F** | The upstream kinds in the hosted cluster, limited to what can be derived from material already present there. |

A to E answer the management side. B and F answer the hosted cluster side.
They can be combined.

| | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| New management objects per control plane | ~170, growing | 0 | 1 | 0 | 0 | 0 |
| New management watches | Yes | No | No | No | Yes, Secrets in all namespaces | No |
| Internal PKI visible in hosted cluster | No | **Yes** | No | No | No | No |
| Hosted cluster admin can alter the record | No | **Yes** | No | No | No | Guest view only |
| Readable when hosted KAS is down | Yes | **No** | Yes | Yes | Yes | No |
| Readable without Secret access | Yes | Yes | Yes | **No** | Yes | Yes |
| Upstream tooling works unchanged | No | Yes | Via converter | Via converter | Partly | Yes |
| New API surface to maintain | 6 kinds | None | 1 kind | None | APIService | None |
| Covers control-plane-internal PKI | Yes | Yes | Yes | Yes | Yes | **No** |
| Needs upstream change | No | Yes | No | No | No | Yes |

Objects added to the management API server as the fleet grows. Bars are
option A and the line is option C. The other options add none.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#c0392b, #1f4e79"
---
xychart-beta
  title "Objects added to the management API server"
  x-axis "Hosted control planes" [100, 200, 300, 400, 500]
  y-axis "Objects" 0 --> 90000
  bar [17000, 34000, 51000, 68000, 85000]
  line [100, 200, 300, 400, 500]
```

Notes on individual options:

* **B, F:** something must run the inspection controller for the hosted
  cluster and skip control-plane definitions.
* **B:** `SecretReference` would carry management-cluster namespace and Secret
  names, and the references dangle.
* **C:** estimated 20 to 25 KB per object, written only when a certificate
  changes.
* **D:** a one-time update of about 85 objects per control plane on upgrade.
  Rollout hashes use Secret and ConfigMap data only, so nothing restarts.
* **E:** an unavailable aggregated API slows discovery and blocks namespace
  deletion on the management cluster.
* **F:** trust bundles are representable today, because a `CABundle` member
  thumbprint may omit its source. Signers and leaves whose key is on the
  management cluster are not, because the definition requires a Secret.

#### Standalone Clusters

This is the primary target. See [Proposal](#proposal).

#### Single-node Deployments or MicroShift

Single-node: one more controller binary from the kube-apiserver operator and
a fixed number of small objects. Resource figures are to be measured.

MicroShift does not run cluster-kube-apiserver-operator. Not in scope.

#### OpenShift Kubernetes Engine

No dependency on features excluded from OKE.

### Implementation Details/Notes/Constraints

* A thumbprint is the lowercase hex SHA-256 of the DER certificate. A bundle
  digest is the SHA-256 of its deduplicated, sorted member thumbprints.
* Instance `spec` is immutable. A change in the backing Secret or ConfigMap
  produces a new instance and increments the ordinal in the definition status.
* `v1` may change in breaking ways until the APIs are enabled by default.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Instances accumulate with every rotation. | Define retention (open question). |
| Management-cluster API server load from hosted control planes. | The subject of the HyperShift options. |
| Hosted clusters learn about management-cluster internals. | See the exposure rows in the options table. |

### Drawbacks

The record is a second copy of state already held in Secrets and ConfigMaps,
and can be stale if the inspection controller is not running.

## Alternatives (Not Implemented)

The HyperShift alternatives are the options above. None is selected yet.

## Open Questions [optional]

1. Which HyperShift option, or combination, do we adopt?
2. Who consumes management-side PKI state (rotation engine, upgrade gate,
   service provider tooling), and do they need a watchable API?
3. Should a hosted cluster administrator see anything about
   control-plane-internal PKI?
4. How is a certificate represented when its private key is not in the
   cluster?
5. Can the inspection controller run outside cluster-kube-apiserver-operator,
   and skip control-plane definitions when the control plane topology is
   external?
6. Which ConfigMap key holds a bundle? `ConfigMapReference` has no key, and
   real bundles use `ca-bundle.crt`, `ca.crt`, and `client-ca-file`.
7. What is the retention policy for instances?
8. When these kinds gain rotation behaviour, how is control-plane rotation
   requested for a hosted cluster?

## Test Plan

To be defined once the HyperShift option is chosen. Standalone tests carry
`[OCPFeatureGate:ClusterWideCertRotation]`.

## Graduation Criteria

To be defined when targeted at a release.

### Dev Preview -> Tech Preview

Not applicable. The gate is already enabled in Tech Preview.

### Tech Preview -> GA

To be defined. Includes scale testing on a management cluster with hundreds
of hosted control planes.

### Removing a deprecated feature

Not applicable.

## Upgrade / Downgrade Strategy

The APIs are observational. Upgrading creates definitions and instances.
Downgrading leaves unused objects behind and does not affect certificates.

## Version Skew Strategy

One management cluster serves hosted control planes of several versions. Any
management-side option must treat missing PKI state from an older control
plane as unknown.

## Operational Aspects of API Extensions

* Standalone: CRDs only. If the inspection controller stops, instances go
  stale. Certificate issuance and rotation are unaffected.
* HyperShift: see the options table for object counts, watches, and the
  aggregated API server in option E.

## Support Procedures

To be defined. Stale state shows as an instance thumbprint that differs from
the one computed from the backing Secret.

## Infrastructure Needed [optional]

None.
