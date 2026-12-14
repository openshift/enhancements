---
title: single-reboot-bare-metal-installation
authors:
  - "@carbonin"
reviewers:
  - "@ravanelli" # CoreOS container installation and early-boot networking
  - "@bfournie" # Agent-Based Installer
  - "@yuqi-zhang" # MCO firstboot and OS identity
approvers:
  - "@dustymabe"
api-approvers:
  - None
creation-date: 2026-12-01
last-updated: 2026-12-03
status: provisional
tracking-link:
  - https://redhat.atlassian.net/browse/OCPSTRAT-3509 # Related iSCSI feature pending a dedicated tracker
see-also:
  - "/enhancements/rhcos/liveisoinstall.md"
  - "/enhancements/installer/single-node-installation-bootstrap-in-place.md"
  - "/enhancements/agent-installer/agent-based-installer.md"
  - "/enhancements/agent-installer/simplified-registry-less-cluster-operations.md"
  - "/enhancements/machine-config/mco-kargs-day1-support.md"
  - "/enhancements/machine-config/install-time-support-for-image-mode-on-openshift.md"
replaces: []
superseded-by: []
---

# Single-reboot bare-metal installation

## Summary

Assisted Installer and Agent-based Installer (ABI) will support using the target OpenShift
release's machine OS container to provision bare-metal hosts from a live ISO. On hosts
qualified for this path, the only installation reboot will be from the live ISO into
the release's full RHEL CoreOS (RHCOS) system with its kernel and required boot
configuration. This path will support local disks and static-IP iSCSI boot from a
storage area network (SAN).

## Motivation

The live ISO and the target release's machine OS container are separate artifacts.
By default, when a matching osmet file is available, `coreos-installer` uses it and the
live system's OSTree objects to reconstruct the corresponding metal disk image. If the
installed OS or its boot configuration differs from that required by the release, the
Machine Config Daemon (MCD) can deploy the desired state on first boot and request another
reboot. Reboots are very costly when deploying on bare-metal and should be avoided if possible.

`assisted-installer` currently implements a method to avoid the second reboot on some hosts.
After running `coreos-installer`, it reads the desired OS image and kernel arguments from
the encapsulated MachineConfig in the host's Ignition source. While still running from the
live ISO, `assisted-installer` replaces the initial OS deployment on disk with one from the
requested container image and sets the kernel arguments for the first disk boot. This
best-effort optimization alters boot artifacts and disk state already prepared by
`coreos-installer`.

Replacing the deployment can discard the NetworkManager keyfiles that
`coreos-installer` embeds in the installed initramfs for static-IP iSCSI boot from SAN.
Those keyfiles bring up networking before the SAN-backed root filesystem is accessible.
When an iSCSI install requests network copying, `assisted-installer` skips the overwrite
to preserve the keyfiles. MCD may then request another reboot depending on its firstboot
checks.
[Firstboot networking regression][ocpbugs-132570]

The same optimization previously grew the root partition into space Ignition needed to
create additional partitions. [Partition growth regression][mgmt-16966]

### User Stories

- As a cluster administrator deploying bare metal at scale, I want each host to boot
  directly into the release's machine OS through my existing install workflow so that I
  can plan predictable install windows.
- As an infrastructure operator, I want to use my static-IP iSCSI SAN with the standard
  live ISO workflow so that nodes retain access to their boot disks without manual
  repair.

### Goals

- Complete installation on the container path with exactly one reboot per node, from
  the live ISO to the installed system. `coreos-installer` installs the final OS
  deployment and configures its bootloader and boot artifacts, including the initramfs.
- Boot directly into the full target machine OS with the expected image identity, kernel,
  and persistent boot configuration, even when the live ISO uses a different OS build.
- Support Assisted Installer and ABI for single-node, compact, and standard multi-node
  clusters, including local disks and static-IP iSCSI.
- Provide a supported `coreos-installer` interface that preserves applicable Ignition
  and disk layout behavior and is usable without OpenShift-specific metadata.

### Non-Goals

- Changes to day-2 node addition, cluster upgrades, or provisioning workflows outside the
  Assisted Installer and ABI live ISO workflows.
- Deferring activation of the release kernel or other OS content to an administrative
  reboot or upgrade.
- Requiring administrators to build custom metal disk images or introducing an
  install-time interface for selecting arbitrary custom OpenShift OS images.
- Migrating RHCOS to bootc-based OS management.

## Proposal

- **`coreos-installer`** will add a container-image source to its `install` command
  alongside the current disk-image sources. It will own the destination layout,
  deployment, bootloader, and configuration of the final deployment's boot artifacts.
  Consumers can install a supported image without knowing how the target system is laid
  out.
