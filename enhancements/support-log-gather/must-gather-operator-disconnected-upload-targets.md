---
title: must-gather-operator-disconnected-upload-targets
authors:
  - "@dattaramba"
reviewers:
  - "@neha037"
  - "@swghosh"
approvers:
  - TBD
api-approvers:
  - TBD
creation-date: 2026-12-30
last-updated: 2026-12-30
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/MG-433
see-also:
  - "/enhancements/support-log-gather/operator-upload-targets.md"
  - "/enhancements/support-log-gather/must-gather-operator-policy.md"
---

# Support additional Must-Gather Operator upload targets in disconnected environments

## Summary

A disconnected cluster can send a diagnostic bundle to an internal SSH jump host, S3-compatible bucket, NFS export, SMB share, or image registry. For OCI, the Must-Gather Operator signs the artifact and confirms that the registry published both the artifact and its associated signature. The consumer independently verifies the signature before using the bundle.

All five targets are in scope. Engineering determines implementation order and release planning. Each request selects at most one destination. None of the five requires a Red Hat case, case credentials, a proxy, a PV or a PVC. The existing `SFTP` case workflow remains available. Customers retain control of review and onward transfer across the network boundary.

This proposal covers the Must-Gather Operator in the Support Log Gather component. It requires no changes to the collection image or the `oc adm must-gather` CLI.

## Motivation

The cluster can reach a jump host but cannot reach Red Hat. Today an administrator can provision a claim, run a gather, arrange access to the volume, identify the output directory, package the result, and copy it to the jump host. That sequence adds manual work during an incident and can leave extra copies of sensitive data.

Overriding the existing SFTP host changes where the client connects. The API still requires a case ID and a Secret, the controller tests username/password authentication, and the uploader applies case-specific naming and routing. A jump host accepting only SSH keys cannot use that contract.

Sites with a shared file server need an archive that support staff can retrieve without arranging cluster storage. Sites that exchange diagnostics through a registry need a signed artifact so the receiving party can verify its origin and integrity offline.

### User Stories

- As an on-call administrator, I want to submit one resource and find the resulting archive in the jump host's restricted incoming directory.
- As a storage administrator, I want to use a private object store and bucket without exposing them through a StorageClass.
- As a file server administrator, I want a complete archive written directly into an NFS export or SMB share without provisioning Kubernetes storage or installing a CSI driver.
- As a cluster administrator, I want the Must-Gather Operator to upload diagnostic bundles as signed OCI artifacts to an internal image registry, so that they can be securely stored and transferred in disconnected environments.
- As a security administrator, I want to control where Must-Gather data can be uploaded, which credentials can be used, and verify that uploads comply with the configured security policy.
- As a support engineer, I want to distinguish a failed collection from an uncertain transfer before I request another bundle.

### Goals

- Enable the Must-Gather Operator to upload diagnostic bundles directly to customer-managed destinations in disconnected environments without requiring internet connectivity or Red Hat case management credentials.
- Ensure that only one upload destination can be configured per MustGather resource, while allowing data collection without an upload destination.
- Preserve gather-only, PVC, obfuscation, audit, custom gather, and existing case upload behavior.
- Ensure that only obfuscated diagnostic bundles are uploaded when obfuscation is enabled.
- Report an upload failure when the diagnostic bundle cannot be successfully transferred to the configured destination.
- Support direct file transfers without kernel mounts or privileged upload containers.
- Sign each OCI artifact, confirm publication of both manifests and their association, and report their digests for retrieval.

### Non-Goals

- Crossing an air gap, operating a relay, opening a support case, or forwarding from the destination to Red Hat.
- Executing remote commands, supporting SCP-only servers, accepting arbitrary upload scripts, or sending to multiple targets.
- Provisioning servers, buckets, shares, credentials, storage drivers, or signing infrastructure.
- Managing registry retention, distributing consumer trust roots, verifying signatures on behalf of consumers, or deciding whether a recipient should accept an artifact.
- Enforcing a cluster-wide data loss prevention policy or changing how the existing SFTP target behaves when no policy exists.

## Proposal

### Workflow Description

| Destination | Request type | What support staff retrieve |
| --- | --- | --- |
| SSH jump host | `SFTPKey` | Archive in the account's incoming directory |
| S3-compatible service | `S3` | Object under the approved bucket prefix |
| NFS server | `NFS` | Archive below the exported path, written by an NFS client in the uploader |
| SMB server | `SMB` | Archive in a share directory, written by an SMB client in the uploader |
| Image registry | `OCI` | Diagnostic artifact addressed by digest with a discoverable signature |

The following manifests illustrate **proposed APIs**. The current CRDs reject the new types. Use a dedicated namespace where only trusted administrators can create gathers and change referenced objects.

#### Configure approved destinations

The destination administrator provisions the receiving account, path or repository and grants the operations listed under the transfer contract. The namespace administrator creates the referenced immutable Secrets and ConfigMaps. Obtain SSH host keys and endpoint CA certificates from trusted sources. For OCI, supply a dedicated signing key and certificate chain.

