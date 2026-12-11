---
title: add-ClusterImagePolicy-and-ImagePolicy-for-Signature-Verification
authors:
  - "@QiWang19"
  - "@aksjadha"
reviewers: # Include a comment about what domain expertise a reviewer is expected to bring and what area of the enhancement you expect them to focus on. For example: - "@networkguru, for networking aspects, please look at IP bootstrapping aspect"
  - "@saschagrunert, for API design, implementation details and graduation criteria"
  - "@mrunalp"
  - "@yuqi-zhang"
  - "@mtrmac"
  - "@wking"
  - "@ingvagabund"
approvers: # A single approver is preferred, the role of the approver is to raise important questions, help ensure the enhancement receives reviews from all applicable areas/SMEs, and determine when consensus is achieved such that the EP can move forward to implementation.  Having multiple approvers makes it difficult to determine who is responsible for the actual approval.
  - "@mrunalp"
  - "@JoelSpeed"
api-approvers: # In case of new or modified APIs or API extensions (CRDs, aggregated apiservers, webhooks, finalizers). If there is no API change, use "None"
  - "@mrunalp"
  - "@JoelSpeed"
creation-date: 2023-05-17
last-updated: 2026-11-11
tracking-link: # link to the tracking ticket (for example: Jira Feature or Epic ticket) that corresponds to this enhancement
  - https://redhat.atlassian.net/browse/OCPSTRAT-3395
  - https://redhat.atlassian.net/browse/OCPNODE-4756
  - https://issues.redhat.com/browse/OCPNODE-1628
---

# Add CRD ImagePolicy to config.openshift.io/v1

## Summary

This enhancement introduces ClusterImagePolicy and ImagePolicy CRDs to independently manage configurations at the cluster and namespace scopes.
It also lets administrators configure a top-level `reject`
policy for images that do not match any registry scope, instead of leaving them
to the existing `insecureAcceptAnything` default.

## Motivation

### User Stories