- **`assisted-installer`** will obtain the target machine OS identity and boot settings
  for each host before invoking `coreos-installer`. It will pass the image source, host
  Ignition, kernel arguments, and boot networking options. The container path will
  complete through one `coreos-installer` operation, retiring
  `assisted-installer`'s separate `OverwriteOsImage` step for that path.
- **Machine Config Operator (MCO)** already skips the firstboot pivot when its
  compatibility checks pass and the installed deployment satisfies the initial
  MachineConfig. Assisted Installer and ABI integration tests will verify that the new
  install path meets those checks.

### Workflow Description

1. The cluster creator selects the release and creates the live ISO through the
   Assisted Installer or ABI workflow.
2. After each host boots the live ISO and registers with `assisted-service`,
   `assisted-installer-agent` receives the install step from `assisted-service` and
   starts `assisted-installer`.
3. `assisted-installer` reads the OS image reference and kernel arguments from the
   encapsulated MachineConfig. On single-node deployments, `assisted-installer` uses
   the Ignition generated by bootstrap in place. On multi-node deployments, it
   downloads host Ignition from `assisted-service` and follows its merge source to the
   Machine Config Server (MCS).
4. `assisted-installer` invokes `coreos-installer install` with the resolved container
   source and host-specific inputs. `coreos-installer` prepares the destination and
   installs the release OS, including the final bootloader configuration and any network
   configuration required in its initramfs.
5. When disk installation succeeds and the applicable bootstrap handoff conditions are
   met, `assisted-installer` reboots the host to disk. Ignition applies host configuration,
   MCD completes firstboot against the booted deployment, and the node joins the cluster.

If configuration retrieval or disk installation fails, the node stays in the live
environment and `assisted-installer` uses its existing failure handling. The operator
can correct the cause and retry through the Assisted Installer or ABI workflow.

### API Extensions

The change uses existing MachineConfig, MachineConfigPool, and OpenShift install
configuration. The new interface is the container source option in the
`coreos-installer` CLI and its corresponding configuration. `assisted-installer`
supplies the source when invoking `coreos-installer`. No Kubernetes API extensions or
new customer-facing OpenShift API fields are proposed.

### Topology Considerations

#### Hypershift / Hosted Control Planes

Hosted Control Planes use a separate provisioning workflow outside the scope of this
proposal.

#### Standalone Clusters

Compact and standard multi-node clusters use the live ISO workflow described above.

#### Single-node Deployments or MicroShift

Single-node OpenShift (SNO) uses the same disk installation step within its existing
bootstrap-in-place workflow. MicroShift uses its own installation workflow.

#### OpenShift Kubernetes Engine

The same disk installation path applies wherever OpenShift Kubernetes Engine supports
Assisted Installer or ABI for bare metal.

### Implementation Details/Notes/Constraints

#### Resolve the OS image and kernel arguments before disk installation

`assisted-installer` already obtains host Ignition before writing the disk. It reads
the encapsulated MachineConfig after the write as part of the best-effort OS
overwrite. For the container path, `assisted-installer` moves its existing
`GetEncapsulatedMC` lookup before invoking `coreos-installer`. This lets it pass the
rendered MachineConfig's `spec.osImageURL` as the container source and
`spec.kernelArguments` alongside the host's existing arguments.
[Installation order in `assisted-installer`][assisted-flow] ·
[OS overwrite][assisted-skip-reboot]

The rendered MachineConfig includes the pool's selected OS image and merged
kernel arguments. On SNO, bootstrap in place already generates the Ignition
`assisted-installer` reads. On multi-node hosts, the lookup follows the host Ignition
merge source to MCS. Workers currently perform the lookup after waiting for the
control plane to be ready. Verify that the earlier lookup fits ABI's rendezvous
handoff. `assisted-installer` checks control plane readiness before rebooting workers.
[MachineConfig render inputs][mco-merge-machineconfigs] ·
[SNO Ignition generation][assisted-sno-ignition]

#### Install the selected container image

The proposed container source for `coreos-installer install` would accept bootable
OSTree native container images, including the RHCOS images published in OpenShift release
payloads. The option would be mutually exclusive with `--image-file`, `--image-url`, and
stream selection. The `coreos-installer` interface will define which existing options
apply, including Ignition, appended and deleted kernel arguments, console and platform
settings, network copying, and partition preservation. Conflicting and unsupported
combinations would fail validation.
[OSTree native container format][ostree-containers] ·
[Current installation options][coreos-install]