The cluster administrator merges the desired entries into the singleton policy. Enable only the destinations required at the site. Replacing an existing policy with this example would disable legacy case uploads. Preserve `SFTP` and its allowed hosts wherever case uploads are still needed.

```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: MustGatherPolicy
metadata:
  name: cluster
spec:
  uploadTargets:
    allowedTypes: [SFTPKey, S3, NFS, SMB, OCI]
    sftpKey:
      destinations:
        - name: incident-drop
          namespace: must-gather-operator
          host: jump.example.internal
          port: 22
          username: diagnostics
          directory: /incoming
          privateKeySecretRef:
            name: jump-writer
          knownHostsConfigMapRef:
            name: jump-trust
    s3:
      destinations:
        - name: incident-bucket
          namespace: must-gather-operator
          host: objects.example.internal
          port: 443
          region: us-east-1
          bucket: diagnostic-bundles
          prefix: incidents
          credentialsSecretRef:
            name: object-writer
          caBundleConfigMapRef:
            name: object-trust
    nfs:
      destinations:
        - name: incident-export
          namespace: must-gather-operator
          host: nfs.example.internal
          port: 2049
          exportPath: /exports/support
          directory: incoming
          kerberos:
            realm: EXAMPLE.INTERNAL
            kdcHost: kdc.example.internal
            principal: mg-nfs@EXAMPLE.INTERNAL
            keytabSecretRef:
              name: nfs-writer
    smb:
      destinations:
        - name: incident-share
          namespace: must-gather-operator
          host: files.example.internal
          port: 445
          share: support
          directory: incoming
          kerberos:
            realm: EXAMPLE.INTERNAL
            kdcHost: kdc.example.internal
            principal: mg-smb@EXAMPLE.INTERNAL
            keytabSecretRef:
              name: smb-writer
    oci:
      destinations:
        - name: incident-registry
          namespace: must-gather-operator
          host: registry.example.internal
          port: 443
          repository: support/diagnostics
          registrySecretRef:
            name: registry-writer
          caBundleConfigMapRef:
            name: registry-ca
          signingKeySecretRef:
            name: diagnostic-signer
```

#### Submit one request

Choose one example and create it with `oc create -f`. All examples request obfuscation and use ephemeral scratch space. The destination name selects a policy entry of the same type and namespace. A requester cannot override its endpoint, path, credential or signer.

**SFTPKey**

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  generateName: disconnected-sftpkey-
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  obfuscate:
    enabled: true
  uploadTarget:
    type: SFTPKey
    sftpKey:
      destinationName: incident-drop
```

**S3**

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  generateName: disconnected-s3-
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  obfuscate:
    enabled: true
  uploadTarget:
    type: S3
    s3:
      destinationName: incident-bucket
```

**NFS**

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  generateName: disconnected-nfs-
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  obfuscate:
    enabled: true
  uploadTarget:
    type: NFS
    nfs:
      destinationName: incident-export
```

**SMB**

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  generateName: disconnected-smb-
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  obfuscate:
    enabled: true
  uploadTarget:
    type: SMB
    smb:
      destinationName: incident-share
```

**OCI**

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  generateName: disconnected-oci-
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  obfuscate:
    enabled: true
  uploadTarget:
    type: OCI
    oci:
      destinationName: incident-registry
```

#### Locate the result

Wait for `status.status: Completed`. For these examples, `FILE` denotes `must-gather-<metadata.uid>.tar.gz`. For OCI, completion confirms publication. Give the recipient the repository and both manifest digests. The recipient uses its own verification tools and trust policy before extracting the archive.

| Target | Example result |
| --- | --- |
| SFTPKey | `jump.example.internal:/incoming/FILE` |
| S3 | `s3://diagnostic-bundles/incidents/FILE` on the configured private endpoint |
| NFS | `nfs.example.internal:/exports/support/incoming/FILE` in the server's NFSv4 namespace |
| SMB | `\\files.example.internal\support\incoming\FILE` |
| OCI | `registry.example.internal/support/diagnostics@sha256:<manifest-digest>` |

#### Retain a local gather without delivery

The following **existing API** example requires a writable claim. It remains available for sites that want to retain a local directory. None of the preceding examples uses that claim. A user can also supply `spec.storage` alongside a target to retain local output independently of remote delivery.

```yaml
apiVersion: operator.openshift.io/v1
kind: MustGather
metadata:
  name: example-disconnected
  namespace: must-gather-operator
spec:
  serviceAccountName: must-gather-admin
  gatherSpec:
    audit: false
  retainResourcesOnCompletion: true
  storage:
    type: PersistentVolume
    persistentVolume:
      claim:
        name: mg-test
```

The operator writes under a generated directory on the claim. Retention keeps Job resources for inspection. The claim has its own lifecycle. Omit `uploadTarget` to avoid all upload credentials.

### API Extensions

Extend the existing discriminated union in both served MustGather schemas to keep reads and writes consistent. Document new usage against `operator.openshift.io/v1`, the storage version. Keep the singleton `MustGatherPolicy` on its current `v1alpha1` API.

