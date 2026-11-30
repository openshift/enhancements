---
title: openshift-iso-builder-for-disconnected-environments
authors:
  - "@andfasano"
reviewers:
  - "@bfournie"
  - "@pawanpinjarkar"
  - "@carbonin"
  - "@giladravid16"
  - "@andrej1991"
  - "@jgyselov"
approvers:
  - "@zaneb"
api-approvers:
  - "None"
creation-date: 2026-11-25
last-updated: 2026-11-25
status: implementable
tracking-link:
  - "https://redhat.atlassian.net/browse/OCPSTRAT-3322"
see-also:
  - "/enhancements/agent-installer/simplified-registry-less-cluster-operations.md"
---

# ISO Builder for Disconnected Environments

## Summary

This enhancement introduces the `iso-builder`, a lightweight CLI tool (<150MB) that enables users
to create custom installation ISOs for disconnected OpenShift environments with registry-less
installation and disconnected Assisted UI. Users initially configure their desired OpenShift
version, OLM operators, and optional network settings via the
[Red Hat Hybrid Cloud Console](https://console.redhat.com/), then download a customized
`iso-builder` binary with the embedded configuration. The customized binary is then executed
within the user build environment to generate ISOs containing the specified content (including
additional custom applications). The ISO is then tested in a validation environment, and finally
deployed in the disconnected site. The generated ISO format is defined in
`/enhancements/agent-installer/simplified-registry-less-cluster-operations.md`.

## Motivation

The registry-less ISO format is currently available only in a fixed-payload implementation for
OpenShift Virtualization Engine (OVE ISO). Users can download the OVE ISO through the Assisted
Installer disconnected installation page on the
[Red Hat Hybrid Cloud Console](https://console.redhat.com/) and provide initial network
configuration. However, they cannot create custom versions with their chosen OpenShift version,
operator set, or custom application images. Additionally, the OVE ISO is ~60GB, requiring
significant download time in many scenarios.

This enhancement addresses these limitations by introducing a lightweight CLI tool (<150MB)
configurable and downloadable through the same Assisted Installer interface. The `iso-builder`
can be quickly downloaded and executed in the user's environment to build custom ISOs with
their chosen payload, offering greater flexibility than the fixed OVE ISO.

### User Stories

* As a platform engineer, I want to configure ISO content via web UI and build custom ISOs
locally, so that I can specify exact OpenShift versions and operator sets without learning
oc-mirror configuration syntax.

* As a platform engineer, I want to execute the iso-builder in either connected or
disconnected build environments, so that I can build ISOs wherever I have appropriate compute
resources and validate before transferring to production sites.

* As a platform engineer, I want to build multiple custom ISOs with different operator
sets for different sites, so that each disconnected environment gets exactly what it needs.

* As a cluster administrator, I want to deploy OpenShift using ISOs with registry-less
installation and disconnected Assisted UI, so that I can install and maintain clusters in
air-gapped environments without external registry infrastructure.

* As an application developer, I want to include my own application container images in
the ISO, so that my applications are available immediately in the disconnected environment
without additional image transfers.

### Goals

* Provide web UI on the [Red Hat Hybrid Cloud Console](https://console.redhat.com/) for
configuring ISO content (OCP version, operators, optional network settings)
* Generate customized iso-builder binaries (<150MB) with embedded configuration
* Support configure-build-test-deploy workflow for ISO creation
* Enable simplified ISO building in connected or disconnected build environments
* Do not require any external dependency to execute the `iso-builder` in the user environment
* Support payload customization: OpenShift release version, OLM operator selection, additional
user's own application container images
* Allow optional boot configuration (rendezvous IP, static network config, SSH keys)
* Eliminate manual oc-mirror configuration and credential management
* Provide `show-config` command to verify embedded configuration
* Generate ISOs compatible with the format defined in
`/enhancements/agent-installer/simplified-registry-less-cluster-operations.md`

### Non-Goals

* Defining the ISO format or installation experience (covered in
`/enhancements/agent-installer/simplified-registry-less-cluster-operations.md`)
* Modifying embedded configuration post-download (binaries are immutable)
* Building ISOs for non-OpenShift platforms
* Replacing oc-mirror for general-purpose image mirroring use cases
* Replace the already existing Assisted Installer approach for connected
environments

## Proposal

The high-level proposal is composed by two distinct parts:

1. Deploy the generic `iso-builder` CLI tool, reusing the same technology
currently adopted for building the OVE ISO, capable to produce a fully
customized ISO. There should be also a way to embed the configuration to
generate a customized `iso-builder`
2. Enrich the Assisted Installer disconnected page on
[Red Hat Hybrid Cloud Console](https://console.redhat.com/) to allow the users to select
the desired OLM operators to be included
in the ISO (in addition to the current configuration). Let the user download
a customized `iso-builder` when selecting this option.

### Workflow Description

The supported workflow follows the _configure-build-test-deploy_ phases,
mainly distributed across the Red Hat web console and the user space environments:

- **Configuration Environment**. Where the user accesses the Red Hat Hybrid Cloud Console
(must be internet-connected)
- **Build Environment**. Where the ISO is generated (can be connected or disconnected; requires
compute resources)
- **Test Environment**. Where the generated ISO is validated before production deployment
- **Deployment Environment**. The final disconnected site where the OpenShift cluster will
be installed (usually a disconnected environment)

```mermaid
flowchart LR
    subgraph Console["Red Hat Console"]
        direction LR
        Config("<b>01 · Configuration</b><br/><br/>Configure and download ISO Builder")
    end

    subgraph User["User Environment"]
        direction LR
        Build("<b>02 · Build</b><br/>Execute the ISO Builder")
        Test("<b>03 · Test</b><br/>Validate<br/>the generated ISO")
        Deploy("<b>04 · Deployment</b><br/>Install OpenShift cluster<br/>at a disconnected site<br/><br/><b>AIR-GAPPED ENVIRONMENT</b>")

        Build -->|ISO image| Test
        Test -.->|Validated ISO| Deploy
    end

    Config -->|customized <br/>ISO Builder binary| Build

    classDef configuration fill:#FFFFFF,stroke:#CC0000,stroke-width:2px,color:#151515
    classDef process fill:#FFFFFF,stroke:#64748B,stroke-width:1.5px,color:#151515
    classDef deployment fill:#DCFCE7,stroke:#15803D,stroke-width:2px,stroke-dasharray:6 4,color:#14532D

    class Config configuration
    class Build,Test process
    class Deploy deployment

    style Console fill:#FFF1F1,stroke:#CC0000,stroke-width:2px,color:#A30000
    style User fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#334155

    linkStyle default stroke:#64748B,stroke-width:2px
```

#### Phase 1: Configuration and Binary Download

1. The user navigates to the
[Red Hat Hybrid Cloud Console](https://console.redhat.com/) and accesses the Assisted
Installer disconnected page
2. The UI presents a configuration form with the following sections:
   a. **Product selection**
   - Choose between "OpenShift Virtualization Engine" or "ISO builder for Red Hat OpenShift"

   b. **OpenShift Version Selection**
   - Choose from available OCP versions (e.g., 4.22.22, 5.0.1 - the allowed selection will depend
     on the previously selected product)
   - Choose the CPU architecture
   - Choose the Host's network configuration (DHCP only or Static IP, bridges, and bonds)

   c. **Static Network configuraton** (only if previously selected)
   - Configure the **Network-wide configurations** and **Host specific configurations** sub-pages

   d. **Optional Configurations**
   - Rendezvous IP address for bootstrap coordination
   - SSH public key for node access
   - Additional NTP sources

   e. **OLM Operators** (only when ISO builder is selected)
   - Browse and select operators from the Red Hat operator catalog for the selected version
   - For every operator, allow the channel selection
3. User reviews the configuration summary, and clicks "Download ISO Builder"
4. Assisted Installer Backend service:
   - Retrieves the user's pull secret from their Red Hat account
   - Generates a configuration JSON structure containing all selected parameters (pull secret
   included)
   - Embeds the configuration into a base iso-builder binary (using a 1 MiB reserved area marked
   with binary markers)
   - Returns the customized binary (named as `openshift-iso-builder-<tag>`) as a download
5. User downloads the customized binary (~150 MiB or less) and transfers it to the Build Environment
using their organization's approved file transfer method

```mermaid
sequenceDiagram
    actor CA as Configuration Administrator
    participant UI as Assisted Installer UI
    participant Backend as Assisted Installer Backend
    participant Storage as Binary Storage

    CA->>UI: Navigate to Disconnected Installation
    UI->>CA: Display configuration form
    CA->>UI: Configure OCP version, network, operators
    CA->>UI: Click "Download ISO Builder"
    UI->>Backend: Request custom binary with config
    Backend->>Backend: Retrieve user pull secret
    Backend->>Backend: Generate config JSON
    Backend->>Storage: Get generic iso-builder binary
    Backend->>Backend: Embed config in binary
    Backend->>CA: Download custom iso-builder binary
    CA->>CA: Transfer binary to Build Environment
```

#### Phase 2: ISO Build

1. (optional) User verifies the embedded configuration: `./openshift-iso-builder-<tag>
show-config`
   - This displays the configuration in human-readable format (with pull secret redacted)
2. User executes the build command: `./openshift-iso-builder-<tag> build --working-dir
/path/to/build/dir`
   - Configuration flag `--image <pullspec>` can be used multiple times to append
     additional user images to the ISO
3. The iso-builder tool:
   - Extracts the embedded configuration
   - Downloads required tools (oc-mirror, oc) if in a connected environment, or uses pre-staged
   tools if disconnected
   - Mirrors the specified OpenShift release images
   - Mirrors the selected OLM operator images
   - Downloads any specified additional images
   - Packages all artifacts into an agent-based installer ISO
   - Writes the output ISO: `agent.<arch>.iso`
4. User transfers the ISO to the Test Environment

```mermaid
sequenceDiagram
    actor BE as Build Engineer
    participant Binary as iso-builder Binary
    participant Tools as External Tools (oc-mirror, oc)
    participant Registries as Container Registries
    participant FS as File System

    BE->>Binary: ./openshift-iso-builder-<tag> build
    Binary->>Binary: Extract embedded config
    Binary->>Tools: Download/verify oc-mirror, oc
    Binary->>Registries: Mirror OCP release images
    Binary->>Registries: Mirror OLM operator images
    Binary->>Registries: Pull additional images
    Binary->>FS: Package all artifacts into ISO
    Binary->>BE: Output: agent.<arch>.iso
    BE->>BE: Transfer ISO to Test Environment
```

#### Phase 3: Test and Validation

1. User boots the ISO in the Test Environment
2. Validation steps:
   - Verify ISO boots successfully, with the static network configuration applied
   - Verify that the disconnected Assisted UI starts correctly
   - Verify all expected operators and images are present
   - Perform a full test installation in the Test Environment
3. If validation fails, return to Phase 1 to adjust configuration
4. If validation succeeds, user approves the ISO for production use
5. User transfers the validated ISO to the Deployment Environment

#### Phase 4: Deployment with disconnected Assisted UI

1. User transfers the validated ISO to the disconnected environment
2. ISO is used for cluster deployment following the process defined in
`/enhancements/agent-installer/simplified-registry-less-cluster-operations.md`
3. When running the installation, the disconnected Assisted UI will be
accessible on the rendezvous node:
3.1 The `Operators` page must display the list of the OLM operators
currently available within the ISO. The user should be allowed to select
which operators will be installed in the cluster.
3.2 A new `Additional Images` review section should be added to display
the list of additional images that are going to be available in the local
InternalReleaseImage registries after the installation.

#### ISO Builder CLI specs

The CLI tool will support the following commands and flags:

| Command     | Description                                    | Output                         |
|-------------|------------------------------------------------|--------------------------------|
| build       | Build the ISO using the embedded configuration | agent.\<arch\>.iso             |
| show-config | Displays, in a human-readable way, the current | Summary of the embedded config |
|             | embedded configuration                         |                                |

##### Build command flags

| Flag                     | Default             | Description                                                                                   |
|--------------------------|---------------------|-----------------------------------------------------------------------------------------------|
| `--working-dir`          | current working dir | Set the working directory                                                                     |
| `--image`                | -                   | Set an additional (application) image to be added in the ISO. Can be specified multiple times |

##### Global Flags

| Flag          | Default | Description               |
|---------------|---------|---------------------------|
| `--log-level` | `info`  | Logging verbosity         |
| `--quiet`     | `false` | Suppress non-error output |     

##### Embedded config file format

The embedded config file must contain the following fields:

| Field                   | Type          | Description                                                                |
|-------------------------|---------------|----------------------------------------------------------------------------|
| `openshiftVersion`      | `string`      | OCP version to be mirrored                                                 |
| `releaseImageURL`       | `string`      | pullspec for the release image. To be used instead of `openshiftVersion`   |
| `pullSecret`            | `string`      | Secret to use when pulling images                                          |
| `sshKey`                | `string list` | Public Secure Shell (SSH) key to provide access to instances               |
| `architecture`          | `string`      | Cluster CPU architecture                                                   |
| `additionalTrustBundle` | `string`      | PEM-encoded X.509 certificate bundle for nodes trusted certificate store   |
| `additionalNTPServers`  | `string list` | List of additional NTP servers to use for provisioning                     |
| `fips`                  | `boolean`     | Configures https://www.nist.gov/itl/fips-general-information               |
| `olmOperators`          | `object list` | OLM operators to be mirrored (name/version/channel)                        |   
| `rendezvousIP`          | `string`      | Defines the rendezvous IP                                                  |
| `networkConfig`         | `object list` | Static network configurations for hosts (interfaces + nmstate YAML config) |
| `additionalImages`      | `string list` | Additional images pullspec to be mirrored                                  |

### API Extensions

This enhancement does not introduce or modify Kubernetes API extensions. The iso-builder is a
standalone CLI tool that runs outside of any Kubernetes cluster, and the Assisted Installer UI
extensions are web-based user interface changes that interact with existing backend APIs.

**Assisted Installer Backend API changes:**

The Assisted Installer backend will require new REST API endpoints to support:
- Configuration submission for disconnected installations
- Binary generation and download

These are HTTP REST APIs, not Kubernetes API extensions, and therefore do not require CRDs,
webhooks, or other Kubernetes API machinery. The details of the Assisted Installer backend
REST API endpoints will be described in a separate enhancement within the Assisted Service
GitHub repository (see the previously related enhancement
[Disconnected Ignition Generation](https://github.com/openshift/assisted-service/blob/master/docs/enhancements/disconnected-iso-ignition-generation.md))

### Topology Considerations

#### Hypershift / Hosted Control Planes

This enhancement is not applicable to Hypershift deployments. The iso-builder tool is designed
for creating installation media for agent-based installer workflows, which are used for on-premises
and edge deployments.

#### Standalone Clusters

This enhancement is highly relevant for standalone clusters, particularly in disconnected
environments. Standalone clusters in air-gapped data centers, edge locations, or regulated
environments are the primary use case for this feature. The iso-builder workflow is specifically
designed to enable deployment of full-featured standalone OpenShift clusters without internet
connectivity.

#### Single-node Deployments or MicroShift

* This enhancement fully supports SNO deployments. The iso-builder can create installation ISOs
for single-node clusters by including the appropriate configuration in the agent-based installer
setup. SNO deployments in disconnected environments are a critical use case, particularly for
far-edge and remote locations.
* This enhancement is not applicable to MicroShift. 

#### OpenShift Kubernetes Engine

This enhancement does not apply to OpenShift Kubernetes Engine (OKE).

### Implementation Details/Notes/Constraints

#### Custom binary naming strategy

Users might become confused about which binary contains which configuration when
managing multiple deployments. Even though the `show-config` command could provide
a non-ambiguous way to determine the content of a given iso-builder, a proper
naming for the customized binary will help to user for a quick identification.

The downloaded binary should be named as `openshift-iso-builder-<tag>`, where tag
is composed by:
- ocp version
- ocp arch
- an optional label

#### Configuration Embedding Mechanism

The iso-builder binary uses a reserved 1 MiB area within the binary itself to store
configuration. This area is marked with specific binary markers that the tool uses to locate
and extract the configuration at runtime. The configuration is base64-encoded before embedding
to handle binary safety.

Key constraints:
- Configuration size cannot exceed 1 MiB (after base64 encoding)
- Configuration is immutable once embedded; users cannot modify it
- Binary size must remain under 150 MB including embedded configuration

#### Binary Generation Process

The backend service workflow:
1. Retrieve base iso-builder binary from storage (architecture-specific: x86_64, aarch64,
ppc64le, s390x)
2. Retrieve user's pull secret from Red Hat account credentials
3. Generate configuration JSON with all user-specified parameters
4. Base64-encode the configuration
5. Inject encoded configuration into the binary's reserved area
   - A dedicated Golang sub-module will be developed to support natively the configuration injection
6. Calculate and store checksum for integrity verification
7. Return customized binary to user

#### Build Environment Requirements

Connected Build Environment:
- Internet access to registry.redhat.io, quay.io, and other operator registries
- Minimum disk space: 100 GB (varies based on number of operators and OCP version)
- Minimum RAM: 8 GB
- CPU: Multi-core recommended for faster image processing
- iso-builder downloads required tools (oc-mirror, oc) automatically

Disconnected Build Environment:
- Pre-staged oc-mirror and oc binaries must be available in PATH
- All mirrored images must be available in a local registry
- Proper mirroring information must be available in `/etc/containers/registries.conf` to access
  the local registry
- Same disk/RAM/CPU requirements as connected environment

#### Build storage checks

For deployments requiring many OLM operators or large custom images, the resulting
ISO may exceed practical size limits (e.g., DVD media, slow network transfer).
ISO builder should provide a warning when configuration will result in very large ISOs (>30 GB).
Also, to avoid exhausting disk space in the build environment, ISO builder will implement 
pre-flight checks to verify available disk space before beginning build

#### Error Handling and Recovery

Configuration errors detected during download:
- UI validation prevents invalid configurations (e.g., incompatible operator combinations)
- Backend returns clear error messages if binary generation fails

Build errors:
- If iso-builder cannot download required tools in a connected environment, it fails with
clear instructions
- If iso-builder is run in a disconnected environment without pre-staged tools, it fails with
instructions to run in a connected environment first
- If image mirroring fails due to network issues, build fails with retry instructions
- Build logs are written to the working directory for troubleshooting

Validation failures:
- If ISO fails to boot, check ISO integrity (checksums provided in build output)
- If operators are missing, verify build logs to ensure mirroring completed successfully

Deployment failures:
- Standard Assisted Installer and Agent-based Installer troubleshooting applies

#### Security Considerations

Pull Secret Handling:
- Pull secrets are retrieved server-side from the user's authenticated Red Hat account
- Secrets are embedded in the binary in the same base64-encoded configuration as other parameters
- The `show-config` command redacts the pull secret in its output
- Binary files should be treated as sensitive and stored securely

Binary Integrity:
- Each generated binary includes a checksum that can be verified
- Binaries are served over HTTPS from console.redhat.com
- Users should verify checksums after download and after transfer to build environment

Network Security:
- Build environment must have appropriate firewall rules to access required registries (if
connected)

### Risks and Mitigations

#### Risk: Pull Secret Exposure

The iso-builder binary contains the user's pull secret embedded in the configuration. If
the binary is compromised, the pull secret could be extracted.

Mitigation:
- Document that iso-builder binaries must be treated as sensitive artifacts
- Recommend using short-lived pull secrets where possible
- Implement binary expiration (e.g., 30 days) after which the embedded pull secret should be
considered invalid
- Provide clear guidance on secure transfer and storage of binaries
- Consider implementing binary encryption for future versions

#### Risk: Operator Dependency Resolution

Users may select operators with incompatible dependencies or missing prerequisites,
leading to installation failures.

Mitigation:
- Implement operator dependency validation in the UI during configuration
- Display dependency information when selecting operators
- Provide operator compatibility matrix for each OCP version
- Include dependency resolution in the backend API validation logic

### Drawbacks

#### Immutable Configuration Model

Once a user downloads a customized iso-builder binary, they cannot modify the
embedded configuration. If they realize they selected the wrong OCP version or forgot an operator,
they must return to the UI and download a new different binary.
This immutability anyhow ensures configuration integrity and prevents errors from
manual configuration file editing, at the cost of the reduced flexibility. 
The `show-config` command allows anyhow users to verify their configuration
before building, and re-downloading a new binary is relatively quick compared to the overall
deployment workflow.

#### Binary Distribution Model

Distributing customized binaries requires significant backend infrastructure for
binary generation and storage. Each user configuration creates a unique binary artifact that
must be generated on-demand and stored temporarily.
This approach is more complex than distributing a single binary and separate
configuration files, but provides better user experience by eliminating manual configuration
file management, supporting also a disconnected ISO generation.
On the other hand, implementing a full remote ISO generation service will be even more complex
and not feasible. The infrastructure cost is acceptable given the target user base (enterprise
customers in regulated environments) and the value provided by the simplified workflow.

## Alternatives (Not Implemented)

### Alternative 1: Separate Binary and Configuration File

Distribute a standard iso-builder binary and have the UI generate a separate JSON
configuration file that users download and pass to the tool via `--config config.json`.

**Pros:**
- Simpler binary distribution (single binary for all users)
- Configuration files are easier to inspect and version control
- Users can manually edit configuration if needed

**Cons:**
- Users must generate and maintain a textual configuration file
- Two artifacts to manage and transfer (binary + config file)
- Risk of using mismatched binary and config file versions
- Pull secret management requires separate secure file handling
- More steps in the workflow (download binary, download config, combine them)

The embedded configuration approach provides better user experience by
reducing the number of artifacts to manage and ensuring version compatibility. The immutability
trade-off is acceptable given the target use case.

### Alternative 2: Container-based Builder

Provide iso-builder as a container image that users run with `podman run` or
similar, passing configuration via environment variables or mounted config files.

**Pros:**
- Familiar container-based workflow for many users
- Easy to version and distribute via container registries
- Could leverage existing container security scanning tools

**Cons:**
- Requires container runtime in build environment (not always available in restricted environments)
- Less portable than a static fully standalone binary
- More complex for users unfamiliar with containers
- Harder to embed configuration immutably

A static binary provides better portability and works in more restricted
environments in a simpler way. Many air-gapped environments have strict controls on container
runtimes.

### Alternative 3: Web-based ISO Builder

Have the backend service build the ISO entirely server-side and provide it as a
download, rather than distributing a builder tool.

**Pros:**
- No build environment required on user side
- Simpler workflow (configure, download ISO, deploy)
- Backend can use more sophisticated build infrastructure

**Cons:**
- Massive bandwidth requirements for large ISOs (10+ GB downloads from console.redhat.com)
- Long wait times for users while ISO builds server-side
- Backend scalability challenges (many concurrent builds)
- Increased backend costs (compute, storage, bandwidth)
- Less flexibility for users who want to customize build process

The bandwidth and scalability requirements make this impractical at
scale. Giving users control over when and where to build ISOs provides better flexibility and
reduces backend load.

### Alternative 4: Extended oc-mirror

Add ISO generation capabilities directly to oc-mirror rather than creating a
separate iso-builder tool.

**Pros:**
- Leverages existing, familiar tool
- Avoids creating a new tool to maintain
- Users already use oc-mirror for mirroring workflows

**Cons:**
- oc-mirror is a general-purpose low-level mirroring tool; adding ISO generation would expand
its scope significantly
- Configuration embedding would be inconsistent with oc-mirror's current config file model
- Harder to integrate with Assisted Installer UI (would need to generate oc-mirror configs
instead of custom binaries)
- Risk of complicating oc-mirror's interface and maintenance
- More complex user interface

Separation of concerns is better served by a purpose-built tool. oc-mirror
should remain focused on mirroring; iso-builder focuses on ISO creation for a specific
installation workflow.

## Open Questions

1. **Binary expiration policy**: Should iso-builder binaries have an embedded expiration date to
encourage users to regenerate with fresh pull secrets? If so, what is an appropriate expiration
window (30 days, 90 days)?

2. **Operator catalog versioning**: Should the UI default to the operator catalog version that
matches the selected OCP version, or allow users to select different catalog versions explicitly?

## Test Plan

* Pre-release e2e job will generate the ISO Builder binary with an embedded configuration (without
using the Red Hat Console web UI). A cluster installation will be performed to using the ISO built
with the binary. At the end of the installation, a number of tests will verify that the ISO builder
configuration has been applied as expected
* Pre-release job to ensure that the Assisted Service backend can generate a customized ISO builder
binary
* Assisted UI tests to verify that the Red Hat Console web UI supports the described workflow
* Disconnected Assisted UI to ensure that the user can select the required operators

## Graduation Criteria

This enhancement will follow the standard OpenShift maturity progression: Dev Preview → Tech
Preview → GA.

### Dev Preview

- Basic iso-builder CLI tool with `build` and `show-config` commands
- Support for x86_64 architecture only
- No Red Hat Console web page support
- Separate tool for embedding configuration (not be used for production)
- Selected OLM operator and additional images will be available in the IRI registries for 
Day 2 installation

### Dev Preview -> Tech Preview

- Red Hat Console web page support
  - OLM Operator selection
  - Customized ISO builder binary download
- Improved error messages and troubleshooting guidance

### Tech Preview -> GA

- Multi-architecture support 
- Disconnected UI operator selection
- ISO signing for integrity verification

### Removing a deprecated feature

n/a

## Upgrade / Downgrade Strategy

See the "/enhancements/agent-installer/simplified-registry-less-cluster-operations.md" for more details 
about the upgrade process.

### iso-builder Tool Versioning

- The iso-builder binary itself may have multiple versions over time (e.g., v1.0.0, v1.1.0, v2.0.0),
not related to the OCP lifecycle
- The binary embedding mechanism should remain stable across tool versions
- Since iso-builder is a standalone tool, there is no "downgrade" scenario
- The Assisted Backend will always pick up the latest available iso-builder version

## Version Skew Strategy

This enhancement has minimal version skew concerns because it involves pre-deployment
tooling rather than runtime cluster components. 

## Operational Aspects of API Extensions

This enhancement does not introduce Kubernetes API extensions (no CRDs, webhooks, aggregated
API servers, or finalizers).

## Support Procedures

### Failure Modes and Detection

Since this enhancement involves pre-deployment tooling rather than runtime cluster components,
failure modes occur during the configuration and build phases, not during cluster operation.

## Infrastructure Needed

The ISO Builder generic CLI tool will be built and release adopting the usual Konflux CI pipeline,
and published on the Red Hat CDN, not directly browsable by the end users. The Assisted Service
backend will require a notification/discovery mechanism to retrieve the latest available ISO 
Builder version.