`assisted-installer` passes the image reference selected by the initial MachineConfig.
The referenced image must be accessible from the live environment through a transport
`coreos-installer` supports. Registry pulls would use the live environment's existing
credentials, mirror and source contact policies, CA trust, and proxy settings.
In ABI's extended ISO workflow, the live environment's mirror configuration directs
the same image pull to a local registry that serves release content from the mounted ISO.

`coreos-installer` verifies the image content against the expected manifest digest,
the image descriptors, and the configured trust policy. When it selects a
platform-specific manifest from an index, it verifies that manifest against its
descriptor. It records the verified image's deployment origin so it resolves to the
reference requested by the MachineConfig regardless of where it retrieved the image.
`assisted-installer` and `coreos-installer` keep install-time credentials in the live
environment and redact them from logs. Ignition supplies the installed system's
credentials.

#### Prepare the final deployment

`coreos-installer` will validate image compatibility and the destination layout before
destructive disk writes where possible. It will provision the disk, deploy the target
OS, and configure the bootloader and boot artifacts for that deployment. Preserve
partitions explicitly selected for retention and leave space for Ignition-created
partitions according to supported layouts. Coordinate pre-install disk cleanup by
`assisted-installer` with those preservation rules.

`coreos-installer` applies the requested kernel arguments with their required order and
multiplicity, preserving platform and storage arguments and rejecting incompatible
combinations. For iSCSI, `assisted-service` supplies the persistent iBFT and multipath
arguments appropriate to the host, including `rd.iscsi.firmware=1` and applicable
`ip=<MAC>:ibft` settings. `coreos-installer` embeds the host's network configuration
in the initramfs used by the final deployment. The target OS must keep the storage
session active while it applies later NMState configuration and re-establish it on
subsequent normal boots. [iSCSI arguments from `assisted-service`][iscsi-args] ·
[Network embedding by `coreos-installer`][network-pr]

#### MCD firstboot behavior

`assisted-installer` already passes the MachineConfig's OS image reference and kernel
arguments to `ostree container image deploy`. With direct installation, `coreos-installer`
must record that reference as the deployment origin and apply the same arguments. MCD
can then skip the pivot under the same conditions as today. [Firstboot comparison][mco-firstboot]

The single-reboot guarantee applies to the initial MachineConfig settings qualified
for the target release.

### Risks and Mitigations

- **Bootstrap waits or deadlocks.** Waiting for MCS before disk installation can reduce
  overlap with bootstrap. Test delayed MCS availability and the ABI rendezvous handoff.
- **Incorrect content or exposed credentials.** Verify image provenance and platform
  before writing the installed deployment, use existing mirror and trust settings, and
  keep pull credentials and network keyfiles out of diagnostic output. Have
  `coreos-installer` maintainers and OpenShift Product Security review image
  verification, handling of credentials, and offline trust.
- **Unbootable or partly installed disk.** Validate support for the selected disk and boot
  configuration and use `coreos-installer` cleanup semantics so a failed destination
  is not treated as ready to boot. Test retry after failure and preservation of selected
  partitions.
- **Loss of SAN connectivity or unexpected extra reboot.** Test the final deployment's
  initramfs, iBFT arguments, and MCD firstboot behavior together. Have documentation
  reviewers and the Assisted Installer and ABI maintainers review the recovery
  instructions.

### Drawbacks

The existing overwrite already obtains the target OS container in the live
environment when it runs. Moving the MCS lookup before the disk write can reduce
overlap between bootstrap and disk installation. The container path requires a
successful image fetch to finish preparing the disk. Today `assisted-installer`
can continue after a lookup or overwrite failure and let MCD reconcile the OS
after reboot.

The `coreos-installer`, Assisted Installer, ABI, and MCO teams will need to
maintain joint compatibility and test coverage across live-image and target-release
combinations.

## Alternatives (Not Implemented)

`assisted-installer` could improve its OS overwrite so that static-IP iSCSI hosts
can boot directly into the target OS. It would use existing `coreos-installer`
commands to extract the NetworkManager keyfiles from the initial deployment's
initramfs and embed them in the replacement deployment's initramfs.

The prototype ran out of space on the boot partition while copying the initramfs
with both deployments present. This approach would also leave `assisted-installer`
responsible for parsing bootloader entries and modifying the replacement
deployment's boot artifacts after the overwrite. [Prototype][assisted-overwrite-poc]

## Open Questions

1. What option and transport syntax should `coreos-installer` use for the container
   source, and how should it apply the live environment's image trust policy?