| MustGather field | Contract |
| --- | --- |
| `spec.uploadTarget` absent | No delivery. Preserve current rules for storage and obfuscation. |
| `type: SFTP` | Exactly `sftp`. Keep required `caseID` and `caseManagementAccountSecretRef`, host default, `internalUser`, proxy support, preflight and case paths. |
| `type: SFTPKey` | Exactly `sftpKey` with required `destinationName`. No case or inline connection fields. |
| `type: S3` | Exactly `s3` with required `destinationName`. No case or inline connection fields. |
| `type: NFS` | Exactly `nfs` with required `destinationName`. No volume reference. |
| `type: SMB` | Exactly `smb` with required `destinationName`. No volume reference. |
| `type: OCI` | Exactly `oci` with required `destinationName`. Signing is mandatory. |

Keep the spec immutable. Require the discriminator, validate its enum, and add a CEL equivalence for each arm, for example `(self.type == 'SFTPKey') == has(self.sftpKey)`. Require a nonempty DNS label of at most 63 characters for each destination name. Do not expose an enum until its implementation ships. Reject unknown types in the controller even if admission was bypassed.

#### Destination policy

Extend `MustGatherPolicy.spec.uploadTargets.allowedTypes` with all five values. Add optional `sftpKey`, `s3`, `nfs`, `smb` and `oci` blocks. Each requires its type in the set and a `destinations` map-list keyed by `name` with 1–32 entries. Names are unique within a type. Each entry authorizes one namespace. A missing block grants nothing. Never combine attributes from different entries.

| Entry fields | Required validation and interpretation |
| --- | --- |
| `name`, `namespace` | DNS labels, 1–63 characters. Match the request name reference and namespace exactly. |
| `host`, `port` | Lowercase DNS hostname up to 253 characters, no wildcard, IP literal, URL, port suffix or trailing dot. Integer port 1–65535. Defaults are 22 for SFTPKey, 443 for S3 and OCI, 2049 for NFS and 445 for SMB. |
| All object references | Required nonempty local `name` only, DNS subdomain up to 253 characters. Resolve in the authorized request namespace. Never accept inline credentials. |
| `sftpKey.username`, `directory` | Account name of 1–64 letters, digits, underscores or hyphens. Absolute directory of at most 512 characters inside the SFTP account root. |
| `sftpKey.privateKeySecretRef`, `knownHostsConfigMapRef` | Required. One unencrypted private key for unattended use. Exact host and port match in `known_hosts`, using bracketed host and port for non-default ports. Reject missing or changed keys. |
| `s3.region`, `bucket` | Explicit signing region of 1–63 lowercase letters, digits or hyphens. DNS-compatible bucket name of 3–63 characters. |
| `s3.prefix` | Optional relative path up to 512 characters. Omission places the archive at the bucket root. |
| `s3.credentialsSecretRef` | Required Opaque Secret with `accessKeyID` and `secretAccessKey`, optional `sessionToken`. Disable ambient credentials, metadata discovery and fallback endpoints. |
| S3 and OCI `caBundleConfigMapRef` | Optional PEM `ca-bundle.crt` added to system roots. Reject invalid input. Always verify TLS certificates and hostnames. |
| `nfs.exportPath` | Required absolute NFSv4 server path, at most 512 characters. Permit the root export explicitly. |
| `smb.share` | Required single share name, 1–80 letters, digits, underscores or hyphens. Reject UNC paths and administrative shares. |
| NFS and SMB `directory` | Optional relative path up to 512 characters under the export or share. Omission selects its root. Require the directory to exist. |
| NFS and SMB `kerberos` | Required `realm` (uppercase DNS form), `kdcHost` (same DNS rules as host), `principal` (one account in that realm, at most 255 characters), and `keytabSecretRef` (Opaque Secret key `krb5.keytab`). |
| `oci.repository` | Required lowercase repository path up to 200 characters. Validate against OCI distribution naming rules. Reject embedded registry authority, tag, digest and URL syntax. |
| `oci.registrySecretRef` | Required `kubernetes.io/dockerconfigjson` Secret with `.dockerconfigjson` scoped to the configured registry authority. No credential helpers or fallback registries. |
| `oci.signingKeySecretRef` | Required dedicated `kubernetes.io/tls` Secret with `tls.key` and `tls.crt` containing a matching signing key and code-signing certificate chain. Never use the registry credentials as signing material. |

Use bounded schema validations and CEL for shape and cross-field constraints. Check key material and protocol semantics at runtime.
Path segments may contain ASCII letters, digits, dots, underscores and hyphens. Reject empty segments, standalone dots, parent traversal, control characters and encoded separators. Allow the SFTP and NFS root `/` explicitly. Construct remote paths from validated components and the generated basename.

**Policy decision for review.** Require explicit approval for all five new types. No policy object, unserved policy API, omitted type, absent name or namespace mismatch denies new delivery before reading credentials or opening upload egress.
Retry transient API failures without starting work. Existing SFTP remains unrestricted when the policy is absent. Installing the first policy changes that behavior, so preserve `SFTP` and its approved hosts where needed.

Record the evaluated revision in `status.inheritsPolicy` and keep `status.observedGeneration`. Bind the resolved non-secret settings and policy identity to the Job at creation.
Repair status from that snapshot after a failed status write. Never resolve an existing Job against a changed destination. Policy changes apply to future Jobs. Revoke remote access and stop the active Job for an emergency cutoff.