As an OpenShift user, I want to verify the container images signed using [sigstore](https://docs.sigstore.dev/about/overview/)
tools, so that I can utilize the increased security of my software supply chain.

As an OpenShift user, I want images that do not match any explicitly configured registry scope to be rejected by default instead of accepted by default, so that an image is accepted only when it matches a scope with a signature-verification policy and satisfies that policy.

As an application administrator, I want to add namespace-scoped signature-verification requirements for image scopes that overlap cluster policies, without weakening the cluster requirements.

### Goals

- ClusterImagePolicy is defined as cluster scoped CRD. ImagePolicy is defined as namespaced CRD.
- The user can create an ImagePolicy instance specifying the images/repositories to be verified and their policy. The MCO will write the configuration for signature verification. Once this is done, CRI-O can verify the images/repositories.
- MCO container runtime config controller watches ImagePolicy instance in different kubernetes namespaces and merges the instances for each namespace into a single [containers-policy.json](https://github.com/containers/image/blob/main/docs/containers-policy.json.5.md) in a predefined `/etc/crio/policies/<NAMESPACE>.json`.
- MCO container runtime config controller watches ClusterImagePolicy instance and merges the instances into a single [/etc/containers/policy.json](https://github.com/containers/image/blob/main/docs/containers-policy.json.5.md).
- The user can configure a cluster-wide default that rejects images not matched by any scoped signature-verification policy.
- The user can configure a namespace default that rejects images not matched by any scoped signature-verification policy in that namespace.
- When a cluster default `Reject` exists, the default does not authorize registry scopes by itself. An ImagePolicy scope that does not equal or nest inside a `ClusterImagePolicy` scope must be inside `allowedRegistries`.
- The user can revert the top-level default policy by deleting all configuration that requires default reject.
- The user can enable intersection merging for an ImagePolicy to add signature-verification requirements to registry scopes that overlap ClusterImagePolicy scopes without weakening the ClusterImagePolicy.
- CRI-O can verify Cosign-signed images using configuration from ClusterImagePolicy and ImagePolicy by matching the namespace from the sandbox config on the `PullImage` RPC.

### Non-Goals

- Providing a tool to mirror the signatures is out of the scope of this enhancement. In order to verify the signature, the disconnected users need to mirror signatures together with the application images.
- Grant the application administrator the ability to weaken cluster-scoped policies, to avoid expanding the set of administrators capable of increasing cluster exposure to vulnerable images.
- Grant namespace administrators in `openshift-*` namespaces the ability to use default `Reject` or `intersectionMerge` in an `ImagePolicy` to reject payload repositories or strengthen existing cluster policies for payload repositories.
- Automatically enabling deny-by-default policies in existing or new clusters (administrators must explicitly create ClusterImagePolicy or ImagePolicy resources to enable this behavior).
- Restricting execution to only Red Hat-authorized signers in vital OpenShift namespaces (tracked separately in [OCPSTRAT-2761](https://redhat.atlassian.net/browse/OCPSTRAT-2761)).
- Providing emergency bypass mechanisms or Pod-level annotations to skip policy enforcement without updating ClusterImagePolicy or ImagePolicy resources.

## Proposal

### Workflow Description

**cluster administrator** Signature Verification Configuration Workflow:
1. The cluster administrator requests the addition of signature verification configurations at the cluster scope.
2. The cluster administrator writes the verification certification to the ClusterImagePolicy YAML file and creates a ClusterImagePolicy CR using `oc create -f imagepolicy.yaml`.
3. The cluster administrator can retrieve the merged cluster-scoped policies by checking `/etc/containers/policy.json` within the `99-<pool>-generated-registries` machine-config.
4. The cluster administrator has the option to delete the signature verification configuration by removing its ClusterImagePolicy instances.

**application administrator** Signature Verification Configuration Workflow:
1. The application administrator requests the addition of signature verification configurations at the namespace scope.
2. The application administrator writes the verification certification to the ImagePolicy YAML file and creates a ImagePolicy CR using `oc create -f imagepolicy.yaml`.
Please note that the application administrator cannot replace or weaken cluster-scoped policies. The pre-validation and merge rules determine whether namespace requirements are added, combined, or skipped. See [Implementation Details](#Update-container-runtime-config-controller-to-watch-ClusterImagePolicy-and-ImagePolicy) for the rules.
3. The application administrator can retrieve the cluster override and merged policies by checking `/etc/crio/policies/<NAMESPACE>.json` within the `99-<pool>-generated-registries` machine-config.
4. The application administrator has the option to remove the signature verification configuration by deleting its ImagePolicy instances.
**Cluster Administrator** Deny by Default workflow:
1. The cluster administrator wants images that do not match any configured registry scope to be rejected cluster-wide. When an image matches a scope, it must satisfy that scope's signature-verification requirements.
2. The cluster administrator creates a ClusterImagePolicy CR with deny-by-default policy configuration.
3. The cluster administrator verifies that `/etc/containers/policy.json` in the `99-<pool>-generated-registries` machine-config contains top level default `"default": [{"type": "reject"}]`.
4. To allow namespace ImagePolicies to add checks under the cluster default reject, the cluster administrator configures ClusterImagePolicy scopes or allowedRegistries entries that cover those namespace scopes.

**Application Administrator** Deny by Default workflow:
1. The application administrator wants images in the namespace that do not match any configured registry scope to be rejected by default.
2. The application administrator creates a namespaced ImagePolicy CR with deny-by-default configuration.
3. The application administrator verifies that `/etc/crio/policies/<NAMESPACE>.json` in the `99-<pool>-generated-registries` machine-config contains `"default": [{"type": "reject"}]`.

**Application Administrator** Intersection for Overlapping Image Scopes workflow:
1. The application administrator wants to add signature-verification requirements for image scopes that overlap registry-scoped ClusterImagePolicies.
2. The application administrator enables intersection merging in an ImagePolicy. It applies only to the registry scopes defined in that ImagePolicy and does not change how another ImagePolicy is merged. If another ImagePolicy defines the same scope without intersection merging and that scope overlaps a ClusterImagePolicy scope, that ImagePolicy scope is skipped and marked Pending; its other scopes remain under the normal rules.
3. The application administrator verifies that `/etc/crio/policies/<NAMESPACE>.json` contains the combined requirements for those scopes. Unrelated registry scopes in the namespace are unaffected.

### API Extensions

`ClusterImagePolicy` is expected to have a similar structure to `ImagePolicy`. `intersectionMerge` is available only on `ImagePolicy`.

#### Type definitions

The full field descriptions are maintained in the OpenShift API repository. This section keeps a compact field sketch.

- [ImagePolicy types](https://github.com/openshift/api/blob/master/config/v1/types_image_policy.go)
- [ClusterImagePolicy types](https://github.com/openshift/api/blob/master/config/v1/types_cluster_image_policy.go)

```go
// ImagePolicySpec is the specification of the ImagePolicy CRD.
// +openshift:validation:FeatureGateAwareXValidation:featureGate="";ImagePolicyDenyByDefault;ImagePolicyIntersectionMerge,rule="self.policy.rootOfTrust.policyType == 'Reject' || has(self.scopes)",message="scopes must be specified for a signature-verification policy"
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ImagePolicyDenyByDefault,rule="has(self.appliesTo) == (self.policy.rootOfTrust.policyType == 'Reject')",message="appliesTo Default and policyType Reject must be specified together"
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ImagePolicyDenyByDefault,rule="!has(self.appliesTo) || !has(self.scopes)",message="scopes must be omitted when appliesTo is Default"
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ImagePolicyIntersectionMerge,rule="!has(self.intersectionMerge) || (has(self.scopes) && size(self.scopes) > 0)",message="intersectionMerge requires at least one scope"
// +openshift:validation:FeatureGateAwareXValidation:requiredFeatureGate=ImagePolicyDenyByDefault;ImagePolicyIntersectionMerge,rule="!has(self.intersectionMerge) || !has(self.appliesTo)",message="intersectionMerge is not supported with appliesTo Default"
type ImagePolicySpec struct {
	// appliesTo specifies whether this policy applies to images that do not match any registry-specific policy.
	// The only supported value is "Default".
	// +optional
	// +openshift:enable:FeatureGate=ImagePolicyDenyByDefault
	AppliesTo PolicyAppliesTo `json:"appliesTo,omitempty"`
	// scopes is an optional field that defines the list of image identities assigned to a policy.
	// +optional
	Scopes []ImageScope `json:"scopes"`
	// intersectionMerge applies intersection merging to every registry scope defined in this ImagePolicy.
	// It does not change how other ImagePolicies are merged.
	// Allowed value: "Enabled".
	// +optional
	// +openshift:enable:FeatureGate=ImagePolicyIntersectionMerge
	IntersectionMerge IntersectionMergePolicy `json:"intersectionMerge,omitempty"`
	// policy is a required field that specifies signature-verification requirements for scopes.
	// +required
	Policy ImageSigstoreVerificationPolicy `json:"policy"`
}

// ImageScope is a container image scope. It must contain between 1 and 512 characters.
type ImageScope string

// ImageSigstoreVerificationPolicy defines the verification policy for the items in the scopes list.
// +openshift:validation:FeatureGateAwareXValidation:featureGate=ImagePolicyDenyByDefault,rule="self.rootOfTrust.policyType != 'Reject' || !has(self.signedIdentity)",message="signedIdentity must not be set when policyType is Reject"
type ImageSigstoreVerificationPolicy struct {
	// rootOfTrust is a required field that defines the root of trust for verifying image signatures during retrieval.
	// +required
	RootOfTrust PolicyRootOfTrust `json:"rootOfTrust"`
	// signedIdentity is an optional field that specifies what image identity the signature claims about the image.
	// +optional
	SignedIdentity *PolicyIdentity `json:"signedIdentity,omitempty"`
}

// PolicyRootOfTrust defines the root of trust based on the selected policyType.
// +union
// +kubebuilder:validation:XValidation:rule="has(self.policyType) && self.policyType == 'PublicKey' ? has(self.publicKey) : !has(self.publicKey)",message="publicKey is required when policyType is PublicKey, and forbidden otherwise"
// +kubebuilder:validation:XValidation:rule="has(self.policyType) && self.policyType == 'FulcioCAWithRekor' ? has(self.fulcioCAWithRekor) : !has(self.fulcioCAWithRekor)",message="fulcioCAWithRekor is required when policyType is FulcioCAWithRekor, and forbidden otherwise"
// +kubebuilder:validation:XValidation:rule="has(self.policyType) && self.policyType == 'PKI' ? has(self.pki) : !has(self.pki)",message="pki is required when policyType is PKI, and forbidden otherwise"
type PolicyRootOfTrust struct {
	// policyType is a required field that specifies the type of the policy for verification.
	// Allowed values: "PublicKey", "FulcioCAWithRekor", "PKI", "Reject". Reject requires appliesTo "Default".
	// +unionDiscriminator
	// +required
	PolicyType PolicyType `json:"policyType"`
	// publicKey defines the root of trust configuration based on a sigstore public key.
	// +optional
	PublicKey *ImagePolicyPublicKeyRootOfTrust `json:"publicKey,omitempty"`
	// fulcioCAWithRekor defines the root of trust configuration based on the Fulcio certificate and the Rekor public key.
	// +optional
	FulcioCAWithRekor *ImagePolicyFulcioCAWithRekorRootOfTrust `json:"fulcioCAWithRekor,omitempty"`
	// pki defines the root of trust configuration based on Bring Your Own Public Key Infrastructure (BYOPKI) Root CA(s) and corresponding intermediate certificates.
	// +optional
	PKI *ImagePolicyPKIRootOfTrust `json:"pki,omitempty"`
}

// ImagePolicyPublicKeyRootOfTrust defines the root of trust based on a sigstore public key.
type ImagePolicyPublicKeyRootOfTrust struct {
	// keyData is a required field that contains inline base64-encoded data for the PEM format public key.
	// +required
	KeyData []byte `json:"keyData"`
	// rekorKeyData is an optional field that contains inline base64-encoded data for the PEM format from the Rekor public key.
	// +optional
	RekorKeyData []byte `json:"rekorKeyData,omitempty"`
}

// ImagePolicyFulcioCAWithRekorRootOfTrust defines the root of trust based on the Fulcio certificate and the Rekor public key.
type ImagePolicyFulcioCAWithRekorRootOfTrust struct {
	// fulcioCAData is a required field that contains inline base64-encoded data for the PEM format Fulcio CA.
	// +required
	FulcioCAData []byte `json:"fulcioCAData"`
	// rekorKeyData is a required field that contains inline base64-encoded data for the PEM format from the Rekor public key.
	// +required
	RekorKeyData []byte `json:"rekorKeyData"`
	// fulcioSubject is a required field that specifies OIDC issuer and the email of the Fulcio authentication configuration.
	// +required
	FulcioSubject PolicyFulcioSubject `json:"fulcioSubject"`
}

// PolicyFulcioSubject defines the OIDC issuer and the email of the Fulcio authentication configuration.
type PolicyFulcioSubject struct {
	// +kubebuilder:validation:XValidation:rule="isURL(self)",message="oidcIssuer must be a valid URL"
	// oidcIssuer is a required field that contains the expected OIDC issuer.
	// +required
	OIDCIssuer string `json:"oidcIssuer"`
	// +kubebuilder:validation:XValidation:rule=`self.matches('^\\S+@\\S+$')`,message="invalid email address"
	// signedEmail is a required field that holds the email address the Fulcio certificate is issued for.
	// +required
	SignedEmail string `json:"signedEmail"`
}

// ImagePolicyPKIRootOfTrust defines the root of trust based on Root CA(s) and corresponding intermediate certificates.
type ImagePolicyPKIRootOfTrust struct {
	// caRootsData contains base64-encoded data of a certificate bundle PEM file.
	// +required
	CertificateAuthorityRootsData []byte `json:"caRootsData"`
	// caIntermediatesData contains base64-encoded data of a certificate bundle PEM file.
	// +optional
	CertificateAuthorityIntermediatesData []byte `json:"caIntermediatesData,omitempty"`
	// pkiCertificateSubject defines the requirements imposed on the subject to which the certificate was issued.
	// +required
	PKICertificateSubject PKICertificateSubject `json:"pkiCertificateSubject"`
}

// PKICertificateSubject defines the requirements imposed on the subject to which the certificate was issued.
// +kubebuilder:validation:XValidation:rule="has(self.email) || has(self.hostname)", message="at least one of email or hostname must be set in pkiCertificateSubject"
type PKICertificateSubject struct {
	// +kubebuilder:validation:XValidation:rule=`self.matches('^\\S+@\\S+$')`,message="invalid email address"
	// email is the email address associated with the certificate identity.
	// +optional
	Email string `json:"email,omitempty"`
	// hostname is the hostname associated with the certificate identity.
	// +optional
	Hostname string `json:"hostname,omitempty"`
}

// PolicyIdentity defines image identity the signature claims about the image.
// +kubebuilder:validation:XValidation:rule="(has(self.matchPolicy) && self.matchPolicy == 'ExactRepository') ? has(self.exactRepository) : !has(self.exactRepository)",message="exactRepository is required when matchPolicy is ExactRepository, and forbidden otherwise"
// +kubebuilder:validation:XValidation:rule="(has(self.matchPolicy) && self.matchPolicy == 'RemapIdentity') ? has(self.remapIdentity) : !has(self.remapIdentity)",message="remapIdentity is required when matchPolicy is RemapIdentity, and forbidden otherwise"
// +union
type PolicyIdentity struct {
	// matchPolicy sets the type of matching to be used.
	// Allowed values: "MatchRepoDigestOrExact", "MatchRepository", "ExactRepository", "RemapIdentity".
	// The default is "MatchRepoDigestOrExact".
	// +required
	MatchPolicy IdentityMatchPolicy `json:"matchPolicy"`
	// exactRepository is required if matchPolicy is set to "ExactRepository".
	// +optional
	PolicyMatchExactRepository *PolicyMatchExactRepository `json:"exactRepository,omitempty"`
	// remapIdentity is required if matchPolicy is set to "RemapIdentity".
	// +optional
	PolicyMatchRemapIdentity *PolicyMatchRemapIdentity `json:"remapIdentity,omitempty"`
}

type PolicyMatchExactRepository struct {
	// repository is the reference of the image identity to be matched.
	// +required
	Repository IdentityRepositoryPrefix `json:"repository"`
}

type PolicyMatchRemapIdentity struct {
	// prefix is the prefix of the image identity to be matched.
	// +required
	Prefix IdentityRepositoryPrefix `json:"prefix"`
	// signedPrefix is the prefix of the image identity to be matched in the signature.
	// +required
	SignedPrefix IdentityRepositoryPrefix `json:"signedPrefix"`
}

type IdentityRepositoryPrefix string

// +kubebuilder:validation:Enum=MatchRepoDigestOrExact;MatchRepository;ExactRepository;RemapIdentity
type IdentityMatchPolicy string

const (
	IdentityMatchPolicyMatchRepoDigestOrExact IdentityMatchPolicy = "MatchRepoDigestOrExact"
	IdentityMatchPolicyMatchRepository        IdentityMatchPolicy = "MatchRepository"
	IdentityMatchPolicyExactRepository        IdentityMatchPolicy = "ExactRepository"
	IdentityMatchPolicyRemapIdentity          IdentityMatchPolicy = "RemapIdentity"
)

type ImagePolicyStatus struct {
	// conditions provide details on the status of this API Resource.
	// +optional
	Conditions []metav1.Condition `json:"conditions,omitempty"`
}
```

### Feature Gate

`ImagePolicyDenyByDefault` is enabled in the `TechPreviewNoUpgrade` and `DevPreviewNoUpgrade` feature sets.
`ImagePolicyIntersectionMerge` is enabled in the `TechPreviewNoUpgrade` and `DevPreviewNoUpgrade` feature sets.

#### Feature-Gated Enhancements

The `ImagePolicyDenyByDefault` feature gate enables:
- The `appliesTo` field on ClusterImagePolicy and ImagePolicy.
- The `Reject` policy type.
- CEL validation for default policies.

The `ImagePolicyIntersectionMerge` feature gate enables:
- The `intersectionMerge` field on ImagePolicy.
- CEL validation for intersection merge configuration.

#### Backward Compatibility

When the feature gates are not enabled, existing ClusterImagePolicy and ImagePolicy behavior remains unchanged. Existing resources continue to work without modification.

### Implementation Details/Notes/Constraints [optional]

#### Update container runtime config controller to watch ClusterImagePolicy and ImagePolicy

Enhance the MCO container runtime config controller to retrieve all ClusterImagePolicy and ImagePolicy instances, manage those resources, and update the signature verification configurations.

**Pre-validation**

| Condition | Result |
|---|---|
| A cluster-wide default `Reject`, or a namespace-scoped default `Reject` in an `openshift-*` namespace, causes a payload repository from `ClusterVersion.status.desired.image`, `ControllerConfig.Spec.ReleaseImage`, `BaseOSContainerImage`, or `BaseOSExtensionsContainerImage` to be rejected in `/etc/containers/policy.json` or that `openshift-*` namespace policy | Omit that default `Reject` from the generated policy, mark the source ClusterImagePolicy or ImagePolicy Pending with the uncovered repositories (this follows the existing `blockedRegistries` payload handling), and continue rolling out other valid policy entries. Non-`openshift-*` namespaces are not subject to this check and apply the default `Reject` as configured.  |
| An `ImagePolicy` in an `openshift-*` namespace enables `intersectionMerge` for a scope that equals or encloses a payload repository from `ClusterVersion.status.desired.image`, `ControllerConfig.Spec.ReleaseImage`, `BaseOSContainerImage`, or `BaseOSExtensionsContainerImage` and would change the effective policy for that payload repository (either by becoming the most-specific matching scope for it or by appending requirements to a `ClusterImagePolicy` scope covering it) | Skip that scope, mark the source ImagePolicy Pending with the affected payload repositories, and continue applying other valid scopes. A scope strictly nested under a payload repository (for example, `quay.io/openshift-release-dev/ocp-v4.0-art-dev/subdir`) does not match payload images from `quay.io/openshift-release-dev/ocp-v4.0-art-dev`, so this rule does not skip it. Non-`openshift-*` namespaces and existing non-intersection `ImagePolicy` behavior remain unchanged. |
| No cluster-wide default `Reject` exists, intersection merging is not enabled, and an ImagePolicy scope equals or nests inside a registry-scoped ClusterImagePolicy scope | Skip the scope and mark the ImagePolicy Pending. |
| A cluster-wide default `Reject` exists and an ImagePolicy scope equals or nests inside a ClusterImagePolicy scope | The scope is eligible only when intersection merging is enabled for it; otherwise skip it and mark the ImagePolicy Pending. |
| A cluster-wide default `Reject` exists and an ImagePolicy scope does not equal or nest inside any ClusterImagePolicy scope | The scope is eligible only when it equals or nests inside an Image CR `allowedRegistries` entry; otherwise skip it and mark the ImagePolicy Pending. |

Pre-validation is evaluated separately for each ImagePolicy scope using the `intersectionMerge` setting on that ImagePolicy. If multiple ImagePolicies define the same registry scope, one ImagePolicy scope can pass while another is skipped and marked Pending. If at least one scope in an ImagePolicy is skipped, continue applying its other valid scopes and mark the ImagePolicy Pending.

**Image Scope Merge Without Intersection Opt-In**

These rules apply only to image scopes that pass pre-validation. Pre-validation failures remain skipped and are marked Pending.

| Scope relationship | ImagePolicy merge result | ClusterImagePolicy merge result |
|---|---|---|
| ImagePolicy scope equals or is nested inside a ClusterImagePolicy scope | Do not apply the conflicting ImagePolicy scope. Non-conflicting scopes from the same ImagePolicy remain applied | The ClusterImagePolicy requirement remains in `/etc/containers/policy.json` and is inherited by generated namespace policy files. |
| ImagePolicy scope is disjoint from every ClusterImagePolicy scope, or is broader than a matching ClusterImagePolicy scope | Add the eligible ImagePolicy requirements at that scope. | The ClusterImagePolicy requirement remains at its own scope in `/etc/containers/policy.json` and is inherited by generated namespace policy files. |
| Same scope in multiple ClusterImagePolicies | N/A | Append all requirements for the same scope to `/etc/containers/policy.json`. |
| Same scope in multiple ImagePolicies in the same namespace | Apply the no-intersection rules separately to each ImagePolicy. Skip a conflicting scope and mark that ImagePolicy Pending. | N/A |

**Image Scope Merge With Intersection Opt-In**

These rules apply only to image scopes that pass pre-validation. When intersection is enabled for a registry scope, the following rules apply to that scope. All combined requirements must be satisfied.

| Scope relationship | ImagePolicy merge result | ClusterImagePolicy merge result |
|---|---|---|
| ImagePolicy scope exactly matches a ClusterImagePolicy scope | Append all ImagePolicy requirements to the same namespace scope as the ClusterImagePolicy requirements. | Retain all ClusterImagePolicy requirements at that scope. |
| ImagePolicy scope is nested inside a ClusterImagePolicy scope | Copy all requirements from the nearest enclosing ClusterImagePolicy scope into the ImagePolicy scope, then append the ImagePolicy requirements. | Retain the ClusterImagePolicy requirements at the enclosing scope. |
| ImagePolicy scope is broader than a ClusterImagePolicy scope | Add the ImagePolicy requirements at the ImagePolicy scope. For each nested ClusterImagePolicy scope, add the nearest enclosing ImagePolicy requirements to that scope while retaining its ClusterImagePolicy requirements. | Retain the ClusterImagePolicy requirements at the nested scope. |
| ImagePolicy and ClusterImagePolicy scopes are disjoint | Add the ImagePolicy requirements at the ImagePolicy scope. | Leave the ClusterImagePolicy scope unchanged. |
| Same scope in multiple ClusterImagePolicies | N/A | Append all requirements for the same scope before combining them with ImagePolicy requirements. |
| Same scope in multiple ImagePolicies in the same namespace | Append requirements from ImagePolicies that enable intersection merging for that scope. Evaluate ImagePolicies that do not enable it separately using the no-intersection table. | N/A |

**Top-Level Default Policy Merge Rules**

Cluster and namespace default `Reject` policies each produce one top-level `Reject` in their respective policy files, and a default does not prevent scoped ImagePolicies from being merged according to the image-scope rules above.

**Default Reject and Image CR Registry Configuration**

| Image CR configuration | ClusterImagePolicy default Reject | ImagePolicy default Reject | Effective `/etc/containers/policy.json` | Effective target `<NAMESPACE>.json` |
|---|---|---|---|---|
| No `allowedRegistries` or `blockedRegistries` | Not configured | Not configured | Default from the base file: `insecureAcceptAnything` | Inherits default `insecureAcceptAnything` |
| No `allowedRegistries` or `blockedRegistries` | Not configured | Configured | Default from the base file: `insecureAcceptAnything` | Default: `reject` |
| No `allowedRegistries` or `blockedRegistries` | Configured | Not configured | Default: `reject` | Inherits default `reject` |
| No `allowedRegistries` or `blockedRegistries` | Configured | Configured | Default: `reject` | Default: `reject` |
| `blockedRegistries` | Configured or not configured | Configured or not configured | Default is unchanged by `blockedRegistries`: `reject` when a cluster default `Reject` is configured, otherwise `insecureAcceptAnything`; blocked scopes: `reject` | Inherits the cluster default and blocked scopes; default: `reject` when an ImagePolicy default `Reject` is configured |
| `allowedRegistries` | Configured or not configured | Configured or not configured | Default: `reject`; allowed scopes: `insecureAcceptAnything` | Default: `reject`; inherits the allowed-scope requirements |

`blockedRegistries` does not change the top-level default. If `blockedRegistries` is configured, ClusterImagePolicy and ImagePolicy scopes must not equal or nest under any blocked registry. If `allowedRegistries` is configured, ClusterImagePolicy and ImagePolicy scopes must equal or nest inside an allowed registry entry.

**Generated Policy Files**

- Add [/etc/containers/registries.d/sigstore-registries.yaml](https://github.com/containers/image/blob/main/docs/containers-registries.d.5.md) to machine config `99-<pool>-generated-registries`, setting `use-sigstore-attachments: true` for each image scope under `docker`.
- The MCO writes `/etc/containers/policy.json` for cluster-scoped policy and `/etc/crio/policies/<NAMESPACE>.json` for merged cluster and namespace-scoped policy, then rolls them out through machine config `99-<pool>-generated-registries`.

#### Examples of ClusterImagePolicy and ImagePolicy

**Example: Basic Image Scope Merge Without Intersection**

This example has no cluster-wide default `Reject` and has intersection merging disabled.

```yaml
kind: ClusterImagePolicy
metadata:
  name: mypolicy-0
spec:
  scopes:
  - test0.com
  policy:
    rootOfTrust:
      policyType: FulcioCAWithRekor
      fulcioCAWithRekor:
        fulcioCAData: dGVzdC1jYS1kYXRhLWRhdGE=
        rekorKeyData: dGVzdC1yZWtvci1rZXktZGF0YQ==
        fulcioSubject:
          oidcIssuer: https://OIDC.example.com
          signedEmail: test-user@example.com
    signedIdentity:
      matchPolicy: RemapIdentity
      remapIdentity:
        prefix: test-remap-prefix
        signedPrefix: test-remap-signed-prefix
```

```yaml
kind: ClusterImagePolicy
metadata:
  name: mypolicy-1
spec:
  scopes:
  - test0.com	# this policy for test0.com and the policy from mypolicy-0 will be appended together
  - test1.com
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: dGVzdC1rZXktZGF0YQ==
        rekorKeyData: dGVzdC1yZWtvci1rZXktZGF0YQ==
    signedIdentity:
      matchPolicy: RemapIdentity
      remapIdentity:
        prefix: test-remap-prefix
        signedPrefix: test-remap-signed-prefix
```

```yaml
kind: ImagePolicy
metadata:
  name: mypolicy-2
  namespace: testnamespace
spec:
  scopes:
  - test0.com	# for test0.com, cluster policy will overwrite this policy
  - test2.com
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: dGVzdC1rZXktZGF0YQ==
```



Feedback from the container runtime config controller:

```yaml
- lastTransitionTime: "4321-03-07T11:21:39Z"
  message: has conflicting scope(s) ["test0.com"] that equal to or nest inside existing clusterimagepolicy, only policy from clusterimagepolicy scope(s) will be applied
  type: Pending
```

Apply the above CRs, if no Image CRs changes the policy.json. The below `/etc/containers/policy.json` will be rolled out.

```json
{
  "default": [
    {
      "type": "insecureAcceptAnything"
    }
  ],
  "transports": {
    "docker": {
      "test0.com": [
        {
          "type": "sigstoreSigned",
          "fulcio": {
            "caData": "dGVzdC1jYS1kYXRhLWRhdGE=",
            "oidcIssuer": "https://OIDC.example.com",
            "subjectEmail": "test-user@example.com"
          },
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        },
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        }
      ],
      "test1.com": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

The merged cluster override policy and namespaced policy in the below `/etc/crio/policies/testnamespace.json` will be rolled out.

```json
{
  "default": [
    {
      "type": "insecureAcceptAnything"
    }
  ],
  "transports": {
    "docker": {
      "test0.com": [
        {
          "type": "sigstoreSigned",
          "fulcio": {
            "caData": "dGVzdC1jYS1kYXRhLWRhdGE=",
            "oidcIssuer": "https://OIDC.example.com",
            "subjectEmail": "test-user@example.com"
          },
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        },
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        }
      ],
      "test1.com": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "rekorPublicKeyData": "dGVzdC1yZWtvci1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "remapIdentity",
            "prefix": "test-remap-prefix",
            "signedPrefix": "test-remap-signed-prefix"
          }
        }
      ],
      "test2.com": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

**Example: Image Scope Intersection With a Nested ImagePolicy Scope**

The ImagePolicy enables intersection merging for its `example.com/team/app` scope.

```yaml
kind: ClusterImagePolicy
metadata:
  name: cluster-team-policy
spec:
  scopes:
  - example.com/team
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: Q0xVU1URVJfS0VZX0E=
```

```yaml
kind: ImagePolicy
metadata:
  name: namespace-app-policy
  namespace: testnamespace
spec:
  intersectionMerge: Enabled
  scopes:
  - example.com/team/app
  policy:
    rootOfTrust:
      policyType: PKI
      pki:
        caRootsData: dGVzdC1rZXktZGF0YQ==
        caIntermediatesData: dGVzdC1rZXktZGF0YQ==
        pkiCertificateSubject:
          email: test-user@test-domain.com
```

The ClusterImagePolicy requirement remains at its original scope in `/etc/containers/policy.json`:

```json
"example.com/team": [
  {
    "type": "sigstoreSigned",
    "keyData": "Q0xVU1URVJfS0VZX0E=",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  }
]
```

The generated `/etc/crio/policies/testnamespace.json` contains both requirements at the more-specific ImagePolicy scope:

```json
"example.com/team": [
  {
    "type": "sigstoreSigned",
    "keyData": "Q0xVU1URVJfS0VZX0E=",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  }
],
"example.com/team/app": [
  {
    "type": "sigstoreSigned",
    "keyData": "Q0xVU1URVJfS0VZX0E=",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  },
  {
    "type": "sigstoreSigned",
    "pki": {
      "caRootsData": "dGVzdC1rZXktZGF0YQ==",
      "caIntermediatesData": "dGVzdC1rZXktZGF0YQ==",
      "subjectEmail": "test-user@test-domain.com"
    },
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  }
]
```

If another ImagePolicy defines `example.com/team/app` without `intersectionMerge` and adds another key requirement, only the ImagePolicy with intersection merging is combined with the ClusterImagePolicy requirement. The ImagePolicy without intersection merging is skipped at that scope and marked Pending. Other scopes from that ImagePolicy remain under the normal rules.

**Example: Image Scope Intersection With a Broader ImagePolicy Scope**

The ImagePolicy enables intersection merging for its `example.com` scope.

```yaml
kind: ImagePolicy
metadata:
  name: namespace-team-policy
  namespace: testnamespace
spec:
  intersectionMerge: Enabled
  scopes:
  - example.com
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: TkFNRVNQQUNFX0tFWV9C
```

Combined with `ClusterImagePolicy/cluster-team-policy` above, the generated `/etc/crio/policies/testnamespace.json` contains:

```json
"example.com": [
  {
    "type": "sigstoreSigned",
    "keyData": "TkFNRVNQQUNFX0tFWV9C",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  }
],
"example.com/team": [
  {
    "type": "sigstoreSigned",
    "keyData": "Q0xVU1URVJfS0VZX0E=",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  },
  {
    "type": "sigstoreSigned",
    "keyData": "TkFNRVNQQUNFX0tFWV9C",
    "signedIdentity": {
      "type": "matchRepoDigestOrExact"
    }
  }
]
```

The broader ImagePolicy requirement is copied into the more-specific ClusterImagePolicy scope because containers/image selects only the most-specific matching scope at runtime.

**Example: Cluster Default Reject With Registry Verification Policies**

```yaml
kind: ClusterImagePolicy
metadata:
  name: default-reject
spec:
  appliesTo: Default
  policy:
    rootOfTrust:
      policyType: Reject
---
kind: ClusterImagePolicy
metadata:
  name: verify-trusted-registries
spec:
  scopes:
  - registry.redhat.io
  - quay.io/openshift-release-dev
  - image-registry.openshift-image-registry.svc:5000
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: dGVzdC1rZXktZGF0YQ==
```

The generated `/etc/containers/policy.json` is:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "registry.redhat.io": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ],
      "quay.io/openshift-release-dev": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ],
      "image-registry.openshift-image-registry.svc:5000": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

**Example: Cluster Default Reject With a Namespace-Scoped Signature Policy**

```yaml
kind: ClusterImagePolicy
metadata:
  name: default-reject
spec:
  appliesTo: Default
  policy:
    rootOfTrust:
      policyType: Reject
---
kind: Image
metadata:
  name: cluster
spec:
  registrySources:
    allowedRegistries:
    - example.com/team
---
kind: ImagePolicy
metadata:
  name: application-signing-policy
  namespace: production
spec:
  scopes:
  - example.com/team/app
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: TkFNRVNQQUNFX0tFWV9C
```

The Image CR allows `example.com/team`, and `example.com/team/app` is inside that entry without conflicting with any ClusterImagePolicy scope, so it passes pre-validation. The cluster policy contains the default Reject policy and the allowed registry scope:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "example.com/team": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

The namespace policy contains the default Reject policy, the inherited allowed registry scopes, and the image-scoped signature-verification policy:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "example.com/team": [
        {
          "type": "insecureAcceptAnything"
        }
      ],
      "example.com/team/app": [
        {
          "type": "sigstoreSigned",
          "keyData": "TkFNRVNQQUNFX0tFWV9C",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

If `example.com/team` were removed from `allowedRegistries` and no ClusterImagePolicy scope covered it, `example.com/team/app` would be ineligible. The MCO would skip that scope, mark the ImagePolicy Pending, and continue applying other valid policy entries.

**Example: Ineligible Namespace Scope Under a Cluster Default Reject**

```yaml
kind: ClusterImagePolicy
metadata:
  name: default-reject
spec:
  appliesTo: Default
  policy:
    rootOfTrust:
      policyType: Reject
---
kind: Image
metadata:
  name: cluster
spec:
  registrySources:
    allowedRegistries:
    - example.com/other
---
kind: ImagePolicy
metadata:
  name: application-signing-policy
  namespace: production
spec:
  scopes:
  - example.com/team/app
  - example.com/other/app
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: TkFNRVNQQUNFX0tFWV9C
```

The cluster policy contains the default Reject policy and the allowed registry scope:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "example.com/other": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

`example.com/team/app` is outside every ClusterImagePolicy scope and outside `allowedRegistries`, so the controller skips it and marks the ImagePolicy Pending. The valid `example.com/other/app` scope remains applied in the namespace policy:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "example.com/other": [
        {
          "type": "insecureAcceptAnything"
        }
      ],
      "example.com/other/app": [
        {
          "type": "sigstoreSigned",
          "keyData": "TkFNRVNQQUNFX0tFWV9C",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ]
    }
  }
}
```

**Example: Namespace Default Reject Without a Cluster-Wide Default**

Non-`openshift-*` namespaces are not subject to payload pre-validation, so the default `Reject` is applied as configured. If workloads in this namespace pull release payload images, the cluster policy must allow those repositories, for example through an Image CR `allowedRegistries` entry or a covering cluster signature-verification policy.

```yaml
kind: ImagePolicy
metadata:
  name: default-reject
  namespace: production
spec:
  appliesTo: Default
  policy:
    rootOfTrust:
      policyType: Reject
---
kind: ImagePolicy
metadata:
  name: trusted-production-images
  namespace: production
spec:
  scopes:
  - image-registry.openshift-image-registry.svc:5000
  - quay.example.com/production
  policy:
    rootOfTrust:
      policyType: PublicKey
      publicKey:
        keyData: dGVzdC1rZXktZGF0YQ==
```

Because no ClusterImagePolicy default is configured, `/etc/containers/policy.json` retains the base default:

```json
{
  "default": [
    {
      "type": "insecureAcceptAnything"
    }
  ],
  "transports": {
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

The generated `/etc/crio/policies/production.json` contains:

```json
{
  "default": [
    {
      "type": "reject"
    }
  ],
  "transports": {
    "docker": {
      "image-registry.openshift-image-registry.svc:5000": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ],
      "quay.example.com/production": [
        {
          "type": "sigstoreSigned",
          "keyData": "dGVzdC1rZXktZGF0YQ==",
          "signedIdentity": {
            "type": "matchRepoDigestOrExact"
          }
        }
      ]
    },
    "docker-daemon": {
      "": [
        {
          "type": "insecureAcceptAnything"
        }
      ]
    }
  }
}
```

### Risks and Mitigations

Risk: The ClusterImagePolicy and ImagePolicy policies overwrite

Mitigation: The [Implementation Details](#Update-container-runtime-config-controller-to-watch-ClusterImagePolicy-and-ImagePolicy) merge rule makes sure ImagePolicy for an image cannot override global definitions when merging ClusterImagePolicy and ImagePolicy.

Risk: A cached image is not revalidated against newly added policy requirements when `imagePullPolicy: IfNotPresent`.

Mitigation: For namespaced policies, CRI-O selects `/etc/crio/policies/<NAMESPACE>.json` at both pull and container-creation time when the file exists, so cached images are revalidated against the namespace policy. Creation-time revalidation for cluster-wide policies is deferred beyond the initial implementation so the behavior and its impact on existing and upgraded clusters can be evaluated before deciding whether to implement it as a follow-up.

### Drawbacks

Creating a cluster default `Reject` rejects images that are not matched by a cluster-authorized scope. Administrators must configure the required ClusterImagePolicy scopes or `allowedRegistries` entries before enabling the default.

In non-`openshift-*` namespaces, a namespace default `Reject` is applied as configured without payload pre-validation. On clusters without the default `openshift` `ClusterImagePolicy`, such as OKD, OpenShift Local, or unsigned builds, payload-based workloads in those namespaces, such as OpenShift builds or deployer pods, fail to pull payload images until the payload repositories are explicitly allowed.

### Topology Considerations

#### Hypershift / Hosted Control Planes

HyperShift manages node configuration through `NodePool.spec.config`, which references management-cluster ConfigMaps containing MCO-compatible manifests. At the referenced [HyperShift revision](https://github.com/openshift/hypershift/blob/f4540b4168b891692eb1c508a336bd4410179803/hypershift-operator/controllers/nodepool/config.go#L460), `ClusterImagePolicy` is accepted through this mechanism. The policy applies across guest namespaces on the configured nodes, but delivery remains NodePool-scoped: adding it to one NodePool does not configure other NodePools.
Hosted clusters do not ship the default `openshift` `ClusterImagePolicy` because its manifest is excluded from hosted clusters. A default `Reject` `ClusterImagePolicy` configured through `NodePool.spec.config` uses the same payload pre-validation as the normal MCO path. If that default would reject an uncovered payload repository, the generated policy omits that default `Reject` and node configuration generation continues. Bootstrap has no `ClusterImagePolicy` status object, so the MCO logs the uncovered repositories instead of marking a resource `Pending`. The NodePool does not receive deny-by-default enforcement until its configuration covers the required payload repositories.

Creating `ClusterImagePolicy` resources directly inside the hosted cluster currently has no effect.

Namespaced `ImagePolicy` is not currently accepted by the HyperShift NodePool configuration validator. MCO can render `/etc/crio/policies/<NAMESPACE>.json`, but that generation support does not establish the complete HyperShift lifecycle: manifest validation, guest namespace preservation, raw-config generation, node rollout, and CRI-O enforcement must each be verified.

This enhancement does not add HyperShift support for `ImagePolicy` through `NodePool.spec.config`. Future support requires an explicit HyperShift configuration case, preservation of the guest-cluster namespace from the manifest, end-to-end enforcement tests, and coverage on every NodePool where workloads from that namespace can run. Creating `ImagePolicy` resources inside the hosted cluster is a separate lifecycle and is not assumed by this enhancement.

#### Single Node OpenShift (SNO)

SNO has the same policy behavior as other standalone OCP topologies. Its topology-specific impact is that no alternate node is available if a required payload pull fails.

#### OpenShift Local (CRC)

OpenShift Local includes the ClusterImagePolicy and ImagePolicy CRDs and supports both policy types. However, it does not ship the `openshift` ClusterImagePolicy (the cluster is installed with `OPENSHIFT_INSTALL_EXPERIMENTAL_DISABLE_IMAGE_POLICY=true`, preventing the CVO from creating it). Users must manually create allow policies for OpenShift payload registries before enabling default Reject. The same upgrade risk constraints as SNO apply.

## Design Details

### Open Questions [optional]

### Test Plan

#### Test Feature Gate: ImagePolicyIntersectionMerge

API validation tests (`openshift/api`):
- Verify CEL rejects `intersectionMerge: Enabled` when `scopes` is omitted or empty.
- Verify CEL rejects `intersectionMerge: Enabled` when combined with `appliesTo: Default`.

MCO unit tests:
- Verify exact, nested, broader, and disjoint ImagePolicy and ClusterImagePolicy scope combinations produce the expected namespace policy.
- Verify that without a cluster-wide default `Reject`, a scope equal to or nested inside a ClusterImagePolicy scope is skipped and marked Pending when intersection is disabled, and is combined when intersection is enabled.
- Verify enabling `intersectionMerge` in one ImagePolicy leaves scopes defined only in other ImagePolicies unchanged.
- Verify a shared scope with one ImagePolicy enabling intersection and another ImagePolicy not enabling it: the enabled ImagePolicy requirement is combined with the ClusterImagePolicy requirement, the disabled ImagePolicy scope is skipped and marked Pending, and other scopes from the disabled ImagePolicy remain applied.
- Verify an `ImagePolicy` with `intersectionMerge: Enabled` in an `openshift-*` namespace skips scopes that equal or enclose a payload repository and would change its effective policy, marks the ImagePolicy Pending, and continues applying other valid scopes, while non-`openshift-*` namespaces apply `intersectionMerge` as configured.
- Verify a non-intersection ImagePolicy scope that changes a payload repository remains in the generated namespace policy when no `openshift` ClusterImagePolicy exists.
- Verify an intersection-enabled ImagePolicy scope strictly nested under a payload repository remains in the generated namespace policy and is not skipped by the payload pre-validation rule.

E2E tests tagged `[OCPFeatureGate:ImagePolicyIntersectionMerge]`:
- Verify an exact-scope intersection requires both the ImagePolicy and ClusterImagePolicy signatures.
- Verify a nested ImagePolicy requirement is materialized together with the nearest enclosing ClusterImagePolicy requirement.
- Verify a broader ImagePolicy requirement is enforced within a more-specific ClusterImagePolicy scope.
- Verify enabling intersection in one ImagePolicy does not affect another ImagePolicy’s different scope or its disabled shared scope: the enabled shared scope uses intersection, the disabled shared scope is skipped and marked Pending, and the other ImagePolicy’s other scopes remain applied.
- Verify an image satisfying only one side of an intersection is rejected.

#### Test Feature Gate: ImagePolicyDenyByDefault

API validation tests (`openshift/api`):
- Verify CEL rejects `policyType: Reject` when `publicKey`, `fulcioCAWithRekor`, `pki`, or `signedIdentity` is set.
- Verify CEL rejects `appliesTo: Default` when `scopes` is set, including `scopes: []`.
- Verify CEL rejects a non-Reject policy when `scopes` is omitted.
- Verify CEL accepts `scopes: []` for a non-Reject policy to preserve existing behavior.
- Verify CEL rejects `appliesTo: Default` when `policyType` is not `Reject`.

MCO unit tests:
- Verify ClusterImagePolicy and ImagePolicy policies merge correctly and generate the expected `policy.json`.
- Verify a default Reject policy generates the top-level `default: reject` entry in global and namespace policy files.
- Verify a scoped policy generates transport-specific entries.
- Verify cluster-default pre-validation applies the eligibility rules for scopes inside and outside ClusterImagePolicy scopes with and without `allowedRegistries`.
- Verify a skipped ImagePolicy scope does not prevent other valid scopes from being added to the namespace policy, and the ImagePolicy is marked Pending.
- Verify a payload repository conflict in a cluster policy or an `openshift-*` namespace policy omits the default `Reject`, marks the source ClusterImagePolicy or ImagePolicy Pending, and continues rolling out other valid policy entries, while non-`openshift-*` namespace default `Reject` policies are applied as configured.

E2E tests tagged `[OCPFeatureGate:ImagePolicyDenyByDefault]`:
- Verify an image not covered by any scoped verification policy is rejected by a cluster default Reject.
- Verify an image matching a scoped signature-verification policy is accepted under a cluster default Reject when the scope is inside `allowedRegistries`.
- Verify in a non-`openshift-*` namespace that a namespace default `Reject` rejects an image not covered by any scope when no cluster-wide default `Reject` exists.
- Verify a scoped signature-verification policy is accepted under a namespace default Reject.
- Verify a payload repository conflict in a cluster policy omits the default `Reject`, marks the source resource Pending, and allows other valid policy entries to roll out.
- Verify an ImagePolicy scope outside every ClusterImagePolicy scope and outside `allowedRegistries` is skipped and marked Pending while another valid scope from the same ImagePolicy remains applied.

E2E test tagged `[OCPFeatureGate:ImagePolicyDenyByDefault][OCPFeatureGate:ImagePolicyIntersectionMerge]`:
- Verify a scope equal to or nested inside a ClusterImagePolicy scope is applied when intersection merging is enabled under a cluster default Reject.

#### Test Feature gate: SigstoreImageVerification (GA - OCP 4.21)

MCO container runtime config controller can add unit tests and e2e tests.
- unit test: verify the policies from ClusterImagePolicy and ImagePolicy instances merged correctly and the controller writes correct format policy.json
- e2e test:
  - verify the MCO writes configuration to the correct location.
  - test demonstrating that an unsigned image in violation of the policy is rejected


### Graduation Criteria

#### Dev Preview -> Tech Preview

**`ImagePolicyDenyByDefault`  and `ImagePolicyIntersectionMerge` feature gates**
- Ability to utilize the enhancement end to end
- End user documentation, relative API stability
- Sufficient test coverage
- Gather feedback from users rather than just developers
- Enumerate service level indicators (SLIs), expose SLIs as metrics
- Write symptoms-based alerts for the component(s)

#### Tech Preview -> GA

**`ImagePolicyDenyByDefault` and `ImagePolicyIntersectionMerge` feature gates**
- Each gate has at least five corresponding e2e tests tagged `[OCPFeatureGate:<gate-name>]`
- Each test runs 14+ times per platform (x86_64, aarch64, ppc64le, s390x)
- 95%+ pass rate across all platforms
- No known critical bugs or security issues
- Complete user-facing documentation in [openshift-docs](https://github.com/openshift/openshift-docs/).
- Gather sufficient feedback from Tech Preview users.

#### Removing a deprecated feature

Not applicable.

### Upgrade / Downgrade Strategy

Upgrade expectations:
- During an upgrade to a version that introduces these CRDs, fields, or required CRI-O support, do not create new ClusterImagePolicy or ImagePolicy resources until MCO and CRI-O have completed the upgrade on all nodes.
- In order to use ClusterImagePolicy and ImagePolicy, an existing cluster will have to make an upgrade to the version that the `ClusterImagePolicy` and `ImagePolicy` CRDs are available.
- If the existing cluster manages `/etc/containers/policy.json` via the MachineConfig, the configuration will continue to work if no new `ClusterImagePolicy` or `ImagePolicy` resources created during the upgrade. If `ImagePolicy` resources created and resulting `/path/to/policies/<NAMESPACE>.json` exists, CRI-O will use the config from `/path/to/policies/<NAMESPACE>.json`.
- **Feature-gated support**:
    - Enable `ImagePolicyDenyByDefault` to use
deny-by-default image policies.
    - Enable `ImagePolicyIntersectionMerge` to use
intersection merging.
    - Existing ClusterImagePolicy and ImagePolicy resources
continue to work without modification when these gates are disabled.

Downgrade expectations:
- If the target older version does not provide the ClusterImagePolicy and ImagePolicy CRDs, remove those resources before downgrading. After downgrade, the API support and configured policies are unavailable unless the cluster is upgraded again to a version that supports them.
- After `ImagePolicyDenyByDefault` or `ImagePolicyIntersectionMerge` is promoted beyond Tech Preview, a downgrade to a version that does not support the enabled fields requires removing or converting ClusterImagePolicy and ImagePolicy resources that use `appliesTo`, default `Reject`, or `intersectionMerge`.
- After downgrade, re-create policies using only fields supported by the target version. Deny-by-default and intersection merging remain unavailable until the cluster is upgraded to a version that provides and enables their feature gates.


### Version Skew Strategy

The base ClusterImagePolicy and ImagePolicy APIs require CRI-O 1.28 or later.

- The deny-by-default and intersection-merge fields require the corresponding feature gates, CRD schema, and MCO merge implementation to be available in the
same OCP release.

### Operational Aspects of API Extensions

#### Failure Modes

- CR field syntax error failure reported from CLI
- CR conflicting value failure: the MCO skips the affected ImagePolicy scope, marks the ImagePolicy Pending, and records the reason in the status and machine config controller logs. Other scopes from that ImagePolicy remain applied.
- MCO rolling out configuration file failure reported by MCO
- If the signature validation fails, then CRI-O will report that in the same way as for any other pull failure. Further enhancements to the kubelet, CRI and CRI-O error handling can be achieved in future Kubernetes releases.
- If a cluster-wide default `Reject`, or an `openshift-*` namespace default `Reject`, would block a payload repository, the MCO omits that default `Reject`, marks the source resource Pending, and continues rolling out other valid policy entries.

Errors that prevent the desired policy from being generated leave the previous policy active. If that previous policy already blocks required payload repositories, nodes can still fail to update or join.
The OCP Node team is likely to be called upon in case of escalation with one of the failure modes.

#### Support Procedures

- detect the failure modes in a support situation, describe possible symptoms (events, metrics,
  alerts, which log output in which component)
  - If a ClusterImagePolicy or ImagePolicy resource does not meet the API and CEL validation requirements, the API server rejects the create or update request.
  - If MCO skips an ImagePolicy scope or does not roll out a ClusterImagePolicy or ImagePolicy resource, the status condition and machine-config-controller logs report the reason.

- Disabling or removing the CRD requires deleting the CR instances first. The customer loses the stored policy configuration.

- What consequences does it have on existing, running workloads?
  - Running containers are not interrupted, but containers recreated from cached images can be revalidated against namespace policy. New pulls can fail if they do not satisfy the effective policy.
  - Create/Update/Delete the ClusterImagePolicy and ImagePolicy resources does not require node reboots. It follows the current [Reload Crio](https://github.com/openshift/machine-config-operator/blob/ff7ef2ec8ddbdf4f5758ee8f3ba3fea2d364e581/docs/MachineConfigDaemon.md?plain=1#L165) action.

- What consequences does it have for newly created workloads?
  - In order to verify signature for new pods, ClusterImagePolicy, ImagePolicy instances should be successfully rolled out before creating new workloads.

- Does functionality fail gracefully and will work resume when re-enabled without risking
  - Users can correct the invalid resource or create another valid policy. The previous generated policy remains active until a new valid policy is rolled out.
  - If a default `Reject` blocks payload or platform images, and the API server can accept policy changes and the MCO can apply them to the affected nodes, delete the ClusterImagePolicy or ImagePolicy that sets default policy, or configure a separate scoped policy that allows the required repositories in the affected scope. For a policy-only change, the MCO rolls out the new policy with a CRI-O reload and no reboot, and pods stuck in `ImagePullBackOff` can recover on their next retry if no other errors remain.
  - For a Pending scope caused by disabled intersection merging or a scope outside `allowedRegistries`, enable intersection merging on that ImagePolicy, add the scope to `allowedRegistries`, or authorize it through a ClusterImagePolicy scope with intersection merging enabled. Other scopes from the same ImagePolicy remain applied.
  - If a default `Reject` was omitted because it would block a payload repository, add ClusterImagePolicy scopes or `allowedRegistries` entries that cover the payload repositories. Until the resource is corrected, the affected cluster or `openshift-*` namespace policy does not contain that default `Reject`.

## Implementation History

- [OCPNODE-1628: Sigstore Support - OpenShift Container Image Validation for cluster wide policies (Dev Preview)](https://issues.redhat.com/browse/OCPNODE-1628) epic will keep track of the ClusterImagePolicy implementation.
- [OCPNODE-2253: OpenShift Container Image Validation for namespaced policies](https://issues.redhat.com/browse/OCPNODE-2253) epic will keep track of the ImagePolicy implementation.
- [OCPSTRAT-2073: GA for sigstore API(clusterimagepolicy, imagepolicy)](https://redhat.atlassian.net/browse/OCPSTRAT-2073)
- [OCPNODE-4756: (Cluster)ImagePolicy for reject-by-default](https://redhat.atlassian.net/browse/OCPNODE-4756) epic tracks the deny-by-default policy extension by adding `Reject` to the existing `policyType` enum.

## Alternatives (Not Implemented)

Several alternative API shapes:

- **Boolean `default: true` field:** OpenShift API conventions discourage boolean fields in favor of explicit string enums that remain extensible.
- **Reserved scope literals (`"**"` or `"default"`) in `scopes`:** `scopes` will mix registry matching with top-level policy selection.
- **Making `appliesTo` a union (`Default` / `Registries`) with a new `registries` field:** `scopes` is already GA on `ClusterImagePolicy` and `ImagePolicy`. Replacing `scopes` with a `registries` field to match an `appliesTo: Registries` option would break backward compatibility, while keeping both would leave two redundant fields specifying image scopes.
- **Single field instead of pairing `appliesTo: Default` and `policyType: Reject`:** Pairing `appliesTo: Default` with `policyType: Reject` separates what the policy targets (`appliesTo` vs. `scopes`) from the policy type, preserves the existing schema, and leaves room for future combinations such as a registry-scoped `Reject` policy.
- **Using the existing `scopes` field with an empty list to select the top-level default:** `scopes` remains required, and `policyType: Reject` with `scopes: []` selects the top-level default; non-Reject policies with `scopes: []` continue to select no image scopes. This avoids adding `appliesTo`, but makes the policy target implicit and gives `scopes: []` different behavior by policy type.

## Infrastructure Needed [optional]

- Registry proxies like registry.k8s.io are not natively usable: https://github.com/containers/image/issues/1952
Workaround: using remapIdentity