2. Which live ISO and target release combinations, architectures, firmware modes, and
   disk sector sizes will be qualified for the new `coreos-installer` container source?
3. When can workers reach their existing MCS endpoint from the live ISO? Does the
   earlier lookup require any change to the ABI rendezvous handoff?
4. Which versions of `assisted-installer` and `coreos-installer` will be qualified
   for preview? Which OpenShift release will first carry the full integration, is a
   backport feasible, and which ticket will track delivery?

## Test Plan

MCO has unit tests for MachineConfig diffs and kernel argument matching, including
argument order and duplicates. [Diff tests][mco-diff-test] ·
[Kernel argument tests][mco-kargs-test]

Its regression test for Assisted Installer checks the firstboot journal on one CoreOS
node for signs of a pivot reboot. [Assisted Installer regression][mco-firstboot-test]

- Test the `coreos-installer` container source independently with an OSTree native
  image and ordinary host inputs. Exercise supported image transports, manifest and
  platform verification, option conflicts, incompatible content, disk layouts, and
  failure and retry behavior. Keep regression coverage for the default path,
  `--image-file`, and `--image-url`.
- In Assisted Installer and ABI end-to-end tests, cover SNO, compact, and standard
  clusters using the new path with no `OverwriteOsImage` call. Include a live ISO with
  a different machine OS build from the selected release. Record distinct boot IDs from
  live boot through cluster convergence. Require exactly one transition per installed
  host, Ready nodes, healthy cluster operators, and updated, non-degraded
  MachineConfigPools. Verify that workers obtain their OS and kernel argument inputs
  before writing the disk and that the ABI rendezvous handoff completes. Compare the
  inputs used to install with the MachineConfig that MCD receives at firstboot.
- On first disk boot, assert the running kernel and kernel arguments, the verified OS
  content, and the deployment's MCO-visible reference. Check the firstboot journal
  for MCD's confirmation that it found no changes and skipped the pivot reboot. Include
  a FIPS-enabled install and verify that the running FIPS state matches the MachineConfig.
- Validate local disks and static-IP iSCSI on representative bare metal, including iBFT,
  supported multipath configurations, and persistent arguments. Verify root connectivity
  at first boot and after a later normal reboot. Cover DHCP and additional
  Ignition-created partitions as regressions.
- Install from a mirror with public registry access blocked, exercising registry auth,
  custom trust, and proxy settings where applicable. Inject MCS delays, image pull
  failures, and interruptions during disk installation. Verify that `assisted-installer`
  uses its existing failure path and that Assisted Installer and ABI support retry after
  the cause is corrected.
- Compare time from live installation start to a healthy cluster against the existing
  flow, with the same release, hardware, and workload. Record time spent waiting for
  configuration, fetching content, writing the disk, and rebooting, and measure live
  resource use on SNO. Exercise qualified and rejected live-image/target-release
  combinations.

## Graduation Criteria

Graduation measures coverage and support of the installation workflow. The
`coreos-installer`, Assisted Installer, ABI, and MCO teams will agree on the target
release and any backports.

### Dev Preview -> Tech Preview

- Agree on the `coreos-installer` interface and initial compatibility matrix across
  the participating components.
- Demonstrate one reboot and full OS convergence through Assisted Installer and ABI,
  including static-IP iSCSI.
- Publish preview and troubleshooting instructions. Record reboot counts, live resource
  consumption, and installation timings in qualification tests.

### Tech Preview -> GA

- Run automated end-to-end coverage for all advertised topologies and supported
  combinations, including static-IP iSCSI. Verify the first disk boot's OS identity and
  kernel, and confirm partition preservation.
- Confirm the published compatibility matrix for live images, target releases,
  architectures, firmware, storage, and initial MachineConfig settings. Document measured
  installation performance and qualify the rollout with Assisted Installer, ABI, and
  CoreOS QE.
- Publish the `coreos-installer` CLI and image access documentation and update the
  OpenShift documentation for Assisted Installer and ABI, including image source
  configuration, static-IP iSCSI, failures, and recovery. [openshift-docs][openshift-docs]

### Removing a deprecated feature

Retire `assisted-installer`'s `OverwriteOsImage` step from the new path as part of
integration. Removal from legacy installation combinations depends on their support
lifecycle and is outside this proposal.

## Upgrade / Downgrade Strategy

Clusters installed by the new path use normal MCO reconciliation and the existing cluster
upgrade procedure. No migration is required for running clusters. The versions of
`assisted-installer` and `coreos-installer`, the live ISO, and the target release
determine which path is available for new installations and retries. Established cluster
downgrade policy continues to apply.