### Topology Considerations

#### Hypershift / Hosted Control Planes

For a guest installation, the request, policy, credentials, Job and egress belong to the guest. Verify connectivity from guest workers. A route from the management cluster alone is insufficient. No management cluster credentials or new cross-cluster access are required.

#### Standalone Clusters

Mirror the operator and gather images. Allow internal DNS, cluster API access and direct routes from the Job to the approved service. Kerberos requires synchronized clocks and access to the approved internal KDC. OCI requires a private registry with local authentication and signature discovery. No public identity, timestamp or transparency service is required.

#### Single-node Deployments or MicroShift

On single-node OpenShift, size local space for the raw tree, optional cleaned tree and compressed archive concurrently. Test disk pressure and cancellation. This enhancement makes no change to operator availability on MicroShift.

#### OpenShift Kubernetes Engine

Where the operator is supported, use the same Job and CRDs. No dependency on an in-cluster object store, registry or additional platform operator is introduced.

### Implementation Details/Notes/Constraints

#### Operator changes

The table describes the changes proposed against [operator commit 43834d9](https://github.com/openshift/must-gather-operator/tree/43834d95c32469876ab2348e134b9d06cbb0141f).

| Current source | Change needed |
| --- | --- |
| [API types](https://github.com/openshift/must-gather-operator/tree/43834d95c32469876ab2348e134b9d06cbb0141f/api) and stable bundle | Extend both MustGather versions and the policy type. Regenerate deepcopy, OpenAPI, CRDs, bundle and examples. |
| [Reconciler](https://github.com/openshift/must-gather-operator/blob/43834d95c32469876ab2348e134b9d06cbb0141f/controllers/mustgather/mustgather_controller.go), `policy_allowlist.go`, `validation.go` | Separate case preflight from policy resolution and local reference validation. Keep the current SFTP branch intact. |
| [Job template](https://github.com/openshift/must-gather-operator/blob/43834d95c32469876ab2348e134b9d06cbb0141f/controllers/mustgather/template.go) | Replace the SFTP-only container selection test with explicit target dispatch plus obfuscation. Mount only the selected credentials and trust material. |
| [Network policy](https://github.com/openshift/must-gather-operator/blob/43834d95c32469876ab2348e134b9d06cbb0141f/controllers/mustgather/networkpolicy.go) | Resolve new destinations before creating their port rules. Reconcile drift using the Job snapshot and keep owner checks and cleanup. |
| [Upload script](https://github.com/openshift/must-gather-operator/blob/43834d95c32469876ab2348e134b9d06cbb0141f/build/bin/upload) | Today missing case inputs can mean successful obfuscation-only completion. Dispatch by target type so this path can never signal successful customer delivery. |

Keep archive creation separate from the code that transfers the archive to each destination.
Share archive creation, cancellation, retry classification and status reporting across clients. Engineering owns sequencing and client selection. Reuse SSH connection handling with separate authentication and trust settings. Keep Red Hat naming, internal-user routing and password handling inside the case adapter.

#### Reconciliation and execution

1. Validate the request, service account and target. Preserve the existing rejection of the operator's own service account. For a new Job, read the singleton via the uncached reader and resolve one authorized entry. Fail closed on an unsupported discriminator. Do not infer gather-only mode from missing credentials.
2. Validate referenced objects, types and required keys after authorization. Require immutable credential and trust objects for new targets. Rotate by changing the policy to new names. Do not replicate Secrets. Check the operator's existing read permissions and avoid additional cluster-wide writes.
3. Retain baseline DNS and API rules. Add the selected TCP port and, only for NFS or SMB, TCP 88 to the approved Kerberos key distribution center (KDC). Exclude proxy variables and ports for new targets. Record all required ports in the Job snapshot, repair drift from it, and remove orphaned rules on failure. Preserve legacy proxy behavior.
4. For new targets run gather as a regular init container in the same Job Pod, followed by the uploader, with shared PID namespace disabled. A failed or killed init container prevents upload. For legacy Jobs, keep the existing check that gather completed successfully before starting the upload.
   Mount the gather service account token only in gather. Give the uploader its own scratch area and read-only credential mounts. Adapt failure reporting to inspect init container termination. Record the changed Job shape in an ADR and update the API, controller, policy, Job and upload design documents.
5. With `obfuscate.source`, skip gather and read the existing PVC subtree read-only. With `obfuscate.enabled`, archive only successfully cleaned output. Keep scratch outside the input tree, reject file reads outside that tree, and exclude key material, temporary archives and control markers. A failed clean or archive operation stops the run.
6. Run the selected client in the uploader. The controller never connects to a new destination or KDC. Connectivity errors can occur after a costly gather. Publish only after archiving finishes. Remove temporary local files on exit where possible.
7. Derive terminal status from the Job and bounded uploader result before normal cleanup. Leave customer files and PVCs under customer control. Deleting the CR must never delete a published object.

#### Transfer contract

Use the request UID for uniqueness and a stable filename within a run. Compute archive length and SHA-256 locally. File and object delivery require confirmed publication and matching remote length. Length alone cannot prove content integrity. Expose the archive digest for independent comparison. OCI uses the publication checks below.

- **SFTPKey.** Use a Go SFTP client over SSH with public-key authentication only. Verify the host before authentication. Write an exclusively created temporary file in the destination directory, close it, check its size, then use a server-supported non-overwriting rename and stat the final file.
  Require these semantics in interoperability tests. Never use a replacing rename or an interactive shell.
- **S3.** Use HTTPS, path-style addressing, explicit region and Signature V4. Reject redirects. Use a conditional create for a single PUT or multipart completion with [If-None-Match](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html).
  Require compatible endpoints, check final length with HEAD, and compare a full-object checksum when supported. An ETag alone is insufficient. Bound part concurrency and abort failed multipart sessions where possible.

#### Direct NFS and SMB delivery

Use userspace protocol clients in the uploader with the archive streamed from local scratch. No PV, PVC, StorageClass, CSI driver, node mount, host path, mount helper, privileged container or `CAP_SYS_ADMIN` is required. The file server sees the Pod's effective network source. Verify routing, source translation and server export rules in each environment.

Acquire short-lived tickets from the configured KDC over TCP using the selected keytab. Use a private in-memory credential cache. Disable discovery, cross-realm referrals, guest access and fallback authentication. Derive the service principal from the approved hostname. Do not follow storage referrals, symlinks, reparse points or redirects outside the approved path.

| Protocol | Session requirements | Publication and required server permissions |
| --- | --- | --- |
| [NFSv4.1](https://www.rfc-editor.org/rfc/rfc8881.html) | TCP, RPCSEC_GSS with Kerberos privacy (`krb5p`), service `nfs/<host>`. Require a server accepting unprivileged client source ports. | Traverse the export, create an exclusive temporary file, write and commit stable data, close and check length. Use LINK to create the final name without replacement, verify file identity and length, then unlink the temporary name. |
| [SMB 3.1.1](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-feature-descriptions) | TCP, Kerberos service `cifs/<host>`, require signing support and encrypted transfer. Reject dialect and encryption downgrades. | Connect to the named share, create exclusively, write, flush and inspect length. Rename within the same directory with replacement disabled. Close and query the final file. Require create, write, query, rename and temporary cleanup rights. |

Use a unique attempt suffix for temporary files. Require the receiving process to ignore temporary names and wait for operator confirmation. Reject an unsupported publication primitive without falling back to an overwriting rename. Report a leftover temporary link separately after a verified commit. Test server ACLs and unprivileged client support before claiming compatibility.

#### Signed OCI publication

| Owner | Responsibility |
| --- | --- |
| Must-Gather Operator | Package and sign the archive, push the artifact and signature, confirm their availability and association in the registry, and report publication status. |
| Customer administrator | Provision the repository, registry credentials and signing material. Manage key rotation and distribute trusted verification material to recipients through an independent channel. |
| Registry administrator | Control repository access, protect stored content, retain digest-addressed manifests and referrers, and clean up incomplete publications. |
| Artifact consumer | Retrieve by digest, verify the signature and signer identity against local trust policy, check the archive against the signed manifest, and decide whether to use the bundle. |

The operator's publication checks end when the registry exposes the expected artifact and signature. A consumer may reject a published artifact under its own policy. That decision does not change the MustGather result or trigger another upload.

Use the [OCI image manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md) for a non-runnable artifact and the [Notary Project signature specification](https://github.com/notaryproject/specifications/blob/main/specs/signature-specification.md) for an offline-verifiable signature. Require OCI 1.1 distribution support, including [referrers discovery](https://github.com/opencontainers/distribution-spec/blob/main/spec.md#listing-referrers).

1. Authenticate over HTTPS to the approved registry. Require push and read access to the selected repository. Permit only same-authority authentication challenges and upload locations. Reject external redirects and unapproved token endpoints. The registry CA bundle authenticates the server and is independent of the consumer's signer trust roots.
2. Build a schema-version 2 manifest with proposed artifact type `application/vnd.openshift.must-gather.v1`, an OCI empty JSON config and one `application/gzip` layer containing the tar archive. Include the generated filename as the layer title and the request UID as a manifest annotation. Include no host, case or cluster details in annotations.
3. Before uploading, check that the configured private key matches the signing certificate and that the certificate is valid for code signing at signing time. Use a Notary library to sign the exact artifact manifest descriptor locally in a COSE envelope. Stop on signing failure. The uploader does not load the recipient's trust policy.
4. Push the archive and config blobs, then the artifact manifest by digest. Push the signature envelope and its manifest in the same repository, with the artifact descriptor as the signature manifest's `subject`. Record the expected digest of each manifest from its serialized bytes.
5. Read both manifests by digest and compare their digests with the local values. Check that the registry exposes the referenced blobs at their expected sizes, the signature manifest names the exact artifact descriptor, and the artifact's referrers include the expected signature manifest digest. Allow bounded retries for registry indexing.

These checks confirm what the operator published. They require neither a second download of the archive nor a consumer trust decision. The consumer independently checks the signature, certificate chain, signer identity and downloaded content before use.

The two manifests can become visible at different times. A successful artifact push alone cannot complete the request. Report a definite rejection or association mismatch as failure. If a timeout leaves publication uncertain, report `UploadOutcomeUnknown` with the known digests. The registry administrator handles quarantine and cleanup. The uploader needs no delete privilege.

#### Recovery and cancellation

Never overwrite a final file or object. If an acknowledgement is lost, repeat the applicable publication checks within the transfer budget. For OCI, check the same manifest digests and referrer association without signing again. Report uncertainty if publication cannot be confirmed. Clean up only this attempt's temporary resources.

For new types propose `backoffLimit: 0` instead of the current template's three Job retries, to avoid a second collection and duplicate delivery. Retry transient connection or part failures at most twice with backoff while the same archive is available and publication is known not to have happened. Do not retry authentication, trust, policy, conflicts or uncertain commits automatically.

Start with a 30-second connection timeout, a 60-second no-progress limit and a one-hour transfer budget. Tune against slow-link tests before graduation. Keep `mustGatherTimeout` scoped to gathering. Handle Job failure conditions as well as failed Pod counts, and bound waits for missing mounts or a stalled gather gate. Cancellation closes active connections.

#### Status and diagnostics

Retain `status.status`, `status.completed`, `status.reason` and the current validation condition. Both success and terminal failure set `completed: true`.
Only `status: Completed` indicates success. Add an optional `status.upload` to both versions for new targets with `fileName`, `sizeBytes` (nonnegative int64) and `sha256` (64 lowercase hex digits) after confirmed delivery. Exclude endpoint and credentials.

For OCI, require `status.upload.manifestDigest` and `status.upload.signatureDigest` on success. They identify the artifact manifest and signature manifest respectively, each in `sha256:<64 lowercase hex digits>` form. The separate `sha256` field covers the compressed archive. On failure, retain any known digests for diagnosis. Digest presence alone does not indicate publication.

The operator reports no consumer verification result. A completed request records publication at the time of the run. It makes no guarantee about later registry retention or acceptance by a recipient.

Use fixed result codes in the uploader termination message. Distinguish authentication, endpoint trust, timeout, conflict and uncertain outcomes. Use `UploadPathDenied` and `UploadProtocolUnsupported` for share failures. For OCI distinguish local `UploadSigningFailed`, registry `UploadSignaturePushFailed` and `UploadPublicationMismatch` for a digest or subject mismatch.
Treat missing or malformed success metadata as unverified. Preserve gather failure precedence and report obfuscation failures separately. Do not forward raw server responses into status or events.

### Risks and Mitigations

| Risk | Mitigation and limit |
| --- | --- |
| A requester redirects data or substitutes trust material | Restrict policy edits to administrators. Restrict creation, deletion and replacement of referenced objects, namespace recreation and Job edits. Recheck approvals when reusing a namespace. Immutable objects can still be deleted and recreated. |
| A gather accesses credentials | Use sequential containers, separate PID namespaces and read-only projections scoped to the uploader. Restrict gather images, commands, namespace access and service accounts. A gather identity with Secret read or Pod creation privileges can bypass mount isolation. |
| A signing key is misused | Restrict access to the signing Secret and limit who can request signed gathers. The customer rotates compromised keys and alerts recipients to review affected digests and update trust policies. |
| Publication is mistaken for approval to use a bundle | Document the meaning of Completed and provide both digests. Recipients verify the signature and archive independently, even when the registry reports a successful push. |
| A share exposes partial data | Restrict temporary files by ACL, require non-replacing publication and test server behavior under disconnects. Do not grant permission to overwrite existing diagnostics. |
| A permitted port reaches another server | [NetworkPolicy rules are additive](https://kubernetes.io/docs/concepts/services-networking/network-policies/) and apply to the Pod. Port rules cannot enforce a DNS allowlist. Require site egress controls for network isolation, plus SSH host key or TLS verification in the client. |
| Sensitive raw bundles persist | Document raw PVC retention even after obfuscation. Use restricted directories or bucket policies, short retention and narrowly scoped credentials. A successful upload does not certify that all sensitive content has been removed. |
| Resource or compatibility failures | Cap buffers and concurrency, test FIPS-enabled images, reject unsupported algorithms, and document supported server operations and required permissions. Test large inputs and insufficient space. |

### Drawbacks

The policy requires administrator setup. Kerberos, server publication semantics and OCI referrers narrow the compatible server set. OCI publication adds registry metadata requests and may wait for referrer indexing. Userspace clients add dependencies, maintenance and FIPS testing. A failed transfer with ephemeral scratch may require a new gather.

## Alternatives (Not Implemented)

- **Make case credentials optional on SFTP.** This leaves host overrides, authentication, paths and naming ambiguous for existing clients. Separate arms preserve the case contract.
- **Put all destination details on each request.** This is easier for a single user but needs independent controls to prevent pairing an approved credential with a different server, bucket or directory.
- **Use only PVC-backed shares.** This requires Kubernetes storage provisioning and produces a directory. It cannot meet the direct archive delivery requirement.
- **Mount shares inside the uploader.** Kernel mounts introduce privileges or node dependencies that userspace protocol clients avoid.
- **Push unsigned artifacts or rely on tags.** Neither provides the required independently verifiable signer identity.
- **Use a separate uploader Job.** This improves credential isolation but requires durable handoff storage. Revisit if security review requires isolation from user-selected gather commands.

## Open Questions

1. Will target customers allow an administrator-managed singleton policy, or must installation without the policy CRD support new targets? The proposal requires the policy.
2. Which server products must the interoperability matrix cover? Can customer file servers provide Kerberos privacy, unprivileged NFS access, hard links and non-replacing SMB rename? Which maintained clients meet these requirements under FIPS?
3. Do customer registries support digest-only retention, local authentication and OCI referrers? Is a dedicated in-cluster signing key acceptable, or must a customer-controlled offline signing service hold it?
4. How long should the operator wait for registry referrer indexing before reporting an uncertain publication outcome?

## Test Plan

| Layer | Required coverage |
| --- | --- |
| API and conversion | Admit every valid arm. Reject mixed or missing arms, invalid reference names, unsafe paths, invalid ports and oversized lists. Test CEL cost and immutability, both served versions, status updates and round trips. |
| Controller | Exercise missing policy, type denial, namespace mismatch, unavailable API and Secret failures. Assert denial precedes Secret reads, new egress rules and Job creation. Test policy edits, status write failures, drift repair, ownership, retention and finalization. |
| Job template | Verify the selected mounts, UID readability, no proxy inheritance for direct uploads, no case environment variables, correct port and no credential mounts on gather. Cover PVC and ephemeral storage, gather-only and obfuscation-source modes. |
| Transport | Exercise wrong host key, wrong private key, expired token, private CA, wrong hostname, forbidden bucket, redirects, short writes, full disk, collisions, interrupted rename or completion, cancellation and retry limits. Scan logs and archives for seeded test credentials. |
| NFS | Test wrong principal, unavailable KDC, clock skew, denied export, unsupported security flavor, missing LINK support, stale handles, quota failure, concurrent final name creation and disconnect during commit. |
| SMB | Test guest and dialect downgrade rejection, missing encryption, denied share, invalid path, DFS referral, reparse point, sharing violation, interrupted flush and non-replacing rename. |
| OCI publication | Test private CA, mismatched key, expired signing certificate, signing failure, token redirect, unsupported or delayed referrers, signature push rejection, wrong subject, missing blobs, digest mismatch and ambiguous acknowledgements. |
| OCI interoperability | Use a separate offline verifier with independent trust roots. Accept a valid bundle and reject a changed archive, forged signature or untrusted signer. This test tool runs outside the operator. |
| Regression | Run existing default and custom case SFTP, internal-user paths, proxy and bypass, allowlist, audit, time filters, custom image, PVC-only and obfuscation tests. Verify retention and cleanup on success and failure. |
| Scale and skew | Test simultaneous requests, reused CR names, large multipart bundles, restricted bandwidth, SNO disk pressure, FIPS, policy CRD installation order, controller upgrade and rollback with retained Jobs. |

**Disconnected end-to-end acceptance test**

1. Mirror required images and block public egress. Remove proxy settings and Red Hat credentials. Run each of the five examples in an environment with no PV, PVC or StorageClass available to the Job. Allow only internal DNS, API, the authorized service and the internal KDC where required.
2. Seed ordinary and sensitive files. Inspect the Job and network audit trail. Verify no storage provisioning, kernel mount, privileged uploader, public dependency or call to Red Hat. Verify the selected account and destination, and that the gather container cannot see credential mounts.
3. For SFTPKey, NFS, SMB and S3, independently retrieve the archive and compare its size and SHA-256 with status. Extract it and check for expected files and absence of sensitive markers and credentials. For file targets check for one final file and no temporary names on clean success. For S3 exercise multipart transfer and conditional writes.
4. Run OCI delivery with no consumer verifier or signer trust store in the Job. Assert completion with both expected digests. Interrupt signature publication in another run and assert that the operator never reports success for the artifact alone.
5. After successful OCI publication, use a separate offline client to verify the signature and layer, then perform the same archive checks as above. Repeat with a consumer policy that distrusts the signer. Confirm the client rejects the artifact while the completed request remains unchanged and no new upload occurs.
6. Repeat with an existing PVC source and check the source is unchanged. Separately deny policy, fail gather and fail obfuscation for each target. Assert zero publication. Interrupt final acknowledgements and verify no unverified success or silent overwrite.

## Graduation Criteria

### Dev Preview -> Tech Preview

For each target require API and security review, a working uploader, passing disconnected acceptance and regression suites, validated bundle upgrades and documented least-privilege setup. Test Kerberos and signing dependencies entirely offline where applicable. Resolve preview gating with API reviewers before exposing stable fields.

### Tech Preview -> GA

Require repeatable disconnected results for each supported server profile, verified FIPS behavior, measured resource usage, recovery tests and support sign-off. Validate jump host, object storage, file share and signed OCI publication workflows. Demonstrate interoperability with an independent offline consumer. These criteria set no delivery order.

### Removing a deprecated feature

No removals. The existing MustGather v1alpha1 deprecation schedule is unchanged.

## Upgrade / Downgrade Strategy

Existing requests need no migration. Keep the default behavior unchanged until an administrator chooses a new destination. Deliver matching CRDs, controller and uploader image through the operator bundle. During an upgrade, block submissions using new types until the updated controller is ready and old replicas have stopped. Install the policy before granting access to the new workflow.

Before downgrade, stop new submissions, wait for active transfers or cancel them, verify uncertain results, and export any needed status.
Remove new-type CRs after preserving required diagnostics and clean up retained Jobs. Remove new policy blocks and enum values while retaining prior SFTP restrictions. Check that no unsupported fields remain before reverting schemas or binaries. Never delete CRDs as a rollback shortcut.

## Version Skew Strategy

An older controller can ignore an unfamiliar target and run gather-only or obfuscation-only. A newer CRD alone is insufficient.
Gate new usage during rollout with administrative admission controls and verify that the intended controller image is active. A new controller with old schemas accepts only the old workflows. An unserved policy API disables new destinations. Restart the operator after late policy CRD installation to register its watch.

Pin each Job to the matching operator image. Leave running Jobs on their original image and accept existing completion formats for legacy workflows. Test old clients reading new objects and ensure they cannot silently drop a target through a spec update.

## Operational Aspects of API Extensions

The operator team owns the two CRD changes and the upload clients. No new webhook, finalizer, cluster service or continuously running workload is required. Admission performs bounded local validation. Remote service availability affects only requests using that destination. Transfers consume worker disk, CPU and network capacity and can affect colocated workloads under pressure.

Track the existing `must_gather_operator_must_gather_total` and `must_gather_operator_must_gather_errors` counters alongside per-request status.
They do not establish remote delivery. Do not add endpoint, namespace, bucket or case labels. QE should compare admission and reconciliation latency, API calls per run, upload duration, peak memory and scratch usage against an equivalent case upload each release. Investigate regressions before promotion.

Escalate packaging, signing and publication defects to Support Log Gather, connectivity to networking, share semantics to storage, and registry or referrer problems to registry engineering. Customers manage endpoints, KDC availability, signing keys, certificate rotation, capacity and retention. Consumers own their verification tooling and trust decisions.

## Support Procedures

Set `NS` and `NAME` to the request namespace and generated name. Inspect the request before collecting logs, since automatic cleanup may have removed the Job.

```sh
oc -n "$NS" get mustgather "$NAME" -o yaml
oc -n "$NS" get jobs,pods,networkpolicies
oc -n "$NS" get events --sort-by=.metadata.creationTimestamp
oc get mustgatherpolicy cluster -o yaml
```

Compare the request UID and policy revision with the destination administrator's records. Identify the Job by owner UID. For retained resources use `oc -n "$NS" logs job/"$JOB" -c upload` after setting `JOB`. Review and redact output before sharing. Never request Secret contents.

| Symptom | Action |
| --- | --- |
| API rejection or no Job | Check installed versions, the selected union arm, policy namespace and name, service account and reference existence. |
| Pod pending | Check image mirrors, volume mounts, claim binding, quota and projected key permissions. |
| Trust or authentication failure | Verify the server fingerprint or CA independently and check account scope. Rotate by creating new immutable objects and updating the policy. |
| Timeout | Check worker DNS, effective egress policies, firewall, service port, link speed and endpoint capacity. |
| NFS or SMB access denied | Check KDC reachability, time synchronization, keytab principal, service principal, share or export ACLs and directory rights. Verify encrypted sessions and the server's required publication operations. Do not enable guest access. |
| OCI signing failure | Check the configured signing Secret reference, key and certificate match, validity dates and code-signing usage. Keep private material out of support logs. |
| OCI publication failed or uncertain | Check registry TLS, repository permissions, both manifest digests, subject and referrers. Ask the registry administrator to quarantine incomplete publications. |
| Consumer rejects a completed OCI upload | Compare the retrieved digests with status. The consumer checks its trust roots, identity rules, certificate policy and archive digest. Escalate malformed signatures or incorrect packaging to Support Log Gather. Do not retry solely because a consumer distrusts the signer. |
| Conflict or unknown outcome | Inspect the exact UID-based destination before resubmitting. Quarantine incomplete data. Never overwrite a prior bundle to clear an error. |

To disable new uploads, remove their policy blocks and allowed types together. Keep the policy object if it restricts case uploads.
Active Jobs retain their snapshot. For emergency cancellation revoke destination access and delete the affected MustGather, then verify Job cleanup and remote state. Gather-only and PVC workflows remain available. After correcting a terminal failure, create a new request with a new UID.

## Infrastructure Needed

Provide isolated CI fixtures for key-only SFTP, private S3, NFSv4.1, SMB 3.1.1, a Kerberos KDC and an OCI registry with referrers. Include private CAs, disposable signing certificates, independent readers, fault injection and blocked public egress. Use mirrored images and synthetic bundles. Check cleanup of abandoned multipart sessions, temporary files and incomplete registry publications.