## Version Skew Strategy

The live ISO's `coreos-installer`, its deployment tooling, and the target OS must be
compatible even when built from different OS release images. For Assisted Installer and
ABI, `assisted-installer` invokes the container source for qualified combinations of the
live ISO, target release, and host configuration. Combinations supported only through
disk-image installation use the existing path. Publish and test the supported skew across
`assisted-installer`, `coreos-installer`, the live OS, target RHCOS, and MCO.

## Operational Aspects of API Extensions

There are no API extensions to operate. `assisted-installer` reports installation
failures in its logs and through the existing host status in `assisted-service`.

## Support Procedures

- For a host that has yet to reboot, collect `assisted-installer` logs, including
  `coreos-installer` output, and the live journal. Identify whether configuration
  acquisition, source verification, disk provisioning, or boot artifact setup failed.
  Check the MCS endpoint and certificate for configuration failures. For source
  failures, confirm the live environment can access and verify the image reference.
- If disk boot fails on iSCSI, collect console and initramfs diagnostics. Verify that the
  final boot entry carries the expected persistent iBFT and multipath arguments and that
  the initramfs contains the expected network configuration. Check for lost sessions while
  network configuration is applied. Escalate boot artifact and disk layout issues to
  `coreos-installer` maintainers, and iSCSI argument selection issues to
  `assisted-service` maintainers.
- If a node reboots again, compare its boot IDs, booted deployment reference from
  `rpm-ostree status --json`, running kernel and command line, and the
  `machine-config-daemon-firstboot.service` journal with the initial MachineConfig. Use
  MachineConfigPool status to confirm convergence. Escalate an unexpected diff or pivot to
  MCO with the `assisted-installer` logs.
- After correcting inputs, retry through the Assisted Installer or ABI recovery workflow.
  A retry that reprovisions a disk follows the existing `assisted-installer` disk
  cleanup and `coreos-installer` partition preservation behavior.

## Infrastructure Needed

Coordinate `coreos-installer` and MCO CI with Assisted Installer and ABI end-to-end
tests. Bare metal validation requires iBFT-capable hosts with local and SAN-backed disks,
supported multipath hardware, and a registry mirror. Capture the live and installed boot
journals and timing evidence in CI artifacts with credentials and network secrets redacted.

[assisted-flow]: https://github.com/openshift/assisted-installer/blob/ab7171da240d7ff877733107de2d4b81a607c65c/src/installer/installer.go#L101-L194
[assisted-overwrite-poc]: https://github.com/openshift/assisted-installer/pull/2486
[assisted-skip-reboot]: https://github.com/openshift/assisted-installer/blob/ab7171da240d7ff877733107de2d4b81a607c65c/src/installer/installer.go#L414-L424
[assisted-sno-ignition]: https://github.com/openshift/assisted-installer/blob/ab7171da240d7ff877733107de2d4b81a607c65c/src/installer/installer.go#L1095-L1115
[coreos-install]: https://coreos.github.io/coreos-installer/cmd/install/
[iscsi-args]: https://github.com/openshift/assisted-service/blob/49c241e294b738a4a79270b6bfa29d6a54d762f7/internal/host/hostcommands/install_cmd.go#L449-L519
[mco-diff-test]: https://github.com/openshift/machine-config-operator/blob/a4da7120c0e538146976279e30e893fa33db5d36/pkg/daemon/update_test.go#L88-L111
[mco-firstboot]: https://github.com/openshift/machine-config-operator/blob/a4da7120c0e538146976279e30e893fa33db5d36/pkg/daemon/daemon.go#L1281-L1384
[mco-firstboot-test]: https://github.com/openshift/machine-config-operator/blob/a4da7120c0e538146976279e30e893fa33db5d36/test/extended-priv/mco_daemon.go#L202-L223
[mco-kargs-test]: https://github.com/openshift/machine-config-operator/blob/a4da7120c0e538146976279e30e893fa33db5d36/pkg/daemon/daemon_test.go#L216-L258
[mco-merge-machineconfigs]: https://github.com/openshift/machine-config-operator/blob/a4da7120c0e538146976279e30e893fa33db5d36/pkg/controller/common/helpers.go#L172-L201
[mgmt-16966]: https://redhat.atlassian.net/browse/MGMT-16966
[network-pr]: https://github.com/coreos/coreos-installer/pull/1765
[ocpbugs-132570]: https://redhat.atlassian.net/browse/OCPBUGS-132570
[openshift-docs]: https://github.com/openshift/openshift-docs/
[ostree-containers]: https://coreos.github.io/rpm-ostree/container/
