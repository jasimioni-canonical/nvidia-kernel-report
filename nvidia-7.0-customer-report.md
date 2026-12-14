# Ubuntu `linux-nvidia` 7.0 — Customer Release & Hardware Support Report

_Prepared 2026-12-14. Sources: the `resolute` kernel repository (`linux-nvidia`, Ubuntu 26.04) and the `nvidia-kernel-patches-verification` repository (revision of 2026-11-30). Every statement below is derived from git tags, commit history, changelogs and files in those two repositories. Neither repository was modified. This is a source-level assessment: it contains no boot or hardware test results._

## Part A — Customer-Facing Report

### A.1 Executive Summary

| Item | Detail |
|---|---|
| Latest released version | Tag `Ubuntu-nvidia-7.0.0-1028.29` — package `linux-nvidia 7.0.0-1028.29` for Ubuntu 26.04 (`resolute`), tagged in git on 2026-12-07. Archive publication status was not verified. |
| Base kernel | Ubuntu base kernel `linux 7.0.0-44.44`, upstream Linux 7.0.14 |
| Previous release | `Ubuntu-nvidia-7.0.0-1027.28` (tagged 2026-12-02) |
| Next release | Version not yet assigned. 28 patches are staged on the 7.0 development branch as of 2026-12-11, with no changelog entry yet. **Unreleased content is subject to change.** |

**Hardware enablement readiness** against the NVIDIA reference patch lists in the verification repository (1,553 entries in total):

| Platform | Required patches | In 1028.29 | Not in 1028.29 | Staged for next release |
|---|---|---|---|---|
| Grace, bare metal (including addendum) | 416 | 394 | 22 | 1 of the 22 |
| Grace I/O virtualization (host and guest) | 755 | 739 | 16 | 2 of the 16 |
| Vera, bare metal (including addendum) | 324 | 161 | 163 | 0 |
| ConnectX-7 / ConnectX-8 / ConnectX-9 NVSwitch bridge | 55 kernel patches | 55 | 0 | — |

"In 1028.29" includes 20 patches that are present by subject but differ in minor ways from the reference text; these are listed in Part B for engineer confirmation.

The kernel configuration was checked against the 62 reference settings in the verification repository: 51 are met, 10 are not met and 1 could not be confirmed without a built configuration file.

### A.2 Hardware Support Matrix

| Hardware / Platform | Required Scope | Status in Latest Release | Status in Next Release | Notes |
|---|---|---|---|---|
| Grace — bare metal: enablement and critical fixes | 37 patches | Present: 37 of 37 | Unchanged | One critical fix is present with a minor text difference (one extra erratum table row). |
| Grace — bare metal: fixes | 114 patches | Present: 93 of 114 | Present: 94 of 114 | 21 fixes not present; the missing NVMe quirk for KIOXIA XG10d is staged for the next release. The other 20 are a CPPC validation and hardening series added to the NVIDIA list on 2026-11-16. |
| Grace — bare metal: performance and CUDA | 54 patches | Present: 54 of 54 | Unchanged | — |
| Grace — bare metal: performance tools and MPAM | 211 patches | Present: 210 of 211 | Unchanged | Not present: KVM change that forces guest EL1 to use the user-space PARTID configuration. |
| Grace — I/O virtualization: host kernel (SMMU, vCMDQ, GPU passthrough) | 695 patches | Present: 693 of 695 | Present: 695 of 695 | Two IOMMU ATS capability patches are staged for the next release. |
| Grace — I/O virtualization: guest kernel (core) | 46 patches | Present: 46 of 46 | Unchanged | — |
| Grace — I/O virtualization: guest performance features | 14 patches | Not present: 0 of 14 | Not present: 0 of 14 | Steal-time governor driver and preferred-CPU placement. The related `CONFIG_STEAL_GOVERNOR` option does not exist in this kernel. |
| Vera — bare metal: enablement | 64 patches | Present: 53 of 64 | Unchanged | 11 not present: Tegra410 I2C/GPIO/SoC support, PCI/SMMU ATS, CPPC v4. |
| Vera — bare metal: critical fixes and fixes | 36 patches | Present: 26 of 36 | Unchanged | 10 not present, including one critical fix (Olympus device store/load ordering erratum). |
| Vera — bare metal: performance | 14 patches | Present: 12 of 14 | Unchanged | 2 not present (SVA hardware access/dirty bits, scheduler NOHZ cleanup). |
| Vera — bare metal: performance tools | 30 patches | Present: 19 of 30 | Unchanged | 11 not present: Tegra410 and Olympus PMU drivers and events. |
| Vera — bare metal: MPAM | 32 patches | Present: 30 of 32 | Unchanged | 2 not present (MPAM v0.1 architecture version support). |
| Vera — addendum: enablement | 66 patches | Present: 1 of 66 | Unchanged | Not present: Live Firmware Activation (9 patches), CCA host/realm support (46), most of the CPPC autonomous-selection series (10 of 11). |
| Vera — addendum: MPAM / resctrl | 78 patches | Present: 20 of 78 | Unchanged | 58 not present. |
| Vera — addendum: fixes, hardware workaround, performance tools | 4 patches | Not present: 0 of 4 | Unchanged | Includes the MT_NORMAL_NC to Device-nGnRE workaround. |
| ConnectX-7 NVSwitch bridge | 11 kernel patches | Present: 11 of 11 | Unchanged | 3 further list entries are rdma-core user-space patches and are not kernel patches. |
| ConnectX-8 NVSwitch bridge | 39 patches | Present: 39 of 39 | Unchanged | — |
| ConnectX-9 NVSwitch bridge | 5 patches | Present: 5 of 5 | Unchanged | — |
| Kernel configuration — Grace bare metal | 48 settings | Met: 43, not met: 4, unconfirmed: 1 | Unchanged | Not met: IOMMU default passthrough (kernel: on, reference: off), IOMMU lazy DMA (reference: on), `INIT_ON_ALLOC_DEFAULT_ON` (reference: off), 64K pages (only in the separate 64K-page flavour). |
| Kernel configuration — Grace I/O virtualization guest | 1 setting | Not met: 1 | Unchanged | `CONFIG_STEAL_GOVERNOR` does not exist in this kernel. |
| Kernel configuration — Vera and Vera addendum | 13 settings | Met: 8, not met: 5 | Unchanged | Not met because the related options do not exist in this kernel: Olympus 1027 erratum, Tegra410 CMEM-latency and C2C PMUs, NC-to-nGnRE workaround, ARM LFA. |

### A.3 What Is in the Latest Release (`Ubuntu-nvidia-7.0.0-1028.29`)

**Package and base kernel**

- `linux-nvidia (7.0.0-1028.29) resolute; urgency=medium`, changelog dated 2026-12-07. Release tracker: LP: #2191072.
- Built on the Ubuntu base kernel `linux (7.0.0-44.44)` (tracker LP: #2173378). The previous release was built on the base kernel lineage ending at 7.0.0-38.38, so this release brings in five Ubuntu base-kernel releases: 7.0.0-39.39, 7.0.0-41.41, 7.0.0-42.42, 7.0.0-43.43 and 7.0.0-44.44.

**Hardware enablement and NVIDIA-specific updates**

- **SMT scheduling on arm64 (LP: #2173514):** four carry patches for asymmetric-SMT and SMT-aware idle selection were replaced by the equivalent upstream series, and SMT packing is now the default on arm64. This aligns the NVIDIA kernel with upstream scheduler behaviour.
- **Arm SMMUv3, used for Grace I/O virtualization (LP: #2173553):** backported fixes for command queue (CMDQv) teardown, including disabling the driver-specific implementation before the SMMU itself is disabled at shutdown.
- **Grace Tegra QSPI (TPM) interface (LP: #2167046):** five patches that move the Tegra210 QSPI driver to hard-IRQ handling with a high-priority workqueue and prevent false timeout warnings on loaded systems.
- **MediaTek MT8901 platform:** USB keyboard and mouse can now wake the system from s2idle (LP: #2172005; four pinctrl and xhci patches), and opening the lid wakes the system from suspend (LP: #2171427).
- **Power management:** support for hierarchical LPI power states in ACPI idle (LP: #2167301).
- **Arm FF-A:** fixed a notification ID collision that prevented the EC service from probing (LP: #2171426).
- **CoreSight (ETM4x trace):** fixed a build failure introduced by an earlier stable backport (LP: #2174422).
- **Containers and memory:** fixed a five-fold drop in container creation rate with udev enabled by publishing the correct number of veth queues (LP: #2173592), and preserved a user-set `min_free_kbytes` (LP: #2173855).
- **Laptops:** fixed dead brightness hotkeys on ASUS laptops with a specific I2C keyboard (LP: #2171100).

**Upstream and base kernel updates**

- The five base-kernel releases carry 15 upstream stable update patchsets published between 2026-08-31 and 2026-11-04, the most recent tracking upstream v7.2.15 and v7.3.1.
- The updates include about 135 `arm64` changes (errata and workarounds, memory management, CPU feature handling), 132 KVM changes (44 of them for arm64, covering the interrupt controller, nested virtualization, SVE and MPAM trap handling), about 73 NVMe, 62 IOMMU and 52 mlx5 networking changes, alongside broad fixes for networking and wireless, storage and file systems, graphics, audio, and BPF/tracing.

**Notable bug fixes and security fixes**

- NVIDIA-specific Launchpad bugs fixed in this release: LP: #2174422, #2173855, #2173592, #2173553, #2173514, #2172005, #2171427, #2167046, #2167301, #2171426 and #2171100.
- Security fixes in the NVIDIA-specific section: "Multiple security related fixes" (LP: #2178418) covering KVM on x86 and arm64, guest FPU state and file-map fault handling, and CVE-2026-99312 (two KVM fixes). Both items were already shipped in 1027.28 and are listed again in this changelog entry.
- The changelog entry references 1,217 distinct CVE identifiers, most of them in the base-kernel sections for 7.0.0-39.39 (634) and 7.0.0-41.41 (564).

### A.4 What Is Coming in the Next Release

**Status:** 28 patches are queued on the 7.0 development branch (commit `96223fc05212`, dated 2026-12-11). No changelog entry or release tag exists yet, and no kernel configuration changes are queued. The content below may change before release.

**Hardware enablement and NVIDIA-specific patches queued**

- **resctrl/MPAM diagnostics:** writing an unknown domain to `schemata` now reports the error in `last_cmd_status` (LP: #2175155).
- **PCI switch workaround:** work-around for the Pericom PI7C9X3G606GPC Port 4 BAR erratum (LP: #2154457).
- **ACPI time and alarm device:** fixes a kernel crash at boot on firmware whose `_GRT` method returns no object (LP: #2191174).
- **IOMMU ATS capability:** adds the device ATS-supported capability and reports ATS status through iommufd (LP: #2191626). This satisfies two Grace I/O virtualization requirements.
- **NVMe:** adds a DMA-pool alignment quirk for the KIOXIA XG10d (LP: #2173943). This satisfies one Grace bare metal requirement.

**Upstream and master updates queued**

- 16 scheduler (`sched_ext`) fixes for dispatch and dequeue locking races (LP: #2178413).
- Two Mellanox mlx5e fixes for hardware receive aggregation with TLS and PSP offload (LP: #2191732).
- Network page-pool scaling (LP: #2148329), a CXL events fix (LP: #2190834) and two BPF selftest fixes (LP: #2178471).
- No security (CVE) fixes are queued yet.

**Known gaps — items still pending before full hardware verification passes**

- **Grace bare metal:** 20 CPPC validation and hardening patches, and one KVM PARTID patch, are not in the kernel.
- **Grace I/O virtualization guest:** the steal-time governor driver and preferred-CPU placement (14 patches), and `CONFIG_STEAL_GOVERNOR`, are not in the kernel.
- **Vera bare metal:** 36 patches are not in the kernel, including the Olympus device store/load ordering erratum, Tegra410 I2C, GPIO and PMU support, PCI/SMMU ATS and MPAM v0.1.
- **Vera addendum:** 127 patches are not in the kernel, including Live Firmware Activation, CCA host/realm support, most of the CPPC autonomous-selection series and 58 MPAM/resctrl patches.
- **Kernel configuration:** 10 reference settings are not met and 1 is unconfirmed (see the matrix). Six of them fail because the kernel option does not exist in this kernel; four differ in the default value chosen for this kernel flavour.

---

## Part B — Internal Engineering Appendix (Not for Customer Distribution)

### B.1 Exact git references used

**Kernel repository** (`/project/resolute`, remote `https://git.launchpad.net/~canonical-kernel/ubuntu/+source/linux-nvidia/+git/resolute`)

| Item | Value |
|---|---|
| Checked-out branch (`HEAD`) | `main` @ `837b23f044def834f8a960451844925862f6788e` — equal to `origin/main` and to tag `Ubuntu-nvidia-7.0.0-1008.8` (2026-05-22) |
| 7.0 development head used as HEAD | `origin/main-next` @ `96223fc05212d9e2f4f36e48bf21219958de268d` (commit date 2026-12-11) |
| `PREV_TAG` | `Ubuntu-nvidia-7.0.0-1027.28` → commit `b0cee45b1986062f5afb2117e19409eb851b223b` (tag created 2026-12-02) |
| `LATEST_TAG` | `Ubuntu-nvidia-7.0.0-1028.29` → commit `6278d6ccbadc3944ca52f3235698791f0e4e13f0` (tag created 2026-12-07) |
| Commits `LATEST_TAG..origin/main-next` | 28 (no merges, all patches) |
| Clone time (reflog) | 2026-12-13; no fetch, pull or checkout was performed |

**Verification repository** (`/project/nvidia-kernel-patches-verification`): `main` @ `59d810f1558b903efb863e537c0cf2ed30a67e27` (2026-11-30, "verify-upstream-commits: normalize upstream subjects").

**Important: the checked-out branch is not the 7.0 development tree.** `main` and `origin/main` are frozen at 1008.8 and contain none of the 21 later `Ubuntu-nvidia-7.0.0-*` release tags. Later releases were built from the lineage that `origin/main-next` now continues. Only the newest tag, `1028.29`, is an ancestor of `origin/main-next`; the 20 earlier tags lie on the previous history, which was rebuilt onto a newer base kernel for 1028.29. Every result in this report therefore uses `origin/main-next` in place of `HEAD`. No unreleased or candidate tag exists. Tags for other packages in the same repository were not analysed: 26 `Ubuntu-nvidia-bos-7.0.0-*` tags and 4 `Ubuntu-nvidia-7.3-*` tags.

**History shape between the two releases.** `1027.28..1028.29` contains 7,826 non-merge commits. Their merge base is `Ubuntu-7.0.0-38.38`; 383 of the commits carry `UBUNTU:`/`NVIDIA:` subjects (the Ubuntu patch stack re-applied on the new base). Comparing subjects between the two histories gives 11 NVIDIA-specific patches new in 1028.29 (plus 4 reverts of carry patches), and 2 carry patches superseded by upstream versions (`tee: optee: support shared memory offsets on large-page kernels`, `sched/fair: Reject misfit pulls onto busy SMT siblings on asym-capacity`).

**Verification method**

- `verify-upstream-commits` was executed unmodified. It is read-only when `-U` is not a URL, so no temporary remote or fetch was created. Commands: `LINUX_GIT=<kernel> verify-upstream-commits [-t] -b <target> -U origin/nvidia-7.3-next <list>`, with target `Ubuntu-nvidia-7.0.0-1028.29` and `origin/main-next`, in SHA mode and in title mode (`-t`).
- The upstream reference `-U origin/nvidia-7.3-next` is a local substitute for the real upstream: 195 of the 1,551 unique list SHAs are not present in the kernel repository, and the repository cannot be fetched. `origin/nvidia-7.3-next` contains all 1,356 list SHAs that are present locally. For 51 Vera addendum entries (46 CCA host patches and 5 others) no reference title exists in that tree either; for these, for the 3 rdma-core entries and for 1 merge commit, the kernel tree was searched directly by subject.
- For speed the script was run against a throwaway mirror of the repository (`git clone --mirror --shared`, plus a commit-graph file written into the mirror only). It reads the same object database. The kernel repository itself was left untouched (`git status` clean, no new files under `.git/objects/info`).
- An independent cross-check was made by subject search over `git log --no-merges` dumps of both targets. It agrees with the script for every entry: 1,183 rows are exact ancestors of the branch, 148 match by subject with an identical diff, 20 match by subject with a different diff, 198 have no subject match and 3 are not kernel patches. A case-insensitive subject search found one additional match (`f69bf9e54e11`).
- The kernel configuration was checked statically against `debian.master/config/annotations` and `debian.nvidia/config/annotations` at `origin/main-next`, using the comparison rules of `check_kernel_config.py` and a Kconfig symbol search. `check_kernel_config.py` itself was not run because no built `.config` exists in the repository.

**Next release version.** No `UNRELEASED` entry exists. The series has incremented both numbers by one per release (1027.28 → 1028.29), which would imply `7.0.0-1029.30`; this is an inference and is not confirmed by the repository.

### B.2 Verification summary by platform and group

| Platform (list file) | Group | Patches | Latest release 1028.29 | Next (main-next) |
|---|---|---|---|---|
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: Enablement | 20 | 20 met | 20 met |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: Critical Fixes | 17 | 16 met, 1 pending review | 16 met, 1 pending review |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: Fixes | 114 | 91 met, 2 pending review, 21 not met | 92 met, 2 pending review, 20 not met |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: Performance | 47 | 47 met | 47 met |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: Performance Tools | 69 | 68 met, 1 pending review | 68 met, 1 pending review |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: CUDA | 7 | 7 met | 7 met |
| Grace bare metal (`grace-baremetal.txt`) | Bare Metal Support: MPAM | 141 | 140 met, 1 not met | 140 met, 1 not met |
| Grace bare metal | **All groups** | **415** | **389 met, 4 pending review, 22 not met** | **390 met, 4 pending review, 21 not met** |
| Grace bare metal (addendum) (`grace-baremetal-addendum.txt`) | Bare Metal Support: Fixes | 1 | 1 met | 1 met |
| Grace bare metal (addendum) | **All groups** | **1** | **1 met** | **1 met** |
| Grace I/O virtualization (`grace-iov.txt`) | Guest Kernel I/O Virtualization: General Fixes and Enablement | 6 | 6 met | 6 met |
| Grace I/O virtualization (`grace-iov.txt`) | Host Kernel I/O Virtualization: GPU Passthrough | 33 | 33 met | 33 met |
| Grace I/O virtualization (`grace-iov.txt`) | Guest Kernel I/O Virtualization: Core SMMU | 18 | 18 met | 18 met |
| Grace I/O virtualization (`grace-iov.txt`) | Host Kernel I/O Virtualization: Core SMMU | 590 | 588 met, 2 not met | 590 met |
| Grace I/O virtualization (`grace-iov.txt`) | Guest Kernel I/O Virtualization: vCMDQ | 19 | 19 met | 19 met |
| Grace I/O virtualization (`grace-iov.txt`) | Host Kernel I/O Virtualization: vCMDQ | 53 | 53 met | 53 met |
| Grace I/O virtualization (`grace-iov.txt`) | Host Kernel Virtualization: Performance | 19 | 19 met | 19 met |
| Grace I/O virtualization (`grace-iov.txt`) | Guest Kernel I/O Virtualization: Performance Features and Fixes | 14 | 0 met, 14 not met | 0 met, 14 not met |
| Grace I/O virtualization (`grace-iov.txt`) | Miscellaneous Fixes | 3 | 3 met | 3 met |
| Grace I/O virtualization | **All groups** | **755** | **739 met, 16 not met** | **741 met, 14 not met** |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: Enablement | 64 | 50 met, 3 pending review, 11 not met | 50 met, 3 pending review, 11 not met |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: Critical Fixes | 2 | 1 met, 1 not met | 1 met, 1 not met |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: Fixes | 34 | 23 met, 2 pending review, 9 not met | 23 met, 2 pending review, 9 not met |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: Performance | 14 | 10 met, 2 pending review, 2 not met | 10 met, 2 pending review, 2 not met |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: Performance Tools | 30 | 19 met, 11 not met | 19 met, 11 not met |
| Vera bare metal (`vera-baremetal.txt`) | Bare Metal Support: MPAM | 32 | 26 met, 4 pending review, 2 not met | 26 met, 4 pending review, 2 not met |
| Vera bare metal | **All groups** | **176** | **129 met, 11 pending review, 36 not met** | **129 met, 11 pending review, 36 not met** |
| Vera bare metal (addendum) (`vera-baremetal-addendum.txt`) | Bare Metal Support: Enablement | 66 | 1 met, 65 not met | 1 met, 65 not met |
| Vera bare metal (addendum) (`vera-baremetal-addendum.txt`) | Bare Metal Support: Fixes | 2 | 0 met, 2 not met | 0 met, 2 not met |
| Vera bare metal (addendum) (`vera-baremetal-addendum.txt`) | Bare Metal Support: Performance Tools | 1 | 0 met, 1 not met | 0 met, 1 not met |
| Vera bare metal (addendum) (`vera-baremetal-addendum.txt`) | Bare Metal Support: Hardware Workarounds | 1 | 0 met, 1 not met | 0 met, 1 not met |
| Vera bare metal (addendum) (`vera-baremetal-addendum.txt`) | Bare Metal Support: MPAM | 78 | 15 met, 5 pending review, 58 not met | 15 met, 5 pending review, 58 not met |
| Vera bare metal (addendum) | **All groups** | **148** | **16 met, 5 pending review, 127 not met** | **16 met, 5 pending review, 127 not met** |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | Support for ConnectX-7 adapter cards in the PCIe subsystem | 1 | 1 met | 1 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | Support for 400Gbps link modes (50Gbps per lane) | 2 | 2 met | 2 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | Support for 100Gbps per lane link modes | 1 | 1 met | 1 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | RDMA features specific to ConnectX-7 hardware | 1 | 1 met | 1 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | Fixes for link speed reporting and active_speed field | 1 | 1 met | 1 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | NDR link speed support (400Gbps for InfiniBand) | 3 | 3 met | 3 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | NDR link speed support for IP over InfiniBand | 2 | 2 met | 2 met |
| ConnectX-7 NVSwitch bridge (`nvswitch-cx7.txt`) | Support for NDR rates in user-space RDMA libraries | 3 | 0 met, 3 n/a | 0 met, 3 n/a |
| ConnectX-7 NVSwitch bridge | **All groups** | **14** | **11 met, 3 n/a** | **11 met, 3 n/a** |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | Enable 4-port and 8-port multiport configurations | 2 | 2 met | 2 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | Support for 800Gbps link modes and XDR speed | 6 | 6 met | 6 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | Multi-plane device and port support for RDMA/IB | 14 | 14 met | 14 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | Data direct device support for direct NIC access | 10 | 10 met | 10 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | Data direct placement for optimized data transfer | 2 | 2 met | 2 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | PCIe extended capability and VFIO improvements | 1 | 1 met | 1 met |
| ConnectX-8 NVSwitch bridge (`nvswitch-cx8.txt`) | ConnectX-8 steering and device support | 4 | 4 met | 4 met |
| ConnectX-8 NVSwitch bridge | **All groups** | **39** | **39 met** | **39 met** |
| ConnectX-9 NVSwitch bridge (`nvswitch-cx9.txt`) | Enable configurations | 1 | 1 met | 1 met |
| ConnectX-9 NVSwitch bridge (`nvswitch-cx9.txt`) | ConnectX-9 support | 4 | 4 met | 4 met |
| ConnectX-9 NVSwitch bridge | **All groups** | **5** | **5 met** | **5 met** |
| **All platforms** | | **1553** | **1329 met, 20 pending review, 201 not met, 3 n/a** | **1332 met, 20 pending review, 198 not met, 3 n/a** |


### B.3 Missing or ambiguous items


**Grace bare metal** (`grace-baremetal.txt`)

Not in 1028.29 but staged on main-next (planned for the next release):

- `c64d9b2c1f4f` nvme-pci: add NVME_QUIRK_DMAPOOL_ALIGN_512 for KIOXIA XG10d — kernel commit `c2693f099d1a (main-next only)`

Not found on main-next (21):

- *Bare Metal Support: Fixes — CPPC validation/hardening series* (20):
  - `fb345025f161` ACPI: CPPC: Validate the _CPC package header
  - `32299b29a887` ACPI: CPPC: Validate _CPC entry and control semantics
  - `3685d9829c71` ACPI: CPPC: Propagate performance-control write errors
  - `50affbde6410` ACPI: CPPC: Serialize PCC single-register payload updates
  - `76e6914a843e` ACPI: CPPC: Serialize PCC EPP payload updates
  - `27954e29d7de` ACPI: CPPC: Release CPC descriptors through kobject
  - `968e29db97bb` ACPI: CPPC: Release PCC data after probe failures
  - `2221dc547b38` ACPI: CPPC: Reject unsafe cross-CPU SystemMemory RMW
  - `09d911c99663` ACPI: CPPC: Reject direct reads of write-only controls
  - `fd1bb9a6cb1f` ACPI: CPPC: Validate and access PCC register layouts
  - `ea5ed1f82e22` ACPI: CPPC: Validate SystemIO register layouts
  - `908a87126a7e` ACPI: CPPC: Validate PCC overlaps across processors
  - `3051865865a8` ACPI: CPPC: Validate SystemIO overlaps across processors
  - `a97aaf2aedae` ACPI: CPPC: Clear Performance Limited without a stale read
  - `487d1ad7535e` ACPI: CPPC: Keep Performance Limited clearable on NVIDIA T41
  - `6b016c5c9644` ACPI: CPPC: Validate FFH register fields before hardware access
  - `36e96b469da2` ACPI: CPPC: Propagate errors from cross-CPU FFH calls
  - `4bcc60d326c5` ACPI: CPPC: Accept requests to retain immutable autonomous selection
  - `21e018235d99` cpufreq: CPPC: Select the frequency-invariance callback per CPU
  - `995e7d468070` cpufreq: CPPC: Create the FIE worker before enabling PCC callbacks
- *Bare Metal Support: MPAM — MPAM: PARTID handling* (1):
  - `67faed4ccb4f` KVM: arm64: Force guest EL1 to use user-space's partid configuration

Present by subject, patch text differs from the reference (4):

- `cfd391e74134` arm64: errata: Mitigate TLBI errata on various Arm CPUs — kernel commit `6aebedfbe241 (1028.29)`
- `4823725d9d1d` sched/fair: Increase weight bits for avg_vruntime — kernel commit `b87173cf3b0d (1028.29)`
- `101f3498b4bd` sched/fair: Revert 6d71a9c61604 ("sched/fair: Fix EEVDF entity placement bug causing scheduling lag") — kernel commit `9e28eceee432 (1028.29)`
- `6680bf0cb726` drm/xe: gate observation streams with perf_allow_cpu() — kernel commit `8e21cdecea6d (1028.29)`


**Grace I/O virtualization** (`grace-iov.txt`)

Not in 1028.29 but staged on main-next (planned for the next release):

- `a82efb8747d1` iommu: Add device ATS supported capability — kernel commit `f2493f005dc9 (main-next only)`
- `a11661a58c06` iommufd: Report ATS not supported status via IOMMU_GET_HW_INFO — kernel commit `e77c29e9ec19 (main-next only)`

Not found on main-next (14):

- *Guest Kernel I/O Virtualization: Performance Features and Fixes — Preferred-CPU placement (guest)* (10):
  - `a8d0854a76a8` sched/cputime: Add kcpustat_field_total helper
  - `cfb463b7172d` cpumask: Introduce cpumask_intersects_and
  - `06a49ef784ac` sched/docs: Document cpu_preferred_mask and Preferred CPU concept
  - `518b32bd5bb3` cpumask: Introduce cpu_preferred_mask
  - `620824516557` sysfs: Add preferred CPU file
  - `d8a3da0de843` sched/core: Try to use a preferred CPU in is_cpu_allowed
  - `4ee29b029058` sched/fair: Load balance only among preferred CPUs
  - `74699f56ebcf` sched/core: Push current task from non preferred CPU
  - `68957caaa9c0` sched/debug: Add migration stats due to non preferred CPUs
  - `4b1f75be23c4` sched/core: Fix context analysis errors in non-preferred CPU push
- *Guest Kernel I/O Virtualization: Performance Features and Fixes — Guest steal-time governor driver* (4):
  - `9a8e740ee9f6` virt: Introduce steal governor driver
  - `4b9302d494ff` virt/steal_governor: Add control knobs for handling steal values
  - `27d47ebce4d6` virt/steal_governor: Implement steal_governor policy loop
  - `1fb28c664a19` virt/steal_governor: Enable the driver


**Vera bare metal** (`vera-baremetal.txt`)

Not found on main-next (36):

- *Bare Metal Support: Enablement — Tegra410 (Vera SoC) enablement* (7):
  - `2423e336d948` gpio: tegra186: Simplify GPIO line name prefix handling
  - `2c299030c681` gpio: tegra186: Support multi-socket devices
  - `4eeb19aaff55` i2c: tegra: Introduce tegra_i2c_variant to identify DVC and VI
  - `0c0e440b0c93` i2c: tegra: Add logic to support different register offsets
  - `59717f260183` i2c: tegra: Add support for Tegra410
  - `8b8ee2e56f95` soc/tegra: Use ARM SMCCC to get chip ID, revision, and platform info
  - `dc9c9c4fcb88` soc/tegra: pmc: Add PMC support for Tegra410
- *Bare Metal Support: Enablement — PCI fixes* (1):
  - `91561e1dc94b` PCI: Add pci_ats_required() for CXL.cache capable devices
- *Bare Metal Support: Enablement — PCI / SMMU ATS* (2):
  - `073e63812525` PCI: Allow ATS to be always on for pre-CXL devices
  - `5ff98a0da6b4` iommu/arm-smmu-v3: Allow ATS to be always on
- *Bare Metal Support: Enablement — CPPC v4* (1):
  - `71e1815113f7` ACPI: CPPC: Add support for CPPC v4
- *Bare Metal Support: Critical Fixes — Olympus CPU erratum* (1):
  - `12aab25ca56e` arm64: errata: work around NVIDIA Olympus device store/load ordering
- *Bare Metal Support: Fixes — IOMMU reset/teardown fixes* (2):
  - `834ab85aa966` iommu: Fix kdocs of pci_dev_reset_iommu_done()
  - `15dd29ca6206` iommu: Warn on premature unblock during DMA aliased sibling reset
- *Bare Metal Support: Fixes — PCI fixes* (4):
  - `702c1d56c717` PCI/CXL: Hide SBR from reset_methods if masked by CXL
  - `e18d1abc3bff` PCI: Avoid saving config space state if inaccessible
  - `ad05c16b290b` PCI: Fail FLR when config space is inaccessible
  - `2e2f69fc8ae2` PCI/MSI: Skip MSI/MSI-X programming while the channel is offline
- *Bare Metal Support: Fixes — Tegra410 (Vera SoC) enablement* (2):
  - `97d0a9c6e809` i2c: tegra: Update Tegra410 I2C timing parameters
  - `265d5d4032c5` soc/tegra: fuse: Fix spurious straps warning on SMCCC platforms
- *Bare Metal Support: Fixes — Scheduler* (1):
  - `25139c11693a` sched/fair: Fix RCU usage in NOHZ exit path on CPU offline
- *Bare Metal Support: Performance — IOMMU reset/teardown fixes* (1):
  - `74fa4c177ad0` iommu/arm-smmu-v3-sva: Enable Hardware Access and Hardware Dirty bits
- *Bare Metal Support: Performance — Scheduler* (1):
  - `c9d93a73ce87` sched/fair: Drop redundant RCU read lock in NOHZ kick path
- *Bare Metal Support: Performance Tools — Performance tools (Olympus / Tegra410 PMU)* (11):
  - `86ff690f45cc` perf vendor events arm64: Add Tegra410 Olympus PMU events
  - `d332424d1d06` perf/arm_cspmu: nvidia: Rename doc to Tegra241
  - `f5caf26fd6c7` perf/arm_cspmu: nvidia: Add Tegra410 UCF PMU
  - `bc86281fe4bd` perf/arm_cspmu: Add arm_cspmu_acpi_dev_get
  - `bf585ba14726` perf/arm_cspmu: nvidia: Add Tegra410 PCIE PMU
  - `3dd73022306b` perf/arm_cspmu: nvidia: Add Tegra410 PCIE-TGT PMU
  - `429b7638b2df` perf: add NVIDIA Tegra410 CPU Memory Latency PMU
  - `2f89b7f78c50` perf: add NVIDIA Tegra410 C2C PMU
  - `49f2413f9b55` perf/arm_pmu: Skip PMCCNTR_EL0 on NVIDIA Olympus
  - `2d85e13c5526` perf vendor events arm64: fix swapped MetricGroup for Tegra410 L1 prefetcher metrics
  - `9453bc6a69ef` perf vendor events arm64: Fix Tegra410 Olympus event 0x0197
- *Bare Metal Support: MPAM — MPAM v0.1* (2):
  - `5302bc1493be` arm64: cpufeature: Add support for the MPAM v0.1 architecture version
  - `50a42e03cdbd` arm_mpam: Update architecture version check for MPAM MSC

Present by subject, patch text differs from the reference (11):

- `70fa8a1860ed` cpufreq: Extract cpufreq_policy_init_qos() function — kernel commit `01df655c6bce (1028.29)`
- `743a3cddb1f0` cpufreq: Set default policy->min/max values for all drivers — kernel commit `eb8f5b215168 (1028.29)`
- `8c83947c5dbb` cpufreq: Use policy->min/max init as QoS request — kernel commit `077c01e57412 (1028.29)`
- `c243e6c470c4` PCI: Introduce PCI_SLOT_PLACEHOLDER constant for slot_nr placeholder value — kernel commit `15e892ea0ebc (1028.29)`
- `c8fc4136fd3c` sched/fair: Honor asymmetric SMT priority in idle selection — kernel commit `bd9f5863ce0a (1028.29)`
- `fdfe5a8cd873` sched/fair: Attach sched_domain_shared to sd_asym_cpucapacity — kernel commit `3bd792b60d57 (1028.29)`
- `293f9611ae73` sched/fair: Prefer fully idle cores for NOHZ balancing — kernel commit `c10a30f4ccb0 (1028.29)`
- `436d111d918a` arm_mpam: resctrl: Pick classes for use as MBM counters — kernel commit `e551bc7b99cd (1028.29)`
- `779cfd653168` arm_mpam: resctrl: Pre-allocate assignable monitors — kernel commit `6202f2368253 (1028.29)`
- `6e0e538a75ce` arm_mpam: resctrl: Add resctrl_arch_config_cntr() for ABMC use — kernel commit `bc4208c92139 (1028.29)`
- `6b4ee75215c9` arm64: mpam: Add memory bandwidth usage (MBWU) documentation — kernel commit `d2049cec3444 (1028.29)`


**Vera bare metal (addendum)** (`vera-baremetal-addendum.txt`)

Not found on main-next (127):

- *Bare Metal Support: Enablement — Live Firmware Activation (LFA)* (9):
  - `a02b6067b1a3` NVIDIA: VR: SAUCE: firmware: smccc: Add support for Live Firmware Activation (LFA)
  - `da6c9c5f96de` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Move image rescanning
  - `3787f08d8bbd` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Add timeout and trigger watchdog
  - `b493759ae44b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Register ACPI notification
  - `1b668004115b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Add auto_activate sysfs file
  - `6e232a12317d` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Register DT interrupt
  - `efad0bf61bfe` NVIDIA: VR: SAUCE: firmware: smccc: lfa: introduce SMC access lock
  - `c243a41c487b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: handle LFA_BUSY in PRIME and ACTIVATE
  - `25680d9cccd2` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Emit a uevent on inventory updates
- *Bare Metal Support: Enablement — CCA host (realm/RMI/RME) support* (46):
  - `15be0b1108f6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose KVM_CAP_ARM_RMI via module parameter
  - `40232ddc66cc` NVIDIA: VR: CCA: SAUCE: arm64: RME: Add bounds check
  - `5bff0713ad68` NVIDIA: VR: CCA: SAUCE: arm64: RME: Add MECID support
  - `c27803b9feac` NVIDIA: VR: CCA: SAUCE: arm64: rsi: Move RSI init to fix Realm guest boot on BBML2
  - `4ef0cea6bd9c` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Allow activating realms
  - `211ad71273e6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose KVM_ARM_VCPU_REC to user space
  - `fa3fb71e29c0` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose support for private memory
  - `d4391814627f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Provide accurate register list
  - `27c761d6fbd4` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Provide register list for unfinalized RMI RECs
  - `2022200543ac` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Configure max SVE vector length for a Realm
  - `85651369ea7f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Propagate max SVE vector length from RMM
  - `37332fbf2bbc` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Initialize PMCR.N with number counter supported by RMM
  - `7a9643913694` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Set breakpoint parameters through SET_ONE_REG
  - `896df3403d99` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Propagate number of breakpoints and watchpoints to userspace
  - `6b7b6e48ad94` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Enable PMU support with a realm guest
  - `3728ba1e092e` NVIDIA: VR: CCA: SAUCE: arm_pmu: Provide a mechanism for disabling the physical IRQ
  - `444f870a936a` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Prevent Device mappings for Realms
  - `ef5622ea45d6` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Always use 4k pages for realms
  - `ad7a21d8468d` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow checking SVE on VM instance
  - `143f8e8b2ea4` NVIDIA: VR: CCA: SAUCE: arm64: RMI: support RSI_HOST_CALL
  - `58261169dfc9` NVIDIA: VR: CCA: SAUCE: arm64: RMI: allow userspace to inject aborts
  - `7dd3b98ac4ca` NVIDIA: VR: CCA: SAUCE: arm64: Don't expose stolen time for realm guests
  - `f01bcb6a0e66` NVIDIA: VR: CCA: SAUCE: KVM: arm64: WARN on injected undef exceptions
  - `18a419990645` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle Realm PSCI requests
  - `be7b2899a345` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Validate register access for a Realm VM
  - `8ac52c7e6503` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle realm VCPU load
  - `ca3149fc3166` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Runtime faulting of memory
  - `2fe28b6aa69e` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow populating initial contents
  - `610706b001c6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle realm MMIO emulation
  - `a9c28f82cd8f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Handle RMI_EXIT_RIPAS_CHANGE
  - `8db3cf906186` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Handle realm enter/exit
  - `450cac2e6f03` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow VMM to set RIPAS
  - `b38c4adc954a` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Support timers in realm RECs
  - `fa0d857a04db` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Support for the VGIC in realms
  - `68ba64e88325` NVIDIA: VR: CCA: SAUCE: KVM: arm64: vgic: Provide helper for number of list registers
  - `70e2daaed0e7` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allocate/free RECs to match vCPUs
  - `708776a91f41` NVIDIA: VR: CCA: SAUCE: arm64: RMI: RTT tear down
  - `9cf54bf6e912` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Allow passing machine type in KVM creation
  - `aba06f2c0e70` NVIDIA: VR: CCA: SAUCE: kvm: arm64: Don't expose unsupported capabilities for realm guests
  - `6f083a05eced` NVIDIA: VR: CCA: SAUCE: arm64: RMI: ioctls to create and configure realms
  - `d17ea1c05651` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Define the user ABI
  - `66ed10c3c34d` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Check for RMI support at KVM init
  - `ee1f7d22a36c` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Add wrappers for RMI calls
  - `dd216457a325` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Add SMC definitions for calling the RMM
  - `167ae21ce3ff` NVIDIA: VR: CCA: SAUCE: arm64: RME: Handle Granule Protection Faults (GPFs)
  - `6120fb3e10ac` NVIDIA: VR: CCA: SAUCE: kvm: arm64: Include kvm_emulate.h in kvm/arm_psci.h
- *Bare Metal Support: Enablement — CPPC autonomous-selection series* (10):
  - `7cca01c39cc8` cpufreq: CPPC: Set CPPC Enable register in cpu_init()
  - `21a4b625f449` ACPI: CPPC: Order performance-control updates
  - `2f1583ed5955` cpufreq: CPPC: Keep the policy across CPU hotplug
  - `ccd739c4a6f8` ACPI: CPPC: Make autonomous selection helpers take a u64
  - `e921207c4f94` cpufreq: CPPC: Preserve OSPM-set registers across hotplug and unload
  - `22f2a52b46d5` cpufreq: CPPC: Preserve OSPM-set registers across suspend/resume
  - `697bcc5b7c3c` ACPI: CPPC: Add ospm_nominal_perf support
  - `f65cb2edd139` cpufreq: CPPC: Add ospm_nominal_freq attribute
  - `d2c6f15e2192` cpufreq: CPPC: Reflect the OSPM nominal in boost and limits
  - `a11a42dc8ad4` cpufreq: CPPC: Program policy limits during initialization
- *Bare Metal Support: Fixes — Live Firmware Activation (LFA)* (1):
  - `11feb0fce275` NVIDIA: VR: SAUCE: firmware: smccc: lfa: fix image names and init cleanup
- *Bare Metal Support: Fixes — CPPC autonomous-selection series* (1):
  - `7aca8e31a8fb` ACPI: CPPC: Reject EPP registers narrower than 8 bits
- *Bare Metal Support: Performance Tools — defconfig: Tegra410 PMU* (1):
  - `2391f7933e73` NVIDIA: VR: SAUCE: arm64: defconfig: Enable NVIDIA TEGRA410 PMU
- *Bare Metal Support: Hardware Workarounds — MT_NORMAL_NC to Device-nGnRE workaround* (1):
  - `8fa90b6a9262` NVIDIA: VR: SAUCE: arm64: Add workaround to convert MT_NORMAL_NC to Device-nGnRE
- *Bare Metal Support: MPAM — MPAM / resctrl* (49):
  - `84e8795c271a` arm_mpam: let low level MSC accessors return an error
  - `174213ad822e` NVIDIA: VR: SAUCE: resctrl/mpam: probe MPAMF_MBW_IDR MAX_LIM and hardlim_rw
  - `0db1715e4c9c` arm_mpam: propagate MSC access errors for hw_probe functions
  - `7ec57e8b75c9` arm_mpam: propagate MSC access errors for MBWU counters
  - `e8166b11399b` arm_mpam: propagate MSC access errors for msmon helpers
  - `d32699539385` arm_mpam: propagate MSC access errors for __ris_msmon_read()
  - `a3a94c13c442` arm_mpam: propagate MSC access errors for state saving function
  - `b4f2217491fc` NVIDIA: VR: SAUCE: resctrl/mpam: track MBW max hard-limit in config
  - `ca539a37d59a` arm_mpam: prepare mon_sel locking for MPAM-Fb
  - `0ef7c5eb77c6` arm_mpam: add MPAM-Fb MSC firmware access support
  - `2e55744cfac6` NVIDIA: VR: SAUCE: arm_mpam: Avoid MSC teardown for the SW programming errors
  - `453654684a0d` arm_mpam: change MPAM-Fb error IRQ to use a threaded IRQ handler
  - `cb351e3f304b` arm_mpam: detect and enable MPAM-Fb PCC support
  - `4cb78d45189c` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Add kunit test for ABMC/CDP interactions
  - `d4a29030f546` NVIDIA: VR: SAUCE: fs/resctrl: Avoid a race with dom_data_exit() and closid_num_dirty_rmid[]
  - `37ceb2e0b8ba` NVIDIA: VR: SAUCE: fs/resctrl: Avoid a race with dom_data_exit() and rmid_ptrs[]
  - `d029487dce80` NVIDIA: VR: SAUCE: fs/resctrl: Add this_is_not_abi mount option
  - `857edbf27060` NVIDIA: VR: SAUCE: fs/resctrl: Uniform data type of component_id/domid/id/cache_id
  - `c44e0dd50789` NVIDIA: VR: SAUCE: arm_mpam: Handle CPU-less numa nodes
  - `61bbb6dee653` NVIDIA: VR: SAUCE: Documentation: resctrl: document max_lim and MB_HLIM for MPAM MBA
  - `8d41624a7a80` NVIDIA: VR: SAUCE: arm_mpam: Allow MSC to be forced to have an unknown location
  - `ab80eab173e8` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Register SMMU capabilities with MPAM
  - `1978ee03c1e6` NVIDIA: VR: SAUCE: fs/resctrl: Use schema format to check the resource is a bitmap
  - `e5c8d2076555` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Convert MB resource to use percentage
  - `32ae261b2a6a` NVIDIA: VR: SAUCE: fs/resctrl: Remove 'range' schema format
  - `b1f4a9a13ca0` NVIDIA: VR: SAUCE: resctrl: add MB_HLIM resource ID and schema type
  - `71e2c8ccb41a` NVIDIA: VR: SAUCE: resctrl: wire MB_HLIM schemata parsing and group setup
  - `2cec800bb783` NVIDIA: VR: SAUCE: resctrl/mpam: bind MB_HLIM resource to MBA MPAM class
  - `5cb25ffaf51e` NVIDIA: VR: SAUCE: resctrl: add membw.mb_max_lim and arch_has_mb_max_lim
  - `5fd5ccc940e6` NVIDIA: VR: SAUCE: resctrl/mpam: populate MBA mb_max_lim from MPAM probe
  - `d7970268fbb6` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Add mpam helpers to query and set state
  - `d8963b11fe0d` NVIDIA: SAUCE: fs/resctrl: Add support for assigning iommu_groups to resctrl groups
  - `d7feed9c186e` NVIDIA: VR: SAUCE: arm_mpam: Add debugfs entries to show the MSC/RIS the driver discovered
  - `4b36ea0dfdc7` NVIDIA: VR: SAUCE: arm_mpam: Add force-disable debugfs trigger
  - `15c6a34fc848` NVIDIA: VR: SAUCE: arm_mpam: Expose the number of NRDY retries in debugfs
  - `bab56ff359bf` NVIDIA: VR: SAUCE: resctrl: add MBA max_lim sysfs and visibility from init
  - `76ae111db0ca` NVIDIA: VR: SAUCE: arm_mpam: Include all MSC components during domain setup
  - `8eb6755e4fe1` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Fix MPAM for indentity-mappings
  - `d94daa7b2e96` NVIDIA: SAUCE: iommu/arm-smmu-v3: Block kdump MPAM updates
  - `75678c905514` NVIDIA: SAUCE: arm_mpam: Fix monitor capability and MBM assign for MB events
  - `8cd3e8d7f969` NVIDIA: SAUCE: fs/resctrl: Fix incorrect PID parsing after IOMMU group token
  - `b4cdf5f46757` NVIDIA: SAUCE: fs/resctrl: Remove unused 'of' parameter from rdtgroup_move_iommu()
  - `3e3f1449de11` NVIDIA: SAUCE: fs/resctrl: Migrate IOMMU groups when removing resource groups
  - `86cd7b6899c6` NVIDIA: SAUCE: fs/resctrl: Fix redefinition of iommu helpers with CONFIG_RESCTRL_IOMMU=n
  - `520e4de12599` NVIDIA: SAUCE: arm_mpam: Initialize mbwu_state values to 0
  - `d6166a06172e` NVIDIA: SAUCE: fs/resctrl: Fix iommu_group reference leaks when iterating groups
  - `8fd4c8525e61` NVIDIA: SAUCE: arm_mpam: Skip NRDY values when saving MBWU state
  - `2aaa6a0fc7b1` NVIDIA: SAUCE: arm_mpam: Scale saved MBWU state for T241-MPAM-6
  - `ee91463cd263` NVIDIA: SAUCE: arm_mpam: Fix PCC channel lifetime during MSC removal
- *Bare Metal Support: MPAM — MPAM: PARTID handling* (3):
  - `60e33a1864fd` arm_mpam: propagate MSC access errors for mpam_reprogram_ris_partid()
  - `f476a2517ee0` NVIDIA: VR: SAUCE: arm_mpam: Allow the maximum partid to be overridden from the command line
  - `87ce868a4953` NVIDIA: SAUCE: arm_mpam: resctrl: Add iommu helpers to get/set the partid and pmg
- *Bare Metal Support: MPAM — other* (6):
  - `48f693b79318` NVIDIA: VR: SAUCE: debugfs: Add helpers for creating cpumask entries in debugfs
  - `d060851d92bb` NVIDIA: VR: SAUCE: iommu: Add helpers to retrieve iommu_groups by id or kobject
  - `86d7c942272a` NVIDIA: VR: SAUCE: kobject: Add kset_get_next_obj() to allow a kset to be walked
  - `c97c67a66fcd` NVIDIA: VR: SAUCE: iommu: Add helper to retrieve iommu kset
  - `09e295980038` NVIDIA: SAUCE: iommu: Add helpers to get and set the QoS state
  - `f1552cb2ec3c` NVIDIA: SAUCE: Fix mbm_L3_assign and mon_local_bytes

Present by subject, patch text differs from the reference (5):

- `9e67d5ab898b` NVIDIA: VR: SAUCE: resctrl/mpam: reset RIS by applying explicit default config — kernel commit `173aa5a8d61c (1028.29)`
- `f268c7b8c283` NVIDIA: VR: SAUCE: fs/resctrl: Add L2 and L3 'MAX' resource schema — kernel commit `387c6b7979c0 (1028.29)`
- `bc6c00e3c615` NVIDIA: VR: SAUCE: fs/resctrl: Add a schema format to the schema, allowing it to be different — kernel commit `eb8fb8bd763c (1028.29)`
- `3052380334ae` NVIDIA: VR: SAUCE: fs/resctrl: Expose the schema format to user-space — kernel commit `e0b0d601dce8 (1028.29)`
- `fbd4a49c1354` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Determine if any exposed counter can overflow — kernel commit `fdc1e8a7e535 (1028.29)`

### B.4 Kernel configuration check (static)

Values come from the arm64 annotations of the `linux-nvidia` flavour. "master" marks an option set in `debian.master/config/annotations`, "nvidia" one overridden in `debian.nvidia/config/annotations`. The annotations are identical at 1028.29 and `main-next`.

| Reference file | Reference table | Option | Required | Kernel (arm64-nvidia annotations) | Result | Detail |
|---|---|---|---|---|---|---|
| Grace bare metal | Required | `CONFIG_NR_CPUS` | 512 >512 | 512 (nvidia) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_NODES_SHIFT` | 6 >6 | 6 (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_ARM_SMMU_V3_SVA` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_ARM64_PMEM` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_ARM_SDE_INTERFACE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_BLK_DEV_PMEM` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_DEVICE_MIGRATION` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_DEVICE_PRIVATE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_GPIO_TEGRA186` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_HOTPLUG_PCI_PCIE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_IOMMU_DEFAULT_PASSTHROUGH` | n | y (nvidia) | Fail | expected n |
| Grace bare metal | Required | `CONFIG_IOMMU_SVA` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_PCIE_DPC` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_PCIE_EDR` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_SPI_TEGRA210_QUAD` | y ==m | y (nvidia) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_TCG_TIS_SPI` | y | y (nvidia) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_MTD_SPI_NOR` | y ==m | m (master) | Pass | accepted alternative m |
| Grace bare metal | Required | `CONFIG_IPMI_SSIF` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_ARCH_TEGRA_241_SOC` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_TEGRA_IVC` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Required | `CONFIG_USB_XHCI_PCI_RENESAS` | y ==m | m (master) | Pass | accepted alternative m |
| Grace bare metal | Required | `CONFIG_ARM64_ERRATUM_4118414` | y | y (nvidia) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_ARM64_64K_PAGES` | y | n (master) | Fail | expected y; arm64-generic-64k flavour: y |
| Grace bare metal | Recommended | `CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE` | y | y (nvidia) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_CPU_FREQ_GOV_SCHEDUTIL` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_PREEMPT_DYNAMIC` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_PREEMPT_NONE` | y | not set in annotations (-) | Undetermined | no annotation for arm64; CONFIG_PREEMPT_LAZY=y is annotated for arm64 in the same preemption-model choice, so PREEMPT_NONE is most likely not set; confirm on a built .config |
| Grace bare metal | Recommended | `CONFIG_DMABUF_HEAPS` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_DMABUF_HEAPS_SYSTEM` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Recommended | `CONFIG_DMI_SYSFS` | y ==m | m (master) | Pass | accepted alternative m |
| Grace bare metal | Recommended | `CONFIG_INIT_ON_ALLOC_DEFAULT_ON` | n | y (master) | Fail | expected n |
| Grace bare metal | Recommended | `CONFIG_IOMMU_DEFAULT_DMA_LAZY` | y | n (nvidia) | Fail | expected y |
| Grace bare metal | Recommended | `CONFIG_ARM64_PSEUDO_NMI` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Performance Tools | `CONFIG_ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Performance Tools | `CONFIG_NVIDIA_CORESIGHT_PMU_ARCH_SYSTEM_PMU` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Performance Tools | `CONFIG_ARM_SPE_PMU` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_ACPI_APEI_EINJ` | m | m (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_ARM_FFA_TRANSPORT` | m ==y | y (nvidia) | Pass | accepted alternative y |
| Grace bare metal | Partner Diagnostics | `CONFIG_ARM_FFA_SMCCC` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_CPU_FREQ_STAT` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_CPU_FREQ_GOV_CONSERVATIVE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_CPU_FREQ_GOV_ONDEMAND` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_CPU_FREQ_GOV_POWERSAVE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_CPU_FREQ_GOV_USERSPACE` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_STRICT_DEVMEM` | y | y (master) | Pass | equals reference value |
| Grace bare metal | Partner Diagnostics | `CONFIG_SENSORS_ACPI_POWER` | m | m (master) | Pass | equals reference value |
| Grace bare metal | MPAM | `CONFIG_ARM64_MPAM` | y | y (master) | Pass | equals reference value |
| Grace bare metal | MPAM | `CONFIG_RESCTRL_FS` | y | y (nvidia) | Pass | equals reference value |
| Grace I/O virtualization guest | Recommended Guest Kernel Configs for the Steal Governor | `CONFIG_STEAL_GOVERNOR` | m | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal | Required | `CONFIG_ARM_ARCH_TIMER_EVTSTREAM` | y | y (master) | Pass | equals reference value |
| Vera bare metal | Required | `CONFIG_TCG_CRB` | y | y (master) | Pass | equals reference value |
| Vera bare metal | Required | `CONFIG_ARM_FFA_TRANSPORT` | y | y (nvidia) | Pass | equals reference value |
| Vera bare metal | Required | `CONFIG_TCG_ARM_CRB_FFA` | y | y (nvidia) | Pass | equals reference value |
| Vera bare metal | Required | `CONFIG_NVIDIA_OLYMPUS_1027_ERRATUM` | y | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal | Required | `CONFIG_HOTPLUG_SMT` | y | y (master) | Pass | equals reference value |
| Vera bare metal | Required | `CONFIG_IMA_INIT_LATE_SYNC` | y | y (nvidia) | Pass | equals reference value |
| Vera bare metal | Performance Tools | `CONFIG_ARM64_BRBE` | y | y (master) | Pass | equals reference value |
| Vera bare metal | Performance Tools | `CONFIG_NVIDIA_TEGRA410_CMEM_LATENCY_PMU` | m | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal | Performance Tools | `CONFIG_NVIDIA_TEGRA410_C2C_PMU` | m | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal (addendum) | Required (Non-Upstream) | `CONFIG_ARM64_WORKAROUND_NC_TO_NGNRE` | y | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal (addendum) | Required (Non-Upstream) | `CONFIG_ARM_LFA` | y | - (-) | Fail | Kconfig symbol does not exist in the tree |
| Vera bare metal (addendum) | Required (Non-Upstream) | `CONFIG_KVM` | y | y (master) | Pass | equals reference value |


### B.5 Patch-by-patch verification table (all 1,553 entries)

Columns: status in the latest release and on `main-next`; the matching kernel commit (`base kernel` = the required commit is itself an ancestor of the branch); match confidence.


**Grace bare metal** (`grace-baremetal.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1 | Bare Metal Support: Enablement | `4c207e7121fa` PCI: Mark some NVIDIA GPUs to avoid bus reset | Included | Included | 4c207e7121fa (base kernel) | Exact SHA (ancestor of branch) |
| 2 | Bare Metal Support: Enablement | `6937b7dd4349` PCI: Add support for ACPI _RST reset method | Included | Included | 6937b7dd4349 (base kernel) | Exact SHA (ancestor of branch) |
| 3 | Bare Metal Support: Enablement | `a9c38c5d267c` dma-mapping: remove bogus test for pfn_valid from dma_map_resource | Included | Included | a9c38c5d267c (base kernel) | Exact SHA (ancestor of branch) |
| 4 | Bare Metal Support: Enablement | `bd2fdedbf2ba` i2c: tegra: Add the ACPI support | Included | Included | bd2fdedbf2ba (base kernel) | Exact SHA (ancestor of branch) |
| 5 | Bare Metal Support: Enablement | `f89d2cc3967a` spi: tegra210-quad: use devm call for cdata memory | Included | Included | f89d2cc3967a (base kernel) | Exact SHA (ancestor of branch) |
| 6 | Bare Metal Support: Enablement | `50665d58db05` i2c: tegra: use i2c_timings for bus clock freq | Included | Included | 50665d58db05 (base kernel) | Exact SHA (ancestor of branch) |
| 7 | Bare Metal Support: Enablement | `5f84e73f9a8f` gpio: tegra186: Add IRQ per bank for Tegra241 | Included | Included | 5f84e73f9a8f (base kernel) | Exact SHA (ancestor of branch) |
| 8 | Bare Metal Support: Enablement | `d1056b771ddb` gpio: tegra186: Add support for Tegra241 | Included | Included | d1056b771ddb (base kernel) | Exact SHA (ancestor of branch) |
| 9 | Bare Metal Support: Enablement | `d7583c8a5748` i2c: tegra: Add SMBus block read function | Included | Included | d7583c8a5748 (base kernel) | Exact SHA (ancestor of branch) |
| 10 | Bare Metal Support: Enablement | `ca0acb511c21` device property: Add fwnode_irq_get_byname | Included | Included | ca0acb511c21 (base kernel) | Exact SHA (ancestor of branch) |
| 11 | Bare Metal Support: Enablement | `a263a84088f6` i2c: smbus: Use device_*() functions instead of of_*() | Included | Included | a263a84088f6 (base kernel) | Exact SHA (ancestor of branch) |
| 12 | Bare Metal Support: Enablement | `20e8ef5c7ffa` docs: firmware-guide: ACPI: Add named interrupt doc | Included | Included | 20e8ef5c7ffa (base kernel) | Exact SHA (ancestor of branch) |
| 13 | Bare Metal Support: Enablement | `ac982578e7d3` spi: tegra210-quad: use device_reset method | Included | Included | ac982578e7d3 (base kernel) | Exact SHA (ancestor of branch) |
| 14 | Bare Metal Support: Enablement | `ea23f0e148b8` spi: tegra210-quad: add new chips to compatible | Included | Included | ea23f0e148b8 (base kernel) | Exact SHA (ancestor of branch) |
| 15 | Bare Metal Support: Enablement | `75a1b44a54bd` spi: tegra210-quad: add acpi support | Included | Included | 75a1b44a54bd (base kernel) | Exact SHA (ancestor of branch) |
| 16 | Bare Metal Support: Enablement | `1b8342cc4a38` spi: tegra210-quad: combined sequence mode | Included | Included | 1b8342cc4a38 (base kernel) | Exact SHA (ancestor of branch) |
| 17 | Bare Metal Support: Enablement | `b76134178168` spi: tegra210-quad: Multi-cs support | Included | Included | b76134178168 (base kernel) | Exact SHA (ancestor of branch) |
| 18 | Bare Metal Support: Enablement | `0ddf10a319f1` arm64: tegra: Enable Tegra SPI & QSPI in deconfig | Included | Included | 0ddf10a319f1 (base kernel) | Exact SHA (ancestor of branch) |
| 19 | Bare Metal Support: Enablement | `721255b9826b` genirq: Use a maple tree for interrupt descriptor management | Included | Included | 721255b9826b (base kernel) | Exact SHA (ancestor of branch) |
| 20 | Bare Metal Support: Enablement | `47c8846a49ba` PCI: Extend ACS configurability | Included | Included | 47c8846a49ba (base kernel) | Exact SHA (ancestor of branch) |
| 21 | Bare Metal Support: Critical Fixes | `5bf71889ad9a` i2c: tegra: Set ACPI node as primary fwnode | Included | Included | 5bf71889ad9a (base kernel) | Exact SHA (ancestor of branch) |
| 22 | Bare Metal Support: Critical Fixes | `9f855779a387` i2c: tegra: Fix PEC support for SMBUS block read | Included | Included | 9f855779a387 (base kernel) | Exact SHA (ancestor of branch) |
| 23 | Bare Metal Support: Critical Fixes | `35727af2b15d` irqchip/gicv3: Workaround for NVIDIA erratum T241-FABRIC-4 | Included | Included | 35727af2b15d (base kernel) | Exact SHA (ancestor of branch) |
| 24 | Bare Metal Support: Critical Fixes | `4327a6137ed4` drm/ast: Fix ARM compatibility | Included | Included | 4327a6137ed4 (base kernel) | Exact SHA (ancestor of branch) |
| 25 | Bare Metal Support: Critical Fixes | `195aba96b854` tpm_tis_spi: Account for SPI header when allocating TPM SPI xfer buffer | Included | Included | 195aba96b854 (base kernel) | Exact SHA (ancestor of branch) |
| 26 | Bare Metal Support: Critical Fixes | `1a596ad00ffe` PCI: Use downstream bridges for distributing resources | Included | Included | 1a596ad00ffe (base kernel) | Exact SHA (ancestor of branch) |
| 27 | Bare Metal Support: Critical Fixes | `e403e8538359` arm64: errata: Assume that unknown CPUs _are_ vulnerable to Spectre BHB | Included | Included | e403e8538359 (base kernel) | Exact SHA (ancestor of branch) |
| 28 | Bare Metal Support: Critical Fixes | `a5951389e58d` arm64: errata: Add newer ARM cores to the spectre_bhb_loop_affected() lists | Included | Included | a5951389e58d (base kernel) | Exact SHA (ancestor of branch) |
| 29 | Bare Metal Support: Critical Fixes | `fee4d171451c` arm64: errata: Add missing sentinels to Spectre-BHB MIDR arrays | Included | Included | fee4d171451c (base kernel) | Exact SHA (ancestor of branch) |
| 30 | Bare Metal Support: Critical Fixes | `d42e6c20de61` arm64/entry: Mask DAIF in cpu_switch_to(), call_on_irq_stack() | Included | Included | d42e6c20de61 (base kernel) | Exact SHA (ancestor of branch) |
| 31 | Bare Metal Support: Critical Fixes | `97c5550b7631` arm64: contpte: fix set_access_flags() no-op check for SMMU/ATS faults | Included | Included | 97c5550b7631 (base kernel) | Exact SHA (ancestor of branch) |
| 32 | Bare Metal Support: Critical Fixes | `a8f78680ee6b` arm64: tlb: Optimize ARM64_WORKAROUND_REPEAT_TLBI | Included | Included | a8f78680ee6b (base kernel) | Exact SHA (ancestor of branch) |
| 33 | Bare Metal Support: Critical Fixes | `bfd9c931d19a` arm64: tlb: Allow XZR argument to TLBI ops | Included | Included | bfd9c931d19a (base kernel) | Exact SHA (ancestor of branch) |
| 34 | Bare Metal Support: Critical Fixes | `e5f72cb9cea5` PCI: Validate window resource type in pbus_select_window_for_type() | Included | Included | e5f72cb9cea5 (base kernel) | Exact SHA (ancestor of branch) |
| 35 | Bare Metal Support: Critical Fixes | `60349e64a6c6` arm64: cputype: Add C1-Ultra definitions | Included | Included | 505c61511617 (1028.29) | Subject + diff match |
| 36 | Bare Metal Support: Critical Fixes | `d28413bfc5a2` arm64: cputype: Add C1-Premium definitions | Included | Included | 69b882edc81b (1028.29) | Subject + diff match |
| 37 | Bare Metal Support: Critical Fixes | `cfd391e74134` arm64: errata: Mitigate TLBI errata on various Arm CPUs | Review | Review | 6aebedfbe241 (1028.29) | Subject match (diff differs) |
| 38 | Bare Metal Support: Fixes | `8777dd9dff40` spi: tegra210-quad: Fix combined sequence | Included | Included | 8777dd9dff40 (base kernel) | Exact SHA (ancestor of branch) |
| 39 | Bare Metal Support: Fixes | `ae4b3c1252f0` spi: tegra210-quad: Don't initialise DMA if not supported | Included | Included | ae4b3c1252f0 (base kernel) | Exact SHA (ancestor of branch) |
| 40 | Bare Metal Support: Fixes | `2197aa6b0aa2` spi: tegra210-quad: Fix duplicate resource error | Included | Included | 2197aa6b0aa2 (base kernel) | Exact SHA (ancestor of branch) |
| 41 | Bare Metal Support: Fixes | `2e3468778dbe` mm: remember young/dirty bit for page migrations | Included | Included | 2e3468778dbe (base kernel) | Exact SHA (ancestor of branch) |
| 42 | Bare Metal Support: Fixes | `101ca8d05913` rtc: efi: Enable SET/GET WAKEUP services as optional | Included | Included | 101ca8d05913 (base kernel) | Exact SHA (ancestor of branch) |
| 43 | Bare Metal Support: Fixes | `ef3691683d7b` KVM: arm64: GICv4.1: Fix race with doorbell on VPE activation/deactivation | Included | Included | ef3691683d7b (base kernel) | Exact SHA (ancestor of branch) |
| 44 | Bare Metal Support: Fixes | `05da178ce0aa` ACPI/IORT: Update SMMUv3 DeviceID support | Included | Included | 05da178ce0aa (base kernel) | Exact SHA (ancestor of branch) |
| 45 | Bare Metal Support: Fixes | `047ee71ae4f4` spi: tegra210-quad: Fix validate combined sequence | Included | Included | 047ee71ae4f4 (base kernel) | Exact SHA (ancestor of branch) |
| 46 | Bare Metal Support: Fixes | `2449d436681d` spi: tegra210-quad: Fix iterator outside loop | Included | Included | 2449d436681d (base kernel) | Exact SHA (ancestor of branch) |
| 47 | Bare Metal Support: Fixes | `f7482d8285b6` spi: tegra210-quad: set half duplex flag | Included | Included | f7482d8285b6 (base kernel) | Exact SHA (ancestor of branch) |
| 48 | Bare Metal Support: Fixes | `010338d729c1` arm64: kaslr: don't pretend KASLR is enabled if offset < MIN_KIMG_ALIGN | Included | Included | 010338d729c1 (base kernel) | Exact SHA (ancestor of branch) |
| 49 | Bare Metal Support: Fixes | `c0e0421a60bf` ACPI: processor: Reorder acpi_processor_driver_init() | Included | Included | c0e0421a60bf (base kernel) | Exact SHA (ancestor of branch) |
| 50 | Bare Metal Support: Fixes | `c43198af05cf` thermal: core: Introduce thermal_cooling_device_present() | Included | Included | c43198af05cf (base kernel) | Exact SHA (ancestor of branch) |
| 51 | Bare Metal Support: Fixes | `790930f44289` thermal: core: Introduce thermal_cooling_device_update() | Included | Included | 790930f44289 (base kernel) | Exact SHA (ancestor of branch) |
| 52 | Bare Metal Support: Fixes | `22c52fa5155a` ACPI: processor: thermal: Update CPU cooling devices on cpufreq policy changes | Included | Included | 22c52fa5155a (base kernel) | Exact SHA (ancestor of branch) |
| 53 | Bare Metal Support: Fixes | `b57841fb0b56` thermal: core: Drop excessive lockdep_assert_held() calls | Included | Included | b57841fb0b56 (base kernel) | Exact SHA (ancestor of branch) |
| 54 | Bare Metal Support: Fixes | `bba5065963f8` PCI/AER: Configure ECRC only if AER is native | Included | Included | bba5065963f8 (base kernel) | Exact SHA (ancestor of branch) |
| 55 | Bare Metal Support: Fixes | `67a142dc9eb9` spi: Add TPM HW flow flag | Included | Included | 67a142dc9eb9 (base kernel) | Exact SHA (ancestor of branch) |
| 56 | Bare Metal Support: Fixes | `967ca91a996f` spi: tegra210-quad: Enable TPM wait polling | Included | Included | 967ca91a996f (base kernel) | Exact SHA (ancestor of branch) |
| 57 | Bare Metal Support: Fixes | `3e35d303ab7d` arm64: module: rework module VA range selection | Included | Included | 3e35d303ab7d (base kernel) | Exact SHA (ancestor of branch) |
| 58 | Bare Metal Support: Fixes | `a86a42ac2bd6` tpm_tis_spi: Add hardware wait polling | Included | Included | a86a42ac2bd6 (base kernel) | Exact SHA (ancestor of branch) |
| 59 | Bare Metal Support: Fixes | `d5afb4b47e13` iommu/arm-smmu-v3: Fix soft lockup triggered by arm_smmu_mm_invalidate_range | Included | Included | d5afb4b47e13 (base kernel) | Exact SHA (ancestor of branch) |
| 60 | Bare Metal Support: Fixes | `416ef04fe00c` mm/page_alloc: fix min_free_kbytes calculation regarding ZONE_MOVABLE | Included | Included | 416ef04fe00c (base kernel) | Exact SHA (ancestor of branch) |
| 61 | Bare Metal Support: Fixes | `081488051d28` mm/mglru: fix underprotected page cache | Included | Included | 081488051d28 (base kernel) | Exact SHA (ancestor of branch) |
| 62 | Bare Metal Support: Fixes | `5095a2b23987` mm/mglru: try to stop at high watermarks | Included | Included | 5095a2b23987 (base kernel) | Exact SHA (ancestor of branch) |
| 63 | Bare Metal Support: Fixes | `8aa420617918` mm/mglru: respect min_ttl_ms with memcgs | Included | Included | 8aa420617918 (base kernel) | Exact SHA (ancestor of branch) |
| 64 | Bare Metal Support: Fixes | `4376807bf2d5` mm/mglru: reclaim offlined memcgs harder | Included | Included | 4376807bf2d5 (base kernel) | Exact SHA (ancestor of branch) |
| 65 | Bare Metal Support: Fixes | `db744ddd59be` PCI/MSI: Prevent MSI hardware interrupt number truncation | Included | Included | db744ddd59be (base kernel) | Exact SHA (ancestor of branch) |
| 66 | Bare Metal Support: Fixes | `6d4266675279` PCI/ASPM: Update save_state when configuration changes | Included | Included | 6d4266675279 (base kernel) | Exact SHA (ancestor of branch) |
| 67 | Bare Metal Support: Fixes | `d806f474a9a7` gpio: tegra186: Fix tegra186_gpio_is_accessible() check | Included | Included | d806f474a9a7 (base kernel) | Exact SHA (ancestor of branch) |
| 68 | Bare Metal Support: Fixes | `04867a7a3332` swiotlb: Fix double-allocation of slots due to broken alignment handling | Included | Included | 04867a7a3332 (base kernel) | Exact SHA (ancestor of branch) |
| 69 | Bare Metal Support: Fixes | `cbf53074a528` swiotlb: Honour dma_alloc_coherent() alignment in swiotlb_alloc() | Included | Included | cbf53074a528 (base kernel) | Exact SHA (ancestor of branch) |
| 70 | Bare Metal Support: Fixes | `51b30ecb73b4` swiotlb: Fix alignment checks when both allocation and DMA masks are present | Included | Included | 51b30ecb73b4 (base kernel) | Exact SHA (ancestor of branch) |
| 71 | Bare Metal Support: Fixes | `afc5aa46ed56` iommu/dma: Force swiotlb_max_mapping_size on an untrusted device | Included | Included | afc5aa46ed56 (base kernel) | Exact SHA (ancestor of branch) |
| 72 | Bare Metal Support: Fixes | `af133562d5af` swiotlb: extend buffer pre-padding to alloc_align_mask if necessary | Included | Included | af133562d5af (base kernel) | Exact SHA (ancestor of branch) |
| 73 | Bare Metal Support: Fixes | `e3ba51ab24fd` arm64: tlb: Fix TLBI RANGE operand | Included | Included | e3ba51ab24fd (base kernel) | Exact SHA (ancestor of branch) |
| 74 | Bare Metal Support: Fixes | `e07255d69702` arm64: tlb: Improve __TLBI_VADDR_RANGE() | Included | Included | e07255d69702 (base kernel) | Exact SHA (ancestor of branch) |
| 75 | Bare Metal Support: Fixes | `73301e464a72` arm64: tlb: Allow range operation for MAX_TLBI_RANGE_PAGES | Included | Included | 73301e464a72 (base kernel) | Exact SHA (ancestor of branch) |
| 76 | Bare Metal Support: Fixes | `7bf9d2af7e89` PCI: Clear Secondary Status errors after enumeration | Included | Included | 7bf9d2af7e89 (base kernel) | Exact SHA (ancestor of branch) |
| 77 | Bare Metal Support: Fixes | `eebab7e3eb4b` PCI/DOE: Support discovery version 2 | Included | Included | eebab7e3eb4b (base kernel) | Exact SHA (ancestor of branch) |
| 78 | Bare Metal Support: Fixes | `90e4ed6bb02a` cpufreq/cppc: Don't compare desired_perf in target() | Included | Included | 90e4ed6bb02a (base kernel) | Exact SHA (ancestor of branch) |
| 79 | Bare Metal Support: Fixes | `4cd7ba16a0af` mm: fix old/young bit handling in the faulting path | Included | Included | 4cd7ba16a0af (base kernel) | Exact SHA (ancestor of branch) |
| 80 | Bare Metal Support: Fixes | `14d069d92951` i2c: tegra: Do not mark ACPI devices as irq safe | Included | Included | 14d069d92951 (base kernel) | Exact SHA (ancestor of branch) |
| 81 | Bare Metal Support: Fixes | `088984c8d54c` ACPI: PRM: Find EFI_MEMORY_RUNTIME block for PRM handler and context | Included | Included | 088984c8d54c (base kernel) | Exact SHA (ancestor of branch) |
| 82 | Bare Metal Support: Fixes | `aa6f8b2593b5` mm/gup: stop leaking pinned pages in low memory conditions | Included | Included | aa6f8b2593b5 (base kernel) | Exact SHA (ancestor of branch) |
| 83 | Bare Metal Support: Fixes | `94efde1d1539` mm/gup: avoid an unnecessary allocation call for FOLL_LONGTERM cases | Included | Included | 94efde1d1539 (base kernel) | Exact SHA (ancestor of branch) |
| 84 | Bare Metal Support: Fixes | `a1268be280d8` mm/gup: handle NULL pages in unpin_user_pages() | Included | Included | a1268be280d8 (base kernel) | Exact SHA (ancestor of branch) |
| 85 | Bare Metal Support: Fixes | `f3c3ccc4fe49` PCI: Fix pci_enable_acs() support for the ACS quirks | Included | Included | f3c3ccc4fe49 (base kernel) | Exact SHA (ancestor of branch) |
| 86 | Bare Metal Support: Fixes | `c47195631960` cppc_cpufreq: Use desired perf if feedback ctrs are 0 or unchanged | Included | Included | c47195631960 (base kernel) | Exact SHA (ancestor of branch) |
| 87 | Bare Metal Support: Fixes | `ea1829d4d413` cppc_cpufreq: Remove HiSilicon CPPC workaround | Included | Included | ea1829d4d413 (base kernel) | Exact SHA (ancestor of branch) |
| 88 | Bare Metal Support: Fixes | `1bc542c6a0d1` mm/vmscan: wake up flushers conditionally to avoid cgroup OOM | Included | Included | 1bc542c6a0d1 (base kernel) | Exact SHA (ancestor of branch) |
| 89 | Bare Metal Support: Fixes | `c8e88de1b44e` ACPI/HMAT: Move HMAT messages to pr_debug() | Included | Included | c8e88de1b44e (base kernel) | Exact SHA (ancestor of branch) |
| 90 | Bare Metal Support: Fixes | `7f5704b6a143` ACPI: PRM: Remove unnecessary strict handler address checks | Included | Included | 7f5704b6a143 (base kernel) | Exact SHA (ancestor of branch) |
| 91 | Bare Metal Support: Fixes | `abc7b3f1f056` RDMA/mlx5: Fix a WARN during dereg_mr for DM type | Included | Included | abc7b3f1f056 (base kernel) | Exact SHA (ancestor of branch) |
| 92 | Bare Metal Support: Fixes | `f7edb07ad7c6` Fix mmu notifiers for range-based invalidates | Included | Included | f7edb07ad7c6 (base kernel) | Exact SHA (ancestor of branch) |
| 93 | Bare Metal Support: Fixes | `9cf8a952d57b` PCI/ACS: Fix 'pci=config_acs=' parameter | Included | Included | 9cf8a952d57b (base kernel) | Exact SHA (ancestor of branch) |
| 94 | Bare Metal Support: Fixes | `b3f6fcd8404f` iommu: Skip PASID validation for devices without PASID capability | Included | Included | b3f6fcd8404f (base kernel) | Exact SHA (ancestor of branch) |
| 95 | Bare Metal Support: Fixes | `41c721fc0939` spi: tegra210-quad: use WARN_ON_ONCE instead of WARN_ON for timeouts | Included | Included | 41c721fc0939 (base kernel) | Exact SHA (ancestor of branch) |
| 96 | Bare Metal Support: Fixes | `21f4314e66ed` spi: tegra210-quad: add rate limiting and simplify timeout error message | Included | Included | 21f4314e66ed (base kernel) | Exact SHA (ancestor of branch) |
| 97 | Bare Metal Support: Fixes | `a6e04f05ce0b` i2c: tegra: check msg length in SMBUS block read | Included | Included | a6e04f05ce0b (base kernel) | Exact SHA (ancestor of branch) |
| 98 | Bare Metal Support: Fixes | `56344e241c54` i2c: tegra: Fix reset error handling with ACPI | Included | Included | 56344e241c54 (base kernel) | Exact SHA (ancestor of branch) |
| 99 | Bare Metal Support: Fixes | `d8966b654133` spi: tegra210-quad: modify chip select (CS) deactivation | Included | Included | d8966b654133 (base kernel) | Exact SHA (ancestor of branch) |
| 100 | Bare Metal Support: Fixes | `635bf3c88533` i2c: tegra: Use internal reset when reset property is not available | Included | Included | 635bf3c88533 (base kernel) | Exact SHA (ancestor of branch) |
| 101 | Bare Metal Support: Fixes | `c7c31f8dc54a` drm/ast: Use msleep instead of mdelay for edid read | Included | Included | c7c31f8dc54a (base kernel) | Exact SHA (ancestor of branch) |
| 102 | Bare Metal Support: Fixes | `7526183cfdbe` net: aquantia: Add missing descriptor cache invalidation on ATL2 | Included | Included | 7526183cfdbe (base kernel) | Exact SHA (ancestor of branch) |
| 103 | Bare Metal Support: Fixes | `5ffcb7b890f6` net: atlantic: fix fragment overflow handling in RX path | Included | Included | 5ffcb7b890f6 (base kernel) | Exact SHA (ancestor of branch) |
| 104 | Bare Metal Support: Fixes | `b4e002d8a7ce` spi: tegra210-quad: Fix timeout handling | Included | Included | b4e002d8a7ce (base kernel) | Exact SHA (ancestor of branch) |
| 105 | Bare Metal Support: Fixes | `6022eacdda8b` spi: tegra210-quad: Refactor error handling into helper functions | Included | Included | 6022eacdda8b (base kernel) | Exact SHA (ancestor of branch) |
| 106 | Bare Metal Support: Fixes | `380fd29d57ab` spi: tegra210-quad: Check hardware status on timeout | Included | Included | 380fd29d57ab (base kernel) | Exact SHA (ancestor of branch) |
| 107 | Bare Metal Support: Fixes | `aabd8ea0aa25` spi: tegra210-quad: Return IRQ_HANDLED when timeout already processed transfer | Included | Included | aabd8ea0aa25 (base kernel) | Exact SHA (ancestor of branch) |
| 108 | Bare Metal Support: Fixes | `ef13ba357656` spi: tegra210-quad: Move curr_xfer read inside spinlock | Included | Included | ef13ba357656 (base kernel) | Exact SHA (ancestor of branch) |
| 109 | Bare Metal Support: Fixes | `f5a4d7f5e32b` spi: tegra210-quad: Protect curr_xfer assignment in tegra_qspi_setup_transfer_one | Included | Included | f5a4d7f5e32b (base kernel) | Exact SHA (ancestor of branch) |
| 110 | Bare Metal Support: Fixes | `bf4528ab28e2` spi: tegra210-quad: Protect curr_xfer in tegra_qspi_combined_seq_xfer | Included | Included | bf4528ab28e2 (base kernel) | Exact SHA (ancestor of branch) |
| 111 | Bare Metal Support: Fixes | `6d7723e8161f` spi: tegra210-quad: Protect curr_xfer clearing in tegra_qspi_non_combined_seq_xfer | Included | Included | 6d7723e8161f (base kernel) | Exact SHA (ancestor of branch) |
| 112 | Bare Metal Support: Fixes | `edf9088b6e1d` spi: tegra210-quad: Protect curr_xfer check in IRQ handler | Included | Included | edf9088b6e1d (base kernel) | Exact SHA (ancestor of branch) |
| 113 | Bare Metal Support: Fixes | `c87f820bc474` soc/tegra: fuse: Do not register SoC device on ACPI boot | Included | Included | c87f820bc474 (base kernel) | Exact SHA (ancestor of branch) |
| 114 | Bare Metal Support: Fixes | `48478b9f7913` arm64/mm: Enable batched TLB flush in unmap_hotplug_range() | Included | Included | 75bf97672e2f (1028.29) | Subject + diff match |
| 115 | Bare Metal Support: Fixes | `4823725d9d1d` sched/fair: Increase weight bits for avg_vruntime | Review | Review | b87173cf3b0d (1028.29) | Subject match (diff differs) |
| 116 | Bare Metal Support: Fixes | `101f3498b4bd` sched/fair: Revert 6d71a9c61604 ("sched/fair: Fix EEVDF entity placement bug causing scheduling lag") | Review | Review | 9e28eceee432 (1028.29) | Subject match (diff differs) |
| 117 | Bare Metal Support: Fixes | `556146ce5e94` sched/fair: Avoid overflow in enqueue_entity() | Included | Included | 1adb0224ce2f (1028.29) | Subject + diff match |
| 118 | Bare Metal Support: Fixes | `5b94c94caafc` spi: tegra210-quad: Fix false positive WARN on interrupt timeout with transfer complete | Included | Included | 0400c3a5e6fe (1028.29) | Subject + diff match |
| 119 | Bare Metal Support: Fixes | `b6eee96843e8` sched/fair: Fix overflow in vruntime_eligible() | Included | Included | a36dbf9a04f2 (1028.29) | Subject + diff match |
| 120 | Bare Metal Support: Fixes | `01b9cae70616` firmware: arm_ffa: Honor partition info descriptor size | Included | Included | 24553232c518 (1028.29) | Subject + diff match |
| 121 | Bare Metal Support: Fixes | `cc7e8f21b9f0` Revert "firmware: arm_ffa: Change initcall level of ffa_init() to rootfs_initcall" | Included | Included | c980408a3eb3 (1028.29) | Subject + diff match |
| 122 | Bare Metal Support: Fixes | `e659fc8e537c` firmware: arm_ffa: Register core as a platform driver | Included | Included | 87246f16fe91 (1028.29) | Subject + diff match |
| 123 | Bare Metal Support: Fixes | `7fe2ec9fb8e9` firmware: arm_ffa: Set the core device as FF-A device parent | Included | Included | 290b29b56705 (1028.29) | Subject + diff match |
| 124 | Bare Metal Support: Fixes | `3acc80a78e45` firmware: arm_ffa: Defer probe until pKVM is initialized | Included | Included | cc9f62720665 (1028.29) | Subject + diff match |
| 125 | Bare Metal Support: Fixes | `9bf93cb2e180` pps: bump PPS device count | Included | Included | 5b909cbd2b94 (1028.29) | Subject + diff match |
| 126 | Bare Metal Support: Fixes | `53716a4d745f` firmware: arm_ffa: Respect firmware advertised RX/TX buffer size limits | Included | Included | 424c7eaaa038 (1028.29) | Subject + diff match |
| 127 | Bare Metal Support: Fixes | `3bb3e80faf21` firmware: arm_ffa: Tear down driver during shutdown | Included | Included | 0bb0c57de12b (1028.29) | Subject + diff match |
| 128 | Bare Metal Support: Fixes | `e329b94b1e47` spi: tegra210-quad: Convert to hard IRQ with high-priority workqueue | Included | Included | ef8b9d97dddd (1028.29) | Subject + diff match |
| 129 | Bare Metal Support: Fixes | `1ff82c13ea94` spi: tegra210-quad: Cache TRANS_STATUS in ISR for timeout handler | Included | Included | b84ec2f47c1d (1028.29) | Subject + diff match |
| 130 | Bare Metal Support: Fixes | `252ee24aff97` spi: tegra210-quad: Process small PIO transfers in hard IRQ context | Included | Included | 702a2c196e99 (1028.29) | Subject + diff match |
| 131 | Bare Metal Support: Fixes | `c64d9b2c1f4f` nvme-pci: add NVME_QUIRK_DMAPOOL_ALIGN_512 for KIOXIA XG10d | Missing | Included | c2693f099d1a (main-next only) | Subject + diff match |
| 132 | Bare Metal Support: Fixes | `fb345025f161` ACPI: CPPC: Validate the _CPC package header | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 133 | Bare Metal Support: Fixes | `32299b29a887` ACPI: CPPC: Validate _CPC entry and control semantics | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 134 | Bare Metal Support: Fixes | `3685d9829c71` ACPI: CPPC: Propagate performance-control write errors | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 135 | Bare Metal Support: Fixes | `50affbde6410` ACPI: CPPC: Serialize PCC single-register payload updates | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 136 | Bare Metal Support: Fixes | `76e6914a843e` ACPI: CPPC: Serialize PCC EPP payload updates | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 137 | Bare Metal Support: Fixes | `27954e29d7de` ACPI: CPPC: Release CPC descriptors through kobject | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 138 | Bare Metal Support: Fixes | `968e29db97bb` ACPI: CPPC: Release PCC data after probe failures | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 139 | Bare Metal Support: Fixes | `2221dc547b38` ACPI: CPPC: Reject unsafe cross-CPU SystemMemory RMW | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 140 | Bare Metal Support: Fixes | `09d911c99663` ACPI: CPPC: Reject direct reads of write-only controls | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 141 | Bare Metal Support: Fixes | `fd1bb9a6cb1f` ACPI: CPPC: Validate and access PCC register layouts | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 142 | Bare Metal Support: Fixes | `ea5ed1f82e22` ACPI: CPPC: Validate SystemIO register layouts | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 143 | Bare Metal Support: Fixes | `908a87126a7e` ACPI: CPPC: Validate PCC overlaps across processors | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 144 | Bare Metal Support: Fixes | `3051865865a8` ACPI: CPPC: Validate SystemIO overlaps across processors | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 145 | Bare Metal Support: Fixes | `a97aaf2aedae` ACPI: CPPC: Clear Performance Limited without a stale read | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 146 | Bare Metal Support: Fixes | `487d1ad7535e` ACPI: CPPC: Keep Performance Limited clearable on NVIDIA T41 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 147 | Bare Metal Support: Fixes | `6b016c5c9644` ACPI: CPPC: Validate FFH register fields before hardware access | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 148 | Bare Metal Support: Fixes | `36e96b469da2` ACPI: CPPC: Propagate errors from cross-CPU FFH calls | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 149 | Bare Metal Support: Fixes | `4bcc60d326c5` ACPI: CPPC: Accept requests to retain immutable autonomous selection | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 150 | Bare Metal Support: Fixes | `21e018235d99` cpufreq: CPPC: Select the frequency-invariance callback per CPU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 151 | Bare Metal Support: Fixes | `995e7d468070` cpufreq: CPPC: Create the FIE worker before enabling PCC callbacks | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 152 | Bare Metal Support: Performance | `a2ee7581afd5` ACPI: thermal: Add Thermal fast Sampling Period (_TFP) support | Included | Included | a2ee7581afd5 (base kernel) | Exact SHA (ancestor of branch) |
| 153 | Bare Metal Support: Performance | `310293a2b941` ACPI: processor: reduce CPUFREQ thermal reduction pctg for Tegra241 | Included | Included | 310293a2b941 (base kernel) | Exact SHA (ancestor of branch) |
| 154 | Bare Metal Support: Performance | `ccb45b34d440` ACPI: arm64: export acpi_arch_thermal_cpufreq_pctg() | Included | Included | ccb45b34d440 (base kernel) | Exact SHA (ancestor of branch) |
| 155 | Bare Metal Support: Performance | `7dc7c5ef6463` mm: allow deferred splitting of arbitrary anon large folios | Included | Included | 7dc7c5ef6463 (base kernel) | Exact SHA (ancestor of branch) |
| 156 | Bare Metal Support: Performance | `372cbd4d5a06` mm: non-pmd-mappable, large folios for folio_add_new_anon_rmap() | Included | Included | 372cbd4d5a06 (base kernel) | Exact SHA (ancestor of branch) |
| 157 | Bare Metal Support: Performance | `3485b88390b0` mm: thp: introduce multi-size THP sysfs interface | Included | Included | 3485b88390b0 (base kernel) | Exact SHA (ancestor of branch) |
| 158 | Bare Metal Support: Performance | `19eaf44954df` mm: thp: support allocation of anonymous multi-size THP | Included | Included | 19eaf44954df (base kernel) | Exact SHA (ancestor of branch) |
| 159 | Bare Metal Support: Performance | `b6aab3384caf` selftests/mm/kugepaged: restore thp settings at exit | Included | Included | b6aab3384caf (base kernel) | Exact SHA (ancestor of branch) |
| 160 | Bare Metal Support: Performance | `00679a183ac6` selftests/mm: factor out thp settings management | Included | Included | 00679a183ac6 (base kernel) | Exact SHA (ancestor of branch) |
| 161 | Bare Metal Support: Performance | `4f5070a5e40d` selftests/mm: support multi-size THP interface in thp_settings | Included | Included | 4f5070a5e40d (base kernel) | Exact SHA (ancestor of branch) |
| 162 | Bare Metal Support: Performance | `9f0704eae8a4` selftests/mm/khugepaged: enlighten for multi-size THP | Included | Included | 9f0704eae8a4 (base kernel) | Exact SHA (ancestor of branch) |
| 163 | Bare Metal Support: Performance | `12dc16b38463` selftests/mm/cow: generalize do_run_with_thp() helper | Included | Included | 12dc16b38463 (base kernel) | Exact SHA (ancestor of branch) |
| 164 | Bare Metal Support: Performance | `c0f79103322c` selftests/mm/cow: add tests for anonymous multi-size THP | Included | Included | c0f79103322c (base kernel) | Exact SHA (ancestor of branch) |
| 165 | Bare Metal Support: Performance | `6280d7317cca` mm: clarify the spec for set_ptes() | Included | Included | 6280d7317cca (base kernel) | Exact SHA (ancestor of branch) |
| 166 | Bare Metal Support: Performance | `2bdba9868a4f` mm: thp: batch-collapse PMD with set_ptes() | Included | Included | 2bdba9868a4f (base kernel) | Exact SHA (ancestor of branch) |
| 167 | Bare Metal Support: Performance | `583ceaaa3399` mm: introduce pte_advance_pfn() and use for pte_next_pfn() | Included | Included | 583ceaaa3399 (base kernel) | Exact SHA (ancestor of branch) |
| 168 | Bare Metal Support: Performance | `c1bd2b4028ae` arm64/mm: convert pte_next_pfn() to pte_advance_pfn() | Included | Included | c1bd2b4028ae (base kernel) | Exact SHA (ancestor of branch) |
| 169 | Bare Metal Support: Performance | `506b586769ec` x86/mm: convert pte_next_pfn() to pte_advance_pfn() | Included | Included | 506b586769ec (base kernel) | Exact SHA (ancestor of branch) |
| 170 | Bare Metal Support: Performance | `fb23bf6bd288` mm: tidy up pte_next_pfn() definition | Included | Included | fb23bf6bd288 (base kernel) | Exact SHA (ancestor of branch) |
| 171 | Bare Metal Support: Performance | `532736558e8e` arm64/mm: convert READ_ONCE(*ptep) to ptep_get(ptep) | Included | Included | 532736558e8e (base kernel) | Exact SHA (ancestor of branch) |
| 172 | Bare Metal Support: Performance | `659e19302791` arm64/mm: convert set_pte_at() to set_ptes(..., 1) | Included | Included | 659e19302791 (base kernel) | Exact SHA (ancestor of branch) |
| 173 | Bare Metal Support: Performance | `cbb0294fdd72` arm64/mm: convert ptep_clear() to ptep_get_and_clear() | Included | Included | cbb0294fdd72 (base kernel) | Exact SHA (ancestor of branch) |
| 174 | Bare Metal Support: Performance | `5a00bfd6a52c` arm64/mm: new ptep layer to manage contig bit | Included | Included | 5a00bfd6a52c (base kernel) | Exact SHA (ancestor of branch) |
| 175 | Bare Metal Support: Performance | `d9d8dc2bd3fb` arm64/mm: dplit __flush_tlb_range() to elide trailing DSB | Included | Included | d9d8dc2bd3fb (base kernel) | Exact SHA (ancestor of branch) |
| 176 | Bare Metal Support: Performance | `4602e5757bcc` arm64/mm: wire up PTE_CONT for user mappings | Included | Included | 4602e5757bcc (base kernel) | Exact SHA (ancestor of branch) |
| 177 | Bare Metal Support: Performance | `311a6cf29690` arm64/mm: implement new wrprotect_ptes() batch API | Included | Included | 311a6cf29690 (base kernel) | Exact SHA (ancestor of branch) |
| 178 | Bare Metal Support: Performance | `6b1e4efb6f54` arm64/mm: implement new [get_and_]clear_full_ptes() batch APIs | Included | Included | 6b1e4efb6f54 (base kernel) | Exact SHA (ancestor of branch) |
| 179 | Bare Metal Support: Performance | `c6ec76a2ebc5` mm: add pte_batch_hint() to reduce scanning in folio_pte_batch() | Included | Included | c6ec76a2ebc5 (base kernel) | Exact SHA (ancestor of branch) |
| 180 | Bare Metal Support: Performance | `fb5451e5f72b` arm64/mm: implement pte_batch_hint() | Included | Included | fb5451e5f72b (base kernel) | Exact SHA (ancestor of branch) |
| 181 | Bare Metal Support: Performance | `b972fc6afba0` arm64/mm: __always_inline to improve fork() perf | Included | Included | b972fc6afba0 (base kernel) | Exact SHA (ancestor of branch) |
| 182 | Bare Metal Support: Performance | `f0c2264958e1` arm64/mm: automatically fold contpte mappings | Included | Included | f0c2264958e1 (base kernel) | Exact SHA (ancestor of branch) |
| 183 | Bare Metal Support: Performance | `ead79118dae6` arm64/io: Provide a WC friendly __iowriteXX_copy() | Included | Included | ead79118dae6 (base kernel) | Exact SHA (ancestor of branch) |
| 184 | Bare Metal Support: Performance | `2b7a5e1fe022` net: hns3: Remove io_stop_wc() calls after __iowrite64_copy() | Included | Included | 2b7a5e1fe022 (base kernel) | Exact SHA (ancestor of branch) |
| 185 | Bare Metal Support: Performance | `ef302283ddfc` IB/mlx5: Use __iowrite64_copy() for write combining stores | Included | Included | ef302283ddfc (base kernel) | Exact SHA (ancestor of branch) |
| 186 | Bare Metal Support: Performance | `37beb4256016` randomize_kstack: Maintain kstack_offset per task | Included | Included | a5391b036bae (1028.29) | Subject + diff match |
| 187 | Bare Metal Support: Performance | `a96ef5848cb0` randomize_kstack: Unify random source across arches | Included | Included | 980423246a90 (1028.29) | Subject + diff match |
| 188 | Bare Metal Support: Performance | `54a3cc145456` KVM: arm64: Remove extra ISBs when using msr_hcr_el2 | Included | Included | de600b66bdcb (1028.29) | Subject + diff match |
| 189 | Bare Metal Support: Performance | `9dc42c907028` workqueue: fix typo in WQ_AFFN_SMT comment | Included | Included | afa394dc3ea0 (1028.29) | Subject + diff match |
| 190 | Bare Metal Support: Performance | `5920d046f7ae` workqueue: add WQ_AFFN_CACHE_SHARD affinity scope | Included | Included | 403eb64d0c5c (1028.29) | Subject + diff match |
| 191 | Bare Metal Support: Performance | `4cdc8a7389d5` workqueue: set WQ_AFFN_CACHE_SHARD as the default affinity scope | Included | Included | ac61968680e5 (1028.29) | Subject + diff match |
| 192 | Bare Metal Support: Performance | `738390a5321c` tools/workqueue: add CACHE_SHARD support to wq_dump.py | Included | Included | 167d1be7f519 (1028.29) | Subject + diff match |
| 193 | Bare Metal Support: Performance | `24b2e73f9700` workqueue: add test_workqueue benchmark module | Included | Included | 935e372b185e (1028.29) | Subject + diff match |
| 194 | Bare Metal Support: Performance | `41e3ccca00b3` docs: workqueue: document WQ_AFFN_CACHE_SHARD affinity scope | Included | Included | 2da9bd8da160 (1028.29) | Subject + diff match |
| 195 | Bare Metal Support: Performance | `1abaae9b38a8` workqueue: fix parse_affn_scope() prefix matching bug | Included | Included | b0ffef5e8385 (1028.29) | Subject + diff match |
| 196 | Bare Metal Support: Performance | `76af54648899` workqueue: validate cpumask_first() result in llc_populate_cpu_shard_id() | Included | Included | 207706895b6f (1028.29) | Subject + diff match |
| 197 | Bare Metal Support: Performance | `c6890f36fc49` workqueue: avoid unguarded 64-bit division | Included | Included | adca7a4de141 (1028.29) | Subject + diff match |
| 198 | Bare Metal Support: Performance | `c494788faffe` mm/gup: fix GUP-fast fallback for NULL-mapping order-0 folios | Included | Included | fedb4b894581 (1028.29) | Subject + diff match |
| 199 | Bare Metal Support: Performance Tools | `1c5d62f5dd97` ACPICA: Add support for ARM Performance Monitoring Unit Table. | Included | Included | 1c5d62f5dd97 (base kernel) | Exact SHA (ancestor of branch) |
| 200 | Bare Metal Support: Performance Tools | `6251d38059ae` ACPI: ARM Performance Monitoring Unit Table (APMT) initial support | Included | Included | 6251d38059ae (base kernel) | Exact SHA (ancestor of branch) |
| 201 | Bare Metal Support: Performance Tools | `e37dfd65731d` perf: arm_cspmu: Add support for ARM CoreSight PMU driver | Included | Included | e37dfd65731d (base kernel) | Exact SHA (ancestor of branch) |
| 202 | Bare Metal Support: Performance Tools | `84481be7167e` perf: arm_cspmu: Add support for NVIDIA SCF and MCF attribute | Included | Included | 84481be7167e (base kernel) | Exact SHA (ancestor of branch) |
| 203 | Bare Metal Support: Performance Tools | `39522031798d` ACPI: APMT: Fix kerneldoc and indentation | Included | Included | 39522031798d (base kernel) | Exact SHA (ancestor of branch) |
| 204 | Bare Metal Support: Performance Tools | `1830902eb896` perf: arm_cspmu: Fix modular builds due to missing MODULE_LICENSE()s | Included | Included | 1830902eb896 (base kernel) | Exact SHA (ancestor of branch) |
| 205 | Bare Metal Support: Performance Tools | `e72dbf9085b5` perf: arm_cspmu: Fix build failure on x86_64 | Included | Included | e72dbf9085b5 (base kernel) | Exact SHA (ancestor of branch) |
| 206 | Bare Metal Support: Performance Tools | `a91bbd5c9984` perf: arm_cspmu: Fix module cyclic dependency | Included | Included | a91bbd5c9984 (base kernel) | Exact SHA (ancestor of branch) |
| 207 | Bare Metal Support: Performance Tools | `16e15834659e` perf: arm_cspmu: Fix variable dereference warning | Included | Included | 16e15834659e (base kernel) | Exact SHA (ancestor of branch) |
| 208 | Bare Metal Support: Performance Tools | `f462eb1d0df3` arm64: defconfig: Enable ARM CoreSight PMU driver | Included | Included | f462eb1d0df3 (base kernel) | Exact SHA (ancestor of branch) |
| 209 | Bare Metal Support: Performance Tools | `225d757012e0` perf: arm_cspmu: Set irq affinitiy only if overflow interrupt is used | Included | Included | 225d757012e0 (base kernel) | Exact SHA (ancestor of branch) |
| 210 | Bare Metal Support: Performance Tools | `71e0cb32d5fc` perf/arm_cspmu: Fix event attribute type | Included | Included | 71e0cb32d5fc (base kernel) | Exact SHA (ancestor of branch) |
| 211 | Bare Metal Support: Performance Tools | `7e51d05e43f1` perf: arm_cspmu: Add missing MODULE_DEVICE_TABLE | Included | Included | 7e51d05e43f1 (base kernel) | Exact SHA (ancestor of branch) |
| 212 | Bare Metal Support: Performance Tools | `87b3b6d53efc` ACPI/APMT: Don't register invalid resource | Included | Included | 87b3b6d53efc (base kernel) | Exact SHA (ancestor of branch) |
| 213 | Bare Metal Support: Performance Tools | `d2e3bb512818` perf/arm_cspmu: Decouple APMT dependency | Included | Included | d2e3bb512818 (base kernel) | Exact SHA (ancestor of branch) |
| 214 | Bare Metal Support: Performance Tools | `f9bd34e3753e` perf/arm_cspmu: Clean up ACPI dependency | Included | Included | f9bd34e3753e (base kernel) | Exact SHA (ancestor of branch) |
| 215 | Bare Metal Support: Performance Tools | `3095e90eee5e` coresight: etm4x: Allocate and device assign 'struct etmv4_drvdata' earlier | Included | Included | 3095e90eee5e (base kernel) | Exact SHA (ancestor of branch) |
| 216 | Bare Metal Support: Performance Tools | `4e3b9a6eae98` coresight: etm4x: Drop iomem 'base' argument from etm4_probe() | Included | Included | 4e3b9a6eae98 (base kernel) | Exact SHA (ancestor of branch) |
| 217 | Bare Metal Support: Performance Tools | `5a1c7097472f` coresight: etm4x: Drop pid argument from etm4_probe() | Included | Included | 5a1c7097472f (base kernel) | Exact SHA (ancestor of branch) |
| 218 | Bare Metal Support: Performance Tools | `73d779a03a76` coresight: etm4x: Change etm4_platform_driver driver for MMIO devices | Included | Included | 73d779a03a76 (base kernel) | Exact SHA (ancestor of branch) |
| 219 | Bare Metal Support: Performance Tools | `3a2888aa1f96` coresight: platform: acpi: Ignore the absence of graph | Included | Included | 3a2888aa1f96 (base kernel) | Exact SHA (ancestor of branch) |
| 220 | Bare Metal Support: Performance Tools | `134124acb57f` coresight: etm4x: Add ACPI support in platform driver | Included | Included | 134124acb57f (base kernel) | Exact SHA (ancestor of branch) |
| 221 | Bare Metal Support: Performance Tools | `1aa3d0274a4a` arm_pmu: acpi: Add a representative platform device for TRBE | Included | Included | 1aa3d0274a4a (base kernel) | Exact SHA (ancestor of branch) |
| 222 | Bare Metal Support: Performance Tools | `81e5ee471609` arm_pmu: acpi: Refactor arm_spe_acpi_register_device() | Included | Included | 81e5ee471609 (base kernel) | Exact SHA (ancestor of branch) |
| 223 | Bare Metal Support: Performance Tools | `4473949074c3` perf vendor events arm64: Update N2 and V2 metrics and events using Arm telemetry repo | Included | Included | 4473949074c3 (base kernel) | Exact SHA (ancestor of branch) |
| 224 | Bare Metal Support: Performance Tools | `15c7ef7341a2` perf: arm_cspmu: Reject events meant for other PMUs | Included | Included | 15c7ef7341a2 (base kernel) | Exact SHA (ancestor of branch) |
| 225 | Bare Metal Support: Performance Tools | `a16afcc58a8c` perf cs-etm: Fix incorrect or missing decoder for raw trace | Included | Included | a16afcc58a8c (base kernel) | Exact SHA (ancestor of branch) |
| 226 | Bare Metal Support: Performance Tools | `bfc653aa89cb` perf: arm_cspmu: Separate Arm and vendor module | Included | Included | bfc653aa89cb (base kernel) | Exact SHA (ancestor of branch) |
| 227 | Bare Metal Support: Performance Tools | `17f8b216e026` coresight: trbe: Enable ACPI based TRBE devices | Included | Included | 17f8b216e026 (base kernel) | Exact SHA (ancestor of branch) |
| 228 | Bare Metal Support: Performance Tools | `4277f035d227` coresight: trbe: Add a representative coresight_platform_data for TRBE | Included | Included | 4277f035d227 (base kernel) | Exact SHA (ancestor of branch) |
| 229 | Bare Metal Support: Performance Tools | `a24d9d9dc096` perf parse-events: Make legacy events lower priority than sysfs/JSON | Included | Included | a24d9d9dc096 (base kernel) | Exact SHA (ancestor of branch) |
| 230 | Bare Metal Support: Performance Tools | `f4d9d9dcc70b` arm64: Add Neoverse-V2 part | Included | Included | f4d9d9dcc70b (base kernel) | Exact SHA (ancestor of branch) |
| 231 | Bare Metal Support: Performance Tools | `dc6abbbde4b0` tools headers arm64: Sync arm64's cputype.h with the kernel sources | Included | Included | dc6abbbde4b0 (base kernel) | Exact SHA (ancestor of branch) |
| 232 | Bare Metal Support: Performance Tools | `b6aa0de9a53a` perf cs-etm: Create decoders after both AUX and HW_ID search passes | Included | Included | b6aa0de9a53a (base kernel) | Exact SHA (ancestor of branch) |
| 233 | Bare Metal Support: Performance Tools | `57880a7966be` perf: cs-etm: Allocate queues for all CPUs | Included | Included | 57880a7966be (base kernel) | Exact SHA (ancestor of branch) |
| 234 | Bare Metal Support: Performance Tools | `77c123f53e97` perf: cs-etm: Move traceid_list to each queue | Included | Included | 77c123f53e97 (base kernel) | Exact SHA (ancestor of branch) |
| 235 | Bare Metal Support: Performance Tools | `19c3e4db38c5` perf: cs-etm: Create decoders based on the trace ID mappings | Included | Included | 19c3e4db38c5 (base kernel) | Exact SHA (ancestor of branch) |
| 236 | Bare Metal Support: Performance Tools | `940007cee539` perf: cs-etm: Only save valid trace IDs into files | Included | Included | 940007cee539 (base kernel) | Exact SHA (ancestor of branch) |
| 237 | Bare Metal Support: Performance Tools | `1506af6db8c4` perf: cs-etm: Support version 0.1 of HW_ID packets | Included | Included | 1506af6db8c4 (base kernel) | Exact SHA (ancestor of branch) |
| 238 | Bare Metal Support: Performance Tools | `022aa67b5ab9` perf: cs-etm: Print queue number in raw trace dump | Included | Included | 022aa67b5ab9 (base kernel) | Exact SHA (ancestor of branch) |
| 239 | Bare Metal Support: Performance Tools | `34172002bdac` coresight: Remove unused ETM Perf stubs | Included | Included | 34172002bdac (base kernel) | Exact SHA (ancestor of branch) |
| 240 | Bare Metal Support: Performance Tools | `eda1d11979c0` coresight: Clarify comments around the PID of the sink owner | Included | Included | eda1d11979c0 (base kernel) | Exact SHA (ancestor of branch) |
| 241 | Bare Metal Support: Performance Tools | `acb0184fe9bc` coresight: Move struct coresight_trace_id_map to common header | Included | Included | acb0184fe9bc (base kernel) | Exact SHA (ancestor of branch) |
| 242 | Bare Metal Support: Performance Tools | `7e52877868ae` coresight: Expose map arguments in trace ID API | Included | Included | 7e52877868ae (base kernel) | Exact SHA (ancestor of branch) |
| 243 | Bare Metal Support: Performance Tools | `d53c8253c782` coresight: Make CPU id map a property of a trace ID map | Included | Included | d53c8253c782 (base kernel) | Exact SHA (ancestor of branch) |
| 244 | Bare Metal Support: Performance Tools | `5ad628a76176` coresight: Use per-sink trace ID maps for Perf sessions | Included | Included | 5ad628a76176 (base kernel) | Exact SHA (ancestor of branch) |
| 245 | Bare Metal Support: Performance Tools | `de0029fdde86` coresight: Remove pending trace ID release mechanism | Included | Included | de0029fdde86 (base kernel) | Exact SHA (ancestor of branch) |
| 246 | Bare Metal Support: Performance Tools | `487eec8da80a` coresight: Emit sink ID in the HW_ID packets | Included | Included | 487eec8da80a (base kernel) | Exact SHA (ancestor of branch) |
| 247 | Bare Metal Support: Performance Tools | `988d40a4d4e7` coresight: Make trace ID map spinlock local to the map | Included | Included | 988d40a4d4e7 (base kernel) | Exact SHA (ancestor of branch) |
| 248 | Bare Metal Support: Performance Tools | `fb98fa3bf868` perf arm-spe: Rename arm_spe__synth_data_source_generic() | Included | Included | fb98fa3bf868 (base kernel) | Exact SHA (ancestor of branch) |
| 249 | Bare Metal Support: Performance Tools | `50b8f1d5bf4a` perf arm-spe: Rename the common data source encoding | Included | Included | 50b8f1d5bf4a (base kernel) | Exact SHA (ancestor of branch) |
| 250 | Bare Metal Support: Performance Tools | `56ae663e7636` perf arm-spe: Introduce arm_spe__is_homogeneous() | Included | Included | 56ae663e7636 (base kernel) | Exact SHA (ancestor of branch) |
| 251 | Bare Metal Support: Performance Tools | `ba5e7169e548` perf arm-spe: Use metadata to decide the data source feature | Included | Included | ba5e7169e548 (base kernel) | Exact SHA (ancestor of branch) |
| 252 | Bare Metal Support: Performance Tools | `6bcf54c89b3d` perf arm-spe: Remove the unused 'midr' field | Included | Included | 6bcf54c89b3d (base kernel) | Exact SHA (ancestor of branch) |
| 253 | Bare Metal Support: Performance Tools | `041c0e5715a6` perf arm-spe: Add Neoverse-V2 to common data source encoding list | Included | Included | 041c0e5715a6 (base kernel) | Exact SHA (ancestor of branch) |
| 254 | Bare Metal Support: Performance Tools | `ea2ead4224fd` perf arm-spe: Add Cortex CPUs to common data source encoding list | Included | Included | ea2ead4224fd (base kernel) | Exact SHA (ancestor of branch) |
| 255 | Bare Metal Support: Performance Tools | `ac4c52956f62` perf: arm_cspmu: nvidia: remove unsupported SCF events | Included | Included | ac4c52956f62 (base kernel) | Exact SHA (ancestor of branch) |
| 256 | Bare Metal Support: Performance Tools | `5f7cd0dc98a6` perf: arm_cspmu: nvidia: fix sysfs path in the kernel doc | Included | Included | 5f7cd0dc98a6 (base kernel) | Exact SHA (ancestor of branch) |
| 257 | Bare Metal Support: Performance Tools | `ca26df4b1036` perf: arm_cspmu: nvidia: enable NVLINK-C2C port filtering | Included | Included | ca26df4b1036 (base kernel) | Exact SHA (ancestor of branch) |
| 258 | Bare Metal Support: Performance Tools | `bce61d5c5764` perf: arm_cspmu: nvidia: monitor all ports by default | Included | Included | bce61d5c5764 (base kernel) | Exact SHA (ancestor of branch) |
| 259 | Bare Metal Support: Performance Tools | `d923782b0412` arm64: amu: Delay allocating cpumask for AMU FIE support | Included | Included | d923782b0412 (base kernel) | Exact SHA (ancestor of branch) |
| 260 | Bare Metal Support: Performance Tools | `004b500a9031` arch_topology: init capacity_freq_ref to 0 | Included | Included | 004b500a9031 (base kernel) | Exact SHA (ancestor of branch) |
| 261 | Bare Metal Support: Performance Tools | `38e480d4fcac` cpufreq: Allow arch_freq_get_on_cpu to return an error | Included | Included | 38e480d4fcac (base kernel) | Exact SHA (ancestor of branch) |
| 262 | Bare Metal Support: Performance Tools | `fbb4a4759b54` cpufreq: Introduce an optional cpuinfo_avg_freq sysfs entry | Included | Included | fbb4a4759b54 (base kernel) | Exact SHA (ancestor of branch) |
| 263 | Bare Metal Support: Performance Tools | `16d1e27475f6` arm64: Provide an AMU-based version of arch_freq_get_on_cpu | Included | Included | 16d1e27475f6 (base kernel) | Exact SHA (ancestor of branch) |
| 264 | Bare Metal Support: Performance Tools | `39b19974982e` arm64: Update AMU-based freq scale factor on entering idle | Included | Included | 39b19974982e (base kernel) | Exact SHA (ancestor of branch) |
| 265 | Bare Metal Support: Performance Tools | `20711efa91e8` arm64: Utilize for_each_cpu_wrap for reference lookup | Included | Included | 20711efa91e8 (base kernel) | Exact SHA (ancestor of branch) |
| 266 | Bare Metal Support: Performance Tools | `d32bf877c0c3` perf/core: out-of-line and export perf_allow_cpu/tracepoint() | Included | Included | ffee766a05c4 (1028.29) | Subject + diff match |
| 267 | Bare Metal Support: Performance Tools | `6680bf0cb726` drm/xe: gate observation streams with perf_allow_cpu() | Review | Review | 8e21cdecea6d (1028.29) | Subject match (diff differs) |
| 268 | Bare Metal Support: CUDA | `18b2db3b0385` mm: Convert page kmemcg type to a page memcg flag | Included | Included | 18b2db3b0385 (base kernel) | Exact SHA (ancestor of branch) |
| 269 | Bare Metal Support: CUDA | `368c0159d492` RDMA/umem: Support importing dma-buf as user memory region | Included | Included | 368c0159d492 (base kernel) | Exact SHA (ancestor of branch) |
| 270 | Bare Metal Support: CUDA | `b392a1989170` vfio/pci: remove vfio_pci_nvlink2 | Included | Included | b392a1989170 (base kernel) | Exact SHA (ancestor of branch) |
| 271 | Bare Metal Support: CUDA | `319561669a59` mm/mmu_notifier.c: fix race in mmu_interval_notifier_remove() | Included | Included | 319561669a59 (base kernel) | Exact SHA (ancestor of branch) |
| 272 | Bare Metal Support: CUDA | `fd35ca3d12cc` mm/migrate_device.c: copy pte dirty bit to page | Included | Included | fd35ca3d12cc (base kernel) | Exact SHA (ancestor of branch) |
| 273 | Bare Metal Support: CUDA | `a3589e1d5fe3` mm/migrate_device.c: add missing flush_cache_page() | Included | Included | a3589e1d5fe3 (base kernel) | Exact SHA (ancestor of branch) |
| 274 | Bare Metal Support: CUDA | `60bae7370896` mm/migrate_device.c: flush TLB while holding PTL | Included | Included | 60bae7370896 (base kernel) | Exact SHA (ancestor of branch) |
| 275 | Bare Metal Support: MPAM | `189572bf4e00` cpumask: Relax cpumask_any_but() | Included | Included | 189572bf4e00 (base kernel) | Exact SHA (ancestor of branch) |
| 276 | Bare Metal Support: MPAM | `13f0a02bf4c1` find: Add find_first_andnot_bit() | Included | Included | 13f0a02bf4c1 (base kernel) | Exact SHA (ancestor of branch) |
| 277 | Bare Metal Support: MPAM | `5da703ef4e4a` cpumask: Add cpumask_{first,next}_andnot() API | Included | Included | 5da703ef4e4a (base kernel) | Exact SHA (ancestor of branch) |
| 278 | Bare Metal Support: MPAM | `94f753143028` x86/resctrl: Optimize cpumask_any_housekeeping() | Included | Included | 94f753143028 (base kernel) | Exact SHA (ancestor of branch) |
| 279 | Bare Metal Support: MPAM | `dcb1d3d3b77b` x86/resctrl: Remove the limit on the number of CLOSID | Included | Included | dcb1d3d3b77b (base kernel) | Exact SHA (ancestor of branch) |
| 280 | Bare Metal Support: MPAM | `7704fb81bc87` x86/resctrl: Rename resctrl_sched_in() to begin with "resctrl_arch_" | Included | Included | 7704fb81bc87 (base kernel) | Exact SHA (ancestor of branch) |
| 281 | Bare Metal Support: MPAM | `8eb7ad66badc` x86/resctrl: Check all domains are offline in resctrl_exit() | Included | Included | 8eb7ad66badc (base kernel) | Exact SHA (ancestor of branch) |
| 282 | Bare Metal Support: MPAM | `8c992e24a062` x86/resctrl: Resctrl_exit() teardown resctrl but leave the mount point | Included | Included | 8c992e24a062 (base kernel) | Exact SHA (ancestor of branch) |
| 283 | Bare Metal Support: MPAM | `bc740420d7ae` x86/resctrl: Drop __init/__exit on assorted symbols | Included | Included | bc740420d7ae (base kernel) | Exact SHA (ancestor of branch) |
| 284 | Bare Metal Support: MPAM | `6c72fb8d8bd7` x86/resctrl: Move is_mba_sc() out of core.c | Included | Included | 6c72fb8d8bd7 (base kernel) | Exact SHA (ancestor of branch) |
| 285 | Bare Metal Support: MPAM | `d4fb6b8e4640` x86/resctrl: Add end-marker to the resctrl_event_id enum | Included | Included | d4fb6b8e4640 (base kernel) | Exact SHA (ancestor of branch) |
| 286 | Bare Metal Support: MPAM | `2a6566038544` x86/resctrl: Expand the width of domid by replacing mon_data_bits | Included | Included | 2a6566038544 (base kernel) | Exact SHA (ancestor of branch) |
| 287 | Bare Metal Support: MPAM | `270f00bcc952` x86/resctrl: Split trace.h | Included | Included | 270f00bcc952 (base kernel) | Exact SHA (ancestor of branch) |
| 288 | Bare Metal Support: MPAM | `003e86077143` x86/resctrl: Add 'resctrl' to the title of the resctrl documentation | Included | Included | 003e86077143 (base kernel) | Exact SHA (ancestor of branch) |
| 289 | Bare Metal Support: MPAM | `bff70402d6d6` fs/resctrl: Add boiler plate for external resctrl code | Included | Included | bff70402d6d6 (base kernel) | Exact SHA (ancestor of branch) |
| 290 | Bare Metal Support: MPAM | `3d95a49b365e` x86/resctrl: Move the filesystem bits to headers visible to fs/resctrl | Included | Included | 3d95a49b365e (base kernel) | Exact SHA (ancestor of branch) |
| 291 | Bare Metal Support: MPAM | `7bdb619c7f9f` x86/resctrl: Move enum resctrl_event_id to resctrl.h | Included | Included | 7bdb619c7f9f (base kernel) | Exact SHA (ancestor of branch) |
| 292 | Bare Metal Support: MPAM | `272ed1c28c9d` x86/resctrl: Fix types in resctrl_arch_mon_ctx_{alloc,free}() stubs | Included | Included | 272ed1c28c9d (base kernel) | Exact SHA (ancestor of branch) |
| 293 | Bare Metal Support: MPAM | `279f225951e3` x86/resctrl: Move pseudo lock prototypes to include/linux/resctrl.h | Included | Included | 279f225951e3 (base kernel) | Exact SHA (ancestor of branch) |
| 294 | Bare Metal Support: MPAM | `556f48a5093b` x86/resctrl: Squelch whitespace anomalies in resctrl core code | Included | Included | 556f48a5093b (base kernel) | Exact SHA (ancestor of branch) |
| 295 | Bare Metal Support: MPAM | `df3dc0efcc01` x86/resctrl: Prefer alloc(sizeof(*foo)) idiom in rdt_init_fs_context() | Included | Included | df3dc0efcc01 (base kernel) | Exact SHA (ancestor of branch) |
| 296 | Bare Metal Support: MPAM | `b7b57edbf568` x86/resctrl: Relax some asm #includes | Included | Included | b7b57edbf568 (base kernel) | Exact SHA (ancestor of branch) |
| 297 | Bare Metal Support: MPAM | `f6b25be204b8` x86/resctrl: Always initialise rid field in rdt_resources_all[] | Included | Included | f6b25be204b8 (base kernel) | Exact SHA (ancestor of branch) |
| 298 | Bare Metal Support: MPAM | `7168ae330e81` x86,fs/resctrl: Move the resctrl filesystem code to live in /fs/resctrl | Included | Included | 7168ae330e81 (base kernel) | Exact SHA (ancestor of branch) |
| 299 | Bare Metal Support: MPAM | `54d14f25664b` MAINTAINERS: Add reviewers for fs/resctrl | Included | Included | 54d14f25664b (base kernel) | Exact SHA (ancestor of branch) |
| 300 | Bare Metal Support: MPAM | `3767def18f4c` x86/cpufeatures: Add support for L3 Smart Data Cache Injection Allocation Enforcement | Included | Included | 3767def18f4c (base kernel) | Exact SHA (ancestor of branch) |
| 301 | Bare Metal Support: MPAM | `4d4840b1251a` x86/resctrl: Add SDCIAE feature in the command line options | Included | Included | 4d4840b1251a (base kernel) | Exact SHA (ancestor of branch) |
| 302 | Bare Metal Support: MPAM | `7923ae7698cf` x86,fs/resctrl: Detect io_alloc feature | Included | Included | 7923ae7698cf (base kernel) | Exact SHA (ancestor of branch) |
| 303 | Bare Metal Support: MPAM | `556d2892aa71` x86,fs/resctrl: Implement "io_alloc" enable/disable handlers | Included | Included | 556d2892aa71 (base kernel) | Exact SHA (ancestor of branch) |
| 304 | Bare Metal Support: MPAM | `48068e565045` fs/resctrl: Introduce interface to display "io_alloc" support | Included | Included | 48068e565045 (base kernel) | Exact SHA (ancestor of branch) |
| 305 | Bare Metal Support: MPAM | `9445c7059c1c` fs/resctrl: Add user interface to enable/disable io_alloc feature | Included | Included | 9445c7059c1c (base kernel) | Exact SHA (ancestor of branch) |
| 306 | Bare Metal Support: MPAM | `77b662326200` fs/resctrl: Introduce interface to display io_alloc CBMs | Included | Included | 77b662326200 (base kernel) | Exact SHA (ancestor of branch) |
| 307 | Bare Metal Support: MPAM | `af1242eeca50` fs/resctrl: Modify struct rdt_parse_data to pass mode and CLOSID | Included | Included | af1242eeca50 (base kernel) | Exact SHA (ancestor of branch) |
| 308 | Bare Metal Support: MPAM | `28fa2cce7a83` fs/resctrl: Introduce interface to modify io_alloc capacity bitmasks | Included | Included | 28fa2cce7a83 (base kernel) | Exact SHA (ancestor of branch) |
| 309 | Bare Metal Support: MPAM | `ac7de456a37f` fs/resctrl: Update bit_usage to reflect io_alloc | Included | Included | ac7de456a37f (base kernel) | Exact SHA (ancestor of branch) |
| 310 | Bare Metal Support: MPAM | `796e29b857ae` ACPI / PPTT: Add a helper to fill a cpumask from a processor container | Included | Included | 796e29b857ae (base kernel) | Exact SHA (ancestor of branch) |
| 311 | Bare Metal Support: MPAM | `eeec7845e966` ACPI / PPTT: Stop acpi_count_levels() expecting callers to clear levels | Included | Included | eeec7845e966 (base kernel) | Exact SHA (ancestor of branch) |
| 312 | Bare Metal Support: MPAM | `cfc085af8398` ACPI / PPTT: Add acpi_pptt_cache_v1_full to use pptt cache as one structure | Included | Included | cfc085af8398 (base kernel) | Exact SHA (ancestor of branch) |
| 313 | Bare Metal Support: MPAM | `41a7bb39fede` ACPI / PPTT: Find cache level by cache-id | Included | Included | 41a7bb39fede (base kernel) | Exact SHA (ancestor of branch) |
| 314 | Bare Metal Support: MPAM | `a39a723a6f1e` ACPI / PPTT: Add a helper to fill a cpumask from a cache_id | Included | Included | a39a723a6f1e (base kernel) | Exact SHA (ancestor of branch) |
| 315 | Bare Metal Support: MPAM | `d8bf01d80919` arm64: kconfig: Add Kconfig entry for MPAM | Included | Included | d8bf01d80919 (base kernel) | Exact SHA (ancestor of branch) |
| 316 | Bare Metal Support: MPAM | `f5915600cc4c` platform: Define platform_device_put cleanup handler | Included | Included | f5915600cc4c (base kernel) | Exact SHA (ancestor of branch) |
| 317 | Bare Metal Support: MPAM | `96f4a4d53e66` ACPI: Define acpi_put_table cleanup handler and acpi_get_table_pointer() helper | Included | Included | 96f4a4d53e66 (base kernel) | Exact SHA (ancestor of branch) |
| 318 | Bare Metal Support: MPAM | `115c5325beae` ACPI / MPAM: Parse the MPAM table | Included | Included | 115c5325beae (base kernel) | Exact SHA (ancestor of branch) |
| 319 | Bare Metal Support: MPAM | `f04046f2577a` arm_mpam: Add probe/remove for mpam msc driver and kbuild boiler plate | Included | Included | f04046f2577a (base kernel) | Exact SHA (ancestor of branch) |
| 320 | Bare Metal Support: MPAM | `01fb4b822472` arm_mpam: Add the class and component structures for firmware described ris | Included | Included | 01fb4b822472 (base kernel) | Exact SHA (ancestor of branch) |
| 321 | Bare Metal Support: MPAM | `aa64b9e11051` arm_mpam: Add MPAM MSC register layout definitions | Included | Included | aa64b9e11051 (base kernel) | Exact SHA (ancestor of branch) |
| 322 | Bare Metal Support: MPAM | `8f8d0ac1da78` arm_mpam: Add cpuhp callbacks to probe MSC hardware | Included | Included | 8f8d0ac1da78 (base kernel) | Exact SHA (ancestor of branch) |
| 323 | Bare Metal Support: MPAM | `bd221f9f82af` arm_mpam: Probe hardware to find the supported partid/pmg values | Included | Included | bd221f9f82af (base kernel) | Exact SHA (ancestor of branch) |
| 324 | Bare Metal Support: MPAM | `d02beb06ca2a` arm_mpam: Add helpers for managing the locking around the mon_sel registers | Included | Included | d02beb06ca2a (base kernel) | Exact SHA (ancestor of branch) |
| 325 | Bare Metal Support: MPAM | `8c90dc68a5de` arm_mpam: Probe the hardware features resctrl supports | Included | Included | 8c90dc68a5de (base kernel) | Exact SHA (ancestor of branch) |
| 326 | Bare Metal Support: MPAM | `c10ca83a7783` arm_mpam: Merge supported features during mpam_enable() into mpam_class | Included | Included | c10ca83a7783 (base kernel) | Exact SHA (ancestor of branch) |
| 327 | Bare Metal Support: MPAM | `f188a36ca241` arm_mpam: Reset MSC controls from cpuhp callbacks | Included | Included | f188a36ca241 (base kernel) | Exact SHA (ancestor of branch) |
| 328 | Bare Metal Support: MPAM | `475228d15dd6` arm_mpam: Add a helper to touch an MSC from any CPU | Included | Included | 475228d15dd6 (base kernel) | Exact SHA (ancestor of branch) |
| 329 | Bare Metal Support: MPAM | `3bd04fe7d807` arm_mpam: Extend reset logic to allow devices to be reset any time | Included | Included | 3bd04fe7d807 (base kernel) | Exact SHA (ancestor of branch) |
| 330 | Bare Metal Support: MPAM | `49aa621c4dca` arm_mpam: Register and enable IRQs | Included | Included | 49aa621c4dca (base kernel) | Exact SHA (ancestor of branch) |
| 331 | Bare Metal Support: MPAM | `3796f75aa795` arm_mpam: Use a static key to indicate when mpam is enabled | Included | Included | 3796f75aa795 (base kernel) | Exact SHA (ancestor of branch) |
| 332 | Bare Metal Support: MPAM | `09b89d2a72f3` arm_mpam: Allow configuration to be applied and restored during cpu online | Included | Included | 09b89d2a72f3 (base kernel) | Exact SHA (ancestor of branch) |
| 333 | Bare Metal Support: MPAM | `880df85d8673` arm_mpam: Probe and reset the rest of the features | Included | Included | 880df85d8673 (base kernel) | Exact SHA (ancestor of branch) |
| 334 | Bare Metal Support: MPAM | `c891bae66423` arm_mpam: Add helpers to allocate monitors | Included | Included | c891bae66423 (base kernel) | Exact SHA (ancestor of branch) |
| 335 | Bare Metal Support: MPAM | `823e7c3712c5` arm_mpam: Add mpam_msmon_read() to read monitor value | Included | Included | 823e7c3712c5 (base kernel) | Exact SHA (ancestor of branch) |
| 336 | Bare Metal Support: MPAM | `41e8a14950e1` arm_mpam: Track bandwidth counter state for power management | Included | Included | 41e8a14950e1 (base kernel) | Exact SHA (ancestor of branch) |
| 337 | Bare Metal Support: MPAM | `b35363793291` arm_mpam: Consider overflow in bandwidth counter state | Included | Included | b35363793291 (base kernel) | Exact SHA (ancestor of branch) |
| 338 | Bare Metal Support: MPAM | `fdc29a141d63` arm_mpam: Probe for long/lwd mbwu counters | Included | Included | fdc29a141d63 (base kernel) | Exact SHA (ancestor of branch) |
| 339 | Bare Metal Support: MPAM | `9e5afb7c3283` arm_mpam: Use long MBWU counters if supported | Included | Included | 9e5afb7c3283 (base kernel) | Exact SHA (ancestor of branch) |
| 340 | Bare Metal Support: MPAM | `201d96ca4c86` arm_mpam: Add helper to reset saved mbwu state | Included | Included | 201d96ca4c86 (base kernel) | Exact SHA (ancestor of branch) |
| 341 | Bare Metal Support: MPAM | `e3565d1fd4dc` arm_mpam: Add kunit test for bitmap reset | Included | Included | e3565d1fd4dc (base kernel) | Exact SHA (ancestor of branch) |
| 342 | Bare Metal Support: MPAM | `2557e0eafec1` arm_mpam: Add kunit tests for props_mismatch() | Included | Included | 2557e0eafec1 (base kernel) | Exact SHA (ancestor of branch) |
| 343 | Bare Metal Support: MPAM | `ce1e1421f8d8` MAINTAINERS: new entry for MPAM Driver | Included | Included | ce1e1421f8d8 (base kernel) | Exact SHA (ancestor of branch) |
| 344 | Bare Metal Support: MPAM | `b56651007fc0` cpumask: Add initialiser to use cleanup helpers | Included | Included | b56651007fc0 (base kernel) | Exact SHA (ancestor of branch) |
| 345 | Bare Metal Support: MPAM | `03eb578b3765` x86,fs/resctrl: Improve domain type checking | Included | Included | 03eb578b3765 (base kernel) | Exact SHA (ancestor of branch) |
| 346 | Bare Metal Support: MPAM | `0d6447623d78` x86/resctrl: Move L3 initialization into new helper function | Included | Included | 0d6447623d78 (base kernel) | Exact SHA (ancestor of branch) |
| 347 | Bare Metal Support: MPAM | `6396fc5351ea` x86/resctrl: Refactor domain_remove_cpu_mon() ready for new domain types | Included | Included | 6396fc5351ea (base kernel) | Exact SHA (ancestor of branch) |
| 348 | Bare Metal Support: MPAM | `c1b630573c8c` x86/resctrl: Clean up domain_remove_cpu_ctrl() | Included | Included | c1b630573c8c (base kernel) | Exact SHA (ancestor of branch) |
| 349 | Bare Metal Support: MPAM | `97fec06d35b2` x86,fs/resctrl: Refactor domain create/remove using struct rdt_domain_hdr | Included | Included | 97fec06d35b2 (base kernel) | Exact SHA (ancestor of branch) |
| 350 | Bare Metal Support: MPAM | `ad5c2ff75e0c` fs/resctrl: Split L3 dependent parts out of __mon_event_count() | Included | Included | ad5c2ff75e0c (base kernel) | Exact SHA (ancestor of branch) |
| 351 | Bare Metal Support: MPAM | `6b10cf7b6ea8` x86,fs/resctrl: Use struct rdt_domain_hdr when reading counters | Included | Included | 6b10cf7b6ea8 (base kernel) | Exact SHA (ancestor of branch) |
| 352 | Bare Metal Support: MPAM | `4bc3ef46ff41` x86,fs/resctrl: Rename struct rdt_mon_domain and rdt_hw_mon_domain | Included | Included | 4bc3ef46ff41 (base kernel) | Exact SHA (ancestor of branch) |
| 353 | Bare Metal Support: MPAM | `9c214d10c509` x86,fs/resctrl: Rename some L3 specific functions | Included | Included | 9c214d10c509 (base kernel) | Exact SHA (ancestor of branch) |
| 354 | Bare Metal Support: MPAM | `dd110880e80d` fs/resctrl: Make event details accessible to functions when reading events | Included | Included | dd110880e80d (base kernel) | Exact SHA (ancestor of branch) |
| 355 | Bare Metal Support: MPAM | `ab0308aee381` x86,fs/resctrl: Handle events that can be read from any CPU | Included | Included | ab0308aee381 (base kernel) | Exact SHA (ancestor of branch) |
| 356 | Bare Metal Support: MPAM | `e37c9a3dc9f9` x86,fs/resctrl: Support binary fixed point event counters | Included | Included | e37c9a3dc9f9 (base kernel) | Exact SHA (ancestor of branch) |
| 357 | Bare Metal Support: MPAM | `39208e73a40e` x86,fs/resctrl: Add an architectural hook called for first mount | Included | Included | 39208e73a40e (base kernel) | Exact SHA (ancestor of branch) |
| 358 | Bare Metal Support: MPAM | `2e53ad66686a` x86,fs/resctrl: Add and initialize a resource for package scope monitoring | Included | Included | 2e53ad66686a (base kernel) | Exact SHA (ancestor of branch) |
| 359 | Bare Metal Support: MPAM | `db64994d115e` fs/resctrl: Emphasize that L3 monitoring resource is required for summing domains | Included | Included | db64994d115e (base kernel) | Exact SHA (ancestor of branch) |
| 360 | Bare Metal Support: MPAM | `1fb2daa60de6` x86/resctrl: Discover hardware telemetry events | Included | Included | 1fb2daa60de6 (base kernel) | Exact SHA (ancestor of branch) |
| 361 | Bare Metal Support: MPAM | `8f6b6ad69b50` x86,fs/resctrl: Fill in details of events for performance and energy GUIDs | Included | Included | 8f6b6ad69b50 (base kernel) | Exact SHA (ancestor of branch) |
| 362 | Bare Metal Support: MPAM | `8ccb1f8fa6a3` x86,fs/resctrl: Add architectural event pointer | Included | Included | 8ccb1f8fa6a3 (base kernel) | Exact SHA (ancestor of branch) |
| 363 | Bare Metal Support: MPAM | `7e6df9614546` x86/resctrl: Find and enable usable telemetry events | Included | Included | 7e6df9614546 (base kernel) | Exact SHA (ancestor of branch) |
| 364 | Bare Metal Support: MPAM | `51541f6ca771` x86/resctrl: Read telemetry events | Included | Included | 51541f6ca771 (base kernel) | Exact SHA (ancestor of branch) |
| 365 | Bare Metal Support: MPAM | `0ec1db4cac82` fs/resctrl: Refactor mkdir_mondata_subdir() | Included | Included | 0ec1db4cac82 (base kernel) | Exact SHA (ancestor of branch) |
| 366 | Bare Metal Support: MPAM | `93d9fd899951` fs/resctrl: Refactor rmdir_mondata_subdir_allrdtgrp() | Included | Included | 93d9fd899951 (base kernel) | Exact SHA (ancestor of branch) |
| 367 | Bare Metal Support: MPAM | `f4e0cd80d3e7` x86,fs/resctrl: Handle domain creation/deletion for RDT_RESOURCE_PERF_PKG | Included | Included | f4e0cd80d3e7 (base kernel) | Exact SHA (ancestor of branch) |
| 368 | Bare Metal Support: MPAM | `842e7f97d71a` x86/resctrl: Add energy/perf choices to rdt boot option | Included | Included | 842e7f97d71a (base kernel) | Exact SHA (ancestor of branch) |
| 369 | Bare Metal Support: MPAM | `67640e333b98` x86/resctrl: Handle number of RMIDs supported by RDT_RESOURCE_PERF_PKG | Included | Included | 67640e333b98 (base kernel) | Exact SHA (ancestor of branch) |
| 370 | Bare Metal Support: MPAM | `ee7f6af79f09` fs/resctrl: Move allocation/free of closid_num_dirty_rmid[] | Included | Included | ee7f6af79f09 (base kernel) | Exact SHA (ancestor of branch) |
| 371 | Bare Metal Support: MPAM | `0ecc988b0232` x86,fs/resctrl: Compute number of RMIDs as minimum across resources | Included | Included | 0ecc988b0232 (base kernel) | Exact SHA (ancestor of branch) |
| 372 | Bare Metal Support: MPAM | `d0891647fbc6` fs/resctrl: Move RMID initialization to first mount | Included | Included | d0891647fbc6 (base kernel) | Exact SHA (ancestor of branch) |
| 373 | Bare Metal Support: MPAM | `4bbfc90122e9` x86/resctrl: Enable RDT_RESOURCE_PERF_PKG | Included | Included | 4bbfc90122e9 (base kernel) | Exact SHA (ancestor of branch) |
| 374 | Bare Metal Support: MPAM | `a8848c4b43ad` x86,fs/resctrl: Update documentation for telemetry events | Included | Included | a8848c4b43ad (base kernel) | Exact SHA (ancestor of branch) |
| 375 | Bare Metal Support: MPAM | `f91e913355f4` arm_mpam: Ensure in_reset_state is false after applying configuration | Included | Included | 46e3de066a20 (1028.29) | Subject + diff match |
| 376 | Bare Metal Support: MPAM | `a1cb6577f575` arm_mpam: Reset when feature configuration bit unset | Included | Included | 30fecaab30bb (1028.29) | Subject + diff match |
| 377 | Bare Metal Support: MPAM | `29fa1be82b83` arm64/sysreg: Add MPAMSM_EL1 register | Included | Included | 85bc7362b765 (1028.29) | Subject + diff match |
| 378 | Bare Metal Support: MPAM | `eda1cd1f9d29` KVM: arm64: Preserve host MPAM configuration when changing traps | Included | Included | dbeb383ef4c3 (1028.29) | Subject + diff match |
| 379 | Bare Metal Support: MPAM | `2e7c684bdb50` KVM: arm64: Make MPAMSM_EL1 accesses UNDEF | Included | Included | 9f5b614b0df3 (1028.29) | Subject + diff match |
| 380 | Bare Metal Support: MPAM | `8e06d04ff1cf` arm64: mpam: Context switch the MPAM registers | Included | Included | f9ba6ca5f230 (1028.29) | Subject + diff match |
| 381 | Bare Metal Support: MPAM | `87b78a5d70e8` arm64: mpam: Re-initialise MPAM regs when CPU comes online | Included | Included | 15a2e9c79974 (1028.29) | Subject + diff match |
| 382 | Bare Metal Support: MPAM | `c544f00a4732` arm64: mpam: Drop the CONFIG_EXPERT restriction | Included | Included | 12c48c33c9b6 (1028.29) | Subject + diff match |
| 383 | Bare Metal Support: MPAM | `831a7f16728c` arm64: mpam: Advertise the CPUs MPAM limits to the driver | Included | Included | 11e2b2c974b0 (1028.29) | Subject + diff match |
| 384 | Bare Metal Support: MPAM | `735dad999905` arm64: mpam: Add cpu_pm notifier to restore MPAM sysregs | Included | Included | 32affe3f02f3 (1028.29) | Subject + diff match |
| 385 | Bare Metal Support: MPAM | `37fe0f984d9c` arm64: mpam: Initialise and context switch the MPAMSM_EL1 register | Included | Included | ba322b6466fa (1028.29) | Subject + diff match |
| 386 | Bare Metal Support: MPAM | `2cf9ca3fae38` arm64: mpam: Add helpers to change a task or cpu's MPAM PARTID/PMG values | Included | Included | 1fa1ba5b2baf (1028.29) | Subject + diff match |
| 387 | Bare Metal Support: MPAM | `67faed4ccb4f` KVM: arm64: Force guest EL1 to use user-space's partid configuration | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 388 | Bare Metal Support: MPAM | `09e61daf8e96` arm_mpam: resctrl: Add boilerplate cpuhp and domain allocation | Included | Included | 1b3f4df98791 (1028.29) | Subject + diff match |
| 389 | Bare Metal Support: MPAM | `52a4edb16121` arm_mpam: resctrl: Pick the caches we will use as resctrl resources | Included | Included | 288f6b4355cd (1028.29) | Subject + diff match |
| 390 | Bare Metal Support: MPAM | `370d166d878d` arm_mpam: resctrl: Implement resctrl_arch_reset_all_ctrls() | Included | Included | ee1d7f4f9692 (1028.29) | Subject + diff match |
| 391 | Bare Metal Support: MPAM | `02cc66168788` arm_mpam: resctrl: Add resctrl_arch_get_config() | Included | Included | 48fa45c613ab (1028.29) | Subject + diff match |
| 392 | Bare Metal Support: MPAM | `9cd2b522be2c` arm_mpam: resctrl: Implement helpers to update configuration | Included | Included | 220c7cb7e829 (1028.29) | Subject + diff match |
| 393 | Bare Metal Support: MPAM | `9d2e1a99fae5` arm_mpam: resctrl: Add plumbing against arm64 task and cpu hooks | Included | Included | e63102f09f3a (1028.29) | Subject + diff match |
| 394 | Bare Metal Support: MPAM | `6789fb99282c` arm_mpam: resctrl: Add CDP emulation | Included | Included | 4867103e2d7d (1028.29) | Subject + diff match |
| 395 | Bare Metal Support: MPAM | `01a0021f6c39` arm_mpam: resctrl: Hide CDP emulation behind CONFIG_EXPERT | Included | Included | 208068fd2372 (1028.29) | Subject + diff match |
| 396 | Bare Metal Support: MPAM | `80d147d29313` arm_mpam: resctrl: Convert to/from MPAMs fixed-point formats | Included | Included | 540b143e0ef9 (1028.29) | Subject + diff match |
| 397 | Bare Metal Support: MPAM | `3e9b35823aab` arm_mpam: resctrl: Add rmid index helpers | Included | Included | b49984ff05b2 (1028.29) | Subject + diff match |
| 398 | Bare Metal Support: MPAM | `1c1e2968a860` arm_mpam: resctrl: Wait for cacheinfo to be ready | Included | Included | 0558643d9931 (1028.29) | Subject + diff match |
| 399 | Bare Metal Support: MPAM | `36528c7681b8` arm_mpam: resctrl: Add support for 'MB' resource | Included | Included | 622bf533bf0a (1028.29) | Subject + diff match |
| 400 | Bare Metal Support: MPAM | `5dc8f73eaa5d` arm_mpam: resctrl: Add kunit test for control format conversions | Included | Included | 74014663c76a (1028.29) | Subject + diff match |
| 401 | Bare Metal Support: MPAM | `264c285999fc` arm_mpam: resctrl: Add monitor initialisation and domain boilerplate | Included | Included | 3b4fb2983f3d (1028.29) | Subject + diff match |
| 402 | Bare Metal Support: MPAM | `1458c4f05335` arm_mpam: resctrl: Add support for csu counters | Included | Included | c31eece8e883 (1028.29) | Subject + diff match |
| 403 | Bare Metal Support: MPAM | `2a3c79c61539` arm_mpam: resctrl: Allow resctrl to allocate monitors | Included | Included | 3c2db5a83062 (1028.29) | Subject + diff match |
| 404 | Bare Metal Support: MPAM | `fb56b29932ca` arm_mpam: resctrl: Add resctrl_arch_rmid_read() | Included | Included | 0d91d19eadfb (1028.29) | Subject + diff match |
| 405 | Bare Metal Support: MPAM | `49b04e401825` arm_mpam: resctrl: Update the rmid reallocation limit | Included | Included | e7b552a6859f (1028.29) | Subject + diff match |
| 406 | Bare Metal Support: MPAM | `efc775eadce2` arm_mpam: resctrl: Add empty definitions for assorted resctrl functions | Included | Included | 853f1cc5a7d1 (1028.29) | Subject + diff match |
| 407 | Bare Metal Support: MPAM | `4aab135bda16` arm64: mpam: Select ARCH_HAS_CPU_RESCTRL | Included | Included | 7765f635cbb2 (1028.29) | Subject + diff match |
| 408 | Bare Metal Support: MPAM | `fb481ec08699` arm_mpam: resctrl: Call resctrl_init() on platforms that can support resctrl | Included | Included | d216b7a16cdc (1028.29) | Subject + diff match |
| 409 | Bare Metal Support: MPAM | `fa7745218c98` arm_mpam: Add quirk framework | Included | Included | b55bb4ce1fd4 (1028.29) | Subject + diff match |
| 410 | Bare Metal Support: MPAM | `70e81fbedc65` arm_mpam: Add workaround for T241-MPAM-1 | Included | Included | ed1493129ca6 (1028.29) | Subject + diff match |
| 411 | Bare Metal Support: MPAM | `a7efe23ed6dd` arm_mpam: Add workaround for T241-MPAM-4 | Included | Included | 570430798574 (1028.29) | Subject + diff match |
| 412 | Bare Metal Support: MPAM | `dc48eb1ff27c` arm_mpam: Add workaround for T241-MPAM-6 | Included | Included | c1c40ed7b345 (1028.29) | Subject + diff match |
| 413 | Bare Metal Support: MPAM | `aeb8595a5f8b` arm_mpam: Quirk CMN-650's CSU NRDY behaviour | Included | Included | 85c4502e4674 (1028.29) | Subject + diff match |
| 414 | Bare Metal Support: MPAM | `4ce0a2ccc035` arm64: mpam: Add initial MPAM documentation | Included | Included | f745f9d86469 (1028.29) | Subject + diff match |
| 415 | Bare Metal Support: MPAM | `021118ce5ea9` arm_mpam: Fix MPAMCFG_MBW_PBM register setting | Included | Included | 66ec0a7d6d8e (1028.29) | Subject + diff match |

**Grace bare metal (addendum)** (`grace-baremetal-addendum.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 416 | Bare Metal Support: Fixes | `e571152a6b47` NVIDIA: SAUCE: spi: tegra210-quad: don't overwrite refreshed status with lost-IRQ snapshot | Included | Included | 4ae0f24a9ffc (1028.29) | Subject + diff match |

**Grace I/O virtualization** (`grace-iov.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 417 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `e686c32590f4` dax/kmem: Fix leak of memory-hotplug resources | Included | Included | e686c32590f4 (base kernel) | Exact SHA (ancestor of branch) |
| 418 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `38b14e2e3de9` arm64/smmu: use TLBI ASID when invalidating entire range | Included | Included | 38b14e2e3de9 (base kernel) | Exact SHA (ancestor of branch) |
| 419 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `57b037dbbadc` mmu_notifiers: fixup comment in mmu_interval_read_begin() | Included | Included | 57b037dbbadc (base kernel) | Exact SHA (ancestor of branch) |
| 420 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `6bbd42e2df8f` mmu_notifiers: call invalidate_range() when invalidating TLBs | Included | Included | 6bbd42e2df8f (base kernel) | Exact SHA (ancestor of branch) |
| 421 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `ec8832d007cb` mmu_notifiers: don't invalidate secondary TLBs as part of mmu_notifier_invalidate_range_end() | Included | Included | ec8832d007cb (base kernel) | Exact SHA (ancestor of branch) |
| 422 | Guest Kernel I/O Virtualization: General Fixes and Enablement | `1af5a8109904` mmu_notifiers: rename invalidate_range notifier | Included | Included | 1af5a8109904 (base kernel) | Exact SHA (ancestor of branch) |
| 423 | Host Kernel I/O Virtualization: GPU Passthrough | `4de676d494cd` vfio/pci: rename and export do_io_rw() | Included | Included | 4de676d494cd (base kernel) | Exact SHA (ancestor of branch) |
| 424 | Host Kernel I/O Virtualization: GPU Passthrough | `30e920e1debb` vfio/pci: rename and export range_intersect_range | Included | Included | 30e920e1debb (base kernel) | Exact SHA (ancestor of branch) |
| 425 | Host Kernel I/O Virtualization: GPU Passthrough | `701ab935859f` vfio/nvgrace-gpu: Add vfio pci variant module for grace hopper | Included | Included | 701ab935859f (base kernel) | Exact SHA (ancestor of branch) |
| 426 | Host Kernel I/O Virtualization: GPU Passthrough | `c034ec84e879` KVM: arm64: Introduce new flag for non-cacheable IO memory | Included | Included | c034ec84e879 (base kernel) | Exact SHA (ancestor of branch) |
| 427 | Host Kernel I/O Virtualization: GPU Passthrough | `5c656fcdd6c6` mm: Introduce new flag to indicate wc safe | Included | Included | 5c656fcdd6c6 (base kernel) | Exact SHA (ancestor of branch) |
| 428 | Host Kernel I/O Virtualization: GPU Passthrough | `8c47ce3e1d2c` KVM: arm64: Set io memory s2 pte as normalnc for vfio pci device | Included | Included | 8c47ce3e1d2c (base kernel) | Exact SHA (ancestor of branch) |
| 429 | Host Kernel I/O Virtualization: GPU Passthrough | `a39d3a966a09` vfio: Convey kvm that the vfio-pci device is wc safe | Included | Included | a39d3a966a09 (base kernel) | Exact SHA (ancestor of branch) |
| 430 | Host Kernel I/O Virtualization: GPU Passthrough | `81617c17bf58` vfio/nvgrace-gpu: Convey kvm to map device memory region as noncached | Included | Included | 81617c17bf58 (base kernel) | Exact SHA (ancestor of branch) |
| 431 | Host Kernel I/O Virtualization: GPU Passthrough | `12cd88a9116a` vfio/nvgrace-gpu: Add a new GH200 SKU to the devid table | Included | Included | 12cd88a9116a (base kernel) | Exact SHA (ancestor of branch) |
| 432 | Host Kernel I/O Virtualization: GPU Passthrough | `bd53764a60ad` vfio/nvgrace-gpu: Read dvsec register to determine need for uncached resmem | Included | Included | bd53764a60ad (base kernel) | Exact SHA (ancestor of branch) |
| 433 | Host Kernel I/O Virtualization: GPU Passthrough | `6a9eb2d125ba` vfio/nvgrace-gpu: Expose the blackwell device PF BAR1 to the VM | Included | Included | 6a9eb2d125ba (base kernel) | Exact SHA (ancestor of branch) |
| 434 | Host Kernel I/O Virtualization: GPU Passthrough | `d85f69d520e6` vfio/nvgrace-gpu: Check the HBM training and C2C link status | Included | Included | d85f69d520e6 (base kernel) | Exact SHA (ancestor of branch) |
| 435 | Host Kernel I/O Virtualization: GPU Passthrough | `2bb447540e71` vfio/nvgrace-gpu: Add GB200 SKU to the devid table | Included | Included | 2bb447540e71 (base kernel) | Exact SHA (ancestor of branch) |
| 436 | Host Kernel I/O Virtualization: GPU Passthrough | `8cc9dc1ae4fb` KVM: arm64: Rename the device variable to s2_force_noncacheable | Included | Included | 8cc9dc1ae4fb (base kernel) | Exact SHA (ancestor of branch) |
| 437 | Host Kernel I/O Virtualization: GPU Passthrough | `216887f79d98` KVM: arm64: Assume non-PFNMAP/MIXEDMAP VMAs can be mapped cacheable | Included | Included | 216887f79d98 (base kernel) | Exact SHA (ancestor of branch) |
| 438 | Host Kernel I/O Virtualization: GPU Passthrough | `2a8dfab26677` KVM: arm64: Block cacheable PFNMAP mapping | Included | Included | 2a8dfab26677 (base kernel) | Exact SHA (ancestor of branch) |
| 439 | Host Kernel I/O Virtualization: GPU Passthrough | `0c67288e0c8b` KVM: arm64: Allow cacheable stage 2 mapping using VMA flags | Included | Included | 0c67288e0c8b (base kernel) | Exact SHA (ancestor of branch) |
| 440 | Host Kernel I/O Virtualization: GPU Passthrough | `f55ce5a6cd33` KVM: arm64: Expose new KVM cap for cacheable PFNMAP | Included | Included | f55ce5a6cd33 (base kernel) | Exact SHA (ancestor of branch) |
| 441 | Host Kernel I/O Virtualization: GPU Passthrough | `407aa63018d1` vfio/nvgrace-gpu: Add GB300 SKU to the devid table | Included | Included | 407aa63018d1 (base kernel) | Exact SHA (ancestor of branch) |
| 442 | Host Kernel I/O Virtualization: GPU Passthrough | `ad9c62bd8946` KVM: arm64: VM exit to userspace to handle SEA | Included | Included | ad9c62bd8946 (base kernel) | Exact SHA (ancestor of branch) |
| 443 | Host Kernel I/O Virtualization: GPU Passthrough | `feee9ef7ac16` KVM: selftests: Test for KVM_EXIT_ARM_SEA | Included | Included | feee9ef7ac16 (base kernel) | Exact SHA (ancestor of branch) |
| 444 | Host Kernel I/O Virtualization: GPU Passthrough | `4debb5e8952e` Documentation: kvm: new UAPI for handling SEA | Included | Included | 4debb5e8952e (base kernel) | Exact SHA (ancestor of branch) |
| 445 | Host Kernel I/O Virtualization: GPU Passthrough | `30d0a1291046` mm: change ghes code to allow poison of non-struct pfn | Included | Included | 30d0a1291046 (base kernel) | Exact SHA (ancestor of branch) |
| 446 | Host Kernel I/O Virtualization: GPU Passthrough | `2ec41967189c` mm: handle poisoning of pfn without struct pages | Included | Included | 2ec41967189c (base kernel) | Exact SHA (ancestor of branch) |
| 447 | Host Kernel I/O Virtualization: GPU Passthrough | `9b92bc7554b5` vfio: refactor vfio_pci_mmap_huge_fault function | Included | Included | 9b92bc7554b5 (base kernel) | Exact SHA (ancestor of branch) |
| 448 | Host Kernel I/O Virtualization: GPU Passthrough | `9db65489b872` vfio/nvgrace-gpu: Add support for huge pfnmap | Included | Included | 9db65489b872 (base kernel) | Exact SHA (ancestor of branch) |
| 449 | Host Kernel I/O Virtualization: GPU Passthrough | `7f5764e179c6` vfio: use vfio_pci_core_setup_barmap to map bar in mmap | Included | Included | 7f5764e179c6 (base kernel) | Exact SHA (ancestor of branch) |
| 450 | Host Kernel I/O Virtualization: GPU Passthrough | `7d055071d73b` vfio/nvgrace-gpu: split the code to wait for GPU ready | Included | Included | 7d055071d73b (base kernel) | Exact SHA (ancestor of branch) |
| 451 | Host Kernel I/O Virtualization: GPU Passthrough | `dfe765499abf` vfio/nvgrace-gpu: Inform devmem unmapped after reset | Included | Included | dfe765499abf (base kernel) | Exact SHA (ancestor of branch) |
| 452 | Host Kernel I/O Virtualization: GPU Passthrough | `a23b10608d42` vfio/nvgrace-gpu: wait for the GPU mem to be ready | Included | Included | a23b10608d42 (base kernel) | Exact SHA (ancestor of branch) |
| 453 | Host Kernel I/O Virtualization: GPU Passthrough | `e6dbcb7c0e7b` mm: fixup pfnmap memory failure handling to use pgoff | Included | Included | e6dbcb7c0e7b (base kernel) | Exact SHA (ancestor of branch) |
| 454 | Host Kernel I/O Virtualization: GPU Passthrough | `e5f19b619fa0` vfio/nvgrace-gpu: register device memory for poison handling | Included | Included | e5f19b619fa0 (base kernel) | Exact SHA (ancestor of branch) |
| 455 | Host Kernel I/O Virtualization: GPU Passthrough | `205e6d17cdf5` mm: add stubs for PFNMAP memory failure registration functions | Included | Included | 205e6d17cdf5 (base kernel) | Exact SHA (ancestor of branch) |
| 456 | Guest Kernel I/O Virtualization: Core SMMU | `678d79b98028` iommu/arm-smmu-v3: Convert to domain_alloc_sva() | Included | Included | 678d79b98028 (base kernel) | Exact SHA (ancestor of branch) |
| 457 | Guest Kernel I/O Virtualization: Core SMMU | `85f2fb6ef413` iommu/arm-smmu-v3: Start building a generic PASID layer | Included | Included | 85f2fb6ef413 (base kernel) | Exact SHA (ancestor of branch) |
| 458 | Guest Kernel I/O Virtualization: Core SMMU | `ad10dce61303` iommu/arm-smmu-v3: Make smmu_domain->devices into an allocated list | Included | Included | ad10dce61303 (base kernel) | Exact SHA (ancestor of branch) |
| 459 | Guest Kernel I/O Virtualization: Core SMMU | `7497f4211f4f` iommu/arm-smmu-v3: Make changing domains be hitless for ATS | Included | Included | 7497f4211f4f (base kernel) | Exact SHA (ancestor of branch) |
| 460 | Guest Kernel I/O Virtualization: Core SMMU | `64efb3def3a5` iommu/arm-smmu-v3: Add ssid to struct arm_smmu_master_domain | Included | Included | 64efb3def3a5 (base kernel) | Exact SHA (ancestor of branch) |
| 461 | Guest Kernel I/O Virtualization: Core SMMU | `be7c90de39fd` iommu/arm-smmu-v3: Do not use master->sva_enable to restrict attaches | Included | Included | be7c90de39fd (base kernel) | Exact SHA (ancestor of branch) |
| 462 | Guest Kernel I/O Virtualization: Core SMMU | `1d5f34f0002f` iommu/arm-smmu-v3: Thread SSID through the arm_smmu_attach_*() interface | Included | Included | 1d5f34f0002f (base kernel) | Exact SHA (ancestor of branch) |
| 463 | Guest Kernel I/O Virtualization: Core SMMU | `d7b2d2ba1b84` iommu/arm-smmu-v3: Make SVA allocate a normal arm_smmu_domain | Included | Included | d7b2d2ba1b84 (base kernel) | Exact SHA (ancestor of branch) |
| 464 | Guest Kernel I/O Virtualization: Core SMMU | `49db2ed23c52` iommu/arm-smmu-v3: Keep track of arm_smmu_master_domain for SVA | Included | Included | 49db2ed23c52 (base kernel) | Exact SHA (ancestor of branch) |
| 465 | Guest Kernel I/O Virtualization: Core SMMU | `d38c28dbefee` iommu/arm-smmu-v3: Put the SVA mmu notifier in the smmu_domain | Included | Included | d38c28dbefee (base kernel) | Exact SHA (ancestor of branch) |
| 466 | Guest Kernel I/O Virtualization: Core SMMU | `ce26ea9e6e12` iommu/arm-smmu-v3: Allow IDENTITY/BLOCKED to be set while PASID is used | Included | Included | ce26ea9e6e12 (base kernel) | Exact SHA (ancestor of branch) |
| 467 | Guest Kernel I/O Virtualization: Core SMMU | `3b5302cbb06a` iommu/arm-smmu-v3: Test the STE S1DSS functionality | Included | Included | 3b5302cbb06a (base kernel) | Exact SHA (ancestor of branch) |
| 468 | Guest Kernel I/O Virtualization: Core SMMU | `8ee9175c2582` iommu/arm-smmu-v3: Allow a PASID to be set when RID is IDENTITY/BLOCKED | Included | Included | 8ee9175c2582 (base kernel) | Exact SHA (ancestor of branch) |
| 469 | Guest Kernel I/O Virtualization: Core SMMU | `f3b273b7c7e4` iommu/arm-smmu-v3: Allow setting a S1 domain to a PASID | Included | Included | f3b273b7c7e4 (base kernel) | Exact SHA (ancestor of branch) |
| 470 | Guest Kernel I/O Virtualization: Core SMMU | `9b640ae7fbba` iommu/arm-smmuv3: Update comments about ATS and bypass | Included | Included | 9b640ae7fbba (base kernel) | Exact SHA (ancestor of branch) |
| 471 | Guest Kernel I/O Virtualization: Core SMMU | `f7edb07ad7c6` Fix mmu notifiers for range-based invalidates | Included | Included | f7edb07ad7c6 (base kernel) | Exact SHA (ancestor of branch) |
| 472 | Guest Kernel I/O Virtualization: Core SMMU | `767e22001dfc` iommu/tegra241-cmdqv: Fix warnings due to dmam_free_coherent() | Included | Included | 767e22001dfc (base kernel) | Exact SHA (ancestor of branch) |
| 473 | Guest Kernel I/O Virtualization: Core SMMU | `685ca577b408` iommu/arm-smmu-v3: Fix smmu_domain->nr_ats_masters decrement | Included | Included | 685ca577b408 (base kernel) | Exact SHA (ancestor of branch) |
| 474 | Host Kernel I/O Virtualization: Core SMMU | `95d4782c34a6` iommu/arm-smmu-v3: Fix size calculation in arm_smmu_mm_invalidate_range() | Included | Included | 95d4782c34a6 (base kernel) | Exact SHA (ancestor of branch) |
| 475 | Host Kernel I/O Virtualization: Core SMMU | `6043257b1de0` iommu: Introduce the domain op enforce_cache_coherency() | Included | Included | 6043257b1de0 (base kernel) | Exact SHA (ancestor of branch) |
| 476 | Host Kernel I/O Virtualization: Core SMMU | `71cfafda9c9b` vfio: Move the Intel no-snoop control off of IOMMU_CACHE | Included | Included | 71cfafda9c9b (base kernel) | Exact SHA (ancestor of branch) |
| 477 | Host Kernel I/O Virtualization: Core SMMU | `f78dc1dad829` iommu: Redefine IOMMU_CAP_CACHE_COHERENCY as the cap flag for IOMMU_CACHE | Included | Included | f78dc1dad829 (base kernel) | Exact SHA (ancestor of branch) |
| 478 | Host Kernel I/O Virtualization: Core SMMU | `e8ae0e140c05` vfio: Require that devices support DMA cache coherence | Included | Included | e8ae0e140c05 (base kernel) | Exact SHA (ancestor of branch) |
| 479 | Host Kernel I/O Virtualization: Core SMMU | `1ea2a07a532b` iommu: Add DMA ownership management interfaces | Included | Included | 1ea2a07a532b (base kernel) | Exact SHA (ancestor of branch) |
| 480 | Host Kernel I/O Virtualization: Core SMMU | `25f3bcfc54bc` driver core: Add dma_cleanup callback in bus_type | Included | Included | 25f3bcfc54bc (base kernel) | Exact SHA (ancestor of branch) |
| 481 | Host Kernel I/O Virtualization: Core SMMU | `4a6d9dd564d0` amba: Stop sharing platform_dma_configure() | Included | Included | 4a6d9dd564d0 (base kernel) | Exact SHA (ancestor of branch) |
| 482 | Host Kernel I/O Virtualization: Core SMMU | `512881eacfa7` bus: platform,amba,fsl-mc,PCI: Add device DMA ownership management | Included | Included | 512881eacfa7 (base kernel) | Exact SHA (ancestor of branch) |
| 483 | Host Kernel I/O Virtualization: Core SMMU | `18c7a349d072` PCI: pci_stub: Set driver_managed_dma | Included | Included | 18c7a349d072 (base kernel) | Exact SHA (ancestor of branch) |
| 484 | Host Kernel I/O Virtualization: Core SMMU | `c7d469849747` PCI: portdrv: Set driver_managed_dma | Included | Included | c7d469849747 (base kernel) | Exact SHA (ancestor of branch) |
| 485 | Host Kernel I/O Virtualization: Core SMMU | `70693f470848` vfio: Set DMA ownership for VFIO devices | Included | Included | 70693f470848 (base kernel) | Exact SHA (ancestor of branch) |
| 486 | Host Kernel I/O Virtualization: Core SMMU | `31076af0cb00` vfio: Remove use of vfio_group_viable() | Included | Included | 31076af0cb00 (base kernel) | Exact SHA (ancestor of branch) |
| 487 | Host Kernel I/O Virtualization: Core SMMU | `93219ea94388` vfio: Delete the unbound_list | Included | Included | 93219ea94388 (base kernel) | Exact SHA (ancestor of branch) |
| 488 | Host Kernel I/O Virtualization: Core SMMU | `3b86f317c9c7` vfio: Remove iommu group notifier | Included | Included | 3b86f317c9c7 (base kernel) | Exact SHA (ancestor of branch) |
| 489 | Host Kernel I/O Virtualization: Core SMMU | `a5f1bd1afacd` iommu: Remove iommu group changes notifier | Included | Included | a5f1bd1afacd (base kernel) | Exact SHA (ancestor of branch) |
| 490 | Host Kernel I/O Virtualization: Core SMMU | `dc15f82f5329` vfio: Delete container_q | Included | Included | dc15f82f5329 (base kernel) | Exact SHA (ancestor of branch) |
| 491 | Host Kernel I/O Virtualization: Core SMMU | `09ea48efffa3` vfio: Make vfio_(un)register_notifier accept a vfio_device | Included | Included | 09ea48efffa3 (base kernel) | Exact SHA (ancestor of branch) |
| 492 | Host Kernel I/O Virtualization: Core SMMU | `0a58795647cd` vfio/ccw: Remove mdev from struct channel_program | Included | Included | 0a58795647cd (base kernel) | Exact SHA (ancestor of branch) |
| 493 | Host Kernel I/O Virtualization: Core SMMU | `8e432bb015b6` vfio/mdev: Pass in a struct vfio_device * to vfio_pin/unpin_pages() | Included | Included | 8e432bb015b6 (base kernel) | Exact SHA (ancestor of branch) |
| 494 | Host Kernel I/O Virtualization: Core SMMU | `c6250ffbacc5` vfio/mdev: Pass in a struct vfio_device * to vfio_dma_rw() | Included | Included | c6250ffbacc5 (base kernel) | Exact SHA (ancestor of branch) |
| 495 | Host Kernel I/O Virtualization: Core SMMU | `5eb20a78c032` drm/i915/gvt: Change from vfio_group_(un)pin_pages to vfio_(un)pin_pages | Included | Included | 5eb20a78c032 (base kernel) | Exact SHA (ancestor of branch) |
| 496 | Host Kernel I/O Virtualization: Core SMMU | `231657b34504` vfio: Remove dead code | Included | Included | 231657b34504 (base kernel) | Exact SHA (ancestor of branch) |
| 497 | Host Kernel I/O Virtualization: Core SMMU | `eadd86f835c6` vfio: Remove calls to vfio_group_add_container_user() | Included | Included | eadd86f835c6 (base kernel) | Exact SHA (ancestor of branch) |
| 498 | Host Kernel I/O Virtualization: Core SMMU | `73b0565f19a8` kvm/vfio: Move KVM_DEV_VFIO_GROUP_* ioctls into functions | Included | Included | 73b0565f19a8 (base kernel) | Exact SHA (ancestor of branch) |
| 499 | Host Kernel I/O Virtualization: Core SMMU | `d55d9e7a4572` kvm/vfio: Store the struct file in the kvm_vfio_group | Included | Included | d55d9e7a4572 (base kernel) | Exact SHA (ancestor of branch) |
| 500 | Host Kernel I/O Virtualization: Core SMMU | `50d63b5bbfd1` vfio: Change vfio_external_user_iommu_id() to vfio_file_iommu_group() | Included | Included | 50d63b5bbfd1 (base kernel) | Exact SHA (ancestor of branch) |
| 501 | Host Kernel I/O Virtualization: Core SMMU | `c38ff5b0c373` vfio: Remove vfio_external_group_match_file() | Included | Included | c38ff5b0c373 (base kernel) | Exact SHA (ancestor of branch) |
| 502 | Host Kernel I/O Virtualization: Core SMMU | `a905ad043f32` vfio: Change vfio_external_check_extension() to vfio_file_enforced_coherent() | Included | Included | a905ad043f32 (base kernel) | Exact SHA (ancestor of branch) |
| 503 | Host Kernel I/O Virtualization: Core SMMU | `ba70a89f3c2a` vfio: Change vfio_group_set_kvm() to vfio_file_set_kvm() | Included | Included | ba70a89f3c2a (base kernel) | Exact SHA (ancestor of branch) |
| 504 | Host Kernel I/O Virtualization: Core SMMU | `3e5449d5f954` kvm/vfio: Remove vfio_group from kvm | Included | Included | 3e5449d5f954 (base kernel) | Exact SHA (ancestor of branch) |
| 505 | Host Kernel I/O Virtualization: Core SMMU | `6a985ae80bef` vfio/pci: Use the struct file as the handle not the vfio_group | Included | Included | 6a985ae80bef (base kernel) | Exact SHA (ancestor of branch) |
| 506 | Host Kernel I/O Virtualization: Core SMMU | `be8d3adae65c` vfio: Add missing locking for struct vfio_group::kvm | Included | Included | be8d3adae65c (base kernel) | Exact SHA (ancestor of branch) |
| 507 | Host Kernel I/O Virtualization: Core SMMU | `c6f4860ef938` vfio: Change struct vfio_group::opened from an atomic to bool | Included | Included | c6f4860ef938 (base kernel) | Exact SHA (ancestor of branch) |
| 508 | Host Kernel I/O Virtualization: Core SMMU | `805bb6c1bd90` vfio: Split up vfio_group_get_device_fd() | Included | Included | 805bb6c1bd90 (base kernel) | Exact SHA (ancestor of branch) |
| 509 | Host Kernel I/O Virtualization: Core SMMU | `e0e29bdb594a` vfio: Fully lock struct vfio_group::container | Included | Included | e0e29bdb594a (base kernel) | Exact SHA (ancestor of branch) |
| 510 | Host Kernel I/O Virtualization: Core SMMU | `b76c0eed7486` vfio: Simplify the life cycle of the group FD | Included | Included | b76c0eed7486 (base kernel) | Exact SHA (ancestor of branch) |
| 511 | Host Kernel I/O Virtualization: Core SMMU | `3ca5470878eb` vfio: Change struct vfio_group::container_users to a non-atomic int | Included | Included | 3ca5470878eb (base kernel) | Exact SHA (ancestor of branch) |
| 512 | Host Kernel I/O Virtualization: Core SMMU | `ce4b4657ff18` vfio: Replace the DMA unmapping notifier with a callback | Included | Included | ce4b4657ff18 (base kernel) | Exact SHA (ancestor of branch) |
| 513 | Host Kernel I/O Virtualization: Core SMMU | `8cfc5b60751b` vfio: Replace the iommu notifier with a device list | Included | Included | 8cfc5b60751b (base kernel) | Exact SHA (ancestor of branch) |
| 514 | Host Kernel I/O Virtualization: Core SMMU | `e8f90717ed3b` vfio: Make vfio_unpin_pages() return void | Included | Included | e8f90717ed3b (base kernel) | Exact SHA (ancestor of branch) |
| 515 | Host Kernel I/O Virtualization: Core SMMU | `2c9e8c01109f` drm/i915/gvt: Replace roundup with DIV_ROUND_UP | Included | Included | 2c9e8c01109f (base kernel) | Exact SHA (ancestor of branch) |
| 516 | Host Kernel I/O Virtualization: Core SMMU | `10e19d492a32` vfio/ap: Pass in physical address of ind to ap_aqic() | Included | Included | 10e19d492a32 (base kernel) | Exact SHA (ancestor of branch) |
| 517 | Host Kernel I/O Virtualization: Core SMMU | `cfedb3d5e602` vfio/ccw: Only pass in contiguous pages | Included | Included | cfedb3d5e602 (base kernel) | Exact SHA (ancestor of branch) |
| 518 | Host Kernel I/O Virtualization: Core SMMU | `44abdd1646e1` vfio: Pass in starting IOVA to vfio_pin/unpin_pages API | Included | Included | 44abdd1646e1 (base kernel) | Exact SHA (ancestor of branch) |
| 519 | Host Kernel I/O Virtualization: Core SMMU | `3fad3a26139d` vfio/ap: Change saved_pfn to saved_iova | Included | Included | 3fad3a26139d (base kernel) | Exact SHA (ancestor of branch) |
| 520 | Host Kernel I/O Virtualization: Core SMMU | `1331460514ff` vfio/ccw: Change pa_pfn list to pa_iova list | Included | Included | 1331460514ff (base kernel) | Exact SHA (ancestor of branch) |
| 521 | Host Kernel I/O Virtualization: Core SMMU | `8561aa4fb7d7` vfio: Rename user_iova of vfio_dma_rw() | Included | Included | 8561aa4fb7d7 (base kernel) | Exact SHA (ancestor of branch) |
| 522 | Host Kernel I/O Virtualization: Core SMMU | `c2863febd88b` vfio/ccw: Add kmap_local_page() for memcpy | Included | Included | c2863febd88b (base kernel) | Exact SHA (ancestor of branch) |
| 523 | Host Kernel I/O Virtualization: Core SMMU | `34a255e67615` vfio: Replace phys_pfn with pages for vfio_pin_pages() | Included | Included | 34a255e67615 (base kernel) | Exact SHA (ancestor of branch) |
| 524 | Host Kernel I/O Virtualization: Core SMMU | `e34a0425b8ef` vfio/pci: Split linux/vfio_pci_core.h | Included | Included | e34a0425b8ef (base kernel) | Exact SHA (ancestor of branch) |
| 525 | Host Kernel I/O Virtualization: Core SMMU | `1e979ef5df8b` vfio/pci: Rename vfio_pci_register_dev_region() | Included | Included | 1e979ef5df8b (base kernel) | Exact SHA (ancestor of branch) |
| 526 | Host Kernel I/O Virtualization: Core SMMU | `c462a8c5d988` vfio/pci: Simplify the is_intx/msi/msix/etc defines | Included | Included | c462a8c5d988 (base kernel) | Exact SHA (ancestor of branch) |
| 527 | Host Kernel I/O Virtualization: Core SMMU | `16f4cbd9e156` vfio-pci: Fix vfio_pci_ioeventfd() to return int | Included | Included | 16f4cbd9e156 (base kernel) | Exact SHA (ancestor of branch) |
| 528 | Host Kernel I/O Virtualization: Core SMMU | `2ecf3b58ed7b` vfio-pci: Break up vfio_pci_core_ioctl() into one function per ioctl | Included | Included | 2ecf3b58ed7b (base kernel) | Exact SHA (ancestor of branch) |
| 529 | Host Kernel I/O Virtualization: Core SMMU | `ea3fc04d4fad` vfio-pci: Re-indent what was vfio_pci_core_ioctl() | Included | Included | ea3fc04d4fad (base kernel) | Exact SHA (ancestor of branch) |
| 530 | Host Kernel I/O Virtualization: Core SMMU | `663eab456e07` vfio-pci: Replace 'void __user *' with proper types in the ioctl functions | Included | Included | 663eab456e07 (base kernel) | Exact SHA (ancestor of branch) |
| 531 | Host Kernel I/O Virtualization: Core SMMU | `150ee2f9cd94` vfio: Fold VFIO_GROUP_GET_DEVICE_FD into vfio_group_get_device_fd() | Included | Included | 150ee2f9cd94 (base kernel) | Exact SHA (ancestor of branch) |
| 532 | Host Kernel I/O Virtualization: Core SMMU | `67671f153e6b` vfio: Fold VFIO_GROUP_SET_CONTAINER into vfio_group_set_container() | Included | Included | 67671f153e6b (base kernel) | Exact SHA (ancestor of branch) |
| 533 | Host Kernel I/O Virtualization: Core SMMU | `b3b43590fa27` vfio: Follow the naming pattern for vfio_group_ioctl_unset_container() | Included | Included | b3b43590fa27 (base kernel) | Exact SHA (ancestor of branch) |
| 534 | Host Kernel I/O Virtualization: Core SMMU | `99a27c088b9c` vfio: Split VFIO_GROUP_GET_STATUS into a function | Included | Included | 99a27c088b9c (base kernel) | Exact SHA (ancestor of branch) |
| 535 | Host Kernel I/O Virtualization: Core SMMU | `a1be74c5384c` net/mlx5: Introduce ifc bits for page tracker | Included | Included | a1be74c5384c (base kernel) | Exact SHA (ancestor of branch) |
| 536 | Host Kernel I/O Virtualization: Core SMMU | `939838632b91` net/mlx5: Query ADV_VIRTUALIZATION capabilities | Included | Included | 939838632b91 (base kernel) | Exact SHA (ancestor of branch) |
| 537 | Host Kernel I/O Virtualization: Core SMMU | `42ee53f9bfd3` vfio: Introduce DMA logging uAPIs | Included | Included | 42ee53f9bfd3 (base kernel) | Exact SHA (ancestor of branch) |
| 538 | Host Kernel I/O Virtualization: Core SMMU | `58ccf0190d19` vfio: Add an IOVA bitmap support | Included | Included | 58ccf0190d19 (base kernel) | Exact SHA (ancestor of branch) |
| 539 | Host Kernel I/O Virtualization: Core SMMU | `80c4b92a2dc4` vfio: Introduce the DMA logging feature support | Included | Included | 80c4b92a2dc4 (base kernel) | Exact SHA (ancestor of branch) |
| 540 | Host Kernel I/O Virtualization: Core SMMU | `79c3cf279926` vfio/mlx5: Init QP based resources for dirty tracking | Included | Included | 79c3cf279926 (base kernel) | Exact SHA (ancestor of branch) |
| 541 | Host Kernel I/O Virtualization: Core SMMU | `c1d050b0d169` vfio/mlx5: Create and destroy page tracker object | Included | Included | c1d050b0d169 (base kernel) | Exact SHA (ancestor of branch) |
| 542 | Host Kernel I/O Virtualization: Core SMMU | `1047797e8ed4` vfio/mlx5: Report dirty pages from tracker | Included | Included | 1047797e8ed4 (base kernel) | Exact SHA (ancestor of branch) |
| 543 | Host Kernel I/O Virtualization: Core SMMU | `e295738756eb` vfio/mlx5: Manage error scenarios on tracker | Included | Included | e295738756eb (base kernel) | Exact SHA (ancestor of branch) |
| 544 | Host Kernel I/O Virtualization: Core SMMU | `f39856aacb07` vfio/mlx5: Set the driver DMA logging callbacks | Included | Included | f39856aacb07 (base kernel) | Exact SHA (ancestor of branch) |
| 545 | Host Kernel I/O Virtualization: Core SMMU | `cb9ff3f3b84c` vfio: Add helpers for unifying vfio_device life cycle | Included | Included | cb9ff3f3b84c (base kernel) | Exact SHA (ancestor of branch) |
| 546 | Host Kernel I/O Virtualization: Core SMMU | `63d7c77989de` vfio/pci: Use the new device life cycle helpers | Included | Included | 63d7c77989de (base kernel) | Exact SHA (ancestor of branch) |
| 547 | Host Kernel I/O Virtualization: Core SMMU | `d3966e305ac4` vfio/mlx5: Use the new device life cycle helpers | Included | Included | d3966e305ac4 (base kernel) | Exact SHA (ancestor of branch) |
| 548 | Host Kernel I/O Virtualization: Core SMMU | `27aeb915595b` vfio/hisi_acc: Use the new device life cycle helpers | Included | Included | 27aeb915595b (base kernel) | Exact SHA (ancestor of branch) |
| 549 | Host Kernel I/O Virtualization: Core SMMU | `603c09f2873d` vfio/mdpy: Use the new device life cycle helpers | Included | Included | 603c09f2873d (base kernel) | Exact SHA (ancestor of branch) |
| 550 | Host Kernel I/O Virtualization: Core SMMU | `67c5a1814f4c` vfio/mtty: Use the new device life cycle helpers | Included | Included | 67c5a1814f4c (base kernel) | Exact SHA (ancestor of branch) |
| 551 | Host Kernel I/O Virtualization: Core SMMU | `3d5d18e1f899` vfio/mbochs: Use the new device life cycle helpers | Included | Included | 3d5d18e1f899 (base kernel) | Exact SHA (ancestor of branch) |
| 552 | Host Kernel I/O Virtualization: Core SMMU | `a5ddd2a99a7a` drm/i915/gvt: Use the new device life cycle helpers | Included | Included | a5ddd2a99a7a (base kernel) | Exact SHA (ancestor of branch) |
| 553 | Host Kernel I/O Virtualization: Core SMMU | `7cb5a82eb162` vfio/ap: Use the new device life cycle helpers | Included | Included | 7cb5a82eb162 (base kernel) | Exact SHA (ancestor of branch) |
| 554 | Host Kernel I/O Virtualization: Core SMMU | `7566692c571d` vfio/fsl-mc: Use the new device life cycle helpers | Included | Included | 7566692c571d (base kernel) | Exact SHA (ancestor of branch) |
| 555 | Host Kernel I/O Virtualization: Core SMMU | `5f6c7e0831a1` vfio/platform: Use the new device life cycle helpers | Included | Included | 5f6c7e0831a1 (base kernel) | Exact SHA (ancestor of branch) |
| 556 | Host Kernel I/O Virtualization: Core SMMU | `ac1237912fbd` vfio/amba: Use the new device life cycle helpers | Included | Included | ac1237912fbd (base kernel) | Exact SHA (ancestor of branch) |
| 557 | Host Kernel I/O Virtualization: Core SMMU | `ebb72b765fb4` vfio/ccw: Use the new device life cycle helpers | Included | Included | ebb72b765fb4 (base kernel) | Exact SHA (ancestor of branch) |
| 558 | Host Kernel I/O Virtualization: Core SMMU | `4a725b8de4cc` vfio: Rename vfio_device_put() and vfio_device_try_get() | Included | Included | 4a725b8de4cc (base kernel) | Exact SHA (ancestor of branch) |
| 559 | Host Kernel I/O Virtualization: Core SMMU | `3c28a76124b2` vfio: Add struct device to vfio_device | Included | Included | 3c28a76124b2 (base kernel) | Exact SHA (ancestor of branch) |
| 560 | Host Kernel I/O Virtualization: Core SMMU | `988289559713` drm/i915/gvt: fix a memory leak in intel_gvt_init_vgpu_types | Included | Included | 988289559713 (base kernel) | Exact SHA (ancestor of branch) |
| 561 | Host Kernel I/O Virtualization: Core SMMU | `1aa3834f510c` drm/i915/gvt: simplify vgpu configuration management | Included | Included | 1aa3834f510c (base kernel) | Exact SHA (ancestor of branch) |
| 562 | Host Kernel I/O Virtualization: Core SMMU | `bdef2b7896df` vfio/mdev: make mdev.h standalone includable | Included | Included | bdef2b7896df (base kernel) | Exact SHA (ancestor of branch) |
| 563 | Host Kernel I/O Virtualization: Core SMMU | `89345d5177aa` vfio/mdev: embedd struct mdev_parent in the parent data structure | Included | Included | 89345d5177aa (base kernel) | Exact SHA (ancestor of branch) |
| 564 | Host Kernel I/O Virtualization: Core SMMU | `da44c340c4fe` vfio/mdev: simplify mdev_type handling | Included | Included | da44c340c4fe (base kernel) | Exact SHA (ancestor of branch) |
| 565 | Host Kernel I/O Virtualization: Core SMMU | `cbf3bb28aaea` vfio/mdev: remove mdev_from_dev | Included | Included | cbf3bb28aaea (base kernel) | Exact SHA (ancestor of branch) |
| 566 | Host Kernel I/O Virtualization: Core SMMU | `2815fe149ffa` vfio/mdev: unexport mdev_bus_type | Included | Included | 2815fe149ffa (base kernel) | Exact SHA (ancestor of branch) |
| 567 | Host Kernel I/O Virtualization: Core SMMU | `062e720cd209` vfio/mdev: remove mdev_parent_dev | Included | Included | 062e720cd209 (base kernel) | Exact SHA (ancestor of branch) |
| 568 | Host Kernel I/O Virtualization: Core SMMU | `c7c1f38f6cba` vfio/mdev: remove mtype_get_parent_dev | Included | Included | c7c1f38f6cba (base kernel) | Exact SHA (ancestor of branch) |
| 569 | Host Kernel I/O Virtualization: Core SMMU | `290aac5df88a` vfio/mdev: consolidate all the device_api sysfs into the core code | Included | Included | 290aac5df88a (base kernel) | Exact SHA (ancestor of branch) |
| 570 | Host Kernel I/O Virtualization: Core SMMU | `0bc79069ccbd` vfio/mdev: consolidate all the name sysfs into the core code | Included | Included | 0bc79069ccbd (base kernel) | Exact SHA (ancestor of branch) |
| 571 | Host Kernel I/O Virtualization: Core SMMU | `f2fbc72e6da4` vfio/mdev: consolidate all the available_instance sysfs into the core code | Included | Included | f2fbc72e6da4 (base kernel) | Exact SHA (ancestor of branch) |
| 572 | Host Kernel I/O Virtualization: Core SMMU | `685a1537f4c6` vfio/mdev: consolidate all the description sysfs into the core code | Included | Included | 685a1537f4c6 (base kernel) | Exact SHA (ancestor of branch) |
| 573 | Host Kernel I/O Virtualization: Core SMMU | `9c799c224d6e` vfio/mdev: add mdev available instance checking to the core | Included | Included | 9c799c224d6e (base kernel) | Exact SHA (ancestor of branch) |
| 574 | Host Kernel I/O Virtualization: Core SMMU | `912b74d26c7d` vfio: Remove the vfio_group->users and users_comp | Included | Included | 912b74d26c7d (base kernel) | Exact SHA (ancestor of branch) |
| 575 | Host Kernel I/O Virtualization: Core SMMU | `c82e81ab2569` vfio: Change vfio_group->group_rwsem to a mutex | Included | Included | c82e81ab2569 (base kernel) | Exact SHA (ancestor of branch) |
| 576 | Host Kernel I/O Virtualization: Core SMMU | `e3bb4de0a038` vfio: Add header guards and includes to drivers/vfio/vfio.h | Included | Included | e3bb4de0a038 (base kernel) | Exact SHA (ancestor of branch) |
| 577 | Host Kernel I/O Virtualization: Core SMMU | `429a781c8e01` vfio: Rename __vfio_group_unset_container() | Included | Included | 429a781c8e01 (base kernel) | Exact SHA (ancestor of branch) |
| 578 | Host Kernel I/O Virtualization: Core SMMU | `03e650f66115` vfio: Split the container logic into vfio_container_attach_group() | Included | Included | 03e650f66115 (base kernel) | Exact SHA (ancestor of branch) |
| 579 | Host Kernel I/O Virtualization: Core SMMU | `444d43ecd010` vfio: Remove #ifdefs around CONFIG_VFIO_NOIOMMU | Included | Included | 444d43ecd010 (base kernel) | Exact SHA (ancestor of branch) |
| 580 | Host Kernel I/O Virtualization: Core SMMU | `c41da4622e08` vfio: Split out container code from the init/cleanup functions | Included | Included | c41da4622e08 (base kernel) | Exact SHA (ancestor of branch) |
| 581 | Host Kernel I/O Virtualization: Core SMMU | `1408640d5788` vfio: Rename vfio_ioctl_check_extension() | Included | Included | 1408640d5788 (base kernel) | Exact SHA (ancestor of branch) |
| 582 | Host Kernel I/O Virtualization: Core SMMU | `9446162e740a` vfio: Split the register_device ops call into functions | Included | Included | 9446162e740a (base kernel) | Exact SHA (ancestor of branch) |
| 583 | Host Kernel I/O Virtualization: Core SMMU | `cdc71fe4ecbf` vfio: Move container code into drivers/vfio/container.c | Included | Included | cdc71fe4ecbf (base kernel) | Exact SHA (ancestor of branch) |
| 584 | Host Kernel I/O Virtualization: Core SMMU | `79218fd0b38b` iommu/amd: Drop unnecessary checks in amd_iommu_attach_device() | Included | Included | 79218fd0b38b (base kernel) | Exact SHA (ancestor of branch) |
| 585 | Host Kernel I/O Virtualization: Core SMMU | `00208852d351` iommu: Add return value rules to attach_dev op and APIs | Included | Included | 00208852d351 (base kernel) | Exact SHA (ancestor of branch) |
| 586 | Host Kernel I/O Virtualization: Core SMMU | `bd7ebb771935` iommu: Regulate EINVAL in ->attach_dev callback functions | Included | Included | bd7ebb771935 (base kernel) | Exact SHA (ancestor of branch) |
| 587 | Host Kernel I/O Virtualization: Core SMMU | `f4a147735793` iommu: Use EINVAL for incompatible device/domain in ->attach_dev | Included | Included | f4a147735793 (base kernel) | Exact SHA (ancestor of branch) |
| 588 | Host Kernel I/O Virtualization: Core SMMU | `04cee82e04d2` iommu: Propagate return value in ->attach_dev callback functions | Included | Included | 04cee82e04d2 (base kernel) | Exact SHA (ancestor of branch) |
| 589 | Host Kernel I/O Virtualization: Core SMMU | `1adf3cc20d69` iommu: Add max_pasids field in struct iommu_device | Included | Included | 1adf3cc20d69 (base kernel) | Exact SHA (ancestor of branch) |
| 590 | Host Kernel I/O Virtualization: Core SMMU | `22d2c7afb369` iommu: Add max_pasids field in struct dev_iommu | Included | Included | 22d2c7afb369 (base kernel) | Exact SHA (ancestor of branch) |
| 591 | Host Kernel I/O Virtualization: Core SMMU | `942fd5435dcc` iommu: Remove SVM_FLAG_SUPERVISOR_MODE support | Included | Included | 942fd5435dcc (base kernel) | Exact SHA (ancestor of branch) |
| 592 | Host Kernel I/O Virtualization: Core SMMU | `201007ef707a` PCI: Enable PASID only when ACS RR & UF enabled on upstream path | Included | Included | 201007ef707a (base kernel) | Exact SHA (ancestor of branch) |
| 593 | Host Kernel I/O Virtualization: Core SMMU | `16603704559c` iommu: Add attach/detach_dev_pasid iommu interfaces | Included | Included | 16603704559c (base kernel) | Exact SHA (ancestor of branch) |
| 594 | Host Kernel I/O Virtualization: Core SMMU | `136467962e49` iommu: Add IOMMU SVA domain support | Included | Included | 136467962e49 (base kernel) | Exact SHA (ancestor of branch) |
| 595 | Host Kernel I/O Virtualization: Core SMMU | `eaca8889a1ef` iommu/vt-d: Add SVA domain support | Included | Included | eaca8889a1ef (base kernel) | Exact SHA (ancestor of branch) |
| 596 | Host Kernel I/O Virtualization: Core SMMU | `386fa64fd52b` arm-smmu-v3/sva: Add SVA domain support | Included | Included | 386fa64fd52b (base kernel) | Exact SHA (ancestor of branch) |
| 597 | Host Kernel I/O Virtualization: Core SMMU | `be51b1d6bbff` iommu/sva: Refactoring iommu_sva_bind/unbind_device() | Included | Included | be51b1d6bbff (base kernel) | Exact SHA (ancestor of branch) |
| 598 | Host Kernel I/O Virtualization: Core SMMU | `1c263576f473` iommu: Remove SVA related callbacks from iommu ops | Included | Included | 1c263576f473 (base kernel) | Exact SHA (ancestor of branch) |
| 599 | Host Kernel I/O Virtualization: Core SMMU | `8cc93159f919` iommu: Prepare IOMMU domain for IOPF | Included | Included | 8cc93159f919 (base kernel) | Exact SHA (ancestor of branch) |
| 600 | Host Kernel I/O Virtualization: Core SMMU | `4bb4211e48fb` iommu: Per-domain I/O page fault handling | Included | Included | 4bb4211e48fb (base kernel) | Exact SHA (ancestor of branch) |
| 601 | Host Kernel I/O Virtualization: Core SMMU | `757636ed2607` iommu: Rename iommu-sva-lib.{c,h} | Included | Included | 757636ed2607 (base kernel) | Exact SHA (ancestor of branch) |
| 602 | Host Kernel I/O Virtualization: Core SMMU | `4989764d8ed3` iommu: Add IOMMU_CAP_ENFORCE_CACHE_COHERENCY | Included | Included | 4989764d8ed3 (base kernel) | Exact SHA (ancestor of branch) |
| 603 | Host Kernel I/O Virtualization: Core SMMU | `89395ccedbc1` iommu: Add device-centric DMA ownership interfaces | Included | Included | 89395ccedbc1 (base kernel) | Exact SHA (ancestor of branch) |
| 604 | Host Kernel I/O Virtualization: Core SMMU | `5fe937862c84` interval-tree: Add a utility to iterate over spans in an interval tree | Included | Included | 5fe937862c84 (base kernel) | Exact SHA (ancestor of branch) |
| 605 | Host Kernel I/O Virtualization: Core SMMU | `632ce1377dbb` scripts/kernel-doc: support EXPORT_SYMBOL_NS_GPL() with -export | Included | Included | 632ce1377dbb (base kernel) | Exact SHA (ancestor of branch) |
| 606 | Host Kernel I/O Virtualization: Core SMMU | `658234de0d2e` iommufd: Document overview of iommufd | Included | Included | 658234de0d2e (base kernel) | Exact SHA (ancestor of branch) |
| 607 | Host Kernel I/O Virtualization: Core SMMU | `2ff4bed7fee7` iommufd: File descriptor, context, kconfig and makefiles | Included | Included | 2ff4bed7fee7 (base kernel) | Exact SHA (ancestor of branch) |
| 608 | Host Kernel I/O Virtualization: Core SMMU | `ce5a23c835aa` kernel/user: Allow user_struct::locked_vm to be usable for iommufd | Included | Included | ce5a23c835aa (base kernel) | Exact SHA (ancestor of branch) |
| 609 | Host Kernel I/O Virtualization: Core SMMU | `f394576eb11d` iommufd: PFN handling for iopt_pages | Included | Included | f394576eb11d (base kernel) | Exact SHA (ancestor of branch) |
| 610 | Host Kernel I/O Virtualization: Core SMMU | `8d160cd4d506` iommufd: Algorithms for PFN storage | Included | Included | 8d160cd4d506 (base kernel) | Exact SHA (ancestor of branch) |
| 611 | Host Kernel I/O Virtualization: Core SMMU | `51fe6141f0f6` iommufd: Data structure to provide IOVA to PFN mapping | Included | Included | 51fe6141f0f6 (base kernel) | Exact SHA (ancestor of branch) |
| 612 | Host Kernel I/O Virtualization: Core SMMU | `aad37e71d5c4` iommufd: IOCTLs for the io_pagetable | Included | Included | aad37e71d5c4 (base kernel) | Exact SHA (ancestor of branch) |
| 613 | Host Kernel I/O Virtualization: Core SMMU | `ea4acfac57b9` iommufd: Add a HW pagetable object | Included | Included | ea4acfac57b9 (base kernel) | Exact SHA (ancestor of branch) |
| 614 | Host Kernel I/O Virtualization: Core SMMU | `e8d57210035b` iommufd: Add kAPI toward external drivers for physical devices | Included | Included | e8d57210035b (base kernel) | Exact SHA (ancestor of branch) |
| 615 | Host Kernel I/O Virtualization: Core SMMU | `8d40205f6093` iommufd: Add kAPI toward external drivers for kernel access | Included | Included | 8d40205f6093 (base kernel) | Exact SHA (ancestor of branch) |
| 616 | Host Kernel I/O Virtualization: Core SMMU | `d624d6652a65` iommufd: vfio container FD ioctl compatibility | Included | Included | d624d6652a65 (base kernel) | Exact SHA (ancestor of branch) |
| 617 | Host Kernel I/O Virtualization: Core SMMU | `f4b20bb34c83` iommufd: Add kernel support for testing iommufd | Included | Included | f4b20bb34c83 (base kernel) | Exact SHA (ancestor of branch) |
| 618 | Host Kernel I/O Virtualization: Core SMMU | `e26eed4f623d` iommufd: Add some fault injection points | Included | Included | e26eed4f623d (base kernel) | Exact SHA (ancestor of branch) |
| 619 | Host Kernel I/O Virtualization: Core SMMU | `52f528583bb3` iommufd: Add additional invariant assertions | Included | Included | 52f528583bb3 (base kernel) | Exact SHA (ancestor of branch) |
| 620 | Host Kernel I/O Virtualization: Core SMMU | `57f0988706fe` iommufd: Add a selftest | Included | Included | 57f0988706fe (base kernel) | Exact SHA (ancestor of branch) |
| 621 | Host Kernel I/O Virtualization: Core SMMU | `294aaccb5013` vfio: Move vfio_device driver open/close code to a function | Included | Included | 294aaccb5013 (base kernel) | Exact SHA (ancestor of branch) |
| 622 | Host Kernel I/O Virtualization: Core SMMU | `bab6fabc01d9` vfio: Move vfio_device_assign_container() into vfio_device_first_open() | Included | Included | bab6fabc01d9 (base kernel) | Exact SHA (ancestor of branch) |
| 623 | Host Kernel I/O Virtualization: Core SMMU | `04f930c3e44b` vfio: Rename vfio_device_assign/unassign_container() | Included | Included | 04f930c3e44b (base kernel) | Exact SHA (ancestor of branch) |
| 624 | Host Kernel I/O Virtualization: Core SMMU | `0d8227b622f3` vfio: Use IOMMU_CAP_ENFORCE_CACHE_COHERENCY for vfio_file_enforced_coherent() | Included | Included | 0d8227b622f3 (base kernel) | Exact SHA (ancestor of branch) |
| 625 | Host Kernel I/O Virtualization: Core SMMU | `2a3dab19a0a6` vfio-iommufd: Allow iommufd to be used in place of a container fd | Included | Included | 2a3dab19a0a6 (base kernel) | Exact SHA (ancestor of branch) |
| 626 | Host Kernel I/O Virtualization: Core SMMU | `a4d1f91db502` vfio-iommufd: Support iommufd for physical VFIO devices | Included | Included | a4d1f91db502 (base kernel) | Exact SHA (ancestor of branch) |
| 627 | Host Kernel I/O Virtualization: Core SMMU | `4741f2e94129` vfio-iommufd: Support iommufd for emulated VFIO devices | Included | Included | 4741f2e94129 (base kernel) | Exact SHA (ancestor of branch) |
| 628 | Host Kernel I/O Virtualization: Core SMMU | `81ab9890da97` vfio: Move container related MODULE_ALIAS statements into container.c | Included | Included | 81ab9890da97 (base kernel) | Exact SHA (ancestor of branch) |
| 629 | Host Kernel I/O Virtualization: Core SMMU | `e5a9ec7e096a` vfio: Make vfio_container optionally compiled | Included | Included | e5a9ec7e096a (base kernel) | Exact SHA (ancestor of branch) |
| 630 | Host Kernel I/O Virtualization: Core SMMU | `01f70cbb26ea` iommufd: Allow iommufd to supply /dev/vfio/vfio | Included | Included | 01f70cbb26ea (base kernel) | Exact SHA (ancestor of branch) |
| 631 | Host Kernel I/O Virtualization: Core SMMU | `1369459b2e21` iommu: Add a gfp parameter to iommu_map() | Included | Included | 1369459b2e21 (base kernel) | Exact SHA (ancestor of branch) |
| 632 | Host Kernel I/O Virtualization: Core SMMU | `4dc6376af596` iommu: Remove iommu_map_atomic() | Included | Included | 4dc6376af596 (base kernel) | Exact SHA (ancestor of branch) |
| 633 | Host Kernel I/O Virtualization: Core SMMU | `f2b2c051be62` iommu: Add a gfp parameter to iommu_map_sg() | Included | Included | f2b2c051be62 (base kernel) | Exact SHA (ancestor of branch) |
| 634 | Host Kernel I/O Virtualization: Core SMMU | `96d578088085` iommu/dma: Use the gfp parameter in __iommu_dma_alloc_noncontiguous() | Included | Included | 96d578088085 (base kernel) | Exact SHA (ancestor of branch) |
| 635 | Host Kernel I/O Virtualization: Core SMMU | `e787a38e31e5` iommufd: Use GFP_KERNEL_ACCOUNT for iommu_map() | Included | Included | e787a38e31e5 (base kernel) | Exact SHA (ancestor of branch) |
| 636 | Host Kernel I/O Virtualization: Core SMMU | `2552d3a2292a` iommu/intel: Add a gfp parameter to alloc_pgtable_page() | Included | Included | 2552d3a2292a (base kernel) | Exact SHA (ancestor of branch) |
| 637 | Host Kernel I/O Virtualization: Core SMMU | `2d4d767659ff` iommu/intel: Support the gfp argument to the map_pages op | Included | Included | 2d4d767659ff (base kernel) | Exact SHA (ancestor of branch) |
| 638 | Host Kernel I/O Virtualization: Core SMMU | `4951eb262384` iommu/intel: Use GFP_KERNEL in sleepable contexts | Included | Included | 4951eb262384 (base kernel) | Exact SHA (ancestor of branch) |
| 639 | Host Kernel I/O Virtualization: Core SMMU | `d3b82825217a` iommu/s390: Push the gfp parameter to the kmem_cache_alloc()'s | Included | Included | d3b82825217a (base kernel) | Exact SHA (ancestor of branch) |
| 640 | Host Kernel I/O Virtualization: Core SMMU | `429f27e36874` iommu/s390: Use GFP_KERNEL in sleepable contexts | Included | Included | 429f27e36874 (base kernel) | Exact SHA (ancestor of branch) |
| 641 | Host Kernel I/O Virtualization: Core SMMU | `c9a397cee9f5` vfio: Support VFIO_NOIOMMU with iommufd | Included | Included | c9a397cee9f5 (base kernel) | Exact SHA (ancestor of branch) |
| 642 | Host Kernel I/O Virtualization: Core SMMU | `17cde5e601b1` genirq/msi: Add msi_device_has_isolated_msi() | Included | Included | 17cde5e601b1 (base kernel) | Exact SHA (ancestor of branch) |
| 643 | Host Kernel I/O Virtualization: Core SMMU | `efc30a8f15a7` iommu: Add iommu_group_has_isolated_msi() | Included | Included | efc30a8f15a7 (base kernel) | Exact SHA (ancestor of branch) |
| 644 | Host Kernel I/O Virtualization: Core SMMU | `6b1a7a00427c` vfio/type1: Convert to iommu_group_has_isolated_msi() | Included | Included | 6b1a7a00427c (base kernel) | Exact SHA (ancestor of branch) |
| 645 | Host Kernel I/O Virtualization: Core SMMU | `25fc417f7938` iommufd: Convert to msi_device_has_isolated_msi() | Included | Included | 25fc417f7938 (base kernel) | Exact SHA (ancestor of branch) |
| 646 | Host Kernel I/O Virtualization: Core SMMU | `a5e72a6bac14` genirq/irqdomain: Remove unused irq_domain_check_msi_remap() code | Included | Included | a5e72a6bac14 (base kernel) | Exact SHA (ancestor of branch) |
| 647 | Host Kernel I/O Virtualization: Core SMMU | `dcb83f6ec1bf` genirq/msi: Rename IRQ_DOMAIN_MSI_REMAP to IRQ_DOMAIN_ISOLATED_MSI | Included | Included | dcb83f6ec1bf (base kernel) | Exact SHA (ancestor of branch) |
| 648 | Host Kernel I/O Virtualization: Core SMMU | `f188bdb5f1df` iommu/x86: Replace IOMMU_CAP_INTR_REMAP with IRQ_DOMAIN_FLAG_ISOLATED_MSI | Included | Included | f188bdb5f1df (base kernel) | Exact SHA (ancestor of branch) |
| 649 | Host Kernel I/O Virtualization: Core SMMU | `bf210f793937` irq/s390: Add arch_is_isolated_msi() for s390 | Included | Included | bf210f793937 (base kernel) | Exact SHA (ancestor of branch) |
| 650 | Host Kernel I/O Virtualization: Core SMMU | `b062007c63eb` iommu: Remove IOMMU_CAP_INTR_REMAP | Included | Included | b062007c63eb (base kernel) | Exact SHA (ancestor of branch) |
| 651 | Host Kernel I/O Virtualization: Core SMMU | `b3551ead6163` iommufd: Make sure to zero vfio_iommu_type1_info before copying to user | Included | Included | b3551ead6163 (base kernel) | Exact SHA (ancestor of branch) |
| 652 | Host Kernel I/O Virtualization: Core SMMU | `b4ff830eca09` iommufd: Do not add the same hwpt to the ioas->hwpt_list twice | Included | Included | b4ff830eca09 (base kernel) | Exact SHA (ancestor of branch) |
| 653 | Host Kernel I/O Virtualization: Core SMMU | `085fcc7eb759` iommufd: Assert devices_lock for iommufd_hw_pagetable_has_group() | Included | Included | 085fcc7eb759 (base kernel) | Exact SHA (ancestor of branch) |
| 654 | Host Kernel I/O Virtualization: Core SMMU | `7214c1c85fe4` iommufd: Add iommufd_lock_obj() around the auto-domains hwpts | Included | Included | 7214c1c85fe4 (base kernel) | Exact SHA (ancestor of branch) |
| 655 | Host Kernel I/O Virtualization: Core SMMU | `e4395701330f` iommufd: Check for uptr overflow | Included | Included | e4395701330f (base kernel) | Exact SHA (ancestor of branch) |
| 656 | Host Kernel I/O Virtualization: Core SMMU | `727c28c1cef2` iommufd: Fix unpinning of pages when an access is present | Included | Included | 727c28c1cef2 (base kernel) | Exact SHA (ancestor of branch) |
| 657 | Host Kernel I/O Virtualization: Core SMMU | `13a0d1ae7ee6` iommufd: Do not corrupt the pfn list when doing batch carry | Included | Included | 13a0d1ae7ee6 (base kernel) | Exact SHA (ancestor of branch) |
| 658 | Host Kernel I/O Virtualization: Core SMMU | `62e37c86bf07` iommufd/selftest: Cover domain unmap with huge pages and access | Included | Included | 62e37c86bf07 (base kernel) | Exact SHA (ancestor of branch) |
| 659 | Host Kernel I/O Virtualization: Core SMMU | `342b9cab8e0c` iommufd: Consistently manage hwpt_item | Included | Included | 342b9cab8e0c (base kernel) | Exact SHA (ancestor of branch) |
| 660 | Host Kernel I/O Virtualization: Core SMMU | `25cde97d9532` iommufd: Move ioas related HWPT destruction into iommufd_hw_pagetable_destroy() | Included | Included | 25cde97d9532 (base kernel) | Exact SHA (ancestor of branch) |
| 661 | Host Kernel I/O Virtualization: Core SMMU | `7e7ec8a56921` iommufd: Move iommufd_device to iommufd_private.h | Included | Included | 7e7ec8a56921 (base kernel) | Exact SHA (ancestor of branch) |
| 662 | Host Kernel I/O Virtualization: Core SMMU | `339fbf3ae144` iommufd: Make iommufd_hw_pagetable_alloc() do iopt_table_add_domain() | Included | Included | 339fbf3ae144 (base kernel) | Exact SHA (ancestor of branch) |
| 663 | Host Kernel I/O Virtualization: Core SMMU | `2cfdeaa07be3` iommufd/selftest: Rename the sefltest 'device_id' to 'stdev_id' | Included | Included | 2cfdeaa07be3 (base kernel) | Exact SHA (ancestor of branch) |
| 664 | Host Kernel I/O Virtualization: Core SMMU | `a150c4229700` iommufd/selftest: Rename domain_id to stdev_id for FIXTURE iommufd_ioas | Included | Included | a150c4229700 (base kernel) | Exact SHA (ancestor of branch) |
| 665 | Host Kernel I/O Virtualization: Core SMMU | `11a86ae93d75` iommufd/selftest: Rename domain_id to hwpt_id for FIXTURE iommufd_mock_domain | Included | Included | 11a86ae93d75 (base kernel) | Exact SHA (ancestor of branch) |
| 666 | Host Kernel I/O Virtualization: Core SMMU | `f8406f65c1cf` iommufd/selftest: Rename the remaining mock device_id's to stdev_id | Included | Included | f8406f65c1cf (base kernel) | Exact SHA (ancestor of branch) |
| 667 | Host Kernel I/O Virtualization: Core SMMU | `65c619ae0680` iommufd/selftest: Make selftest create a more complete mock device | Included | Included | 65c619ae0680 (base kernel) | Exact SHA (ancestor of branch) |
| 668 | Host Kernel I/O Virtualization: Core SMMU | `4ed4791afb34` iommufd/selftest: Add a selftest for iommufd_device_attach() with a hwpt argument | Included | Included | 4ed4791afb34 (base kernel) | Exact SHA (ancestor of branch) |
| 669 | Host Kernel I/O Virtualization: Core SMMU | `fd8c1a4aee97` iommufd/selftest: Catch overflow of uptr and length | Included | Included | fd8c1a4aee97 (base kernel) | Exact SHA (ancestor of branch) |
| 670 | Host Kernel I/O Virtualization: Core SMMU | `325de950297b` iommu/iommufd: Pass iommufd_ctx pointer in iommufd_get_ioas() | Included | Included | 325de950297b (base kernel) | Exact SHA (ancestor of branch) |
| 671 | Host Kernel I/O Virtualization: Core SMMU | `54b47585db66` iommufd: Create access in vfio_iommufd_emulated_bind() | Included | Included | 54b47585db66 (base kernel) | Exact SHA (ancestor of branch) |
| 672 | Host Kernel I/O Virtualization: Core SMMU | `4508a533fce4` vfio-iommufd: No need to record iommufd_ctx in vfio_device | Included | Included | 4508a533fce4 (base kernel) | Exact SHA (ancestor of branch) |
| 673 | Host Kernel I/O Virtualization: Core SMMU | `632fda7f912c` vfio-iommufd: Make vfio_iommufd_emulated_bind() return iommufd_access ID | Included | Included | 632fda7f912c (base kernel) | Exact SHA (ancestor of branch) |
| 674 | Host Kernel I/O Virtualization: Core SMMU | `0a782d15e1d4` vfio/mdev: Uses the vfio emulated iommufd ops set in the mdev sample drivers | Included | Included | 0a782d15e1d4 (base kernel) | Exact SHA (ancestor of branch) |
| 675 | Host Kernel I/O Virtualization: Core SMMU | `7d12578c5d50` vfio: Check the presence for iommufd callbacks in __vfio_register_dev() | Included | Included | 7d12578c5d50 (base kernel) | Exact SHA (ancestor of branch) |
| 676 | Host Kernel I/O Virtualization: Core SMMU | `c52159b5be78` iommufd/selftest: Set varaiable mock_iommu_device storage-class-specifier to static | Included | Included | c52159b5be78 (base kernel) | Exact SHA (ancestor of branch) |
| 677 | Host Kernel I/O Virtualization: Core SMMU | `c60f93204330` vfio/pci: Update comment around group_fd get in vfio_pci_ioctl_pci_hot_reset() | Included | Included | c60f93204330 (base kernel) | Exact SHA (ancestor of branch) |
| 678 | Host Kernel I/O Virtualization: Core SMMU | `6e6c513fe1d8` vfio/pci: Move the existing hot reset logic to be a helper | Included | Included | 6e6c513fe1d8 (base kernel) | Exact SHA (ancestor of branch) |
| 679 | Host Kernel I/O Virtualization: Core SMMU | `eda175dfe248` iommufd: Reserve all negative IDs in the iommufd xarray | Included | Included | eda175dfe248 (base kernel) | Exact SHA (ancestor of branch) |
| 680 | Host Kernel I/O Virtualization: Core SMMU | `86b0a96c2952` iommufd: Add iommufd_ctx_has_group() | Included | Included | 86b0a96c2952 (base kernel) | Exact SHA (ancestor of branch) |
| 681 | Host Kernel I/O Virtualization: Core SMMU | `78d3df457ae5` iommufd: Add helper to retrieve iommufd_ctx and devid | Included | Included | 78d3df457ae5 (base kernel) | Exact SHA (ancestor of branch) |
| 682 | Host Kernel I/O Virtualization: Core SMMU | `af949759bad2` vfio: Mark cdev usage in vfio_device | Included | Included | af949759bad2 (base kernel) | Exact SHA (ancestor of branch) |
| 683 | Host Kernel I/O Virtualization: Core SMMU | `a80e1de93275` vfio: Add helper to search vfio_device in a dev_set | Included | Included | a80e1de93275 (base kernel) | Exact SHA (ancestor of branch) |
| 684 | Host Kernel I/O Virtualization: Core SMMU | `9062ff405b49` vfio/pci: Extend VFIO_DEVICE_GET_PCI_HOT_RESET_INFO for vfio device cdev | Included | Included | 9062ff405b49 (base kernel) | Exact SHA (ancestor of branch) |
| 685 | Host Kernel I/O Virtualization: Core SMMU | `b56b7aabcf3c` vfio/pci: Copy hot-reset device info to userspace in the devices loop | Included | Included | b56b7aabcf3c (base kernel) | Exact SHA (ancestor of branch) |
| 686 | Host Kernel I/O Virtualization: Core SMMU | `71791b9246c7` vfio/pci: Allow passing zero-length fd array in VFIO_DEVICE_PCI_HOT_RESET | Included | Included | 71791b9246c7 (base kernel) | Exact SHA (ancestor of branch) |
| 687 | Host Kernel I/O Virtualization: Core SMMU | `b1a3b5c61d27` vfio: Allocate per device file structure | Included | Included | b1a3b5c61d27 (base kernel) | Exact SHA (ancestor of branch) |
| 688 | Host Kernel I/O Virtualization: Core SMMU | `b1a59be8a2b6` vfio: Refine vfio file kAPIs for KVM | Included | Included | b1a59be8a2b6 (base kernel) | Exact SHA (ancestor of branch) |
| 689 | Host Kernel I/O Virtualization: Core SMMU | `34aeeecdb335` vfio: Accept vfio device file in the KVM facing kAPI | Included | Included | 34aeeecdb335 (base kernel) | Exact SHA (ancestor of branch) |
| 690 | Host Kernel I/O Virtualization: Core SMMU | `2f99073a722b` kvm/vfio: Prepare for accepting vfio device fd | Included | Included | 2f99073a722b (base kernel) | Exact SHA (ancestor of branch) |
| 691 | Host Kernel I/O Virtualization: Core SMMU | `dcc31ea60b42` kvm/vfio: Accept vfio device file from userspace | Included | Included | dcc31ea60b42 (base kernel) | Exact SHA (ancestor of branch) |
| 692 | Host Kernel I/O Virtualization: Core SMMU | `05f37e1c03b6` vfio: Pass struct vfio_device_file * to vfio_device_open/close() | Included | Included | 05f37e1c03b6 (base kernel) | Exact SHA (ancestor of branch) |
| 693 | Host Kernel I/O Virtualization: Core SMMU | `82d93f580f0b` vfio: Block device access via device fd until device is opened | Included | Included | 82d93f580f0b (base kernel) | Exact SHA (ancestor of branch) |
| 694 | Host Kernel I/O Virtualization: Core SMMU | `270bf4c019b9` vfio: Add cdev_device_open_cnt to vfio_group | Included | Included | 270bf4c019b9 (base kernel) | Exact SHA (ancestor of branch) |
| 695 | Host Kernel I/O Virtualization: Core SMMU | `839e692fa4eb` vfio: Make vfio_df_open() single open for device cdev path | Included | Included | 839e692fa4eb (base kernel) | Exact SHA (ancestor of branch) |
| 696 | Host Kernel I/O Virtualization: Core SMMU | `6086efe73498` vfio-iommufd: Move noiommu compat validation out of vfio_iommufd_bind() | Included | Included | 6086efe73498 (base kernel) | Exact SHA (ancestor of branch) |
| 697 | Host Kernel I/O Virtualization: Core SMMU | `6f240ee677eb` vfio-iommufd: Split bind/attach into two steps | Included | Included | 6f240ee677eb (base kernel) | Exact SHA (ancestor of branch) |
| 698 | Host Kernel I/O Virtualization: Core SMMU | `31014aef9e4c` vfio: Record devid in vfio_device_file | Included | Included | 31014aef9e4c (base kernel) | Exact SHA (ancestor of branch) |
| 699 | Host Kernel I/O Virtualization: Core SMMU | `9048c7341c4d` vfio-iommufd: Add detach_ioas support for physical VFIO devices | Included | Included | 9048c7341c4d (base kernel) | Exact SHA (ancestor of branch) |
| 700 | Host Kernel I/O Virtualization: Core SMMU | `e23a6217f3bb` iommufd/device: Add iommufd_access_detach() API | Included | Included | e23a6217f3bb (base kernel) | Exact SHA (ancestor of branch) |
| 701 | Host Kernel I/O Virtualization: Core SMMU | `8cfa71860233` vfio-iommufd: Add detach_ioas support for emulated VFIO devices | Included | Included | 8cfa71860233 (base kernel) | Exact SHA (ancestor of branch) |
| 702 | Host Kernel I/O Virtualization: Core SMMU | `291872a533a2` vfio: Move vfio_device_group_unregister() to be the first operation in unregister | Included | Included | 291872a533a2 (base kernel) | Exact SHA (ancestor of branch) |
| 703 | Host Kernel I/O Virtualization: Core SMMU | `38c24544e10a` vfio: Move device_del() before waiting for the last vfio_device registration refcount | Included | Included | 38c24544e10a (base kernel) | Exact SHA (ancestor of branch) |
| 704 | Host Kernel I/O Virtualization: Core SMMU | `8b6f173a4ce4` vfio: Add cdev for vfio_device | Included | Included | 8b6f173a4ce4 (base kernel) | Exact SHA (ancestor of branch) |
| 705 | Host Kernel I/O Virtualization: Core SMMU | `5c6de3ea7376` vfio: Test kvm pointer in _vfio_device_get_kvm_safe() | Included | Included | 5c6de3ea7376 (base kernel) | Exact SHA (ancestor of branch) |
| 706 | Host Kernel I/O Virtualization: Core SMMU | `1c9dc07487cb` iommufd: Add iommufd_ctx_from_fd() | Included | Included | 1c9dc07487cb (base kernel) | Exact SHA (ancestor of branch) |
| 707 | Host Kernel I/O Virtualization: Core SMMU | `ca9e45b41470` vfio: Avoid repeated user pointer cast in vfio_device_fops_unl_ioctl() | Included | Included | ca9e45b41470 (base kernel) | Exact SHA (ancestor of branch) |
| 708 | Host Kernel I/O Virtualization: Core SMMU | `5fcc26969a16` vfio: Add VFIO_DEVICE_BIND_IOMMUFD | Included | Included | 5fcc26969a16 (base kernel) | Exact SHA (ancestor of branch) |
| 709 | Host Kernel I/O Virtualization: Core SMMU | `b290a05fd858` vfio: Add VFIO_DEVICE_[AT/DE]TACH_IOMMUFD_PT | Included | Included | b290a05fd858 (base kernel) | Exact SHA (ancestor of branch) |
| 710 | Host Kernel I/O Virtualization: Core SMMU | `5398be2564eb` vfio: Move the IOMMU_CAP_CACHE_COHERENCY check in __vfio_register_dev() | Included | Included | 5398be2564eb (base kernel) | Exact SHA (ancestor of branch) |
| 711 | Host Kernel I/O Virtualization: Core SMMU | `c1cce6d079b8` vfio: Compile vfio_group infrastructure optionally | Included | Included | c1cce6d079b8 (base kernel) | Exact SHA (ancestor of branch) |
| 712 | Host Kernel I/O Virtualization: Core SMMU | `094671300fea` docs: vfio: Add vfio device cdev description | Included | Included | 094671300fea (base kernel) | Exact SHA (ancestor of branch) |
| 713 | Host Kernel I/O Virtualization: Core SMMU | `d525a5b8cf39` iommufd: Move isolated msi enforcement to iommufd_device_bind() | Included | Included | d525a5b8cf39 (base kernel) | Exact SHA (ancestor of branch) |
| 714 | Host Kernel I/O Virtualization: Core SMMU | `3a3329a7f14a` iommufd: Add iommufd_group | Included | Included | 3a3329a7f14a (base kernel) | Exact SHA (ancestor of branch) |
| 715 | Host Kernel I/O Virtualization: Core SMMU | `91a2e17e243f` iommufd: Replace the hwpt->devices list with iommufd_group | Included | Included | 91a2e17e243f (base kernel) | Exact SHA (ancestor of branch) |
| 716 | Host Kernel I/O Virtualization: Core SMMU | `8d0e2e9d93d2` iommu: Export iommu_get_resv_regions() | Included | Included | 8d0e2e9d93d2 (base kernel) | Exact SHA (ancestor of branch) |
| 717 | Host Kernel I/O Virtualization: Core SMMU | `34f327a985ff` iommufd: Keep track of each device's reserved regions instead of groups | Included | Included | 34f327a985ff (base kernel) | Exact SHA (ancestor of branch) |
| 718 | Host Kernel I/O Virtualization: Core SMMU | `269c5238c5b1` iommufd: Use the iommufd_group to avoid duplicate MSI setup | Included | Included | 269c5238c5b1 (base kernel) | Exact SHA (ancestor of branch) |
| 719 | Host Kernel I/O Virtualization: Core SMMU | `1d149ab2e006` iommufd: Make sw_msi_start a group global | Included | Included | 1d149ab2e006 (base kernel) | Exact SHA (ancestor of branch) |
| 720 | Host Kernel I/O Virtualization: Core SMMU | `d03f1336fd91` iommufd: Move putting a hwpt to a helper function | Included | Included | d03f1336fd91 (base kernel) | Exact SHA (ancestor of branch) |
| 721 | Host Kernel I/O Virtualization: Core SMMU | `17bad52708b4` iommufd: Add enforced_cache_coherency to iommufd_hw_pagetable_alloc() | Included | Included | 17bad52708b4 (base kernel) | Exact SHA (ancestor of branch) |
| 722 | Host Kernel I/O Virtualization: Core SMMU | `70eadc7fc7ef` iommufd: Allow a hwpt to be aborted after allocation | Included | Included | 70eadc7fc7ef (base kernel) | Exact SHA (ancestor of branch) |
| 723 | Host Kernel I/O Virtualization: Core SMMU | `31422dff187b` iommufd: Fix locking around hwpt allocation | Included | Included | 31422dff187b (base kernel) | Exact SHA (ancestor of branch) |
| 724 | Host Kernel I/O Virtualization: Core SMMU | `ea2d6124b523` iommufd: Reorganize iommufd_device_attach into iommufd_device_change_pt | Included | Included | ea2d6124b523 (base kernel) | Exact SHA (ancestor of branch) |
| 725 | Host Kernel I/O Virtualization: Core SMMU | `addb665924f3` iommu: Introduce a new iommu_group_replace_domain() API | Included | Included | addb665924f3 (base kernel) | Exact SHA (ancestor of branch) |
| 726 | Host Kernel I/O Virtualization: Core SMMU | `e88d4ec154a8` iommufd: Add iommufd_device_replace() | Included | Included | e88d4ec154a8 (base kernel) | Exact SHA (ancestor of branch) |
| 727 | Host Kernel I/O Virtualization: Core SMMU | `83f7bc6fdfd2` iommufd: Make destroy_rwsem use a lock class per object type | Included | Included | 83f7bc6fdfd2 (base kernel) | Exact SHA (ancestor of branch) |
| 728 | Host Kernel I/O Virtualization: Core SMMU | `fa1ffdb9e293` iommufd/selftest: Test iommufd_device_replace() | Included | Included | fa1ffdb9e293 (base kernel) | Exact SHA (ancestor of branch) |
| 729 | Host Kernel I/O Virtualization: Core SMMU | `7074d7bd67d4` iommufd: Add IOMMU_HWPT_ALLOC | Included | Included | 7074d7bd67d4 (base kernel) | Exact SHA (ancestor of branch) |
| 730 | Host Kernel I/O Virtualization: Core SMMU | `7a467e02b339` iommufd/selftest: Return the real idev id from selftest mock_domain | Included | Included | 7a467e02b339 (base kernel) | Exact SHA (ancestor of branch) |
| 731 | Host Kernel I/O Virtualization: Core SMMU | `6583c865dec5` iommufd/selftest: Add a selftest for IOMMU_HWPT_ALLOC | Included | Included | 6583c865dec5 (base kernel) | Exact SHA (ancestor of branch) |
| 732 | Host Kernel I/O Virtualization: Core SMMU | `89e07fd46809` vfio: Do not allow !ops->dma_unmap in vfio_pin/unpin_pages() | Included | Included | 89e07fd46809 (base kernel) | Exact SHA (ancestor of branch) |
| 733 | Host Kernel I/O Virtualization: Core SMMU | `5d5c85ff6246` iommufd: Allow passing in iopt_access_list_id to iopt_remove_access() | Included | Included | 5d5c85ff6246 (base kernel) | Exact SHA (ancestor of branch) |
| 734 | Host Kernel I/O Virtualization: Core SMMU | `9227da7816dd` iommufd: Add iommufd_access_change_ioas(_id) helpers | Included | Included | 9227da7816dd (base kernel) | Exact SHA (ancestor of branch) |
| 735 | Host Kernel I/O Virtualization: Core SMMU | `6129b59fcdf3` iommufd: Use iommufd_access_change_ioas in iommufd_access_destroy_object | Included | Included | 6129b59fcdf3 (base kernel) | Exact SHA (ancestor of branch) |
| 736 | Host Kernel I/O Virtualization: Core SMMU | `70c16123d865` iommufd: Add iommufd_access_replace() API | Included | Included | 70c16123d865 (base kernel) | Exact SHA (ancestor of branch) |
| 737 | Host Kernel I/O Virtualization: Core SMMU | `c154660b6e26` iommufd/selftest: Add IOMMU_TEST_OP_ACCESS_REPLACE_IOAS coverage | Included | Included | c154660b6e26 (base kernel) | Exact SHA (ancestor of branch) |
| 738 | Host Kernel I/O Virtualization: Core SMMU | `c157fd886199` vfio: Support IO page table replacement | Included | Included | c157fd886199 (base kernel) | Exact SHA (ancestor of branch) |
| 739 | Host Kernel I/O Virtualization: Core SMMU | `92766e1b953d` iommu: Move dev_iommu_ops() to private header | Included | Included | 92766e1b953d (base kernel) | Exact SHA (ancestor of branch) |
| 740 | Host Kernel I/O Virtualization: Core SMMU | `60fedb262bbc` iommu: Add new iommu op to get iommu hardware information | Included | Included | 60fedb262bbc (base kernel) | Exact SHA (ancestor of branch) |
| 741 | Host Kernel I/O Virtualization: Core SMMU | `55dd4023cead` iommufd: Add IOMMU_GET_HW_INFO | Included | Included | 55dd4023cead (base kernel) | Exact SHA (ancestor of branch) |
| 742 | Host Kernel I/O Virtualization: Core SMMU | `af4fde93c319` iommufd/selftest: Add coverage for IOMMU_GET_HW_INFO ioctl | Included | Included | af4fde93c319 (base kernel) | Exact SHA (ancestor of branch) |
| 743 | Host Kernel I/O Virtualization: Core SMMU | `55243393b06c` iommu/vt-d: Implement hw_info for iommu capability query | Included | Included | 55243393b06c (base kernel) | Exact SHA (ancestor of branch) |
| 744 | Host Kernel I/O Virtualization: Core SMMU | `54d606816b32` iommu: Add IOMMU_DOMAIN_NESTED | Included | Included | 54d606816b32 (base kernel) | Exact SHA (ancestor of branch) |
| 745 | Host Kernel I/O Virtualization: Core SMMU | `9744a7ab62cc` iommufd: Rename IOMMUFD_OBJ_HW_PAGETABLE to IOMMUFD_OBJ_HWPT_PAGING | Included | Included | 9744a7ab62cc (base kernel) | Exact SHA (ancestor of branch) |
| 746 | Host Kernel I/O Virtualization: Core SMMU | `58d84f430dc7` iommufd/device: Wrap IOMMUFD_OBJ_HWPT_PAGING-only configurations | Included | Included | 58d84f430dc7 (base kernel) | Exact SHA (ancestor of branch) |
| 747 | Host Kernel I/O Virtualization: Core SMMU | `89db31635c87` iommufd: Derive iommufd_hwpt_paging from iommufd_hw_pagetable | Included | Included | 89db31635c87 (base kernel) | Exact SHA (ancestor of branch) |
| 748 | Host Kernel I/O Virtualization: Core SMMU | `b5021cb264e6` iommufd: Share iommufd_hwpt_alloc with IOMMUFD_OBJ_HWPT_NESTED | Included | Included | b5021cb264e6 (base kernel) | Exact SHA (ancestor of branch) |
| 749 | Host Kernel I/O Virtualization: Core SMMU | `2bdabb8e82f5` iommu: Pass in parent domain with user_data to domain_alloc_user op | Included | Included | 2bdabb8e82f5 (base kernel) | Exact SHA (ancestor of branch) |
| 750 | Host Kernel I/O Virtualization: Core SMMU | `bd529dbb661d` iommufd: Add a nested HW pagetable object | Included | Included | bd529dbb661d (base kernel) | Exact SHA (ancestor of branch) |
| 751 | Host Kernel I/O Virtualization: Core SMMU | `e9d36c07bb78` iommu: Add iommu_copy_struct_from_user helper | Included | Included | e9d36c07bb78 (base kernel) | Exact SHA (ancestor of branch) |
| 752 | Host Kernel I/O Virtualization: Core SMMU | `65fe32f7a447` iommufd/selftest: Add nested domain allocation for mock domain | Included | Included | 65fe32f7a447 (base kernel) | Exact SHA (ancestor of branch) |
| 753 | Host Kernel I/O Virtualization: Core SMMU | `55a01657cbee` iommufd/selftest: Add coverage for IOMMU_HWPT_ALLOC with nested HWPTs | Included | Included | 55a01657cbee (base kernel) | Exact SHA (ancestor of branch) |
| 754 | Host Kernel I/O Virtualization: Core SMMU | `987a878e09c6` iommu/arm-smmu-v3: Move ctx_desc out of s1_cfg | Included | Included | 987a878e09c6 (base kernel) | Exact SHA (ancestor of branch) |
| 755 | Host Kernel I/O Virtualization: Core SMMU | `1f8588834016` iommu/arm-smmu-v3: Replace s1_cfg with cdtab_cfg | Included | Included | 1f8588834016 (base kernel) | Exact SHA (ancestor of branch) |
| 756 | Host Kernel I/O Virtualization: Core SMMU | `e3aad74c51a7` iommu/arm-smmu-v3: Encapsulate ctx_desc_cfg init in alloc_cd_tables | Included | Included | e3aad74c51a7 (base kernel) | Exact SHA (ancestor of branch) |
| 757 | Host Kernel I/O Virtualization: Core SMMU | `1228cc509fc6` iommu/arm-smmu-v3: move stall_enabled to the cd table | Included | Included | 1228cc509fc6 (base kernel) | Exact SHA (ancestor of branch) |
| 758 | Host Kernel I/O Virtualization: Core SMMU | `24503148c545` iommu/arm-smmu-v3: Refactor write_ctx_desc | Included | Included | 24503148c545 (base kernel) | Exact SHA (ancestor of branch) |
| 759 | Host Kernel I/O Virtualization: Core SMMU | `10e4968cd511` iommu/arm-smmu-v3: Move CD table to arm_smmu_master | Included | Included | 10e4968cd511 (base kernel) | Exact SHA (ancestor of branch) |
| 760 | Host Kernel I/O Virtualization: Core SMMU | `5e14313df2c8` iommu/arm-smmu-v3: Cleanup arm_smmu_domain_finalise | Included | Included | 5e14313df2c8 (base kernel) | Exact SHA (ancestor of branch) |
| 761 | Host Kernel I/O Virtualization: Core SMMU | `6032f58498b7` iommu/arm-smmu-v3: Update comment about STE liveness | Included | Included | 6032f58498b7 (base kernel) | Exact SHA (ancestor of branch) |
| 762 | Host Kernel I/O Virtualization: Core SMMU | `475918e9c4eb` iommu/arm-smmu-v3: Rename cdcfg to cd_table | Included | Included | 475918e9c4eb (base kernel) | Exact SHA (ancestor of branch) |
| 763 | Host Kernel I/O Virtualization: Core SMMU | `909f4abd1097` iommu: Add new iommu op to create domains owned by userspace | Included | Included | 909f4abd1097 (base kernel) | Exact SHA (ancestor of branch) |
| 764 | Host Kernel I/O Virtualization: Core SMMU | `7975b722087f` iommufd: Use the domain_alloc_user() op for domain allocation | Included | Included | 7975b722087f (base kernel) | Exact SHA (ancestor of branch) |
| 765 | Host Kernel I/O Virtualization: Core SMMU | `89d63875d80e` iommufd: Flow user flags for domain allocation to domain_alloc_user() | Included | Included | 89d63875d80e (base kernel) | Exact SHA (ancestor of branch) |
| 766 | Host Kernel I/O Virtualization: Core SMMU | `4ff542163397` iommufd: Support allocating nested parent domain | Included | Included | 4ff542163397 (base kernel) | Exact SHA (ancestor of branch) |
| 767 | Host Kernel I/O Virtualization: Core SMMU | `408663619fcf` iommufd/selftest: Add domain_alloc_user() support in iommu mock | Included | Included | 408663619fcf (base kernel) | Exact SHA (ancestor of branch) |
| 768 | Host Kernel I/O Virtualization: Core SMMU | `c97d1b20d383` iommu/vt-d: Add domain_alloc_user op | Included | Included | c97d1b20d383 (base kernel) | Exact SHA (ancestor of branch) |
| 769 | Host Kernel I/O Virtualization: Core SMMU | `a2cdecdf9d23` iommu/vt-d: Enhance capability check for nested parent domain allocation | Included | Included | a2cdecdf9d23 (base kernel) | Exact SHA (ancestor of branch) |
| 770 | Host Kernel I/O Virtualization: Core SMMU | `b5f9e63278d6` iommufd: Correct IOMMU_HWPT_ALLOC_NEST_PARENT description | Included | Included | b5f9e63278d6 (base kernel) | Exact SHA (ancestor of branch) |
| 771 | Host Kernel I/O Virtualization: Core SMMU | `53f0b020218f` vfio/iova_bitmap: Export more API symbols | Included | Included | 53f0b020218f (base kernel) | Exact SHA (ancestor of branch) |
| 772 | Host Kernel I/O Virtualization: Core SMMU | `8c9c727b6142` vfio: Move iova_bitmap into iommufd | Included | Included | 8c9c727b6142 (base kernel) | Exact SHA (ancestor of branch) |
| 773 | Host Kernel I/O Virtualization: Core SMMU | `13578d4ebe8b` iommufd/iova_bitmap: Move symbols to IOMMUFD namespace | Included | Included | 13578d4ebe8b (base kernel) | Exact SHA (ancestor of branch) |
| 774 | Host Kernel I/O Virtualization: Core SMMU | `750e2e902b71` iommu: Add iommu_domain ops for dirty tracking | Included | Included | 750e2e902b71 (base kernel) | Exact SHA (ancestor of branch) |
| 775 | Host Kernel I/O Virtualization: Core SMMU | `5f9bdbf4c658` iommufd: Add a flag to enforce dirty tracking on attach | Included | Included | 5f9bdbf4c658 (base kernel) | Exact SHA (ancestor of branch) |
| 776 | Host Kernel I/O Virtualization: Core SMMU | `e2a4b2947849` iommufd: Add IOMMU_HWPT_SET_DIRTY_TRACKING | Included | Included | e2a4b2947849 (base kernel) | Exact SHA (ancestor of branch) |
| 777 | Host Kernel I/O Virtualization: Core SMMU | `b9a60d6f850e` iommufd: Add IOMMU_HWPT_GET_DIRTY_BITMAP | Included | Included | b9a60d6f850e (base kernel) | Exact SHA (ancestor of branch) |
| 778 | Host Kernel I/O Virtualization: Core SMMU | `7623683857e5` iommufd: Add capabilities to IOMMU_GET_HW_INFO | Included | Included | 7623683857e5 (base kernel) | Exact SHA (ancestor of branch) |
| 779 | Host Kernel I/O Virtualization: Core SMMU | `609848132c71` iommufd: Add a flag to skip clearing of IOPTE dirty | Included | Included | 609848132c71 (base kernel) | Exact SHA (ancestor of branch) |
| 780 | Host Kernel I/O Virtualization: Core SMMU | `134288158a41` iommu/amd: Add domain_alloc_user based domain allocation | Included | Included | 134288158a41 (base kernel) | Exact SHA (ancestor of branch) |
| 781 | Host Kernel I/O Virtualization: Core SMMU | `421a511a293f` iommu/amd: Access/Dirty bit support in IOPTEs | Included | Included | 421a511a293f (base kernel) | Exact SHA (ancestor of branch) |
| 782 | Host Kernel I/O Virtualization: Core SMMU | `f35f22cc760e` iommu/vt-d: Access/Dirty bit support for SS domains | Included | Included | f35f22cc760e (base kernel) | Exact SHA (ancestor of branch) |
| 783 | Host Kernel I/O Virtualization: Core SMMU | `e04b23c8d4ed` iommufd/selftest: Expand mock_domain with dev_flags | Included | Included | e04b23c8d4ed (base kernel) | Exact SHA (ancestor of branch) |
| 784 | Host Kernel I/O Virtualization: Core SMMU | `266ce58989ba` iommufd/selftest: Test IOMMU_HWPT_ALLOC_DIRTY_TRACKING | Included | Included | 266ce58989ba (base kernel) | Exact SHA (ancestor of branch) |
| 785 | Host Kernel I/O Virtualization: Core SMMU | `7adf267d66d1` iommufd/selftest: Test IOMMU_HWPT_SET_DIRTY_TRACKING | Included | Included | 7adf267d66d1 (base kernel) | Exact SHA (ancestor of branch) |
| 786 | Host Kernel I/O Virtualization: Core SMMU | `a9af47e382a4` iommufd/selftest: Test IOMMU_HWPT_GET_DIRTY_BITMAP | Included | Included | a9af47e382a4 (base kernel) | Exact SHA (ancestor of branch) |
| 787 | Host Kernel I/O Virtualization: Core SMMU | `ae36fe70cea4` iommufd/selftest: Test out_capabilities in IOMMU_GET_HW_INFO | Included | Included | ae36fe70cea4 (base kernel) | Exact SHA (ancestor of branch) |
| 788 | Host Kernel I/O Virtualization: Core SMMU | `0795b305da89` iommufd/selftest: Test IOMMU_HWPT_GET_DIRTY_BITMAP_NO_CLEAR flag | Included | Included | 0795b305da89 (base kernel) | Exact SHA (ancestor of branch) |
| 789 | Host Kernel I/O Virtualization: Core SMMU | `2e22aac3ea9c` iommufd/selftest: Fix page-size check in iommufd_test_dirty() | Included | Included | 2e22aac3ea9c (base kernel) | Exact SHA (ancestor of branch) |
| 790 | Host Kernel I/O Virtualization: Core SMMU | `f35b88b66fbb` iommu: Add cache_invalidate_user op | Included | Included | f35b88b66fbb (base kernel) | Exact SHA (ancestor of branch) |
| 791 | Host Kernel I/O Virtualization: Core SMMU | `8c6eabae3807` iommufd: Add IOMMU_HWPT_INVALIDATE | Included | Included | 8c6eabae3807 (base kernel) | Exact SHA (ancestor of branch) |
| 792 | Host Kernel I/O Virtualization: Core SMMU | `77785117f9c7` iommu: Add iommu_copy_struct_from_user_array helper | Included | Included | 77785117f9c7 (base kernel) | Exact SHA (ancestor of branch) |
| 793 | Host Kernel I/O Virtualization: Core SMMU | `ac8691203c07` iommufd/selftest: Add mock_domain_cache_invalidate_user support | Included | Included | ac8691203c07 (base kernel) | Exact SHA (ancestor of branch) |
| 794 | Host Kernel I/O Virtualization: Core SMMU | `e1fa6640d58e` iommufd/selftest: Add IOMMU_TEST_OP_MD_CHECK_IOTLB test op | Included | Included | e1fa6640d58e (base kernel) | Exact SHA (ancestor of branch) |
| 795 | Host Kernel I/O Virtualization: Core SMMU | `bf26eb83fd3b` iommufd/selftest: Add coverage for IOMMU_HWPT_INVALIDATE ioctl | Included | Included | bf26eb83fd3b (base kernel) | Exact SHA (ancestor of branch) |
| 796 | Host Kernel I/O Virtualization: Core SMMU | `393a5778b72a` iommufd: Add data structure for Intel VT-d stage-1 cache invalidation | Included | Included | 393a5778b72a (base kernel) | Exact SHA (ancestor of branch) |
| 797 | Host Kernel I/O Virtualization: Core SMMU | `f6f3721244a8` iommu/vt-d: Add iotlb flush for nested domain | Included | Included | f6f3721244a8 (base kernel) | Exact SHA (ancestor of branch) |
| 798 | Host Kernel I/O Virtualization: Core SMMU | `8f23f5dba6b4` iommu: Change kconfig around IOMMU_SVA | Included | Included | 8f23f5dba6b4 (base kernel) | Exact SHA (ancestor of branch) |
| 799 | Host Kernel I/O Virtualization: Core SMMU | `5c79705d7ce8` iommu/vt-d: Remove mm->pasid in intel_sva_bind_mm() | Included | Included | 5c79705d7ce8 (base kernel) | Exact SHA (ancestor of branch) |
| 800 | Host Kernel I/O Virtualization: Core SMMU | `2396046d75d3` iommu: Add mm_get_enqcmd_pasid() helper function | Included | Included | 2396046d75d3 (base kernel) | Exact SHA (ancestor of branch) |
| 801 | Host Kernel I/O Virtualization: Core SMMU | `541a3e257d48` mm: Add structure to keep sva information | Included | Included | 541a3e257d48 (base kernel) | Exact SHA (ancestor of branch) |
| 802 | Host Kernel I/O Virtualization: Core SMMU | `092edaddb660` iommu: Support mm PASID 1:n with sva domains | Included | Included | 092edaddb660 (base kernel) | Exact SHA (ancestor of branch) |
| 803 | Host Kernel I/O Virtualization: Core SMMU | `1fa05c932dc7` mm: Deprecate pasid field | Included | Included | 1fa05c932dc7 (base kernel) | Exact SHA (ancestor of branch) |
| 804 | Host Kernel I/O Virtualization: Core SMMU | `00a9bc607043` iommu: Move iommu fault data to linux/iommu.h | Included | Included | 00a9bc607043 (base kernel) | Exact SHA (ancestor of branch) |
| 805 | Host Kernel I/O Virtualization: Core SMMU | `66014df73b30` iommu/arm-smmu-v3: Remove unrecoverable faults reporting | Included | Included | 66014df73b30 (base kernel) | Exact SHA (ancestor of branch) |
| 806 | Host Kernel I/O Virtualization: Core SMMU | `0edeab66eba8` iommu: Remove unrecoverable fault data | Included | Included | 0edeab66eba8 (base kernel) | Exact SHA (ancestor of branch) |
| 807 | Host Kernel I/O Virtualization: Core SMMU | `8b32a3bea262` iommu: Cleanup iopf data structure definitions | Included | Included | 8b32a3bea262 (base kernel) | Exact SHA (ancestor of branch) |
| 808 | Host Kernel I/O Virtualization: Core SMMU | `15fc60cdd2d2` iommu: Merge iopf_device_param into iommu_fault_param | Included | Included | 15fc60cdd2d2 (base kernel) | Exact SHA (ancestor of branch) |
| 809 | Host Kernel I/O Virtualization: Core SMMU | `1ff25d798e52` iommu: Remove iommu_[un]register_device_fault_handler() | Included | Included | 1ff25d798e52 (base kernel) | Exact SHA (ancestor of branch) |
| 810 | Host Kernel I/O Virtualization: Core SMMU | `3f02a9dc7000` iommu: Merge iommu_fault_event and iopf_fault | Included | Included | 3f02a9dc7000 (base kernel) | Exact SHA (ancestor of branch) |
| 811 | Host Kernel I/O Virtualization: Core SMMU | `24b5d268b5ab` iommu: Prepare for separating SVA and IOPF | Included | Included | 24b5d268b5ab (base kernel) | Exact SHA (ancestor of branch) |
| 812 | Host Kernel I/O Virtualization: Core SMMU | `351ffcb11ca0` iommu: Make iommu_queue_iopf() more generic | Included | Included | 351ffcb11ca0 (base kernel) | Exact SHA (ancestor of branch) |
| 813 | Host Kernel I/O Virtualization: Core SMMU | `17c51a0ea36b` iommu: Separate SVA and IOPF | Included | Included | 17c51a0ea36b (base kernel) | Exact SHA (ancestor of branch) |
| 814 | Host Kernel I/O Virtualization: Core SMMU | `cc7338e9d807` iommu: Refine locking for per-device fault data management | Included | Included | cc7338e9d807 (base kernel) | Exact SHA (ancestor of branch) |
| 815 | Host Kernel I/O Virtualization: Core SMMU | `a74c077b9021` iommu: Use refcount for fault data access | Included | Included | a74c077b9021 (base kernel) | Exact SHA (ancestor of branch) |
| 816 | Host Kernel I/O Virtualization: Core SMMU | `0095bf83554f` iommu: Improve iopf_queue_remove_device() | Included | Included | 0095bf83554f (base kernel) | Exact SHA (ancestor of branch) |
| 817 | Host Kernel I/O Virtualization: Core SMMU | `199112327135` iommu: Track iopf group instead of last fault | Included | Included | 199112327135 (base kernel) | Exact SHA (ancestor of branch) |
| 818 | Host Kernel I/O Virtualization: Core SMMU | `b554e396e51c` iommu: Make iopf_group_response() return void | Included | Included | b554e396e51c (base kernel) | Exact SHA (ancestor of branch) |
| 819 | Host Kernel I/O Virtualization: Core SMMU | `3dfa64aecbaf` iommu: Make iommu_report_device_fault() return void | Included | Included | 3dfa64aecbaf (base kernel) | Exact SHA (ancestor of branch) |
| 820 | Host Kernel I/O Virtualization: Core SMMU | `7da51af9125c` iommu/arm-smmu-v3: Make STE programming independent of the callers | Included | Included | 7da51af9125c (base kernel) | Exact SHA (ancestor of branch) |
| 821 | Host Kernel I/O Virtualization: Core SMMU | `7686aa5f8d61` iommu/arm-smmu-v3: Consolidate the STE generation for abort/bypass | Included | Included | 7686aa5f8d61 (base kernel) | Exact SHA (ancestor of branch) |
| 822 | Host Kernel I/O Virtualization: Core SMMU | `efe15df08727` iommu/arm-smmu-v3: Move the STE generation for S1 and S2 domains into functions | Included | Included | efe15df08727 (base kernel) | Exact SHA (ancestor of branch) |
| 823 | Host Kernel I/O Virtualization: Core SMMU | `71b0aa10b18d` iommu/arm-smmu-v3: Build the whole STE in arm_smmu_make_s2_domain_ste() | Included | Included | 71b0aa10b18d (base kernel) | Exact SHA (ancestor of branch) |
| 824 | Host Kernel I/O Virtualization: Core SMMU | `9f7c68911579` iommu/arm-smmu-v3: Hold arm_smmu_asid_lock during all of attach_dev | Included | Included | 9f7c68911579 (base kernel) | Exact SHA (ancestor of branch) |
| 825 | Host Kernel I/O Virtualization: Core SMMU | `65547275d769` iommu/arm-smmu-v3: Compute the STE only once for each master | Included | Included | 65547275d769 (base kernel) | Exact SHA (ancestor of branch) |
| 826 | Host Kernel I/O Virtualization: Core SMMU | `8c73c32c83ce` iommu/arm-smmu-v3: Do not change the STE twice during arm_smmu_attach_dev() | Included | Included | 8c73c32c83ce (base kernel) | Exact SHA (ancestor of branch) |
| 827 | Host Kernel I/O Virtualization: Core SMMU | `d2e053d73247` iommu/arm-smmu-v3: Put writing the context descriptor in the right order | Included | Included | d2e053d73247 (base kernel) | Exact SHA (ancestor of branch) |
| 828 | Host Kernel I/O Virtualization: Core SMMU | `d550ddc5b789` iommu/arm-smmu-v3: Pass smmu_domain to arm_enable/disable_ats() | Included | Included | d550ddc5b789 (base kernel) | Exact SHA (ancestor of branch) |
| 829 | Host Kernel I/O Virtualization: Core SMMU | `1b50017d39f6` iommu/arm-smmu-v3: Remove arm_smmu_master->domain | Included | Included | 1b50017d39f6 (base kernel) | Exact SHA (ancestor of branch) |
| 830 | Host Kernel I/O Virtualization: Core SMMU | `ae91f6552c30` iommu/arm-smmu-v3: Check that the RID domain is S1 in SVA | Included | Included | ae91f6552c30 (base kernel) | Exact SHA (ancestor of branch) |
| 831 | Host Kernel I/O Virtualization: Core SMMU | `12dacfb5b938` iommu/arm-smmu-v3: Add a global static IDENTITY domain | Included | Included | 12dacfb5b938 (base kernel) | Exact SHA (ancestor of branch) |
| 832 | Host Kernel I/O Virtualization: Core SMMU | `352bd64cd828` iommu/arm-smmu-v3: Add a global static BLOCKED domain | Included | Included | 352bd64cd828 (base kernel) | Exact SHA (ancestor of branch) |
| 833 | Host Kernel I/O Virtualization: Core SMMU | `d36464f40f29` iommu/arm-smmu-v3: Use the identity/blocked domain during release | Included | Included | d36464f40f29 (base kernel) | Exact SHA (ancestor of branch) |
| 834 | Host Kernel I/O Virtualization: Core SMMU | `d8cd200609cf` iommu/arm-smmu-v3: Pass arm_smmu_domain and arm_smmu_device to finalize | Included | Included | d8cd200609cf (base kernel) | Exact SHA (ancestor of branch) |
| 835 | Host Kernel I/O Virtualization: Core SMMU | `327e10b47ae9` iommu/arm-smmu-v3: Convert to domain_alloc_paging() | Included | Included | 327e10b47ae9 (base kernel) | Exact SHA (ancestor of branch) |
| 836 | Host Kernel I/O Virtualization: Core SMMU | `de31c3555412` iommu/arm-smmu-v3: Add an ops indirection to the STE code | Included | Included | de31c3555412 (base kernel) | Exact SHA (ancestor of branch) |
| 837 | Host Kernel I/O Virtualization: Core SMMU | `78a5fbe8395b` iommu/arm-smmu-v3: Make CD programming use arm_smmu_write_entry() | Included | Included | 78a5fbe8395b (base kernel) | Exact SHA (ancestor of branch) |
| 838 | Host Kernel I/O Virtualization: Core SMMU | `e9d1e4ff74b9` iommu/arm-smmu-v3: Move the CD generation for S1 domains into a function | Included | Included | e9d1e4ff74b9 (base kernel) | Exact SHA (ancestor of branch) |
| 839 | Host Kernel I/O Virtualization: Core SMMU | `af8f0b83ea2b` iommu/arm-smmu-v3: Consolidate clearing a CD table entry | Included | Included | af8f0b83ea2b (base kernel) | Exact SHA (ancestor of branch) |
| 840 | Host Kernel I/O Virtualization: Core SMMU | `b2f4c0fcf094` iommu/arm-smmu-v3: Make arm_smmu_alloc_cd_ptr() | Included | Included | b2f4c0fcf094 (base kernel) | Exact SHA (ancestor of branch) |
| 841 | Host Kernel I/O Virtualization: Core SMMU | `13abe4faac43` iommu/arm-smmu-v3: Allocate the CD table entry in advance | Included | Included | 13abe4faac43 (base kernel) | Exact SHA (ancestor of branch) |
| 842 | Host Kernel I/O Virtualization: Core SMMU | `7b87c93c8b86` iommu/arm-smmu-v3: Move the CD generation for SVA into a function | Included | Included | 7b87c93c8b86 (base kernel) | Exact SHA (ancestor of branch) |
| 843 | Host Kernel I/O Virtualization: Core SMMU | `04905c17f648` iommu/arm-smmu-v3: Build the whole CD in arm_smmu_make_s1_cd() | Included | Included | 04905c17f648 (base kernel) | Exact SHA (ancestor of branch) |
| 844 | Host Kernel I/O Virtualization: Core SMMU | `56e1a4cc2588` iommu/arm-smmu-v3: Add unit tests for arm_smmu_write_entry | Included | Included | 56e1a4cc2588 (base kernel) | Exact SHA (ancestor of branch) |
| 845 | Host Kernel I/O Virtualization: Core SMMU | `e8e4398d53f9` iommu/arm-smmu-v3: Add a type for the CD entry | Included | Included | e8e4398d53f9 (base kernel) | Exact SHA (ancestor of branch) |
| 846 | Host Kernel I/O Virtualization: Core SMMU | `86e5ca098dd9` iommu/arm-smmu-v3: Do not ATC invalidate the entire domain | Included | Included | 86e5ca098dd9 (base kernel) | Exact SHA (ancestor of branch) |
| 847 | Host Kernel I/O Virtualization: Core SMMU | `fdc69d39e77f` iommu/arm-smmu-v3: Do not allow a SVA domain to be set on the wrong PASID | Included | Included | fdc69d39e77f (base kernel) | Exact SHA (ancestor of branch) |
| 848 | Host Kernel I/O Virtualization: Core SMMU | `14678219cf40` iommu: Introduce domain attachment handle | Included | Included | 14678219cf40 (base kernel) | Exact SHA (ancestor of branch) |
| 849 | Host Kernel I/O Virtualization: Core SMMU | `3e7f57d1ef3f` iommu: Remove sva handle list | Included | Included | 3e7f57d1ef3f (base kernel) | Exact SHA (ancestor of branch) |
| 850 | Host Kernel I/O Virtualization: Core SMMU | `06cdcc32d657` iommu: Add attach handle to struct iopf_group | Included | Included | 06cdcc32d657 (base kernel) | Exact SHA (ancestor of branch) |
| 851 | Host Kernel I/O Virtualization: Core SMMU | `8519e689834a` iommu: Extend domain attach group with handle support | Included | Included | 8519e689834a (base kernel) | Exact SHA (ancestor of branch) |
| 852 | Host Kernel I/O Virtualization: Core SMMU | `c714f15860fc` iommufd: Add fault and response message definitions | Included | Included | c714f15860fc (base kernel) | Exact SHA (ancestor of branch) |
| 853 | Host Kernel I/O Virtualization: Core SMMU | `07838f7fd529` iommufd: Add iommufd fault object | Included | Included | 07838f7fd529 (base kernel) | Exact SHA (ancestor of branch) |
| 854 | Host Kernel I/O Virtualization: Core SMMU | `b7d8833677ba` iommufd: Fault-capable hwpt attach/detach/replace | Included | Included | b7d8833677ba (base kernel) | Exact SHA (ancestor of branch) |
| 855 | Host Kernel I/O Virtualization: Core SMMU | `34765cbc679c` iommufd: Associate fault object with iommufd_hw_pgtable | Included | Included | 34765cbc679c (base kernel) | Exact SHA (ancestor of branch) |
| 856 | Host Kernel I/O Virtualization: Core SMMU | `ddee19971081` iommufd/selftest: Add IOPF support for mock device | Included | Included | ddee19971081 (base kernel) | Exact SHA (ancestor of branch) |
| 857 | Host Kernel I/O Virtualization: Core SMMU | `d1211768b62d` iommufd/selftest: Add coverage for IOPF test | Included | Included | d1211768b62d (base kernel) | Exact SHA (ancestor of branch) |
| 858 | Host Kernel I/O Virtualization: Core SMMU | `52acd7d8a413` iommu/arm-smmu-v3: Add support for domain_alloc_user fn | Included | Included | 52acd7d8a413 (base kernel) | Exact SHA (ancestor of branch) |
| 859 | Host Kernel I/O Virtualization: Core SMMU | `2f8d6178b4fe` iommu/arm-smmu-v3: Add feature detection for HTTU | Included | Included | 2f8d6178b4fe (base kernel) | Exact SHA (ancestor of branch) |
| 860 | Host Kernel I/O Virtualization: Core SMMU | `4fe88fd8b4ae` iommu/io-pgtable-arm: Add read_and_clear_dirty() support | Included | Included | 4fe88fd8b4ae (base kernel) | Exact SHA (ancestor of branch) |
| 861 | Host Kernel I/O Virtualization: Core SMMU | `eb054d67b21a` iommu/arm-smmu-v3: Add support for dirty tracking in domain alloc | Included | Included | eb054d67b21a (base kernel) | Exact SHA (ancestor of branch) |
| 862 | Host Kernel I/O Virtualization: Core SMMU | `25c776dd03b3` iommu/arm-smmu-v3: Enable HTTU for stage1 with io-pgtable mapping | Included | Included | 25c776dd03b3 (base kernel) | Exact SHA (ancestor of branch) |
| 863 | Host Kernel I/O Virtualization: Core SMMU | `ec61f820a2ff` iommufd/selftest: Fix dirty bitmap tests with u8 bitmaps | Included | Included | ec61f820a2ff (base kernel) | Exact SHA (ancestor of branch) |
| 864 | Host Kernel I/O Virtualization: Core SMMU | `9560393b830b` iommufd/selftest: Fix iommufd_test_dirty() to handle <u8 bitmaps | Included | Included | 9560393b830b (base kernel) | Exact SHA (ancestor of branch) |
| 865 | Host Kernel I/O Virtualization: Core SMMU | `33335584eb78` iommufd/selftest: Add tests for <= u8 bitmap sizes | Included | Included | 33335584eb78 (base kernel) | Exact SHA (ancestor of branch) |
| 866 | Host Kernel I/O Virtualization: Core SMMU | `ffa3c799ce15` iommufd/selftest: Fix tests to use MOCK_PAGE_SIZE based buffer sizes | Included | Included | ffa3c799ce15 (base kernel) | Exact SHA (ancestor of branch) |
| 867 | Host Kernel I/O Virtualization: Core SMMU | `dceb5304d726` iommufd/selftest: Do not record head iova to better match iommu drivers | Included | Included | dceb5304d726 (base kernel) | Exact SHA (ancestor of branch) |
| 868 | Host Kernel I/O Virtualization: Core SMMU | `792583656f55` iommufd/iova_bitmap: Check iova_bitmap_done() after set ahead | Included | Included | 792583656f55 (base kernel) | Exact SHA (ancestor of branch) |
| 869 | Host Kernel I/O Virtualization: Core SMMU | `a84c690e10ae` iommufd/iova_bitmap: Cache mapped length in iova_bitmap_map struct | Included | Included | a84c690e10ae (base kernel) | Exact SHA (ancestor of branch) |
| 870 | Host Kernel I/O Virtualization: Core SMMU | `781bc08797a2` iommufd/iova_bitmap: Move initial pinning to iova_bitmap_for_each() | Included | Included | 781bc08797a2 (base kernel) | Exact SHA (ancestor of branch) |
| 871 | Host Kernel I/O Virtualization: Core SMMU | `00fa1a89917f` iommufd/iova_bitmap: Consolidate iova_bitmap_set exit conditionals | Included | Included | 00fa1a89917f (base kernel) | Exact SHA (ancestor of branch) |
| 872 | Host Kernel I/O Virtualization: Core SMMU | `7a7bba16244a` iommufd/iova_bitmap: Dynamic pinning on iova_bitmap_set() | Included | Included | 7a7bba16244a (base kernel) | Exact SHA (ancestor of branch) |
| 873 | Host Kernel I/O Virtualization: Core SMMU | `53e6b65693b6` iommufd/iova_bitmap: Remove iterator logic | Included | Included | 53e6b65693b6 (base kernel) | Exact SHA (ancestor of branch) |
| 874 | Host Kernel I/O Virtualization: Core SMMU | `c84c5ab76c9c` iommu/arm-smmu-v3: Do not zero the strtab twice | Included | Included | c84c5ab76c9c (base kernel) | Exact SHA (ancestor of branch) |
| 875 | Host Kernel I/O Virtualization: Core SMMU | `a4d75360f7a6` iommu/arm-smmu-v3: Shrink the strtab l1_desc array | Included | Included | a4d75360f7a6 (base kernel) | Exact SHA (ancestor of branch) |
| 876 | Host Kernel I/O Virtualization: Core SMMU | `ce410410f1a7` iommu/arm-smmu-v3: Add arm_smmu_strtab_l1/2_idx() | Included | Included | ce410410f1a7 (base kernel) | Exact SHA (ancestor of branch) |
| 877 | Host Kernel I/O Virtualization: Core SMMU | `abb4f9d323a8` iommu/arm-smmu-v3: Add types for each level of the 2 level stream table | Included | Included | abb4f9d323a8 (base kernel) | Exact SHA (ancestor of branch) |
| 878 | Host Kernel I/O Virtualization: Core SMMU | `85196f54743d` iommu/arm-smmu-v3: Reorganize struct arm_smmu_strtab_cfg | Included | Included | 85196f54743d (base kernel) | Exact SHA (ancestor of branch) |
| 879 | Host Kernel I/O Virtualization: Core SMMU | `8c153ef95697` iommu/arm-smmu-v3: Remove strtab_base/cfg | Included | Included | 8c153ef95697 (base kernel) | Exact SHA (ancestor of branch) |
| 880 | Host Kernel I/O Virtualization: Core SMMU | `47b2de35cab2` iommu/arm-smmu-v3: Do not use devm for the cd table allocations | Included | Included | 47b2de35cab2 (base kernel) | Exact SHA (ancestor of branch) |
| 881 | Host Kernel I/O Virtualization: Core SMMU | `c0a25a96dee9` iommu/arm-smmu-v3: Shrink the cdtab l1_desc array | Included | Included | c0a25a96dee9 (base kernel) | Exact SHA (ancestor of branch) |
| 882 | Host Kernel I/O Virtualization: Core SMMU | `7c567eb1e1d2` iommu/arm-smmu-v3: Add types for each level of the CD table | Included | Included | 7c567eb1e1d2 (base kernel) | Exact SHA (ancestor of branch) |
| 883 | Host Kernel I/O Virtualization: Core SMMU | `e3b1be2e73db` iommu/arm-smmu-v3: Reorganize struct arm_smmu_ctx_desc_cfg | Included | Included | e3b1be2e73db (base kernel) | Exact SHA (ancestor of branch) |
| 884 | Host Kernel I/O Virtualization: Core SMMU | `a2bb820e862d` iommu/arm-smmu-v3: Use the new rb tree helpers | Included | Included | a2bb820e862d (base kernel) | Exact SHA (ancestor of branch) |
| 885 | Host Kernel I/O Virtualization: Core SMMU | `b2f44814680b` iommufd/device: Enforce reserved IOVA also when attached to hwpt_nested | Included | Included | b2f44814680b (base kernel) | Exact SHA (ancestor of branch) |
| 886 | Host Kernel I/O Virtualization: Core SMMU | `af048ec9c051` iommu/arm-smmu-v3: Fix a NULL vs IS_ERR() check | Included | Included | af048ec9c051 (base kernel) | Exact SHA (ancestor of branch) |
| 887 | Host Kernel I/O Virtualization: Core SMMU | `1d4684fbe88d` iommufd: Reorder include files | Included | Included | 1d4684fbe88d (base kernel) | Exact SHA (ancestor of branch) |
| 888 | Host Kernel I/O Virtualization: Core SMMU | `79ea4a496ab5` iommufd/selftest: Fix buffer read overrrun in the dirty test | Included | Included | 79ea4a496ab5 (base kernel) | Exact SHA (ancestor of branch) |
| 889 | Host Kernel I/O Virtualization: Core SMMU | `8f6887349b2f` iommufd: Protect against overflow of ALIGN() during iova allocation | Included | Included | 8f6887349b2f (base kernel) | Exact SHA (ancestor of branch) |
| 890 | Host Kernel I/O Virtualization: Core SMMU | `73183ad6ea51` iommufd: Check the domain owner of the parent before creating a nesting domain | Included | Included | 73183ad6ea51 (base kernel) | Exact SHA (ancestor of branch) |
| 891 | Host Kernel I/O Virtualization: Core SMMU | `f63237f54cf1` iommu/arm-smmu-v3: Fix last_sid_idx calculation for sid_bits==32 | Included | Included | f63237f54cf1 (base kernel) | Exact SHA (ancestor of branch) |
| 892 | Host Kernel I/O Virtualization: Core SMMU | `7de7d35429aa` iommu/arm-smmu-v3: Convert comma to semicolon | Included | Included | 7de7d35429aa (base kernel) | Exact SHA (ancestor of branch) |
| 893 | Host Kernel I/O Virtualization: Core SMMU | `35890f85573c` vfio: Remove VFIO_TYPE1_NESTING_IOMMU | Included | Included | 35890f85573c (base kernel) | Exact SHA (ancestor of branch) |
| 894 | Host Kernel I/O Virtualization: Core SMMU | `1b8655bb8d97` ACPICA: IORT: Update for revision E.f | Included | Included | 1b8655bb8d97 (base kernel) | Exact SHA (ancestor of branch) |
| 895 | Host Kernel I/O Virtualization: Core SMMU | `807404d66fcf` ACPI/IORT: Support CANWBS memory access flag | Included | Included | 807404d66fcf (base kernel) | Exact SHA (ancestor of branch) |
| 896 | Host Kernel I/O Virtualization: Core SMMU | `e89573cf4a13` iommu/arm-smmu-v3: Report IOMMU_CAP_ENFORCE_CACHE_COHERENCY for CANWBS | Included | Included | e89573cf4a13 (base kernel) | Exact SHA (ancestor of branch) |
| 897 | Host Kernel I/O Virtualization: Core SMMU | `6912ec91828b` iommu/arm-smmu-v3: Support IOMMU_GET_HW_INFO via struct arm_smmu_hw_info | Included | Included | 6912ec91828b (base kernel) | Exact SHA (ancestor of branch) |
| 898 | Host Kernel I/O Virtualization: Core SMMU | `874b87c7539f` iommu/arm-smmu-v3: Implement IOMMU_HWPT_ALLOC_NEST_PARENT | Included | Included | 874b87c7539f (base kernel) | Exact SHA (ancestor of branch) |
| 899 | Host Kernel I/O Virtualization: Core SMMU | `f6681abd4139` iommu/arm-smmu-v3: Expose the arm_smmu_attach interface | Included | Included | f6681abd4139 (base kernel) | Exact SHA (ancestor of branch) |
| 900 | Host Kernel I/O Virtualization: Core SMMU | `69d9b312f38a` iommu/arm-smmu-v3: Support IOMMU_VIOMMU_ALLOC | Included | Included | 69d9b312f38a (base kernel) | Exact SHA (ancestor of branch) |
| 901 | Host Kernel I/O Virtualization: Core SMMU | `1e8be08d1c91` iommu/arm-smmu-v3: Support IOMMU_DOMAIN_NESTED | Included | Included | 1e8be08d1c91 (base kernel) | Exact SHA (ancestor of branch) |
| 902 | Host Kernel I/O Virtualization: Core SMMU | `67e4fe398513` iommu/arm-smmu-v3: Use S2FWB for NESTED domains | Included | Included | 67e4fe398513 (base kernel) | Exact SHA (ancestor of branch) |
| 903 | Host Kernel I/O Virtualization: Core SMMU | `f27298a82ba0` iommu/arm-smmu-v3: Allow ATS for IOMMU_DOMAIN_NESTED | Included | Included | f27298a82ba0 (base kernel) | Exact SHA (ancestor of branch) |
| 904 | Host Kernel I/O Virtualization: Core SMMU | `d68beb276ba2` iommu/arm-smmu-v3: Support IOMMU_HWPT_INVALIDATE using a VIOMMU object | Included | Included | d68beb276ba2 (base kernel) | Exact SHA (ancestor of branch) |
| 905 | Host Kernel I/O Virtualization: Core SMMU | `d1b3dad9de79` iommufd: Move struct iommufd_object to public iommufd header | Included | Included | d1b3dad9de79 (base kernel) | Exact SHA (ancestor of branch) |
| 906 | Host Kernel I/O Virtualization: Core SMMU | `7d4f46c2372d` iommufd: Move _iommufd_object_alloc helper to a sharable file | Included | Included | 7d4f46c2372d (base kernel) | Exact SHA (ancestor of branch) |
| 907 | Host Kernel I/O Virtualization: Core SMMU | `6b22d562fcd6` iommufd: Introduce IOMMUFD_OBJ_VIOMMU and its related struct | Included | Included | 6b22d562fcd6 (base kernel) | Exact SHA (ancestor of branch) |
| 908 | Host Kernel I/O Virtualization: Core SMMU | `d56d1e8405a9` iommufd: Verify object in iommufd_object_finalize/abort() | Included | Included | d56d1e8405a9 (base kernel) | Exact SHA (ancestor of branch) |
| 909 | Host Kernel I/O Virtualization: Core SMMU | `4db97c21ed07` iommufd/viommu: Add IOMMU_VIOMMU_ALLOC ioctl | Included | Included | 4db97c21ed07 (base kernel) | Exact SHA (ancestor of branch) |
| 910 | Host Kernel I/O Virtualization: Core SMMU | `69d2689e57f5` iommufd: Add alloc_domain_nested op to iommufd_viommu_ops | Included | Included | 69d2689e57f5 (base kernel) | Exact SHA (ancestor of branch) |
| 911 | Host Kernel I/O Virtualization: Core SMMU | `13a750180fc8` iommufd: Allow pt_id to carry viommu_id for IOMMU_HWPT_ALLOC | Included | Included | 13a750180fc8 (base kernel) | Exact SHA (ancestor of branch) |
| 912 | Host Kernel I/O Virtualization: Core SMMU | `fd6b853f50c8` iommufd/selftest: Add container_of helpers | Included | Included | fd6b853f50c8 (base kernel) | Exact SHA (ancestor of branch) |
| 913 | Host Kernel I/O Virtualization: Core SMMU | `18f819901d53` iommufd/selftest: Prepare for mock_viommu_alloc_domain_nested() | Included | Included | 18f819901d53 (base kernel) | Exact SHA (ancestor of branch) |
| 914 | Host Kernel I/O Virtualization: Core SMMU | `86070569450e` iommufd/selftest: Add refcount to mock_iommu_device | Included | Included | 86070569450e (base kernel) | Exact SHA (ancestor of branch) |
| 915 | Host Kernel I/O Virtualization: Core SMMU | `db70827a8827` iommufd/selftest: Add IOMMU_VIOMMU_TYPE_SELFTEST | Included | Included | db70827a8827 (base kernel) | Exact SHA (ancestor of branch) |
| 916 | Host Kernel I/O Virtualization: Core SMMU | `7156cd9ef245` iommufd/selftest: Add IOMMU_VIOMMU_ALLOC test coverage | Included | Included | 7156cd9ef245 (base kernel) | Exact SHA (ancestor of branch) |
| 917 | Host Kernel I/O Virtualization: Core SMMU | `87210b100e49` Documentation: userspace-api: iommufd: Update vIOMMU | Included | Included | 87210b100e49 (base kernel) | Exact SHA (ancestor of branch) |
| 918 | Host Kernel I/O Virtualization: Core SMMU | `0ce5c2477af2` iommufd/viommu: Add IOMMUFD_OBJ_VDEVICE and IOMMU_VDEVICE_ALLOC ioctl | Included | Included | 0ce5c2477af2 (base kernel) | Exact SHA (ancestor of branch) |
| 919 | Host Kernel I/O Virtualization: Core SMMU | `5778c75703c6` iommufd/selftest: Add IOMMU_VDEVICE_ALLOC test coverage | Included | Included | 5778c75703c6 (base kernel) | Exact SHA (ancestor of branch) |
| 920 | Host Kernel I/O Virtualization: Core SMMU | `67db79dc1a41` iommu/viommu: Add cache_invalidate to iommufd_viommu_ops | Included | Included | 67db79dc1a41 (base kernel) | Exact SHA (ancestor of branch) |
| 921 | Host Kernel I/O Virtualization: Core SMMU | `54ce69e36c71` iommufd: Allow hwpt_id to carry viommu_id for IOMMU_HWPT_INVALIDATE | Included | Included | 54ce69e36c71 (base kernel) | Exact SHA (ancestor of branch) |
| 922 | Host Kernel I/O Virtualization: Core SMMU | `4f2e59ccb698` iommu: Add iommu_copy_struct_from_full_user_array helper | Included | Included | 4f2e59ccb698 (base kernel) | Exact SHA (ancestor of branch) |
| 923 | Host Kernel I/O Virtualization: Core SMMU | `c747e67978ff` iommufd/viommu: Add iommufd_viommu_find_dev helper | Included | Included | c747e67978ff (base kernel) | Exact SHA (ancestor of branch) |
| 924 | Host Kernel I/O Virtualization: Core SMMU | `d6563aa2a830` iommufd/selftest: Add mock_viommu_cache_invalidate | Included | Included | d6563aa2a830 (base kernel) | Exact SHA (ancestor of branch) |
| 925 | Host Kernel I/O Virtualization: Core SMMU | `576ad6eb45d6` iommufd/selftest: Add IOMMU_TEST_OP_DEV_CHECK_CACHE test command | Included | Included | 576ad6eb45d6 (base kernel) | Exact SHA (ancestor of branch) |
| 926 | Host Kernel I/O Virtualization: Core SMMU | `49ad12771924` iommufd/selftest: Add vIOMMU coverage for IOMMU_HWPT_INVALIDATE ioctl | Included | Included | 49ad12771924 (base kernel) | Exact SHA (ancestor of branch) |
| 927 | Host Kernel I/O Virtualization: Core SMMU | `b047c0644f4e` Documentation: userspace-api: iommufd: Update vDEVICE | Included | Included | b047c0644f4e (base kernel) | Exact SHA (ancestor of branch) |
| 928 | Host Kernel I/O Virtualization: Core SMMU | `b45a3777ceab` iommu: Pass old domain to set_dev_pasid op | Included | Included | b45a3777ceab (base kernel) | Exact SHA (ancestor of branch) |
| 929 | Host Kernel I/O Virtualization: Core SMMU | `9bd008f1a915` iommu/vt-d: Add a helper to flush cache for updating present pasid entry | Included | Included | 9bd008f1a915 (base kernel) | Exact SHA (ancestor of branch) |
| 930 | Host Kernel I/O Virtualization: Core SMMU | `2cb5ff623d95` iommu/vt-d: Refactor the pasid setup helpers | Included | Included | 2cb5ff623d95 (base kernel) | Exact SHA (ancestor of branch) |
| 931 | Host Kernel I/O Virtualization: Core SMMU | `7543ee63e811` iommu/vt-d: Add pasid replace helpers | Included | Included | 7543ee63e811 (base kernel) | Exact SHA (ancestor of branch) |
| 932 | Host Kernel I/O Virtualization: Core SMMU | `d93cf86cc66a` iommu/vt-d: Consolidate the struct dev_pasid_info add/remove | Included | Included | d93cf86cc66a (base kernel) | Exact SHA (ancestor of branch) |
| 933 | Host Kernel I/O Virtualization: Core SMMU | `a1deee90a2cd` iommu/vt-d: Add iommu_domain_did() to get did | Included | Included | a1deee90a2cd (base kernel) | Exact SHA (ancestor of branch) |
| 934 | Host Kernel I/O Virtualization: Core SMMU | `c8596d65b267` iommu/vt-d: Make intel_iommu_set_dev_pasid() to handle domain replacement | Included | Included | c8596d65b267 (base kernel) | Exact SHA (ancestor of branch) |
| 935 | Host Kernel I/O Virtualization: Core SMMU | `c33e20869c59` iommu/vt-d: Limit intel_iommu_set_dev_pasid() for paging domain | Included | Included | c33e20869c59 (base kernel) | Exact SHA (ancestor of branch) |
| 936 | Host Kernel I/O Virtualization: Core SMMU | `cfb31f194a1c` iommu/vt-d: Make intel_svm_set_dev_pasid() support domain replacement | Included | Included | cfb31f194a1c (base kernel) | Exact SHA (ancestor of branch) |
| 937 | Host Kernel I/O Virtualization: Core SMMU | `9bc18d283d9a` iommu/vt-d: Make identity_domain_set_dev_pasid() to handle domain replacement | Included | Included | 9bc18d283d9a (base kernel) | Exact SHA (ancestor of branch) |
| 938 | Host Kernel I/O Virtualization: Core SMMU | `67f6f56b5912` iommu/vt-d: Add set_dev_pasid callback for nested domain | Included | Included | 67f6f56b5912 (base kernel) | Exact SHA (ancestor of branch) |
| 939 | Host Kernel I/O Virtualization: Core SMMU | `e9f1f727e63a` iommu/arm-smmu-v3: Make set_dev_pasid() op support replace | Included | Included | e9f1f727e63a (base kernel) | Exact SHA (ancestor of branch) |
| 940 | Host Kernel I/O Virtualization: Core SMMU | `980e3016ebcc` iommu: Make set_dev_pasid op support domain replacement | Included | Included | 980e3016ebcc (base kernel) | Exact SHA (ancestor of branch) |
| 941 | Host Kernel I/O Virtualization: Core SMMU | `64214c2b9536` iommu: Add ops->domain_alloc_nested() | Included | Included | 64214c2b9536 (base kernel) | Exact SHA (ancestor of branch) |
| 942 | Host Kernel I/O Virtualization: Core SMMU | `d53764723ecd` iommu: Rename ops->domain_alloc_user() to domain_alloc_paging_flags() | Included | Included | d53764723ecd (base kernel) | Exact SHA (ancestor of branch) |
| 943 | Host Kernel I/O Virtualization: Core SMMU | `6d026e6d48cd` iommu/arm-smmu-v3: Import IOMMUFD module namespace | Included | Included | 6d026e6d48cd (base kernel) | Exact SHA (ancestor of branch) |
| 944 | Host Kernel I/O Virtualization: Core SMMU | `af7f4780514f` iommufd: Fix out_fput in iommufd_fault_alloc() | Included | Included | af7f4780514f (base kernel) | Exact SHA (ancestor of branch) |
| 945 | Host Kernel I/O Virtualization: Core SMMU | `a8c9df25f90e` iommufd/selftest: Cover IOMMU_FAULT_QUEUE_ALLOC in iommufd_fail_nth | Included | Included | a8c9df25f90e (base kernel) | Exact SHA (ancestor of branch) |
| 946 | Host Kernel I/O Virtualization: Core SMMU | `541b967f5a91` iommu: Refactor __iommu_domain_alloc() | Included | Included | 541b967f5a91 (base kernel) | Exact SHA (ancestor of branch) |
| 947 | Host Kernel I/O Virtualization: Core SMMU | `20858d4ebb42` iommu: Introduce iommu_paging_domain_alloc_flags() | Included | Included | 20858d4ebb42 (base kernel) | Exact SHA (ancestor of branch) |
| 948 | Host Kernel I/O Virtualization: Core SMMU | `b7a0855eb95f` iommu: Add new flag to explictly request PASID capable domain | Included | Included | b7a0855eb95f (base kernel) | Exact SHA (ancestor of branch) |
| 949 | Host Kernel I/O Virtualization: Core SMMU | `60c30aa6afa2` iommu/arm-smmu-v3: Enhance domain_alloc_user() to allocate PASID capable domain | Included | Included | 60c30aa6afa2 (base kernel) | Exact SHA (ancestor of branch) |
| 950 | Host Kernel I/O Virtualization: Core SMMU | `b0ffdb23e94f` iommu/amd: Add helper function to check GIOSUP/GTSUP | Included | Included | b0ffdb23e94f (base kernel) | Exact SHA (ancestor of branch) |
| 951 | Host Kernel I/O Virtualization: Core SMMU | `d15f55d645a8` iommu/amd: Move V2 page table support check to early_amd_iommu_init() | Included | Included | d15f55d645a8 (base kernel) | Exact SHA (ancestor of branch) |
| 952 | Host Kernel I/O Virtualization: Core SMMU | `b3c989083dab` iommu/amd: Separate page table setup from domain allocation | Included | Included | b3c989083dab (base kernel) | Exact SHA (ancestor of branch) |
| 953 | Host Kernel I/O Virtualization: Core SMMU | `a005ef62f992` iommu/amd: Pass page table type as param to pdom_setup_pgtable() | Included | Included | a005ef62f992 (base kernel) | Exact SHA (ancestor of branch) |
| 954 | Host Kernel I/O Virtualization: Core SMMU | `ce2cd175469f` iommu/amd: Enhance amd_iommu_domain_alloc_user() | Included | Included | ce2cd175469f (base kernel) | Exact SHA (ancestor of branch) |
| 955 | Host Kernel I/O Virtualization: Core SMMU | `4402f2627d30` iommu/amd: Implement global identity domain | Included | Included | 4402f2627d30 (base kernel) | Exact SHA (ancestor of branch) |
| 956 | Host Kernel I/O Virtualization: Core SMMU | `4208849ec7a6` iommu: Put domain allocation in __iommu_group_alloc_blocking_domain() | Included | Included | 4208849ec7a6 (base kernel) | Exact SHA (ancestor of branch) |
| 957 | Host Kernel I/O Virtualization: Core SMMU | `4490ccc45fb7` iommu: Create __iommu_alloc_identity_domain() | Included | Included | 4490ccc45fb7 (base kernel) | Exact SHA (ancestor of branch) |
| 958 | Host Kernel I/O Virtualization: Core SMMU | `43ca55f5555b` iommu/arm-smmu-v3: Introduce struct arm_smmu_event | Included | Included | 43ca55f5555b (base kernel) | Exact SHA (ancestor of branch) |
| 959 | Host Kernel I/O Virtualization: Core SMMU | `d814b70b9b90` iommu/arm-smmu-v3: Log better event records | Included | Included | d814b70b9b90 (base kernel) | Exact SHA (ancestor of branch) |
| 960 | Host Kernel I/O Virtualization: Core SMMU | `48e7b8e284e5` iommu/arm-smmu-v3: Remove arm_smmu_domain_finalise() during attach | Included | Included | 48e7b8e284e5 (base kernel) | Exact SHA (ancestor of branch) |
| 961 | Host Kernel I/O Virtualization: Core SMMU | `bb857c5c0150` iommu/arm-smmu-v3: Make domain_alloc_paging_flags() directly determine the S1/S2 | Included | Included | bb857c5c0150 (base kernel) | Exact SHA (ancestor of branch) |
| 962 | Host Kernel I/O Virtualization: Core SMMU | `cdfb9840fcc6` iommu/arm-smmu-v3: Remove domain_alloc_paging() | Included | Included | cdfb9840fcc6 (base kernel) | Exact SHA (ancestor of branch) |
| 963 | Host Kernel I/O Virtualization: Core SMMU | `d61927d784e2` iommufd/selftest: Remove domain_alloc_paging() | Included | Included | d61927d784e2 (base kernel) | Exact SHA (ancestor of branch) |
| 964 | Host Kernel I/O Virtualization: Core SMMU | `11534b4de2a1` iommufd: Deal with IOMMU_HWPT_FAULT_ID_VALID in iommufd core | Included | Included | 11534b4de2a1 (base kernel) | Exact SHA (ancestor of branch) |
| 965 | Host Kernel I/O Virtualization: Core SMMU | `442003f3a842` iommufd: Keep OBJ/IOCTL lists in an alphabetical order | Included | Included | 442003f3a842 (base kernel) | Exact SHA (ancestor of branch) |
| 966 | Host Kernel I/O Virtualization: Core SMMU | `3f4818ec1390` iommufd/fault: Destroy response and mutex in iommufd_fault_destroy() | Included | Included | 3f4818ec1390 (base kernel) | Exact SHA (ancestor of branch) |
| 967 | Host Kernel I/O Virtualization: Core SMMU | `3d49020a327c` iommufd/fault: Use a separate spinlock to protect fault->deliver list | Included | Included | 3d49020a327c (base kernel) | Exact SHA (ancestor of branch) |
| 968 | Host Kernel I/O Virtualization: Core SMMU | `e721f619e3ec` iommufd: Fix struct iommu_hwpt_pgfault init and padding | Included | Included | e721f619e3ec (base kernel) | Exact SHA (ancestor of branch) |
| 969 | Host Kernel I/O Virtualization: Core SMMU | `fb3de9f9b085` iommu: Prevent pasid attach if no ops->remove_dev_pasid | Included | Included | fb3de9f9b085 (base kernel) | Exact SHA (ancestor of branch) |
| 970 | Host Kernel I/O Virtualization: Core SMMU | `1fbf73425f51` iommu: Consolidate the ops->remove_dev_pasid usage into a helper | Included | Included | 1fbf73425f51 (base kernel) | Exact SHA (ancestor of branch) |
| 971 | Host Kernel I/O Virtualization: Core SMMU | `b18301b9156a` iommu: Detaching pasid by attaching to the blocked_domain | Included | Included | b18301b9156a (base kernel) | Exact SHA (ancestor of branch) |
| 972 | Host Kernel I/O Virtualization: Core SMMU | `ef181762cb54` iommu/arm-smmu-v3: Make the blocked domain support PASID | Included | Included | ef181762cb54 (base kernel) | Exact SHA (ancestor of branch) |
| 973 | Host Kernel I/O Virtualization: Core SMMU | `4f0bdab175d6` iommu/vt-d: Make the blocked domain support PASID | Included | Included | 4f0bdab175d6 (base kernel) | Exact SHA (ancestor of branch) |
| 974 | Host Kernel I/O Virtualization: Core SMMU | `5f5363888239` iommu/amd: Make the blocked domain support PASID | Included | Included | 5f5363888239 (base kernel) | Exact SHA (ancestor of branch) |
| 975 | Host Kernel I/O Virtualization: Core SMMU | `647b7aad1949` iommu: Remove the remove_dev_pasid op | Included | Included | 647b7aad1949 (base kernel) | Exact SHA (ancestor of branch) |
| 976 | Host Kernel I/O Virtualization: Core SMMU | `1f7df3a69174` genirq/msi: Store the IOMMU IOVA directly in msi_desc instead of iommu_cookie | Included | Included | 1f7df3a69174 (base kernel) | Exact SHA (ancestor of branch) |
| 977 | Host Kernel I/O Virtualization: Core SMMU | `9349887e9300` genirq/msi: Refactor iommu_dma_compose_msi_msg() | Included | Included | 9349887e9300 (base kernel) | Exact SHA (ancestor of branch) |
| 978 | Host Kernel I/O Virtualization: Core SMMU | `288683c92b1a` iommu: Make iommu_dma_prepare_msi() into a generic operation | Included | Included | 288683c92b1a (base kernel) | Exact SHA (ancestor of branch) |
| 979 | Host Kernel I/O Virtualization: Core SMMU | `96093fe54f48` irqchip: Have CONFIG_IRQ_MSI_IOMMU be selected by irqchips that need it | Included | Included | 96093fe54f48 (base kernel) | Exact SHA (ancestor of branch) |
| 980 | Host Kernel I/O Virtualization: Core SMMU | `748706d7ca06` iommu: Turn fault_data to iommufd private pointer | Included | Included | 748706d7ca06 (base kernel) | Exact SHA (ancestor of branch) |
| 981 | Host Kernel I/O Virtualization: Core SMMU | `40f5175d0eb7` iommufd: Implement sw_msi support natively | Included | Included | 40f5175d0eb7 (base kernel) | Exact SHA (ancestor of branch) |
| 982 | Host Kernel I/O Virtualization: Core SMMU | `fb21b1568ada` iommufd: Make attach_handle generic than fault specific | Included | Included | fb21b1568ada (base kernel) | Exact SHA (ancestor of branch) |
| 983 | Host Kernel I/O Virtualization: Core SMMU | `dc10ba25d43f` iommufd/fault: Remove iommufd_fault_domain_attach/detach/replace_dev() | Included | Included | dc10ba25d43f (base kernel) | Exact SHA (ancestor of branch) |
| 984 | Host Kernel I/O Virtualization: Core SMMU | `6aa63a4ec947` iommu: Sort out domain user data | Included | Included | 6aa63a4ec947 (base kernel) | Exact SHA (ancestor of branch) |
| 985 | Host Kernel I/O Virtualization: Core SMMU | `ec031e1b35de` iommufd: Move iommufd_sw_msi and related functions to driver.c | Included | Included | ec031e1b35de (base kernel) | Exact SHA (ancestor of branch) |
| 986 | Host Kernel I/O Virtualization: Core SMMU | `06d54f00f3f5` iommu: Drop sw_msi from iommu_domain | Included | Included | 06d54f00f3f5 (base kernel) | Exact SHA (ancestor of branch) |
| 987 | Host Kernel I/O Virtualization: Core SMMU | `ada14b9f1aab` iommu: Require passing new handles to APIs supporting handle | Included | Included | ada14b9f1aab (base kernel) | Exact SHA (ancestor of branch) |
| 988 | Host Kernel I/O Virtualization: Core SMMU | `8a9e1e773f60` iommu: Introduce a replace API for device pasid | Included | Included | 8a9e1e773f60 (base kernel) | Exact SHA (ancestor of branch) |
| 989 | Host Kernel I/O Virtualization: Core SMMU | `03c9b102bea6` iommufd: Pass @pasid through the device attach/replace path | Included | Included | 03c9b102bea6 (base kernel) | Exact SHA (ancestor of branch) |
| 990 | Host Kernel I/O Virtualization: Core SMMU | `bc06f7f66de4` iommufd/device: Only add reserved_iova in non-pasid path | Included | Included | bc06f7f66de4 (base kernel) | Exact SHA (ancestor of branch) |
| 991 | Host Kernel I/O Virtualization: Core SMMU | `2eaa7f845e14` iommufd/device: Replace idev->igroup with local variable | Included | Included | 2eaa7f845e14 (base kernel) | Exact SHA (ancestor of branch) |
| 992 | Host Kernel I/O Virtualization: Core SMMU | `ba1de6cd41d0` iommufd/device: Add helper to detect the first attach of a group | Included | Included | ba1de6cd41d0 (base kernel) | Exact SHA (ancestor of branch) |
| 993 | Host Kernel I/O Virtualization: Core SMMU | `75f990aef38e` iommufd/device: Wrap igroup->hwpt and igroup->device_list into attach struct | Included | Included | 75f990aef38e (base kernel) | Exact SHA (ancestor of branch) |
| 994 | Host Kernel I/O Virtualization: Core SMMU | `831b40f8416c` iommufd/device: Replace device_list with device_array | Included | Included | 831b40f8416c (base kernel) | Exact SHA (ancestor of branch) |
| 995 | Host Kernel I/O Virtualization: Core SMMU | `c0e301b2978d` iommufd/device: Add pasid_attach array to track per-PASID attach | Included | Included | c0e301b2978d (base kernel) | Exact SHA (ancestor of branch) |
| 996 | Host Kernel I/O Virtualization: Core SMMU | `ff3f014ebb1e` iommufd: Enforce PASID-compatible domain in PASID path | Included | Included | ff3f014ebb1e (base kernel) | Exact SHA (ancestor of branch) |
| 997 | Host Kernel I/O Virtualization: Core SMMU | `2fb69c602d57` iommufd: Support pasid attach/replace | Included | Included | 2fb69c602d57 (base kernel) | Exact SHA (ancestor of branch) |
| 998 | Host Kernel I/O Virtualization: Core SMMU | `4c3f4f432c2d` iommufd: Enforce PASID-compatible domain for RID | Included | Included | 4c3f4f432c2d (base kernel) | Exact SHA (ancestor of branch) |
| 999 | Host Kernel I/O Virtualization: Core SMMU | `ce15c13e7a14` iommu/vt-d: Add IOMMU_HWPT_ALLOC_PASID support | Included | Included | ce15c13e7a14 (base kernel) | Exact SHA (ancestor of branch) |
| 1000 | Host Kernel I/O Virtualization: Core SMMU | `dbc5f37b4f8a` iommufd: Allow allocating PASID-compatible domain | Included | Included | dbc5f37b4f8a (base kernel) | Exact SHA (ancestor of branch) |
| 1001 | Host Kernel I/O Virtualization: Core SMMU | `9eb59204d519` iommufd/selftest: Add set_dev_pasid in mock iommu | Included | Included | 9eb59204d519 (base kernel) | Exact SHA (ancestor of branch) |
| 1002 | Host Kernel I/O Virtualization: Core SMMU | `068e14025158` iommufd/selftest: Add a helper to get test device | Included | Included | 068e14025158 (base kernel) | Exact SHA (ancestor of branch) |
| 1003 | Host Kernel I/O Virtualization: Core SMMU | `c1b52b0a97ae` iommufd/selftest: Add test ops to test pasid attach/detach | Included | Included | c1b52b0a97ae (base kernel) | Exact SHA (ancestor of branch) |
| 1004 | Host Kernel I/O Virtualization: Core SMMU | `d57a1fb34255` iommufd/selftest: Add coverage for iommufd pasid attach/detach | Included | Included | d57a1fb34255 (base kernel) | Exact SHA (ancestor of branch) |
| 1005 | Host Kernel I/O Virtualization: Core SMMU | `7fe6b987166b` ida: Add ida_find_first_range() | Included | Included | 7fe6b987166b (base kernel) | Exact SHA (ancestor of branch) |
| 1006 | Host Kernel I/O Virtualization: Core SMMU | `290641346d0d` vfio-iommufd: Support pasid [at/de]tach for physical VFIO devices | Included | Included | 290641346d0d (base kernel) | Exact SHA (ancestor of branch) |
| 1007 | Host Kernel I/O Virtualization: Core SMMU | `ad744ed5dd8b` vfio: VFIO_DEVICE_[AT/DE]TACH_IOMMUFD_PT support pasid | Included | Included | ad744ed5dd8b (base kernel) | Exact SHA (ancestor of branch) |
| 1008 | Host Kernel I/O Virtualization: Core SMMU | `803f97298e7d` iommufd: Extend IOMMU_GET_HW_INFO to report PASID capability | Included | Included | 803f97298e7d (base kernel) | Exact SHA (ancestor of branch) |
| 1009 | Host Kernel I/O Virtualization: Core SMMU | `6d9500bb1ff8` iommufd/selftest: Add coverage for reporting max_pasid_log2 via IOMMU_HW_INFO | Included | Included | 6d9500bb1ff8 (base kernel) | Exact SHA (ancestor of branch) |
| 1010 | Host Kernel I/O Virtualization: Core SMMU | `b00d24997a11` iommu/arm-smmu-v3: Fix iommu_device_probe bug due to duplicated stream ids | Included | Included | b00d24997a11 (base kernel) | Exact SHA (ancestor of branch) |
| 1011 | Host Kernel I/O Virtualization: Core SMMU | `be5a2d3f8f97` iommu/arm-smmu-v3: Fix incorrect return in arm_smmu_attach_dev | Included | Included | be5a2d3f8f97 (base kernel) | Exact SHA (ancestor of branch) |
| 1012 | Host Kernel I/O Virtualization: Core SMMU | `a25e7962db0d` PCI/P2PDMA: Refactor the p2pdma mapping helpers | Included | Included | a25e7962db0d (base kernel) | Exact SHA (ancestor of branch) |
| 1013 | Host Kernel I/O Virtualization: Core SMMU | `ca2c2e4a78c6` dma-mapping: move the PCI P2PDMA mapping helpers to pci-p2pdma.h | Included | Included | ca2c2e4a78c6 (base kernel) | Exact SHA (ancestor of branch) |
| 1014 | Host Kernel I/O Virtualization: Core SMMU | `5c87cffe2d38` iommu: generalize the batched sync after map interface | Included | Included | 5c87cffe2d38 (base kernel) | Exact SHA (ancestor of branch) |
| 1015 | Host Kernel I/O Virtualization: Core SMMU | `dc2e69294358` iommu: add kernel-doc for iommu_unmap_fast | Included | Included | dc2e69294358 (base kernel) | Exact SHA (ancestor of branch) |
| 1016 | Host Kernel I/O Virtualization: Core SMMU | `393cf700e624` dma-mapping: Provide an interface to allow allocate IOVA | Included | Included | 393cf700e624 (base kernel) | Exact SHA (ancestor of branch) |
| 1017 | Host Kernel I/O Virtualization: Core SMMU | `ed18a46262be` iommu/dma: Factor out a iommu_dma_map_swiotlb helper | Included | Included | ed18a46262be (base kernel) | Exact SHA (ancestor of branch) |
| 1018 | Host Kernel I/O Virtualization: Core SMMU | `433a76207dcf` dma-mapping: Implement link/unlink ranges API | Included | Included | 433a76207dcf (base kernel) | Exact SHA (ancestor of branch) |
| 1019 | Host Kernel I/O Virtualization: Core SMMU | `5f3b133a23c5` dma-mapping: add a dma_need_unmap helper | Included | Included | 5f3b133a23c5 (base kernel) | Exact SHA (ancestor of branch) |
| 1020 | Host Kernel I/O Virtualization: Core SMMU | `3ee7d9496342` docs: core-api: document the IOVA-based API | Included | Included | 3ee7d9496342 (base kernel) | Exact SHA (ancestor of branch) |
| 1021 | Host Kernel I/O Virtualization: Core SMMU | `eadaa8b255f3` dma-mapping: introduce new DMA attribute to indicate MMIO memory | Included | Included | eadaa8b255f3 (base kernel) | Exact SHA (ancestor of branch) |
| 1022 | Host Kernel I/O Virtualization: Core SMMU | `c288d657dd51` iommu/dma: implement DMA_ATTR_MMIO for dma_iova_link(). | Included | Included | c288d657dd51 (base kernel) | Exact SHA (ancestor of branch) |
| 1023 | Host Kernel I/O Virtualization: Core SMMU | `e9e81d86fee6` dma-debug: refactor to use physical addresses for page mapping | Included | Included | e9e81d86fee6 (base kernel) | Exact SHA (ancestor of branch) |
| 1024 | Host Kernel I/O Virtualization: Core SMMU | `76bb7c49f50c` dma-mapping: rename trace_dma_*map_page to trace_dma_*map_phys | Included | Included | 76bb7c49f50c (base kernel) | Exact SHA (ancestor of branch) |
| 1025 | Host Kernel I/O Virtualization: Core SMMU | `513559f73700` iommu/dma: rename iommu_dma_*map_page to iommu_dma_*map_phys | Included | Included | 513559f73700 (base kernel) | Exact SHA (ancestor of branch) |
| 1026 | Host Kernel I/O Virtualization: Core SMMU | `f9374de14c0e` iommu/dma: implement DMA_ATTR_MMIO for iommu_dma_(un)map_phys() | Included | Included | f9374de14c0e (base kernel) | Exact SHA (ancestor of branch) |
| 1027 | Host Kernel I/O Virtualization: Core SMMU | `e53d29f957b3` dma-mapping: convert dma_direct_*map_page to be phys_addr_t based | Included | Included | e53d29f957b3 (base kernel) | Exact SHA (ancestor of branch) |
| 1028 | Host Kernel I/O Virtualization: Core SMMU | `6eb1e769b2c1` kmsan: convert kmsan_handle_dma to use physical addresses | Included | Included | 6eb1e769b2c1 (base kernel) | Exact SHA (ancestor of branch) |
| 1029 | Host Kernel I/O Virtualization: Core SMMU | `18c9cbb042c9` dma-mapping: implement DMA_ATTR_MMIO for dma_(un)map_page_attrs() | Included | Included | 18c9cbb042c9 (base kernel) | Exact SHA (ancestor of branch) |
| 1030 | Host Kernel I/O Virtualization: Core SMMU | `bf0ecb3c3239` xen: swiotlb: Open code map_resource callback | Included | Included | bf0ecb3c3239 (base kernel) | Exact SHA (ancestor of branch) |
| 1031 | Host Kernel I/O Virtualization: Core SMMU | `f7326196a781` dma-mapping: export new dma_*map_phys() interface | Included | Included | f7326196a781 (base kernel) | Exact SHA (ancestor of branch) |
| 1032 | Host Kernel I/O Virtualization: Core SMMU | `e1d69da24fb8` mm/hmm: migrate to physical address-based DMA mapping API | Included | Included | e1d69da24fb8 (base kernel) | Exact SHA (ancestor of branch) |
| 1033 | Host Kernel I/O Virtualization: Core SMMU | `ec818caebc08` mm/hmm: properly take MMIO path | Included | Included | ec818caebc08 (base kernel) | Exact SHA (ancestor of branch) |
| 1034 | Host Kernel I/O Virtualization: Core SMMU | `f58ef9d1d135` PCI/P2PDMA: Separate the mmap() support from the core logic | Included | Included | f58ef9d1d135 (base kernel) | Exact SHA (ancestor of branch) |
| 1035 | Host Kernel I/O Virtualization: Core SMMU | `d4504262f745` PCI/P2PDMA: Simplify bus address mapping API | Included | Included | d4504262f745 (base kernel) | Exact SHA (ancestor of branch) |
| 1036 | Host Kernel I/O Virtualization: Core SMMU | `372d6d1b8ae3` PCI/P2PDMA: Refactor to separate core P2P functionality from memory allocation | Included | Included | 372d6d1b8ae3 (base kernel) | Exact SHA (ancestor of branch) |
| 1037 | Host Kernel I/O Virtualization: Core SMMU | `395698bd2cd7` PCI/P2PDMA: Provide an access to pci_p2pdma_map_type() function | Included | Included | 395698bd2cd7 (base kernel) | Exact SHA (ancestor of branch) |
| 1038 | Host Kernel I/O Virtualization: Core SMMU | `50d44fce53b6` PCI/P2PDMA: Document DMABUF model | Included | Included | 50d44fce53b6 (base kernel) | Exact SHA (ancestor of branch) |
| 1039 | Host Kernel I/O Virtualization: Core SMMU | `3aa31a8bb11e` dma-buf: provide phys_vec to scatter-gather mapping routine | Included | Included | 3aa31a8bb11e (base kernel) | Exact SHA (ancestor of branch) |
| 1040 | Host Kernel I/O Virtualization: Core SMMU | `64a5dedcff80` vfio: Export vfio device get and put registration helpers | Included | Included | 64a5dedcff80 (base kernel) | Exact SHA (ancestor of branch) |
| 1041 | Host Kernel I/O Virtualization: Core SMMU | `47d13c939d89` vfio/pci: Share the core device pointer while invoking feature functions | Included | Included | 47d13c939d89 (base kernel) | Exact SHA (ancestor of branch) |
| 1042 | Host Kernel I/O Virtualization: Core SMMU | `35c3503908d3` vfio/pci: Enable peer-to-peer DMA transactions by default | Included | Included | 35c3503908d3 (base kernel) | Exact SHA (ancestor of branch) |
| 1043 | Host Kernel I/O Virtualization: Core SMMU | `5d74781ebc86` vfio/pci: Add dma-buf export support for MMIO regions | Included | Included | 5d74781ebc86 (base kernel) | Exact SHA (ancestor of branch) |
| 1044 | Host Kernel I/O Virtualization: Core SMMU | `5415d887db0e` vfio/nvgrace: Support get_dmabuf_phys | Included | Included | 5415d887db0e (base kernel) | Exact SHA (ancestor of branch) |
| 1045 | Host Kernel I/O Virtualization: Core SMMU | `590d74568030` dma-buf: fix integer overflow in fill_sg_entry() for buffers >= 8GiB | Included | Included | 590d74568030 (base kernel) | Exact SHA (ancestor of branch) |
| 1046 | Host Kernel I/O Virtualization: Core SMMU | `96ce2aeb15bd` vfio/pci: Add vfio_pci_dma_buf_iommufd_map() | Included | Included | 96ce2aeb15bd (base kernel) | Exact SHA (ancestor of branch) |
| 1047 | Host Kernel I/O Virtualization: Core SMMU | `71db84a092c3` iommufd: Add DMABUF to iopt_pages | Included | Included | 71db84a092c3 (base kernel) | Exact SHA (ancestor of branch) |
| 1048 | Host Kernel I/O Virtualization: Core SMMU | `71e2409a0c85` iommufd: Do not map/unmap revoked DMABUFs | Included | Included | 71e2409a0c85 (base kernel) | Exact SHA (ancestor of branch) |
| 1049 | Host Kernel I/O Virtualization: Core SMMU | `fc7063abd98e` iommufd: Allow a DMABUF to be revoked | Included | Included | fc7063abd98e (base kernel) | Exact SHA (ancestor of branch) |
| 1050 | Host Kernel I/O Virtualization: Core SMMU | `3114c674401e` iommufd: Allow MMIO pages in a batch | Included | Included | 3114c674401e (base kernel) | Exact SHA (ancestor of branch) |
| 1051 | Host Kernel I/O Virtualization: Core SMMU | `74014a4b55f5` iommufd: Have pfn_reader process DMABUF iopt_pages | Included | Included | 74014a4b55f5 (base kernel) | Exact SHA (ancestor of branch) |
| 1052 | Host Kernel I/O Virtualization: Core SMMU | `217725f0b2c3` iommufd: Have iopt_map_file_pages convert the fd to a file | Included | Included | 217725f0b2c3 (base kernel) | Exact SHA (ancestor of branch) |
| 1053 | Host Kernel I/O Virtualization: Core SMMU | `44ebaa1744fd` iommufd: Accept a DMABUF through IOMMU_IOAS_MAP_FILE | Included | Included | 44ebaa1744fd (base kernel) | Exact SHA (ancestor of branch) |
| 1054 | Host Kernel I/O Virtualization: Core SMMU | `d2041f1f11dd` iommufd/selftest: Add some tests for the dmabuf flow | Included | Included | d2041f1f11dd (base kernel) | Exact SHA (ancestor of branch) |
| 1055 | Host Kernel I/O Virtualization: Core SMMU | `81c45c62dc3e` iommu/arm-smmu-v3-iommufd: Allow attaching nested domain for GBPA cases | Included | Included | 81c45c62dc3e (base kernel) | Exact SHA (ancestor of branch) |
| 1056 | Host Kernel I/O Virtualization: Core SMMU | `9ee5d1766c8b` mm/hugetlb: fix incorrect error return from hugetlb_reserve_pages() | Included | Included | 9ee5d1766c8b (base kernel) | Exact SHA (ancestor of branch) |
| 1057 | Host Kernel I/O Virtualization: Core SMMU | `2781f2a930ab` iommu/arm-smmu-v3: Add update_safe bits to fix STE update sequence | Included | Included | 2781f2a930ab (base kernel) | Exact SHA (ancestor of branch) |
| 1058 | Host Kernel I/O Virtualization: Core SMMU | `f3c1d372dbb8` iommu/arm-smmu-v3: Mark STE MEV safe when computing the update sequence | Included | Included | f3c1d372dbb8 (base kernel) | Exact SHA (ancestor of branch) |
| 1059 | Host Kernel I/O Virtualization: Core SMMU | `7cad80048595` iommu/arm-smmu-v3: Mark EATS_TRANS safe when computing the update sequence | Included | Included | 7cad80048595 (base kernel) | Exact SHA (ancestor of branch) |
| 1060 | Host Kernel I/O Virtualization: Core SMMU | `a4f976edcb87` iommu/arm-smmu-v3-test: Add nested s1bypass/s1dssbypass coverage | Included | Included | a4f976edcb87 (base kernel) | Exact SHA (ancestor of branch) |
| 1061 | Host Kernel I/O Virtualization: Core SMMU | `a45dd3466302` iommu/arm-smmu-v3: Do not set disable_ats unless vSTE is Translate | Included | Included | a45dd3466302 (base kernel) | Exact SHA (ancestor of branch) |
| 1062 | Host Kernel I/O Virtualization: Core SMMU | `a82efb8747d1` iommu: Add device ATS supported capability | Missing | Included | f2493f005dc9 (main-next only) | Subject + diff match |
| 1063 | Host Kernel I/O Virtualization: Core SMMU | `a11661a58c06` iommufd: Report ATS not supported status via IOMMU_GET_HW_INFO | Missing | Included | e77c29e9ec19 (main-next only) | Subject + diff match |
| 1064 | Guest Kernel I/O Virtualization: vCMDQ | `56ae8866f3b4` iommu/arm-smmu-v3: Issue a batch of commands to the same cmdq | Included | Included | 56ae8866f3b4 (base kernel) | Exact SHA (ancestor of branch) |
| 1065 | Guest Kernel I/O Virtualization: vCMDQ | `2ea1f0120f90` iommu/arm-smmu-v3: Pass in cmdq pointer to arm_smmu_cmdq_build_sync_cmd | Included | Included | 2ea1f0120f90 (base kernel) | Exact SHA (ancestor of branch) |
| 1066 | Guest Kernel I/O Virtualization: vCMDQ | `e736c895c45b` iommu/arm-smmu-v3: Pass in cmdq pointer to arm_smmu_cmdq_init | Included | Included | e736c895c45b (base kernel) | Exact SHA (ancestor of branch) |
| 1067 | Guest Kernel I/O Virtualization: vCMDQ | `a7a08b857a32` iommu/arm-smmu-v3: Make symbols public for CONFIG_TEGRA241_CMDQV | Included | Included | a7a08b857a32 (base kernel) | Exact SHA (ancestor of branch) |
| 1068 | Guest Kernel I/O Virtualization: vCMDQ | `b935a5b1c670` iommu/arm-smmu-v3: Add ARM_SMMU_OPT_TEGRA241_CMDQV | Included | Included | b935a5b1c670 (base kernel) | Exact SHA (ancestor of branch) |
| 1069 | Guest Kernel I/O Virtualization: vCMDQ | `6f3f9ff43d00` iommu/arm-smmu-v3: Add acpi_smmu_iort_probe_model for impl | Included | Included | 6f3f9ff43d00 (base kernel) | Exact SHA (ancestor of branch) |
| 1070 | Guest Kernel I/O Virtualization: vCMDQ | `6de80d619203` iommu/arm-smmu-v3: Add struct arm_smmu_impl_ops | Included | Included | 6de80d619203 (base kernel) | Exact SHA (ancestor of branch) |
| 1071 | Guest Kernel I/O Virtualization: vCMDQ | `918eb5c856f6` iommu/arm-smmu-v3: Add in-kernel support for NVIDIA Tegra241 (Grace) CMDQV | Included | Included | 918eb5c856f6 (base kernel) | Exact SHA (ancestor of branch) |
| 1072 | Guest Kernel I/O Virtualization: vCMDQ | `f59e85490712` iommu/arm-smmu-v3: Start a new batch if new command is not supported | Included | Included | f59e85490712 (base kernel) | Exact SHA (ancestor of branch) |
| 1073 | Guest Kernel I/O Virtualization: vCMDQ | `a9d40285bdef` iommu/tegra241-cmdqv: Limit CMDs for VCMDQs of a guest owned VINTF | Included | Included | a9d40285bdef (base kernel) | Exact SHA (ancestor of branch) |
| 1074 | Guest Kernel I/O Virtualization: vCMDQ | `db184a1ced56` iommu/tegra241-cmdqv: Fix -Wformat-truncation warnings in lvcmdq_error_header | Included | Included | db184a1ced56 (base kernel) | Exact SHA (ancestor of branch) |
| 1075 | Guest Kernel I/O Virtualization: vCMDQ | `086a3c40ebd0` iommu/tegra241-cmdqv: Fix ioremap() error handling in probe() | Included | Included | 086a3c40ebd0 (base kernel) | Exact SHA (ancestor of branch) |
| 1076 | Guest Kernel I/O Virtualization: vCMDQ | `483e0bd8883a` iommu/tegra241-cmdqv: Do not allocate vcmdq until dma_set_mask_and_coherent | Included | Included | 483e0bd8883a (base kernel) | Exact SHA (ancestor of branch) |
| 1077 | Guest Kernel I/O Virtualization: vCMDQ | `2408b81f817b` iommu/tegra241-cmdqv: Drop static at local variable | Included | Included | 2408b81f817b (base kernel) | Exact SHA (ancestor of branch) |
| 1078 | Guest Kernel I/O Virtualization: vCMDQ | `a3799717b881` iommu/tegra241-cmdqv: Fix alignment failure at max_n_shift | Included | Included | a3799717b881 (base kernel) | Exact SHA (ancestor of branch) |
| 1079 | Guest Kernel I/O Virtualization: vCMDQ | `1f806218164d` iommu/tegra241-cmdqv: do not use smp_processor_id in preemptible context | Included | Included | 1f806218164d (base kernel) | Exact SHA (ancestor of branch) |
| 1080 | Guest Kernel I/O Virtualization: vCMDQ | `89edbe88db28` iommu/tegra241-cmdqv: Staticize cmdqv_debugfs_dir | Included | Included | 89edbe88db28 (base kernel) | Exact SHA (ancestor of branch) |
| 1081 | Guest Kernel I/O Virtualization: vCMDQ | `5492f0c4085a` iommu/tegra241-cmdqv: Fix unused variable warning | Included | Included | 5492f0c4085a (base kernel) | Exact SHA (ancestor of branch) |
| 1082 | Guest Kernel I/O Virtualization: vCMDQ | `e94dc6ddda8d` iommu/tegra241-cmdqv: Read SMMU IDR1.CMDQS instead of hardcoding | Included | Included | e94dc6ddda8d (base kernel) | Exact SHA (ancestor of branch) |
| 1083 | Host Kernel I/O Virtualization: vCMDQ | `dbf00d7d8912` iommufd/fault: Move two fault functions out of the header | Included | Included | dbf00d7d8912 (base kernel) | Exact SHA (ancestor of branch) |
| 1084 | Host Kernel I/O Virtualization: vCMDQ | `927dabc9aa4d` iommufd/fault: Add an iommufd_fault_init() helper | Included | Included | 927dabc9aa4d (base kernel) | Exact SHA (ancestor of branch) |
| 1085 | Host Kernel I/O Virtualization: vCMDQ | `5426a78bebef` iommufd: Abstract an iommufd_eventq from iommufd_fault | Included | Included | 5426a78bebef (base kernel) | Exact SHA (ancestor of branch) |
| 1086 | Host Kernel I/O Virtualization: vCMDQ | `0507f337fc0c` iommufd: Rename fault.c to eventq.c | Included | Included | 0507f337fc0c (base kernel) | Exact SHA (ancestor of branch) |
| 1087 | Host Kernel I/O Virtualization: vCMDQ | `e36ba5ab808e` iommufd: Add IOMMUFD_OBJ_VEVENTQ and IOMMUFD_CMD_VEVENTQ_ALLOC | Included | Included | e36ba5ab808e (base kernel) | Exact SHA (ancestor of branch) |
| 1088 | Host Kernel I/O Virtualization: vCMDQ | `ea94b211c548` iommufd/viommu: Add iommufd_viommu_get_vdev_id helper | Included | Included | ea94b211c548 (base kernel) | Exact SHA (ancestor of branch) |
| 1089 | Host Kernel I/O Virtualization: vCMDQ | `e8e1ef9b77a7` iommufd/viommu: Add iommufd_viommu_report_event helper | Included | Included | e8e1ef9b77a7 (base kernel) | Exact SHA (ancestor of branch) |
| 1090 | Host Kernel I/O Virtualization: vCMDQ | `941d0719aa66` iommufd/selftest: Require vdev_id when attaching to a nested domain | Included | Included | 941d0719aa66 (base kernel) | Exact SHA (ancestor of branch) |
| 1091 | Host Kernel I/O Virtualization: vCMDQ | `b3cc0b7599cc` iommufd/selftest: Add IOMMU_TEST_OP_TRIGGER_VEVENT for vEVENTQ coverage | Included | Included | b3cc0b7599cc (base kernel) | Exact SHA (ancestor of branch) |
| 1092 | Host Kernel I/O Virtualization: vCMDQ | `97717a1f283f` iommufd/selftest: Add IOMMU_VEVENTQ_ALLOC test coverage | Included | Included | 97717a1f283f (base kernel) | Exact SHA (ancestor of branch) |
| 1093 | Host Kernel I/O Virtualization: vCMDQ | `2ec0458eb0e5` Documentation: userspace-api: iommufd: Update FAULT and VEVENTQ | Included | Included | 2ec0458eb0e5 (base kernel) | Exact SHA (ancestor of branch) |
| 1094 | Host Kernel I/O Virtualization: vCMDQ | `f0ea207ed781` iommu/arm-smmu-v3: Introduce struct arm_smmu_vmaster | Included | Included | f0ea207ed781 (base kernel) | Exact SHA (ancestor of branch) |
| 1095 | Host Kernel I/O Virtualization: vCMDQ | `e7d3fa3d29d5` iommu/arm-smmu-v3: Report events that belong to devices attached to vIOMMU | Included | Included | e7d3fa3d29d5 (base kernel) | Exact SHA (ancestor of branch) |
| 1096 | Host Kernel I/O Virtualization: vCMDQ | `da0c56520e88` iommu/arm-smmu-v3: Set MEV bit in nested STE for DoS mitigations | Included | Included | da0c56520e88 (base kernel) | Exact SHA (ancestor of branch) |
| 1097 | Host Kernel I/O Virtualization: vCMDQ | `41464a4628f3` iommufd: Initialize the flags of vevent in iommufd_viommu_report_event() | Included | Included | 41464a4628f3 (base kernel) | Exact SHA (ancestor of branch) |
| 1098 | Host Kernel I/O Virtualization: vCMDQ | `6fc85bbbeaea` iommufd: Balance veventq->num_events inc/dec | Included | Included | 6fc85bbbeaea (base kernel) | Exact SHA (ancestor of branch) |
| 1099 | Host Kernel I/O Virtualization: vCMDQ | `b23e09f99977` iommufd: Report unmapped bytes in the error path of iopt_unmap_iova_range | Included | Included | b23e09f99977 (base kernel) | Exact SHA (ancestor of branch) |
| 1100 | Host Kernel I/O Virtualization: vCMDQ | `fca02263f27e` iommufd: Correct virt_id kdoc at struct iommu_vdevice_alloc | Included | Included | fca02263f27e (base kernel) | Exact SHA (ancestor of branch) |
| 1101 | Host Kernel I/O Virtualization: vCMDQ | `c50a5de2c465` iommufd/viommu: Explicitly define vdev->virt_id | Included | Included | c50a5de2c465 (base kernel) | Exact SHA (ancestor of branch) |
| 1102 | Host Kernel I/O Virtualization: vCMDQ | `4b57c057f9e6` iommu: Use enum iommu_hw_info_type for type in hw_info op | Included | Included | 4b57c057f9e6 (base kernel) | Exact SHA (ancestor of branch) |
| 1103 | Host Kernel I/O Virtualization: vCMDQ | `3fcf56a2393b` iommu: Add iommu_copy_struct_to_user helper | Included | Included | 3fcf56a2393b (base kernel) | Exact SHA (ancestor of branch) |
| 1104 | Host Kernel I/O Virtualization: vCMDQ | `c3436d42f812` iommu: Pass in a driver-level user data structure to viommu_init op | Included | Included | c3436d42f812 (base kernel) | Exact SHA (ancestor of branch) |
| 1105 | Host Kernel I/O Virtualization: vCMDQ | `1976cdf61ce9` iommufd/viommu: Allow driver-specific user data for a vIOMMU object | Included | Included | 1976cdf61ce9 (base kernel) | Exact SHA (ancestor of branch) |
| 1106 | Host Kernel I/O Virtualization: vCMDQ | `afeaf592c1d4` iommufd/selftest: Support user_data in mock_viommu_alloc | Included | Included | afeaf592c1d4 (base kernel) | Exact SHA (ancestor of branch) |
| 1107 | Host Kernel I/O Virtualization: vCMDQ | `0e3e0b0c08e3` iommufd/selftest: Add coverage for viommu data | Included | Included | 0e3e0b0c08e3 (base kernel) | Exact SHA (ancestor of branch) |
| 1108 | Host Kernel I/O Virtualization: vCMDQ | `1c26c3bbdee1` iommufd/access: Add internal APIs for HW queue to use | Included | Included | 1c26c3bbdee1 (base kernel) | Exact SHA (ancestor of branch) |
| 1109 | Host Kernel I/O Virtualization: vCMDQ | `27b77ea5feaa` iommufd/access: Bypass access->ops->unmap for internal use | Included | Included | 27b77ea5feaa (base kernel) | Exact SHA (ancestor of branch) |
| 1110 | Host Kernel I/O Virtualization: vCMDQ | `ed42eee797ff` iommufd/viommu: Add driver-defined vDEVICE support | Included | Included | ed42eee797ff (base kernel) | Exact SHA (ancestor of branch) |
| 1111 | Host Kernel I/O Virtualization: vCMDQ | `e2e936002258` iommufd/viommu: Introduce IOMMUFD_OBJ_HW_QUEUE and its related struct | Included | Included | e2e936002258 (base kernel) | Exact SHA (ancestor of branch) |
| 1112 | Host Kernel I/O Virtualization: vCMDQ | `2238ddc2b056` iommufd/viommu: Add IOMMUFD_CMD_HW_QUEUE_ALLOC ioctl | Included | Included | 2238ddc2b056 (base kernel) | Exact SHA (ancestor of branch) |
| 1113 | Host Kernel I/O Virtualization: vCMDQ | `0b37d892d042` iommufd/driver: Add iommufd_hw_queue_depend/undepend() helpers | Included | Included | 0b37d892d042 (base kernel) | Exact SHA (ancestor of branch) |
| 1114 | Host Kernel I/O Virtualization: vCMDQ | `20896914da8a` iommufd/selftest: Add coverage for IOMMUFD_CMD_HW_QUEUE_ALLOC | Included | Included | 20896914da8a (base kernel) | Exact SHA (ancestor of branch) |
| 1115 | Host Kernel I/O Virtualization: vCMDQ | `56e9a0d8e53f` iommufd: Add mmap interface | Included | Included | 56e9a0d8e53f (base kernel) | Exact SHA (ancestor of branch) |
| 1116 | Host Kernel I/O Virtualization: vCMDQ | `80478a2b450e` iommufd/selftest: Add coverage for the new mmap interface | Included | Included | 80478a2b450e (base kernel) | Exact SHA (ancestor of branch) |
| 1117 | Host Kernel I/O Virtualization: vCMDQ | `035c9211f05b` Documentation: userspace-api: iommufd: Update HW QUEUE | Included | Included | 035c9211f05b (base kernel) | Exact SHA (ancestor of branch) |
| 1118 | Host Kernel I/O Virtualization: vCMDQ | `62622a8753fa` iommu: Allow an input type in hw_info op | Included | Included | 62622a8753fa (base kernel) | Exact SHA (ancestor of branch) |
| 1119 | Host Kernel I/O Virtualization: vCMDQ | `a9f10bab2e50` iommufd: Allow an input data_type via iommu_hw_info | Included | Included | a9f10bab2e50 (base kernel) | Exact SHA (ancestor of branch) |
| 1120 | Host Kernel I/O Virtualization: vCMDQ | `3a35f7d4a467` iommufd/selftest: Update hw_info coverage for an input data_type | Included | Included | 3a35f7d4a467 (base kernel) | Exact SHA (ancestor of branch) |
| 1121 | Host Kernel I/O Virtualization: vCMDQ | `61dd912ee02e` iommu/arm-smmu-v3-iommufd: Add vsmmu_size/type and vsmmu_init impl ops | Included | Included | 61dd912ee02e (base kernel) | Exact SHA (ancestor of branch) |
| 1122 | Host Kernel I/O Virtualization: vCMDQ | `9eb6a666df7f` iommu/arm-smmu-v3-iommufd: Add hw_info to impl_ops | Included | Included | 9eb6a666df7f (base kernel) | Exact SHA (ancestor of branch) |
| 1123 | Host Kernel I/O Virtualization: vCMDQ | `1eb468744cca` iommu/tegra241-cmdqv: Use request_threaded_irq | Included | Included | 1eb468744cca (base kernel) | Exact SHA (ancestor of branch) |
| 1124 | Host Kernel I/O Virtualization: vCMDQ | `589899ee299e` iommu/tegra241-cmdqv: Simplify deinit flow in tegra241_cmdqv_remove_vintf() | Included | Included | 589899ee299e (base kernel) | Exact SHA (ancestor of branch) |
| 1125 | Host Kernel I/O Virtualization: vCMDQ | `81f81db6328b` iommu/tegra241-cmdqv: Do not statically map LVCMDQs | Included | Included | 81f81db6328b (base kernel) | Exact SHA (ancestor of branch) |
| 1126 | Host Kernel I/O Virtualization: vCMDQ | `4dc0d12474f9` iommu/tegra241-cmdqv: Add user-space use support | Included | Included | 4dc0d12474f9 (base kernel) | Exact SHA (ancestor of branch) |
| 1127 | Host Kernel I/O Virtualization: vCMDQ | `32b2d3a57e26` iommu/tegra241-cmdqv: Add IOMMU_VEVENTQ_TYPE_TEGRA241_CMDQV support | Included | Included | 32b2d3a57e26 (base kernel) | Exact SHA (ancestor of branch) |
| 1128 | Host Kernel I/O Virtualization: vCMDQ | `601b1d0d9395` iommu/tegra241-cmdqv: import IOMMUFD module namespace | Included | Included | 601b1d0d9395 (base kernel) | Exact SHA (ancestor of branch) |
| 1129 | Host Kernel I/O Virtualization: vCMDQ | `5510bd89da24` iommufd: Do not allow _iommufd_object_alloc_ucmd if abort op is set | Included | Included | 5510bd89da24 (base kernel) | Exact SHA (ancestor of branch) |
| 1130 | Host Kernel I/O Virtualization: vCMDQ | `80f1a2c2332f` iommu/tegra241-cmdqv: Reset VCMDQ in tegra241_vcmdq_hw_init_user() | Included | Included | 80f1a2c2332f (base kernel) | Exact SHA (ancestor of branch) |
| 1131 | Host Kernel I/O Virtualization: vCMDQ | `803e41f36d22` iommu/tegra241-cmdqv: Set supports_cmd op in tegra241_vcmdq_hw_init() | Included | Included | 68e04462ea8d (1028.29) | Subject + diff match |
| 1132 | Host Kernel I/O Virtualization: vCMDQ | `9dcef98dbee3` iommu/tegra241-cmdqv: Update uAPI to clarify HYP_OWN requirement | Included | Included | 2c4aad640d26 (1028.29) | Subject + diff match |
| 1133 | Host Kernel I/O Virtualization: vCMDQ | `2bd22a0d4050` iommu/arm-smmu-v3: Manage teardown with devm | Included | Included | a844170c1f98 (1028.29) | Subject + diff match |
| 1134 | Host Kernel I/O Virtualization: vCMDQ | `9ff145a25c5c` iommu/tegra241-cmdqv: Fix CMD_SYNC use-after-free on teardown | Included | Included | 30186dead87c (1028.29) | Subject + diff match |
| 1135 | Host Kernel I/O Virtualization: vCMDQ | `ab0dbf411ace` iommu/arm-smmu-v3: Disable the impl before disabling the SMMU on shutdown | Included | Included | 1272195d0401 (1028.29) | Subject + diff match |
| 1136 | Host Kernel Virtualization: Performance | `6857be5fecae` mm: introduce ARCH_SUPPORTS_HUGE_PFNMAP and special bits to pmd/pud | Included | Included | 6857be5fecae (base kernel) | Exact SHA (ancestor of branch) |
| 1137 | Host Kernel Virtualization: Performance | `ef713ec3a566` mm: drop is_huge_zero_pud() | Included | Included | ef713ec3a566 (base kernel) | Exact SHA (ancestor of branch) |
| 1138 | Host Kernel Virtualization: Performance | `3c8e44c9b369` mm: mark special bits for huge pfn mappings when inject | Included | Included | 3c8e44c9b369 (base kernel) | Exact SHA (ancestor of branch) |
| 1139 | Host Kernel Virtualization: Performance | `5dd40721f147` mm: allow THP orders for PFNMAPs | Included | Included | 5dd40721f147 (base kernel) | Exact SHA (ancestor of branch) |
| 1140 | Host Kernel Virtualization: Performance | `ae3c99e650da` mm/gup: detect huge pfnmap entries in gup-fast | Included | Included | ae3c99e650da (base kernel) | Exact SHA (ancestor of branch) |
| 1141 | Host Kernel Virtualization: Performance | `10d83d7781a8` mm/pagewalk: check pfnmap for folio_walk_start() | Included | Included | 10d83d7781a8 (base kernel) | Exact SHA (ancestor of branch) |
| 1142 | Host Kernel Virtualization: Performance | `bc02afbd4d73` mm/fork: accept huge pfnmap entries | Included | Included | bc02afbd4d73 (base kernel) | Exact SHA (ancestor of branch) |
| 1143 | Host Kernel Virtualization: Performance | `0515e022e167` mm: always define pxx_pgprot() | Included | Included | 0515e022e167 (base kernel) | Exact SHA (ancestor of branch) |
| 1144 | Host Kernel Virtualization: Performance | `6da8e9634bb7` mm: new follow_pfnmap API | Included | Included | 6da8e9634bb7 (base kernel) | Exact SHA (ancestor of branch) |
| 1145 | Host Kernel Virtualization: Performance | `5731aacd54a8` KVM: use follow_pfnmap API | Included | Included | 5731aacd54a8 (base kernel) | Exact SHA (ancestor of branch) |
| 1146 | Host Kernel Virtualization: Performance | `bd8c2d18bf5c` s390/pci_mmio: use follow_pfnmap API | Included | Included | bd8c2d18bf5c (base kernel) | Exact SHA (ancestor of branch) |
| 1147 | Host Kernel Virtualization: Performance | `cbea8536d933` mm/x86/pat: use the new follow_pfnmap API | Included | Included | cbea8536d933 (base kernel) | Exact SHA (ancestor of branch) |
| 1148 | Host Kernel Virtualization: Performance | `a77f9489f1d7` vfio: use the new follow_pfnmap API | Included | Included | a77f9489f1d7 (base kernel) | Exact SHA (ancestor of branch) |
| 1149 | Host Kernel Virtualization: Performance | `e6bc784c24fd` acrn: use the new follow_pfnmap API | Included | Included | e6bc784c24fd (base kernel) | Exact SHA (ancestor of branch) |
| 1150 | Host Kernel Virtualization: Performance | `b17269a51cc7` mm/access_process_vm: use the new follow_pfnmap API | Included | Included | b17269a51cc7 (base kernel) | Exact SHA (ancestor of branch) |
| 1151 | Host Kernel Virtualization: Performance | `b0a1c0d0edcd` mm: remove follow_pte() | Included | Included | b0a1c0d0edcd (base kernel) | Exact SHA (ancestor of branch) |
| 1152 | Host Kernel Virtualization: Performance | `75182022a043` mm/x86: support large pfn mappings | Included | Included | 75182022a043 (base kernel) | Exact SHA (ancestor of branch) |
| 1153 | Host Kernel Virtualization: Performance | `3e509c9b03f9` mm/arm64: support large pfn mappings | Included | Included | 3e509c9b03f9 (base kernel) | Exact SHA (ancestor of branch) |
| 1154 | Host Kernel Virtualization: Performance | `f9e54c3a2f5b` vfio/pci: implement huge_fault support | Included | Included | f9e54c3a2f5b (base kernel) | Exact SHA (ancestor of branch) |
| 1155 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `a8d0854a76a8` sched/cputime: Add kcpustat_field_total helper | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1156 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `cfb463b7172d` cpumask: Introduce cpumask_intersects_and | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1157 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `06a49ef784ac` sched/docs: Document cpu_preferred_mask and Preferred CPU concept | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1158 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `518b32bd5bb3` cpumask: Introduce cpu_preferred_mask | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1159 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `620824516557` sysfs: Add preferred CPU file | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1160 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `d8a3da0de843` sched/core: Try to use a preferred CPU in is_cpu_allowed | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1161 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `4ee29b029058` sched/fair: Load balance only among preferred CPUs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1162 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `74699f56ebcf` sched/core: Push current task from non preferred CPU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1163 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `68957caaa9c0` sched/debug: Add migration stats due to non preferred CPUs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1164 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `9a8e740ee9f6` virt: Introduce steal governor driver | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1165 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `4b9302d494ff` virt/steal_governor: Add control knobs for handling steal values | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1166 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `27d47ebce4d6` virt/steal_governor: Implement steal_governor policy loop | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1167 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `1fb28c664a19` virt/steal_governor: Enable the driver | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1168 | Guest Kernel I/O Virtualization: Performance Features and Fixes | `4b1f75be23c4` sched/core: Fix context analysis errors in non-preferred CPU push | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1169 | Miscellaneous Fixes | `22e1992cf7b0` vhost: Add smp_rmb() in vhost_vq_avail_empty() | Included | Included | 22e1992cf7b0 (base kernel) | Exact SHA (ancestor of branch) |
| 1170 | Miscellaneous Fixes | `df9ace7647d4` vhost: Add smp_rmb() in vhost_enable_notify() | Included | Included | df9ace7647d4 (base kernel) | Exact SHA (ancestor of branch) |
| 1171 | Miscellaneous Fixes | `f6944d4a0b87` vfio/pci: Collect hot-reset devices to local buffer | Included | Included | f6944d4a0b87 (base kernel) | Exact SHA (ancestor of branch) |

**Vera bare metal** (`vera-baremetal.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1172 | Bare Metal Support: Enablement | `f69767a1ada3` PCI: Add TLP Processing Hints (TPH) support | Included | Included | f69767a1ada3 (base kernel) | Exact SHA (ancestor of branch) |
| 1173 | Bare Metal Support: Enablement | `d2e8a34876ce` PCI/TPH: Add Steering Tag support | Included | Included | d2e8a34876ce (base kernel) | Exact SHA (ancestor of branch) |
| 1174 | Bare Metal Support: Enablement | `48d0fd2b903e` PCI/TPH: Add TPH documentation | Included | Included | 48d0fd2b903e (base kernel) | Exact SHA (ancestor of branch) |
| 1175 | Bare Metal Support: Enablement | `b880a80011f5` arm64: rsi: Add RSI definitions | Included | Included | b880a80011f5 (base kernel) | Exact SHA (ancestor of branch) |
| 1176 | Bare Metal Support: Enablement | `c077711f718b` arm64: Detect if in a realm and set RIPAS RAM | Included | Included | c077711f718b (base kernel) | Exact SHA (ancestor of branch) |
| 1177 | Bare Metal Support: Enablement | `399306954996` arm64: realm: Query IPA size from the RMM | Included | Included | 399306954996 (base kernel) | Exact SHA (ancestor of branch) |
| 1178 | Bare Metal Support: Enablement | `371589437616` arm64: rsi: Add support for checking whether an MMIO is protected | Included | Included | 371589437616 (base kernel) | Exact SHA (ancestor of branch) |
| 1179 | Bare Metal Support: Enablement | `3c6c70613956` arm64: rsi: Map unprotected MMIO as decrypted | Included | Included | 3c6c70613956 (base kernel) | Exact SHA (ancestor of branch) |
| 1180 | Bare Metal Support: Enablement | `491db21d8256` efi: arm64: Map Device with Prot Shared | Included | Included | 491db21d8256 (base kernel) | Exact SHA (ancestor of branch) |
| 1181 | Bare Metal Support: Enablement | `fbf979a01375` arm64: Enforce bounce buffers for realm DMA | Included | Included | fbf979a01375 (base kernel) | Exact SHA (ancestor of branch) |
| 1182 | Bare Metal Support: Enablement | `0e9cb5995b25` arm64: mm: Avoid TLBI when marking pages as valid | Included | Included | 0e9cb5995b25 (base kernel) | Exact SHA (ancestor of branch) |
| 1183 | Bare Metal Support: Enablement | `42be24a4178f` arm64: Enable memory encrypt for Realms | Included | Included | 42be24a4178f (base kernel) | Exact SHA (ancestor of branch) |
| 1184 | Bare Metal Support: Enablement | `7999edc484ca` virt: arm-cca-guest: TSM_REPORT support for realms | Included | Included | 7999edc484ca (base kernel) | Exact SHA (ancestor of branch) |
| 1185 | Bare Metal Support: Enablement | `972d755f0195` arm64: Document Arm Confidential Compute | Included | Included | 972d755f0195 (base kernel) | Exact SHA (ancestor of branch) |
| 1186 | Bare Metal Support: Enablement | `e185c8a0d842` arm64: cputype: Add NVIDIA Olympus definitions | Included | Included | e185c8a0d842 (base kernel) | Exact SHA (ancestor of branch) |
| 1187 | Bare Metal Support: Enablement | `cc80537caaa7` arm64: cpufeature: Add Olympus MIDR to BBML2 allow list | Included | Included | cc80537caaa7 (base kernel) | Exact SHA (ancestor of branch) |
| 1188 | Bare Metal Support: Enablement | `fa84e534c3ec` arm64: realm: ioremap: Allow mapping memory as encrypted | Included | Included | fa84e534c3ec (base kernel) | Exact SHA (ancestor of branch) |
| 1189 | Bare Metal Support: Enablement | `9e8a3df3e7f7` arm64: Enable EFI secret area Securityfs support | Included | Included | 9e8a3df3e7f7 (base kernel) | Exact SHA (ancestor of branch) |
| 1190 | Bare Metal Support: Enablement | `9631a10083d8` gpio: tegra186: Add support for Tegra410 | Included | Included | 9631a10083d8 (base kernel) | Exact SHA (ancestor of branch) |
| 1191 | Bare Metal Support: Enablement | `f75db6f7f907` gpio: tegra186: Use generic macro for port definitions | Included | Included | f75db6f7f907 (base kernel) | Exact SHA (ancestor of branch) |
| 1192 | Bare Metal Support: Enablement | `67f9b828d4e5` gpio: tegra186: Fix GPIO name collisions for Tegra410 | Included | Included | 67f9b828d4e5 (base kernel) | Exact SHA (ancestor of branch) |
| 1193 | Bare Metal Support: Enablement | `b53232fd220a` i2c: tegra: Do not configure DMA if not supported | Included | Included | b53232fd220a (base kernel) | Exact SHA (ancestor of branch) |
| 1194 | Bare Metal Support: Enablement | `8b80b61e6f4f` i2c: tegra: Use separate variables for fast and fastplus | Included | Included | 8b80b61e6f4f (base kernel) | Exact SHA (ancestor of branch) |
| 1195 | Bare Metal Support: Enablement | `81d4c5350f01` i2c: tegra: Update Tegra256 timing parameters | Included | Included | 81d4c5350f01 (base kernel) | Exact SHA (ancestor of branch) |
| 1196 | Bare Metal Support: Enablement | `978b3ccbbac3` i2c: tegra: Add HS mode support | Included | Included | 978b3ccbbac3 (base kernel) | Exact SHA (ancestor of branch) |
| 1197 | Bare Metal Support: Enablement | `6077cfd716fb` i2c: tegra: Add support for SW mutex register | Included | Included | 6077cfd716fb (base kernel) | Exact SHA (ancestor of branch) |
| 1198 | Bare Metal Support: Enablement | `1ac9e16dd226` i2c: tegra: Add Tegra264 support | Included | Included | 1ac9e16dd226 (base kernel) | Exact SHA (ancestor of branch) |
| 1199 | Bare Metal Support: Enablement | `5d5388b0e190` iommu: Lock group->mutex in iommu_deferred_attach() | Included | Included | 5d5388b0e190 (base kernel) | Exact SHA (ancestor of branch) |
| 1200 | Bare Metal Support: Enablement | `4a73abb965b7` iommu: Tidy domain for iommu_setup_dma_ops() | Included | Included | 4a73abb965b7 (base kernel) | Exact SHA (ancestor of branch) |
| 1201 | Bare Metal Support: Enablement | `a75b2be249d6` iommu: Add iommu_driver_get_domain_for_dev() helper | Included | Included | a75b2be249d6 (base kernel) | Exact SHA (ancestor of branch) |
| 1202 | Bare Metal Support: Enablement | `c279e83953d9` iommu: Introduce pci_dev_reset_iommu_prepare/done() | Included | Included | c279e83953d9 (base kernel) | Exact SHA (ancestor of branch) |
| 1203 | Bare Metal Support: Enablement | `f5b16b802174` PCI: Suspend iommu function prior to resetting a device | Included | Included | f5b16b802174 (base kernel) | Exact SHA (ancestor of branch) |
| 1204 | Bare Metal Support: Enablement | `eeb95c07d5fc` PCI: Add ASPEED vendor ID to pci_ids.h | Included | Included | eeb95c07d5fc (base kernel) | Exact SHA (ancestor of branch) |
| 1205 | Bare Metal Support: Enablement | `550a190494a0` PCI: Add PCI_BRIDGE_NO_ALIAS quirk for ASPEED AST1150 | Included | Included | 550a190494a0 (base kernel) | Exact SHA (ancestor of branch) |
| 1206 | Bare Metal Support: Enablement | `4a1cf5ed51b1` cpufreq: CPPC: Add generic helpers for sysfs show/store | Included | Included | 4a1cf5ed51b1 (base kernel) | Exact SHA (ancestor of branch) |
| 1207 | Bare Metal Support: Enablement | `7cb6f10ce3ed` ACPI: CPPC: Clean up cppc_perf_caps and cppc_perf_ctrls structs | Included | Included | 7cb6f10ce3ed (base kernel) | Exact SHA (ancestor of branch) |
| 1208 | Bare Metal Support: Enablement | `83e2908c1d42` ACPI: CPPC: Rename EPP constants for clarity | Included | Included | 83e2908c1d42 (base kernel) | Exact SHA (ancestor of branch) |
| 1209 | Bare Metal Support: Enablement | `658fa7b1c47a` ACPI: CPPC: Add cppc_get_perf() API to read performance controls | Included | Included | e89c2f8c4523 (1028.29) | Subject + diff match |
| 1210 | Bare Metal Support: Enablement | `b3e45fb2db9d` ACPI: CPPC: Warn on missing mandatory DESIRED_PERF register | Included | Included | 6bfdfc8a2264 (1028.29) | Subject + diff match |
| 1211 | Bare Metal Support: Enablement | `38428a680026` ACPI: CPPC: Extend cppc_set_epp_perf() for FFH/SystemMemory | Included | Included | 5d2fc9eadb84 (1028.29) | Subject + diff match |
| 1212 | Bare Metal Support: Enablement | `24ad4c6c136b` cpufreq: CPPC: Update cached perf_ctrls on sysfs write | Included | Included | c65ddc246e67 (1028.29) | Subject + diff match |
| 1213 | Bare Metal Support: Enablement | `ea3db45ae476` cpufreq: cppc: Update MIN_PERF/MAX_PERF in target callbacks | Included | Included | ce488aedb771 (1028.29) | Subject + diff match |
| 1214 | Bare Metal Support: Enablement | `13c45a26635f` ACPI: CPPC: add APIs and sysfs interface for perf_limited | Included | Included | 55d8bd7ad394 (1028.29) | Subject + diff match |
| 1215 | Bare Metal Support: Enablement | `856250ba2e81` cpufreq: CPPC: Add sysfs documentation for perf_limited | Included | Included | 3a24932187b3 (1028.29) | Subject + diff match |
| 1216 | Bare Metal Support: Enablement | `0cc24977224a` ACPI: CPPC: Check cpc_read() return values consistently | Included | Included | 7e226d06c9d3 (1028.29) | Subject + diff match |
| 1217 | Bare Metal Support: Enablement | `04aa9d0726cc` cpufreq: Remove max_freq_req update for pre-existing policy | Included | Included | 222a0259c94c (1028.29) | Subject + diff match |
| 1218 | Bare Metal Support: Enablement | `6e39ba4e5a82` cpufreq: Add boost_freq_req QoS request | Included | Included | bd84836d73dd (1028.29) | Subject + diff match |
| 1219 | Bare Metal Support: Enablement | `9266b4da051a` cpufreq: Allocate QoS freq_req objects with policy | Included | Included | 9ff795a0fba6 (1028.29) | Subject + diff match |
| 1220 | Bare Metal Support: Enablement | `2423e336d948` gpio: tegra186: Simplify GPIO line name prefix handling | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1221 | Bare Metal Support: Enablement | `2c299030c681` gpio: tegra186: Support multi-socket devices | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1222 | Bare Metal Support: Enablement | `4eeb19aaff55` i2c: tegra: Introduce tegra_i2c_variant to identify DVC and VI | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1223 | Bare Metal Support: Enablement | `0c0e440b0c93` i2c: tegra: Add logic to support different register offsets | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1224 | Bare Metal Support: Enablement | `59717f260183` i2c: tegra: Add support for Tegra410 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1225 | Bare Metal Support: Enablement | `8b8ee2e56f95` soc/tegra: Use ARM SMCCC to get chip ID, revision, and platform info | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1226 | Bare Metal Support: Enablement | `8a3571618c2e` soc/tegra: fuse: Register nvmem lookups at probe | Included | Included | b2867fba36f7 (1028.29) | Subject + diff match |
| 1227 | Bare Metal Support: Enablement | `91561e1dc94b` PCI: Add pci_ats_required() for CXL.cache capable devices | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1228 | Bare Metal Support: Enablement | `073e63812525` PCI: Allow ATS to be always on for pre-CXL devices | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1229 | Bare Metal Support: Enablement | `5ff98a0da6b4` iommu/arm-smmu-v3: Allow ATS to be always on | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1230 | Bare Metal Support: Enablement | `71e1815113f7` ACPI: CPPC: Add support for CPPC v4 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1231 | Bare Metal Support: Enablement | `70fa8a1860ed` cpufreq: Extract cpufreq_policy_init_qos() function | Review | Review | 01df655c6bce (1028.29) | Subject match (diff differs) |
| 1232 | Bare Metal Support: Enablement | `743a3cddb1f0` cpufreq: Set default policy->min/max values for all drivers | Review | Review | eb8f5b215168 (1028.29) | Subject match (diff differs) |
| 1233 | Bare Metal Support: Enablement | `db80ad776cd2` cpufreq: Remove driver default policy->min/max init | Included | Included | 2db6cf86c4f4 (1028.29) | Subject + diff match |
| 1234 | Bare Metal Support: Enablement | `8c83947c5dbb` cpufreq: Use policy->min/max init as QoS request | Review | Review | 077c01e57412 (1028.29) | Subject match (diff differs) |
| 1235 | Bare Metal Support: Enablement | `dc9c9c4fcb88` soc/tegra: pmc: Add PMC support for Tegra410 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1236 | Bare Metal Support: Critical Fixes | `ec7216f92e4e` arm64: errata: Mitigate TLBI errata on NVIDIA Olympus CPU | Included | Included | 13a09ab41074 (1028.29) | Subject + diff match |
| 1237 | Bare Metal Support: Critical Fixes | `12aab25ca56e` arm64: errata: work around NVIDIA Olympus device store/load ordering | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1238 | Bare Metal Support: Fixes | `12f78021973a` iommu/arm-smmu-v3: Fix pgsize_bit for sva domains | Included | Included | 12f78021973a (base kernel) | Exact SHA (ancestor of branch) |
| 1239 | Bare Metal Support: Fixes | `89a2d212bdb4` dma/pool: Ensure DMA_DIRECT_REMAP allocations are decrypted | Included | Included | 89a2d212bdb4 (base kernel) | Exact SHA (ancestor of branch) |
| 1240 | Bare Metal Support: Fixes | `4fe5934db4a7` ACPI: CPPC: Detect preferred core availability on online CPUs | Included | Included | 4fe5934db4a7 (base kernel) | Exact SHA (ancestor of branch) |
| 1241 | Bare Metal Support: Fixes | `6dd3b8a709a1` ACPI: CPPC: Check _CPC validity for only the online CPUs | Included | Included | 6dd3b8a709a1 (base kernel) | Exact SHA (ancestor of branch) |
| 1242 | Bare Metal Support: Fixes | `8821c8e80a65` ACPI: CPPC: Perform fast check switch only for online CPUs | Included | Included | 8821c8e80a65 (base kernel) | Exact SHA (ancestor of branch) |
| 1243 | Bare Metal Support: Fixes | `0fce75870666` ACPI: CPPC: Limit perf ctrs in PCC check only to online CPUs | Included | Included | 0fce75870666 (base kernel) | Exact SHA (ancestor of branch) |
| 1244 | Bare Metal Support: Fixes | `56eb0c0ed345` ACPI: CPPC: Fix remaining for_each_possible_cpu() to use online CPUs | Included | Included | 56eb0c0ed345 (base kernel) | Exact SHA (ancestor of branch) |
| 1245 | Bare Metal Support: Fixes | `7c29ba02210c` PCI: Introduce pcie_is_cxl() | Included | Included | 7c29ba02210c (base kernel) | Exact SHA (ancestor of branch) |
| 1246 | Bare Metal Support: Fixes | `16d021c878dc` PCI/NPEM: Set LED_HW_PLUGGABLE for hotplug-capable ports | Included | Included | 09342e7772fc (1028.29) | Subject + diff match |
| 1247 | Bare Metal Support: Fixes | `a55f80233f38` fwctl: Fix class init ordering to avoid NULL pointer dereference on device removal | Included | Included | 454acd222eda (1028.29) | Subject + diff match |
| 1248 | Bare Metal Support: Fixes | `d769711fcddd` iommu: Fix NULL group->domain dereference in pci_dev_reset_iommu_done() | Included | Included | 7aaeae0e2977 (1028.29) | Subject + diff match |
| 1249 | Bare Metal Support: Fixes | `834ab85aa966` iommu: Fix kdocs of pci_dev_reset_iommu_done() | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1250 | Bare Metal Support: Fixes | `b296ca1fb43a` iommu: Replace per-group resetting_domain with per-gdev blocked flag | Included | Included | ef58fbaf8504 (1028.29) | Subject + diff match |
| 1251 | Bare Metal Support: Fixes | `1615e8896a8f` iommu: Fix pasid attach in pci_dev_reset_iommu_prepare/done() | Included | Included | 2fd9a458d62c (1028.29) | Subject + diff match |
| 1252 | Bare Metal Support: Fixes | `0d5fd7a9323c` iommu: Fix nested pci_dev_reset_iommu_prepare/done() | Included | Included | 5d5027e85392 (1028.29) | Subject + diff match |
| 1253 | Bare Metal Support: Fixes | `fc3523b16d2b` iommu: Fix ATS invalidation timeouts during __iommu_remove_group_pasid() | Included | Included | 93a52c4a6185 (1028.29) | Subject + diff match |
| 1254 | Bare Metal Support: Fixes | `5474e6e17a26` iommu: Fix WARN_ON in __iommu_group_set_domain_nofail() due to reset | Included | Included | b17470a1366a (1028.29) | Subject + diff match |
| 1255 | Bare Metal Support: Fixes | `15dd29ca6206` iommu: Warn on premature unblock during DMA aliased sibling reset | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1256 | Bare Metal Support: Fixes | `702c1d56c717` PCI/CXL: Hide SBR from reset_methods if masked by CXL | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1257 | Bare Metal Support: Fixes | `97d0a9c6e809` i2c: tegra: Update Tegra410 I2C timing parameters | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1258 | Bare Metal Support: Fixes | `25139c11693a` sched/fair: Fix RCU usage in NOHZ exit path on CPU offline | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1259 | Bare Metal Support: Fixes | `265d5d4032c5` soc/tegra: fuse: Fix spurious straps warning on SMCCC platforms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1260 | Bare Metal Support: Fixes | `677042afb97a` tpm: tpm_crb_ffa: revert defered_probed when tpm_crb_ffa is built-in | Included | Included | cf5934e7489a (1028.29) | Subject + diff match |
| 1261 | Bare Metal Support: Fixes | `c243e6c470c4` PCI: Introduce PCI_SLOT_PLACEHOLDER constant for slot_nr placeholder value | Review | Review | 15e892ea0ebc (1028.29) | Subject match (diff differs) |
| 1262 | Bare Metal Support: Fixes | `dcc5bec09e23` PCI: Allow per function PCI slots to fix slot reset on s390 | Included | Included | dd724ada889a (1028.29) | Subject + diff match |
| 1263 | Bare Metal Support: Fixes | `e18d1abc3bff` PCI: Avoid saving config space state if inaccessible | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1264 | Bare Metal Support: Fixes | `ad05c16b290b` PCI: Fail FLR when config space is inaccessible | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1265 | Bare Metal Support: Fixes | `231c7a57d193` PCI/MSI: Enable memory decoding before restoring MSI-X messages | Included | Included | 83c492fc6c5c (1028.29) | Subject + diff match |
| 1266 | Bare Metal Support: Fixes | `fd88b5cb8b58` security: lsm: allow LSMs to register for late_initcall_sync init | Included | Included | 657833e079d2 (1028.29) | Subject + diff match |
| 1267 | Bare Metal Support: Fixes | `1ebe7997b53b` security: ima: introduce IMA_INIT_LATE_SYNC option | Included | Included | 6d075cfc0df9 (1028.29) | Subject + diff match |
| 1268 | Bare Metal Support: Fixes | `c0fc127a9819` security: ima: rename boot_aggregate when ima is initialised at late_sync | Included | Included | 33133ecc4bef (1028.29) | Subject + diff match |
| 1269 | Bare Metal Support: Fixes | `2e2f69fc8ae2` PCI/MSI: Skip MSI/MSI-X programming while the channel is offline | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1270 | Bare Metal Support: Fixes | `c8fc4136fd3c` sched/fair: Honor asymmetric SMT priority in idle selection | Review | Review | bd9f5863ce0a (1028.29) | Subject match (diff differs) |
| 1271 | Bare Metal Support: Fixes | `648d44bda731` sched/topology: Add asymmetric SMT packing override | Included | Included | 3d59b38fd4bb (1028.29) | Subject + diff match |
| 1272 | Bare Metal Support: Performance | `f174a9ffcd48` KVM: arm64: Add exit to userspace on {LD,ST}64B* outside of memslots | Included | Included | f174a9ffcd48 (base kernel) | Exact SHA (ancestor of branch) |
| 1273 | Bare Metal Support: Performance | `902eebac8fa3` KVM: arm64: Add documentation for KVM_EXIT_ARM_LDST64B | Included | Included | 902eebac8fa3 (base kernel) | Exact SHA (ancestor of branch) |
| 1274 | Bare Metal Support: Performance | `2937aeec9dc5` KVM: arm64: Handle DABT caused by LS64* instructions on unsupported memory | Included | Included | 2937aeec9dc5 (base kernel) | Exact SHA (ancestor of branch) |
| 1275 | Bare Metal Support: Performance | `dea58da4b6fe` arm64: Provide basic EL2 setup for FEAT_{LS64, LS64_V} usage at EL0/1 | Included | Included | dea58da4b6fe (base kernel) | Exact SHA (ancestor of branch) |
| 1276 | Bare Metal Support: Performance | `151b92c92a45` KVM: arm64: Enable FEAT_{LS64, LS64_V} in the supported guest | Included | Included | 151b92c92a45 (base kernel) | Exact SHA (ancestor of branch) |
| 1277 | Bare Metal Support: Performance | `58ce78667a64` arm64: Add support for FEAT_{LS64, LS64_V} | Included | Included | 58ce78667a64 (base kernel) | Exact SHA (ancestor of branch) |
| 1278 | Bare Metal Support: Performance | `57a96356bb69` kselftest/arm64: Add HWCAP test for FEAT_LS64 | Included | Included | 57a96356bb69 (base kernel) | Exact SHA (ancestor of branch) |
| 1279 | Bare Metal Support: Performance | `74fa4c177ad0` iommu/arm-smmu-v3-sva: Enable Hardware Access and Hardware Dirty bits | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1280 | Bare Metal Support: Performance | `c9d93a73ce87` sched/fair: Drop redundant RCU read lock in NOHZ kick path | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1281 | Bare Metal Support: Performance | `fdfe5a8cd873` sched/fair: Attach sched_domain_shared to sd_asym_cpucapacity | Review | Review | 3bd792b60d57 (1028.29) | Subject match (diff differs) |
| 1282 | Bare Metal Support: Performance | `25a32e400a14` sched/fair: Prefer fully-idle SMT cores in asym-capacity idle selection | Included | Included | 480bfec120f6 (1028.29) | Subject + diff match |
| 1283 | Bare Metal Support: Performance | `bf6aa722198d` sched/fair: Reject misfit pulls onto busy SMT siblings on asym-capacity | Included | Included | 1188883dee5f (1028.29) | Subject + diff match |
| 1284 | Bare Metal Support: Performance | `61ea17a63719` sched/fair: Add SIS_UTIL support to select_idle_capacity() | Included | Included | 5ac7d5a598c7 (1028.29) | Subject + diff match |
| 1285 | Bare Metal Support: Performance | `293f9611ae73` sched/fair: Prefer fully idle cores for NOHZ balancing | Review | Review | c10a30f4ccb0 (1028.29) | Subject match (diff differs) |
| 1286 | Bare Metal Support: Performance Tools | `04bd15c4cbc3` perf: arm_pmuv3: Call kvm_vcpu_pmu_resync_el0() before enabling counters | Included | Included | 04bd15c4cbc3 (base kernel) | Exact SHA (ancestor of branch) |
| 1287 | Bare Metal Support: Performance Tools | `dcca27bc1ecc` perf: arm_pmu: Don't disable counter in armpmu_add() | Included | Included | dcca27bc1ecc (base kernel) | Exact SHA (ancestor of branch) |
| 1288 | Bare Metal Support: Performance Tools | `4b0567ad0be5` perf: arm_pmuv3: Don't disable counter in armv8pmu_enable_event() | Included | Included | 4b0567ad0be5 (base kernel) | Exact SHA (ancestor of branch) |
| 1289 | Bare Metal Support: Performance Tools | `7a5387748215` perf: arm_v7_pmu: Drop obvious comments for enabling/disabling counters and interrupts | Included | Included | 7a5387748215 (base kernel) | Exact SHA (ancestor of branch) |
| 1290 | Bare Metal Support: Performance Tools | `7bf1001e0d91` perf: arm_v7_pmu: Don't disable counter in (armv7/krait_/scorpion_)pmu_enable_event() | Included | Included | 7bf1001e0d91 (base kernel) | Exact SHA (ancestor of branch) |
| 1291 | Bare Metal Support: Performance Tools | `dc4d58a752ea` perf: arm_pmu: Move PMUv3-specific data | Included | Included | dc4d58a752ea (base kernel) | Exact SHA (ancestor of branch) |
| 1292 | Bare Metal Support: Performance Tools | `52e4a56ab8b8` arm64/sysreg: Add BRBE registers and fields | Included | Included | 52e4a56ab8b8 (base kernel) | Exact SHA (ancestor of branch) |
| 1293 | Bare Metal Support: Performance Tools | `ae344bcb0d49` arm64: Handle BRBE booting requirements | Included | Included | ae344bcb0d49 (base kernel) | Exact SHA (ancestor of branch) |
| 1294 | Bare Metal Support: Performance Tools | `d7567e9b9ba5` KVM: arm64: nvhe: Disable branch generation in nVHE guests | Included | Included | d7567e9b9ba5 (base kernel) | Exact SHA (ancestor of branch) |
| 1295 | Bare Metal Support: Performance Tools | `58074a0fce66` perf: arm_pmuv3: Add support for the Branch Record Buffer Extension (BRBE) | Included | Included | 58074a0fce66 (base kernel) | Exact SHA (ancestor of branch) |
| 1296 | Bare Metal Support: Performance Tools | `a2573bc7908d` perf/arm_cspmu: Add callback to reset filter config | Included | Included | a2573bc7908d (base kernel) | Exact SHA (ancestor of branch) |
| 1297 | Bare Metal Support: Performance Tools | `04330be8dc7f` perf/arm_cspmu: Add pmpidr support | Included | Included | 04330be8dc7f (base kernel) | Exact SHA (ancestor of branch) |
| 1298 | Bare Metal Support: Performance Tools | `82dfd72bfb03` perf/arm_cspmu: nvidia: Add revision id matching | Included | Included | 82dfd72bfb03 (base kernel) | Exact SHA (ancestor of branch) |
| 1299 | Bare Metal Support: Performance Tools | `decc3684c241` perf/arm_cspmu: nvidia: Add pmevfiltr2 support | Included | Included | decc3684c241 (base kernel) | Exact SHA (ancestor of branch) |
| 1300 | Bare Metal Support: Performance Tools | `f8f89e8cf3d6` perf: arm_pmuv3: Factor out PMCCNTR_EL0 use conditions | Included | Included | f8f89e8cf3d6 (base kernel) | Exact SHA (ancestor of branch) |
| 1301 | Bare Metal Support: Performance Tools | `c3d78c34ad00` perf: arm_pmuv3: Don't use PMCCNTR_EL0 on SMT cores | Included | Included | c3d78c34ad00 (base kernel) | Exact SHA (ancestor of branch) |
| 1302 | Bare Metal Support: Performance Tools | `7ab06ea41af5` arch_topology: Provide a stub topology_core_has_smt() for !CONFIG_GENERIC_ARCH_TOPOLOGY | Included | Included | 7ab06ea41af5 (base kernel) | Exact SHA (ancestor of branch) |
| 1303 | Bare Metal Support: Performance Tools | `d852b838eb05` perf arm-spe: Add NVIDIA Olympus to neoverse list | Included | Included | d852b838eb05 (base kernel) | Exact SHA (ancestor of branch) |
| 1304 | Bare Metal Support: Performance Tools | `d5e4c710b54a` tools headers arm64: Add NVIDIA Olympus part | Included | Included | d5e4c710b54a (base kernel) | Exact SHA (ancestor of branch) |
| 1305 | Bare Metal Support: Performance Tools | `86ff690f45cc` perf vendor events arm64: Add Tegra410 Olympus PMU events | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1306 | Bare Metal Support: Performance Tools | `d332424d1d06` perf/arm_cspmu: nvidia: Rename doc to Tegra241 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1307 | Bare Metal Support: Performance Tools | `f5caf26fd6c7` perf/arm_cspmu: nvidia: Add Tegra410 UCF PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1308 | Bare Metal Support: Performance Tools | `bc86281fe4bd` perf/arm_cspmu: Add arm_cspmu_acpi_dev_get | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1309 | Bare Metal Support: Performance Tools | `bf585ba14726` perf/arm_cspmu: nvidia: Add Tegra410 PCIE PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1310 | Bare Metal Support: Performance Tools | `3dd73022306b` perf/arm_cspmu: nvidia: Add Tegra410 PCIE-TGT PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1311 | Bare Metal Support: Performance Tools | `429b7638b2df` perf: add NVIDIA Tegra410 CPU Memory Latency PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1312 | Bare Metal Support: Performance Tools | `2f89b7f78c50` perf: add NVIDIA Tegra410 C2C PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1313 | Bare Metal Support: Performance Tools | `49f2413f9b55` perf/arm_pmu: Skip PMCCNTR_EL0 on NVIDIA Olympus | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1314 | Bare Metal Support: Performance Tools | `2d85e13c5526` perf vendor events arm64: fix swapped MetricGroup for Tegra410 L1 prefetcher metrics | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1315 | Bare Metal Support: Performance Tools | `9453bc6a69ef` perf vendor events arm64: Fix Tegra410 Olympus event 0x0197 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1316 | Bare Metal Support: MPAM | `4ad79c874e53` arm_mpam: Fix null pointer dereference when restoring bandwidth counters | Included | Included | 4ad79c874e53 (base kernel) | Exact SHA (ancestor of branch) |
| 1317 | Bare Metal Support: MPAM | `c1376f1ff3f0` arm_mpam: Disable preemption when making accesses to fake MSC in kunit test | Included | Included | c1376f1ff3f0 (base kernel) | Exact SHA (ancestor of branch) |
| 1318 | Bare Metal Support: MPAM | `1ef2a89584b7` arm_mpam: Fix monitor instance selection when checking for hardware NRDY | Included | Included | b4c3b9e961e0 (1028.29) | Subject + diff match |
| 1319 | Bare Metal Support: MPAM | `4387970bbd84` arm_mpam: Pretend that NRDY is always hardware managed | Included | Included | 9629886de4c8 (1028.29) | Subject + diff match |
| 1320 | Bare Metal Support: MPAM | `ccad6001be5c` arm_mpam: Improve check for whether or not NRDY is hardware managed | Included | Included | 0ae6d09e25f3 (1028.29) | Subject + diff match |
| 1321 | Bare Metal Support: MPAM | `f1caff3335ea` arm_mpam: Fix false positive assert failure during mpam_disable() | Included | Included | ebf4b7730c69 (1028.29) | Subject + diff match |
| 1322 | Bare Metal Support: MPAM | `6ccbb613b42a` arm_mpam: Check whether the config array is allocated before destroying it | Included | Included | 0773e88fc1bd (1028.29) | Subject + diff match |
| 1323 | Bare Metal Support: MPAM | `5302bc1493be` arm64: cpufeature: Add support for the MPAM v0.1 architecture version | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1324 | Bare Metal Support: MPAM | `50a42e03cdbd` arm_mpam: Update architecture version check for MPAM MSC | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1325 | Bare Metal Support: MPAM | `c2803bd580db` arm_mpam: Stop using uninitialized variables in __ris_msmon_read() | Included | Included | c2803bd580db (base kernel) | Exact SHA (ancestor of branch) |
| 1326 | Bare Metal Support: MPAM | `b5a69c486921` arm_mpam: Remove duplicate linux/srcu.h header | Included | Included | b5a69c486921 (base kernel) | Exact SHA (ancestor of branch) |
| 1327 | Bare Metal Support: MPAM | `b9f5c38e4af1` arm_mpam: Use non-atomic bitops when modifying feature bitmap | Included | Included | b9f5c38e4af1 (base kernel) | Exact SHA (ancestor of branch) |
| 1328 | Bare Metal Support: MPAM | `7625632fed43` fs/resctrl: Tidy up the error path in resctrl_mkdir_event_configs() | Included | Included | c95f1c604f8e (1028.29) | Subject + diff match |
| 1329 | Bare Metal Support: MPAM | `94a1206522d1` x86,fs/resctrl: Create 'event_filter' files read only if they're not configurable | Included | Included | 9e936e30cad8 (1028.29) | Subject + diff match |
| 1330 | Bare Metal Support: MPAM | `f52abe650241` fs/resctrl: Disallow the software controller when MBM counters are assignable | Included | Included | a556064ecb33 (1028.29) | Subject + diff match |
| 1331 | Bare Metal Support: MPAM | `ee3d4c81d89c` fs/resctrl: Add monitor property 'mbm_cntr_assign_fixed' | Included | Included | e963f36c31a2 (1028.29) | Subject + diff match |
| 1332 | Bare Metal Support: MPAM | `3aec86e4ea01` fs/resctrl: Continue counter allocation after failure | Included | Included | 70ff73d0143a (1028.29) | Subject + diff match |
| 1333 | Bare Metal Support: MPAM | `9a1646211f8c` fs/resctrl: Document that automatic counter assignment is best effort | Included | Included | 5276a57e4543 (1028.29) | Subject + diff match |
| 1334 | Bare Metal Support: MPAM | `1cfa74c683ea` fs/resctrl: Document tasks file behaviour for task id 0 and idle tasks | Included | Included | 786111c0ca3d (1028.29) | Subject + diff match |
| 1335 | Bare Metal Support: MPAM | `d06b8e7c97c3` fs/resctrl: Report invalid domain ID when parsing io_alloc_cbm | Included | Included | ace1bedff227 (1028.29) | Subject + diff match |
| 1336 | Bare Metal Support: MPAM | `c611752be9d7` MAINTAINERS: Update resctrl entry | Included | Included | 411cb5474e35 (1028.29) | Subject + diff match |
| 1337 | Bare Metal Support: MPAM | `79727019ce3d` fs/resctrl: Add missing return value descriptions | Included | Included | 0a6fa4f1afbf (1028.29) | Subject + diff match |
| 1338 | Bare Metal Support: MPAM | `f758340da529` arm_mpam: resctrl: Fix MBA CDP alloc_capable handling on unmount | Included | Included | 7bb34278902f (1028.29) | Subject + diff match |
| 1339 | Bare Metal Support: MPAM | `67c0a487efa5` arm_mpam: resctrl: Fix the check for no monitor components found | Included | Included | 53c4d277556b (1028.29) | Subject + diff match |
| 1340 | Bare Metal Support: MPAM | `4d5bbbafc170` arm_mpam: resctrl: Make resctrl_mon_ctx_waiters static | Included | Included | d21eaa6cabb7 (1028.29) | Subject + diff match |
| 1341 | Bare Metal Support: MPAM | `d2bf45d067c7` fs/resctrl: Add "*" shorthand to set io_alloc CBM for all domains | Included | Included | a214c18e419a (1028.29) | Subject + diff match |
| 1342 | Bare Metal Support: MPAM | `436d111d918a` arm_mpam: resctrl: Pick classes for use as MBM counters | Review | Review | e551bc7b99cd (1028.29) | Subject match (diff differs) |
| 1343 | Bare Metal Support: MPAM | `779cfd653168` arm_mpam: resctrl: Pre-allocate assignable monitors | Review | Review | 6202f2368253 (1028.29) | Subject match (diff differs) |
| 1344 | Bare Metal Support: MPAM | `6e0e538a75ce` arm_mpam: resctrl: Add resctrl_arch_config_cntr() for ABMC use | Review | Review | bc4208c92139 (1028.29) | Subject match (diff differs) |
| 1345 | Bare Metal Support: MPAM | `a5ff6ef2d73e` arm_mpam: resctrl: Add resctrl_arch_cntr_read() & resctrl_arch_reset_cntr() | Included | Included | 56ecb093e798 (1028.29) | Subject + diff match |
| 1346 | Bare Metal Support: MPAM | `6b4ee75215c9` arm64: mpam: Add memory bandwidth usage (MBWU) documentation | Review | Review | d2049cec3444 (1028.29) | Subject match (diff differs) |
| 1347 | Bare Metal Support: MPAM | `2c43aced9be3` arm_mpam: Apply T241-MPAM-6 to 63-bit counters | Included | Included | e15a8cf2199b (1028.29) | Subject + diff match |

**Vera bare metal (addendum)** (`vera-baremetal-addendum.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1348 | Bare Metal Support: Enablement | `a02b6067b1a3` NVIDIA: VR: SAUCE: firmware: smccc: Add support for Live Firmware Activation (LFA) | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1349 | Bare Metal Support: Enablement | `da6c9c5f96de` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Move image rescanning | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1350 | Bare Metal Support: Enablement | `3787f08d8bbd` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Add timeout and trigger watchdog | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1351 | Bare Metal Support: Enablement | `b493759ae44b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Register ACPI notification | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1352 | Bare Metal Support: Enablement | `1b668004115b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Add auto_activate sysfs file | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1353 | Bare Metal Support: Enablement | `6e232a12317d` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Register DT interrupt | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1354 | Bare Metal Support: Enablement | `efad0bf61bfe` NVIDIA: VR: SAUCE: firmware: smccc: lfa: introduce SMC access lock | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1355 | Bare Metal Support: Enablement | `c243a41c487b` NVIDIA: VR: SAUCE: firmware: smccc: lfa: handle LFA_BUSY in PRIME and ACTIVATE | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1356 | Bare Metal Support: Enablement | `25680d9cccd2` NVIDIA: VR: SAUCE: firmware: smccc: lfa: Emit a uevent on inventory updates | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1357 | Bare Metal Support: Enablement | `15be0b1108f6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose KVM_CAP_ARM_RMI via module parameter | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1358 | Bare Metal Support: Enablement | `40232ddc66cc` NVIDIA: VR: CCA: SAUCE: arm64: RME: Add bounds check | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1359 | Bare Metal Support: Enablement | `5bff0713ad68` NVIDIA: VR: CCA: SAUCE: arm64: RME: Add MECID support | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1360 | Bare Metal Support: Enablement | `c27803b9feac` NVIDIA: VR: CCA: SAUCE: arm64: rsi: Move RSI init to fix Realm guest boot on BBML2 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1361 | Bare Metal Support: Enablement | `4ef0cea6bd9c` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Allow activating realms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1362 | Bare Metal Support: Enablement | `211ad71273e6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose KVM_ARM_VCPU_REC to user space | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1363 | Bare Metal Support: Enablement | `fa3fb71e29c0` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Expose support for private memory | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1364 | Bare Metal Support: Enablement | `d4391814627f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Provide accurate register list | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1365 | Bare Metal Support: Enablement | `27c761d6fbd4` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Provide register list for unfinalized RMI RECs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1366 | Bare Metal Support: Enablement | `2022200543ac` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Configure max SVE vector length for a Realm | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1367 | Bare Metal Support: Enablement | `85651369ea7f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Propagate max SVE vector length from RMM | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1368 | Bare Metal Support: Enablement | `37332fbf2bbc` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Initialize PMCR.N with number counter supported by RMM | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1369 | Bare Metal Support: Enablement | `7a9643913694` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Set breakpoint parameters through SET_ONE_REG | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1370 | Bare Metal Support: Enablement | `896df3403d99` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Propagate number of breakpoints and watchpoints to userspace | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1371 | Bare Metal Support: Enablement | `6b7b6e48ad94` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Enable PMU support with a realm guest | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1372 | Bare Metal Support: Enablement | `3728ba1e092e` NVIDIA: VR: CCA: SAUCE: arm_pmu: Provide a mechanism for disabling the physical IRQ | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1373 | Bare Metal Support: Enablement | `444f870a936a` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Prevent Device mappings for Realms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1374 | Bare Metal Support: Enablement | `ef5622ea45d6` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Always use 4k pages for realms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1375 | Bare Metal Support: Enablement | `ad7a21d8468d` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow checking SVE on VM instance | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1376 | Bare Metal Support: Enablement | `143f8e8b2ea4` NVIDIA: VR: CCA: SAUCE: arm64: RMI: support RSI_HOST_CALL | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1377 | Bare Metal Support: Enablement | `58261169dfc9` NVIDIA: VR: CCA: SAUCE: arm64: RMI: allow userspace to inject aborts | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1378 | Bare Metal Support: Enablement | `7dd3b98ac4ca` NVIDIA: VR: CCA: SAUCE: arm64: Don't expose stolen time for realm guests | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1379 | Bare Metal Support: Enablement | `f01bcb6a0e66` NVIDIA: VR: CCA: SAUCE: KVM: arm64: WARN on injected undef exceptions | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1380 | Bare Metal Support: Enablement | `18a419990645` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle Realm PSCI requests | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1381 | Bare Metal Support: Enablement | `be7b2899a345` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Validate register access for a Realm VM | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1382 | Bare Metal Support: Enablement | `8ac52c7e6503` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle realm VCPU load | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1383 | Bare Metal Support: Enablement | `ca3149fc3166` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Runtime faulting of memory | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1384 | Bare Metal Support: Enablement | `2fe28b6aa69e` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow populating initial contents | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1385 | Bare Metal Support: Enablement | `610706b001c6` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Handle realm MMIO emulation | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1386 | Bare Metal Support: Enablement | `a9c28f82cd8f` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Handle RMI_EXIT_RIPAS_CHANGE | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1387 | Bare Metal Support: Enablement | `8db3cf906186` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Handle realm enter/exit | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1388 | Bare Metal Support: Enablement | `450cac2e6f03` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allow VMM to set RIPAS | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1389 | Bare Metal Support: Enablement | `b38c4adc954a` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Support timers in realm RECs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1390 | Bare Metal Support: Enablement | `fa0d857a04db` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Support for the VGIC in realms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1391 | Bare Metal Support: Enablement | `68ba64e88325` NVIDIA: VR: CCA: SAUCE: KVM: arm64: vgic: Provide helper for number of list registers | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1392 | Bare Metal Support: Enablement | `70e2daaed0e7` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Allocate/free RECs to match vCPUs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1393 | Bare Metal Support: Enablement | `708776a91f41` NVIDIA: VR: CCA: SAUCE: arm64: RMI: RTT tear down | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1394 | Bare Metal Support: Enablement | `9cf54bf6e912` NVIDIA: VR: CCA: SAUCE: KVM: arm64: Allow passing machine type in KVM creation | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1395 | Bare Metal Support: Enablement | `aba06f2c0e70` NVIDIA: VR: CCA: SAUCE: kvm: arm64: Don't expose unsupported capabilities for realm guests | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1396 | Bare Metal Support: Enablement | `6f083a05eced` NVIDIA: VR: CCA: SAUCE: arm64: RMI: ioctls to create and configure realms | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1397 | Bare Metal Support: Enablement | `d17ea1c05651` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Define the user ABI | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1398 | Bare Metal Support: Enablement | `66ed10c3c34d` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Check for RMI support at KVM init | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1399 | Bare Metal Support: Enablement | `ee1f7d22a36c` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Add wrappers for RMI calls | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1400 | Bare Metal Support: Enablement | `dd216457a325` NVIDIA: VR: CCA: SAUCE: arm64: RMI: Add SMC definitions for calling the RMM | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1401 | Bare Metal Support: Enablement | `167ae21ce3ff` NVIDIA: VR: CCA: SAUCE: arm64: RME: Handle Granule Protection Faults (GPFs) | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1402 | Bare Metal Support: Enablement | `6120fb3e10ac` NVIDIA: VR: CCA: SAUCE: kvm: arm64: Include kvm_emulate.h in kvm/arm_psci.h | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1403 | Bare Metal Support: Enablement | `7cca01c39cc8` cpufreq: CPPC: Set CPPC Enable register in cpu_init() | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1404 | Bare Metal Support: Enablement | `21a4b625f449` ACPI: CPPC: Order performance-control updates | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1405 | Bare Metal Support: Enablement | `2f1583ed5955` cpufreq: CPPC: Keep the policy across CPU hotplug | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1406 | Bare Metal Support: Enablement | `ccd739c4a6f8` ACPI: CPPC: Make autonomous selection helpers take a u64 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1407 | Bare Metal Support: Enablement | `e921207c4f94` cpufreq: CPPC: Preserve OSPM-set registers across hotplug and unload | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1408 | Bare Metal Support: Enablement | `22f2a52b46d5` cpufreq: CPPC: Preserve OSPM-set registers across suspend/resume | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1409 | Bare Metal Support: Enablement | `697bcc5b7c3c` ACPI: CPPC: Add ospm_nominal_perf support | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1410 | Bare Metal Support: Enablement | `f65cb2edd139` cpufreq: CPPC: Add ospm_nominal_freq attribute | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1411 | Bare Metal Support: Enablement | `d2c6f15e2192` cpufreq: CPPC: Reflect the OSPM nominal in boost and limits | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1412 | Bare Metal Support: Enablement | `a11a42dc8ad4` cpufreq: CPPC: Program policy limits during initialization | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1413 | Bare Metal Support: Enablement | `f69bf9e54e11` cpufreq: CPPC: Add autonomous mode boot parameter support | Included | Included | df7a47fb3f01 (1028.29) | Subject match only (case differs: kernel subject is '...add autonomous mode...') |
| 1414 | Bare Metal Support: Fixes | `11feb0fce275` NVIDIA: VR: SAUCE: firmware: smccc: lfa: fix image names and init cleanup | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1415 | Bare Metal Support: Fixes | `7aca8e31a8fb` ACPI: CPPC: Reject EPP registers narrower than 8 bits | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1416 | Bare Metal Support: Performance Tools | `2391f7933e73` NVIDIA: VR: SAUCE: arm64: defconfig: Enable NVIDIA TEGRA410 PMU | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1417 | Bare Metal Support: Hardware Workarounds | `8fa90b6a9262` NVIDIA: VR: SAUCE: arm64: Add workaround to convert MT_NORMAL_NC to Device-nGnRE | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1418 | Bare Metal Support: MPAM | `84e8795c271a` arm_mpam: let low level MSC accessors return an error | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1419 | Bare Metal Support: MPAM | `174213ad822e` NVIDIA: VR: SAUCE: resctrl/mpam: probe MPAMF_MBW_IDR MAX_LIM and hardlim_rw | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1420 | Bare Metal Support: MPAM | `0db1715e4c9c` arm_mpam: propagate MSC access errors for hw_probe functions | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1421 | Bare Metal Support: MPAM | `7ec57e8b75c9` arm_mpam: propagate MSC access errors for MBWU counters | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1422 | Bare Metal Support: MPAM | `e8166b11399b` arm_mpam: propagate MSC access errors for msmon helpers | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1423 | Bare Metal Support: MPAM | `d32699539385` arm_mpam: propagate MSC access errors for __ris_msmon_read() | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1424 | Bare Metal Support: MPAM | `a3a94c13c442` arm_mpam: propagate MSC access errors for state saving function | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1425 | Bare Metal Support: MPAM | `f444c3d67ddb` NVIDIA: VR: SAUCE: arm_mpam: Allow cmax/cmin to be configured | Included | Included | bc3efa2bc2a1 (1028.29) | Subject + diff match |
| 1426 | Bare Metal Support: MPAM | `68993795d87a` NVIDIA: VR: SAUCE: arm_mpam: Rename mbw conversion to 'fract16' for code re-use | Included | Included | 15b483a1cc42 (1028.29) | Subject + diff match |
| 1427 | Bare Metal Support: MPAM | `9e67d5ab898b` NVIDIA: VR: SAUCE: resctrl/mpam: reset RIS by applying explicit default config | Review | Review | 173aa5a8d61c (1028.29) | Subject match (diff differs) |
| 1428 | Bare Metal Support: MPAM | `b4f2217491fc` NVIDIA: VR: SAUCE: resctrl/mpam: track MBW max hard-limit in config | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1429 | Bare Metal Support: MPAM | `60e33a1864fd` arm_mpam: propagate MSC access errors for mpam_reprogram_ris_partid() | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1430 | Bare Metal Support: MPAM | `ca539a37d59a` arm_mpam: prepare mon_sel locking for MPAM-Fb | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1431 | Bare Metal Support: MPAM | `0ef7c5eb77c6` arm_mpam: add MPAM-Fb MSC firmware access support | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1432 | Bare Metal Support: MPAM | `2e55744cfac6` NVIDIA: VR: SAUCE: arm_mpam: Avoid MSC teardown for the SW programming errors | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1433 | Bare Metal Support: MPAM | `453654684a0d` arm_mpam: change MPAM-Fb error IRQ to use a threaded IRQ handler | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1434 | Bare Metal Support: MPAM | `cb351e3f304b` arm_mpam: detect and enable MPAM-Fb PCC support | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1435 | Bare Metal Support: MPAM | `4cb78d45189c` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Add kunit test for ABMC/CDP interactions | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1436 | Bare Metal Support: MPAM | `d4a29030f546` NVIDIA: VR: SAUCE: fs/resctrl: Avoid a race with dom_data_exit() and closid_num_dirty_rmid[] | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1437 | Bare Metal Support: MPAM | `37ceb2e0b8ba` NVIDIA: VR: SAUCE: fs/resctrl: Avoid a race with dom_data_exit() and rmid_ptrs[] | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1438 | Bare Metal Support: MPAM | `48f693b79318` NVIDIA: VR: SAUCE: debugfs: Add helpers for creating cpumask entries in debugfs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1439 | Bare Metal Support: MPAM | `79433a1b8c14` NVIDIA: VR: SAUCE: arm_mpam: Add resctrl_arch_round_bw() | Included | Included | b32bcf1c7ffe (1028.29) | Subject + diff match |
| 1440 | Bare Metal Support: MPAM | `eb9f2f2ab728` NVIDIA: VR: SAUCE: fs/resctrl,x86/resctrl: Factor mba rounding to be per-arch | Included | Included | c58cf7424423 (1028.29) | Subject + diff match |
| 1441 | Bare Metal Support: MPAM | `f476a2517ee0` NVIDIA: VR: SAUCE: arm_mpam: Allow the maximum partid to be overridden from the command line | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1442 | Bare Metal Support: MPAM | `d029487dce80` NVIDIA: VR: SAUCE: fs/resctrl: Add this_is_not_abi mount option | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1443 | Bare Metal Support: MPAM | `d060851d92bb` NVIDIA: VR: SAUCE: iommu: Add helpers to retrieve iommu_groups by id or kobject | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1444 | Bare Metal Support: MPAM | `86d7c942272a` NVIDIA: VR: SAUCE: kobject: Add kset_get_next_obj() to allow a kset to be walked | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1445 | Bare Metal Support: MPAM | `c569c143b7d1` NVIDIA: VR: SAUCE: x86/resctrl: Add stub to allow other architecture to disable monitor overflow | Included | Included | dda0390589e0 (1028.29) | Subject + diff match |
| 1446 | Bare Metal Support: MPAM | `857edbf27060` NVIDIA: VR: SAUCE: fs/resctrl: Uniform data type of component_id/domid/id/cache_id | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1447 | Bare Metal Support: MPAM | `cbc067bda79c` NVIDIA: VR: SAUCE: fs/resctrl: Group all the MBA specific properties in a separate struct | Included | Included | eb294d00ce82 (1028.29) | Subject + diff match |
| 1448 | Bare Metal Support: MPAM | `1182297e55e2` NVIDIA: VR: SAUCE: fs/resctrl: Abstract duplicate domain test to a helper | Included | Included | e533887178ab (1028.29) | Subject + diff match |
| 1449 | Bare Metal Support: MPAM | `88aaac4ab8bf` NVIDIA: VR: SAUCE: fs/resctrl: Rename resctrl_get_default_ctrl() to include resource | Included | Included | c74dd06e61ea (1028.29) | Subject + diff match |
| 1450 | Bare Metal Support: MPAM | `70402e6328f0` NVIDIA: VR: SAUCE: x86/resctrl: Move over to specifying MBA control formats | Included | Included | 81abd7285fdc (1028.29) | Subject + diff match |
| 1451 | Bare Metal Support: MPAM | `c30b5d230519` NVIDIA: VR: SAUCE: fs/resctrl: Add additional files for percentage and bitmap controls | Included | Included | 62b82f5c97d7 (1028.29) | Subject + diff match |
| 1452 | Bare Metal Support: MPAM | `f268c7b8c283` NVIDIA: VR: SAUCE: fs/resctrl: Add L2 and L3 'MAX' resource schema | Review | Review | 387c6b7979c0 (1028.29) | Subject match (diff differs) |
| 1453 | Bare Metal Support: MPAM | `c44e0dd50789` NVIDIA: VR: SAUCE: arm_mpam: Handle CPU-less numa nodes | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1454 | Bare Metal Support: MPAM | `61bbb6dee653` NVIDIA: VR: SAUCE: Documentation: resctrl: document max_lim and MB_HLIM for MPAM MBA | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1455 | Bare Metal Support: MPAM | `8d41624a7a80` NVIDIA: VR: SAUCE: arm_mpam: Allow MSC to be forced to have an unknown location | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1456 | Bare Metal Support: MPAM | `ab80eab173e8` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Register SMMU capabilities with MPAM | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1457 | Bare Metal Support: MPAM | `c97c67a66fcd` NVIDIA: VR: SAUCE: iommu: Add helper to retrieve iommu kset | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1458 | Bare Metal Support: MPAM | `7992bad03da0` NVIDIA: VR: SAUCE: fs/resctrl: Move MBA supported check to parse_line() instead of parse_bw() | Included | Included | 784ece271adf (1028.29) | Subject + diff match |
| 1459 | Bare Metal Support: MPAM | `bc6c00e3c615` NVIDIA: VR: SAUCE: fs/resctrl: Add a schema format to the schema, allowing it to be different | Review | Review | eb8fb8bd763c (1028.29) | Subject match (diff differs) |
| 1460 | Bare Metal Support: MPAM | `1978ee03c1e6` NVIDIA: VR: SAUCE: fs/resctrl: Use schema format to check the resource is a bitmap | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1461 | Bare Metal Support: MPAM | `1688071dccf0` NVIDIA: VR: SAUCE: fs/resctrl: Add specific schema types for 'range' | Included | Included | 1f1247aa503b (1028.29) | Subject + diff match |
| 1462 | Bare Metal Support: MPAM | `e5c8d2076555` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Convert MB resource to use percentage | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1463 | Bare Metal Support: MPAM | `32ae261b2a6a` NVIDIA: VR: SAUCE: fs/resctrl: Remove 'range' schema format | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1464 | Bare Metal Support: MPAM | `431102cc2595` NVIDIA: VR: SAUCE: fs/resctrl: Add fflags_from_schema() for files based on schema format | Included | Included | 9c92aeede166 (1028.29) | Subject + diff match |
| 1465 | Bare Metal Support: MPAM | `3052380334ae` NVIDIA: VR: SAUCE: fs/resctrl: Expose the schema format to user-space | Review | Review | e0b0d601dce8 (1028.29) | Subject match (diff differs) |
| 1466 | Bare Metal Support: MPAM | `8643188a22c7` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Add the glue code to convert to/from cmax | Included | Included | 0b1068724519 (1028.29) | Subject + diff match |
| 1467 | Bare Metal Support: MPAM | `b1f4a9a13ca0` NVIDIA: VR: SAUCE: resctrl: add MB_HLIM resource ID and schema type | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1468 | Bare Metal Support: MPAM | `71e2c8ccb41a` NVIDIA: VR: SAUCE: resctrl: wire MB_HLIM schemata parsing and group setup | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1469 | Bare Metal Support: MPAM | `2cec800bb783` NVIDIA: VR: SAUCE: resctrl/mpam: bind MB_HLIM resource to MBA MPAM class | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1470 | Bare Metal Support: MPAM | `5cb25ffaf51e` NVIDIA: VR: SAUCE: resctrl: add membw.mb_max_lim and arch_has_mb_max_lim | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1471 | Bare Metal Support: MPAM | `5fd5ccc940e6` NVIDIA: VR: SAUCE: resctrl/mpam: populate MBA mb_max_lim from MPAM probe | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1472 | Bare Metal Support: MPAM | `d7970268fbb6` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Add mpam helpers to query and set state | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1473 | Bare Metal Support: MPAM | `09e295980038` NVIDIA: SAUCE: iommu: Add helpers to get and set the QoS state | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1474 | Bare Metal Support: MPAM | `87ce868a4953` NVIDIA: SAUCE: arm_mpam: resctrl: Add iommu helpers to get/set the partid and pmg | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1475 | Bare Metal Support: MPAM | `d8963b11fe0d` NVIDIA: SAUCE: fs/resctrl: Add support for assigning iommu_groups to resctrl groups | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1476 | Bare Metal Support: MPAM | `d7feed9c186e` NVIDIA: VR: SAUCE: arm_mpam: Add debugfs entries to show the MSC/RIS the driver discovered | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1477 | Bare Metal Support: MPAM | `4b36ea0dfdc7` NVIDIA: VR: SAUCE: arm_mpam: Add force-disable debugfs trigger | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1478 | Bare Metal Support: MPAM | `15c6a34fc848` NVIDIA: VR: SAUCE: arm_mpam: Expose the number of NRDY retries in debugfs | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1479 | Bare Metal Support: MPAM | `fbd4a49c1354` NVIDIA: VR: SAUCE: arm_mpam: resctrl: Determine if any exposed counter can overflow | Review | Review | fdc1e8a7e535 (1028.29) | Subject match (diff differs) |
| 1480 | Bare Metal Support: MPAM | `ebd7710556fb` NVIDIA: VR: SAUCE: fs/restrl: Allow the overflow handler to be disabled | Included | Included | 78ff3aecb546 (1028.29) | Subject + diff match |
| 1481 | Bare Metal Support: MPAM | `bab56ff359bf` NVIDIA: VR: SAUCE: resctrl: add MBA max_lim sysfs and visibility from init | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1482 | Bare Metal Support: MPAM | `76ae111db0ca` NVIDIA: VR: SAUCE: arm_mpam: Include all MSC components during domain setup | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1483 | Bare Metal Support: MPAM | `8eb6755e4fe1` NVIDIA: VR: SAUCE: iommu/arm-smmu-v3: Fix MPAM for indentity-mappings | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1484 | Bare Metal Support: MPAM | `d94daa7b2e96` NVIDIA: SAUCE: iommu/arm-smmu-v3: Block kdump MPAM updates | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1485 | Bare Metal Support: MPAM | `f1552cb2ec3c` NVIDIA: SAUCE: Fix mbm_L3_assign and mon_local_bytes | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1486 | Bare Metal Support: MPAM | `75678c905514` NVIDIA: SAUCE: arm_mpam: Fix monitor capability and MBM assign for MB events | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1487 | Bare Metal Support: MPAM | `8cd3e8d7f969` NVIDIA: SAUCE: fs/resctrl: Fix incorrect PID parsing after IOMMU group token | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1488 | Bare Metal Support: MPAM | `b4cdf5f46757` NVIDIA: SAUCE: fs/resctrl: Remove unused 'of' parameter from rdtgroup_move_iommu() | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1489 | Bare Metal Support: MPAM | `3e3f1449de11` NVIDIA: SAUCE: fs/resctrl: Migrate IOMMU groups when removing resource groups | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1490 | Bare Metal Support: MPAM | `86cd7b6899c6` NVIDIA: SAUCE: fs/resctrl: Fix redefinition of iommu helpers with CONFIG_RESCTRL_IOMMU=n | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1491 | Bare Metal Support: MPAM | `520e4de12599` NVIDIA: SAUCE: arm_mpam: Initialize mbwu_state values to 0 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1492 | Bare Metal Support: MPAM | `d6166a06172e` NVIDIA: SAUCE: fs/resctrl: Fix iommu_group reference leaks when iterating groups | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1493 | Bare Metal Support: MPAM | `8fd4c8525e61` NVIDIA: SAUCE: arm_mpam: Skip NRDY values when saving MBWU state | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1494 | Bare Metal Support: MPAM | `2aaa6a0fc7b1` NVIDIA: SAUCE: arm_mpam: Scale saved MBWU state for T241-MPAM-6 | Missing | Missing | - | Missing (no subject match in kernel tree) |
| 1495 | Bare Metal Support: MPAM | `ee91463cd263` NVIDIA: SAUCE: arm_mpam: Fix PCC channel lifetime during MSC removal | Missing | Missing | - | Missing (no subject match in kernel tree) |

**ConnectX-7 NVSwitch bridge** (`nvswitch-cx7.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1496 | Support for ConnectX-7 adapter cards in the PCIe subsystem | `505a7f547806` net/mlx5: Update the list of the PCI supported devices | Included | Included | 505a7f547806 (base kernel) | Exact SHA (ancestor of branch) |
| 1497 | Support for 400Gbps link modes (50Gbps per lane) | `14af7fd1d427` ethtool: Add support for 400Gbps (50Gbps per lane) link modes | Included | Included | 14af7fd1d427 (base kernel) | Exact SHA (ancestor of branch) |
| 1498 | Support for 400Gbps link modes (50Gbps per lane) | `c70f51de8530` RDMA/mlx5: Support 400Gbps IB rate in mlx5 driver | Included | Included | c70f51de8530 (base kernel) | Exact SHA (ancestor of branch) |
| 1499 | Support for 100Gbps per lane link modes | `065e0d42a0a7` ethtool: Add support for 100Gbps per lane link modes | Included | Included | 065e0d42a0a7 (base kernel) | Exact SHA (ancestor of branch) |
| 1500 | RDMA features specific to ConnectX-7 hardware | `896ec9735336` RDMA/mlx5: Set mkey relaxed ordering by UMR with ConnectX-7 | Included | Included | 896ec9735336 (base kernel) | Exact SHA (ancestor of branch) |
| 1501 | Fixes for link speed reporting and active_speed field | `376ceb31ff87` RDMA: Fix link active_speed size | Included | Included | 376ceb31ff87 (base kernel) | Exact SHA (ancestor of branch) |
| 1502 | NDR link speed support (400Gbps for InfiniBand) | `f946e45f59ef` IB/mlx5: Add support for NDR link speed | Included | Included | f946e45f59ef (base kernel) | Exact SHA (ancestor of branch) |
| 1503 | NDR link speed support (400Gbps for InfiniBand) | `c7adf7717301` IB/core: Add support for NDR link speed | Included | Included | c7adf7717301 (base kernel) | Exact SHA (ancestor of branch) |
| 1504 | NDR link speed support (400Gbps for InfiniBand) | `fbdb0ba7051e` IB/mlx5: Expose NDR speed through MAD | Included | Included | fbdb0ba7051e (base kernel) | Exact SHA (ancestor of branch) |
| 1505 | NDR link speed support for IP over InfiniBand | `235b6ac30695` RDMA/ipoib: Add 50Gb and 100Gb link speeds to ethtool | Included | Included | 235b6ac30695 (base kernel) | Exact SHA (ancestor of branch) |
| 1506 | NDR link speed support for IP over InfiniBand | `ab57a912befe` net/mlx5e: IPoIB, Add support for NDR speed | Included | Included | ab57a912befe (base kernel) | Exact SHA (ancestor of branch) |
| 1507 | Support for NDR rates in user-space RDMA libraries | `eb7a7fb3` ibdiags: Extend support of NDR rates | N/A | N/A | - | Not a kernel patch (rdma-core user-space); not verifiable in a kernel repo |
| 1508 | Support for NDR rates in user-space RDMA libraries | `f6c49e79` verbs: Extend support of NDR rates | N/A | N/A | - | Not a kernel patch (rdma-core user-space); not verifiable in a kernel repo |
| 1509 | Support for NDR rates in user-space RDMA libraries | `49c2d6e7` pyverbs: Extend support of NDR rates | N/A | N/A | - | Not a kernel patch (rdma-core user-space); not verifiable in a kernel repo |

**ConnectX-8 NVSwitch bridge** (`nvswitch-cx8.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1510 | Enable 4-port and 8-port multiport configurations | `e738e3550452` net/mlx5: Enable 4 ports multiport E-switch | Included | Included | e738e3550452 (base kernel) | Exact SHA (ancestor of branch) |
| 1511 | Enable 4-port and 8-port multiport configurations | `e0e6adfe8c20` net/mlx5: Enable 8 ports LAG | Included | Included | e0e6adfe8c20 (base kernel) | Exact SHA (ancestor of branch) |
| 1512 | Support for 800Gbps link modes and XDR speed | `4f4db190893f` IB/mlx5: Adjust mlx5 rate mapping to support 800Gb | Included | Included | 4f4db190893f (base kernel) | Exact SHA (ancestor of branch) |
| 1513 | Support for 800Gbps link modes and XDR speed | `b28ad32442be` IB/mlx5: Rename 400G_8X speed to comply to naming convention | Included | Included | b28ad32442be (base kernel) | Exact SHA (ancestor of branch) |
| 1514 | Support for 800Gbps link modes and XDR speed | `948f0bf5ad6a` IB/mlx5: Add support for 800G_8X lane speed | Included | Included | 948f0bf5ad6a (base kernel) | Exact SHA (ancestor of branch) |
| 1515 | Support for 800Gbps link modes and XDR speed | `561b4a3ac655` IB/mlx5: Expose XDR speed through MAD | Included | Included | 561b4a3ac655 (base kernel) | Exact SHA (ancestor of branch) |
| 1516 | Support for 800Gbps link modes and XDR speed | `703289ce43f7` IB/core: Add support for XDR link speed | Included | Included | 703289ce43f7 (base kernel) | Exact SHA (ancestor of branch) |
| 1517 | Support for 800Gbps link modes and XDR speed | `8c54c89ad45a` net/mlx5e: Add support for 800Gbps link modes | Included | Included | 8c54c89ad45a (base kernel) | Exact SHA (ancestor of branch) |
| 1518 | Multi-plane device and port support for RDMA/IB | `af48f95492dc` RDMA/core: Introduce "name_assign_type" for an IB device | Included | Included | af48f95492dc (base kernel) | Exact SHA (ancestor of branch) |
| 1519 | Multi-plane device and port support for RDMA/IB | `7a2210a57d42` RDMA/mlx5: Support per-plane port IB counters by querying PPCNT register | Included | Included | 7a2210a57d42 (base kernel) | Exact SHA (ancestor of branch) |
| 1520 | Multi-plane device and port support for RDMA/IB | `c6b6677d85d4` net/mlx5: mlx5_ifc update for accessing ppcnt register of plane ports | Included | Included | c6b6677d85d4 (base kernel) | Exact SHA (ancestor of branch) |
| 1521 | Multi-plane device and port support for RDMA/IB | `3b43399b297c` RDMA/mlx5: Add plane index support when querying PTYS registers | Included | Included | 3b43399b297c (base kernel) | Exact SHA (ancestor of branch) |
| 1522 | Multi-plane device and port support for RDMA/IB | `294424839b5e` RDMA/nldev: Add support to dump device type and parent device if exists | Included | Included | 294424839b5e (base kernel) | Exact SHA (ancestor of branch) |
| 1523 | Multi-plane device and port support for RDMA/IB | `060c642b2ab8` RDMA/nldev: Add support to add/delete a sub IB device through netlink | Included | Included | 060c642b2ab8 (base kernel) | Exact SHA (ancestor of branch) |
| 1524 | Multi-plane device and port support for RDMA/IB | `026a425990af` RDMA/mlx5: Support plane device and driver APIs to add and delete it | Included | Included | 026a425990af (base kernel) | Exact SHA (ancestor of branch) |
| 1525 | Multi-plane device and port support for RDMA/IB | `a9e0facacfd1` RDMA/core: Create GSI QP only when CM is supported | Included | Included | a9e0facacfd1 (base kernel) | Exact SHA (ancestor of branch) |
| 1526 | Multi-plane device and port support for RDMA/IB | `bca51197620a` RDMA/core: Support IB sub device with type "SMI" | Included | Included | bca51197620a (base kernel) | Exact SHA (ancestor of branch) |
| 1527 | Multi-plane device and port support for RDMA/IB | `2a5db20fa532` RDMA/mlx5: Add support to multi-plane device and port | Included | Included | 2a5db20fa532 (base kernel) | Exact SHA (ancestor of branch) |
| 1528 | Multi-plane device and port support for RDMA/IB | `65528cfb21fd` net/mlx5: mlx5_ifc update for multi-plane support | Included | Included | 65528cfb21fd (base kernel) | Exact SHA (ancestor of branch) |
| 1529 | Multi-plane device and port support for RDMA/IB | `50660c5197f5` RDMA/core: Create "issm*" device nodes only when SMI is supported | Included | Included | 50660c5197f5 (base kernel) | Exact SHA (ancestor of branch) |
| 1530 | Multi-plane device and port support for RDMA/IB | `eb3d354efb39` RDMA/mlx5: Support querying per-plane IB PortCounters | Included | Included | eb3d354efb39 (base kernel) | Exact SHA (ancestor of branch) |
| 1531 | Multi-plane device and port support for RDMA/IB | `45d339fefaa3` RDMA/mlx5: Enable multiplane mode only when it is supported | Included | Included | 45d339fefaa3 (base kernel) | Exact SHA (ancestor of branch) |
| 1532 | Data direct device support for direct NIC access | `c77aec65e828` RDMA/mlx5: Consider the query_vuid cap for data_direct | Included | Included | c77aec65e828 (base kernel) | Exact SHA (ancestor of branch) |
| 1533 | Data direct device support for direct NIC access | `ec7ad6530909` RDMA/mlx5: Introduce GET_DATA_DIRECT_SYSFS_PATH ioctl | Included | Included | ec7ad6530909 (base kernel) | Exact SHA (ancestor of branch) |
| 1534 | Data direct device support for direct NIC access | `de8f847a5114` RDMA/mlx5: Add support for DMABUF MR registrations with Data-direct | Included | Included | de8f847a5114 (base kernel) | Exact SHA (ancestor of branch) |
| 1535 | Data direct device support for direct NIC access | `3aa73c6b795b` RDMA: Pass uverbs_attr_bundle as part of '.reg_user_mr_dmabuf' API | Included | Included | 3aa73c6b795b (base kernel) | Exact SHA (ancestor of branch) |
| 1536 | Data direct device support for direct NIC access | `253c61dc256b` RDMA/umem: Introduce an option to revoke DMABUF umem | Included | Included | 253c61dc256b (base kernel) | Exact SHA (ancestor of branch) |
| 1537 | Data direct device support for direct NIC access | `682358fd35de` RDMA/umem: Add support for creating pinned DMABUF umem with a given dma device | Included | Included | 682358fd35de (base kernel) | Exact SHA (ancestor of branch) |
| 1538 | Data direct device support for direct NIC access | `2e8e631d7a41` RDMA/mlx5: Add the initialization flow to utilize the 'data direct' device | Included | Included | 2e8e631d7a41 (base kernel) | Exact SHA (ancestor of branch) |
| 1539 | Data direct device support for direct NIC access | `6910e3660d86` RDMA/mlx5: Introduce the 'data direct' driver | Included | Included | 6910e3660d86 (base kernel) | Exact SHA (ancestor of branch) |
| 1540 | Data direct device support for direct NIC access | `c772a2c69018` net/mlx5: Add IFC related stuff for data direct | Included | Included | c772a2c69018 (base kernel) | Exact SHA (ancestor of branch) |
| 1541 | Data direct device support for direct NIC access | `47c8846a49ba` PCI: Extend ACS configurability | Included | Included | 47c8846a49ba (base kernel) | Exact SHA (ancestor of branch) |
| 1542 | Data direct placement for optimized data transfer | `8b36f7c3c661` RDMA/mlx5: Support OOO RX WQE consumption | Included | Included | 8b36f7c3c661 (base kernel) | Exact SHA (ancestor of branch) |
| 1543 | Data direct placement for optimized data transfer | `8439662f6f16` Introduce mlx5 data direct placement (DDP) | Included | Included | 8439662f6f16 (merge commit, base kernel) | Exact SHA (ancestor of branch) |
| 1544 | PCIe extended capability and VFIO improvements | `fe4bf8d0b671` vfio/pci: Properly hide first-in-list PCIe extended capability | Included | Included | fe4bf8d0b671 (base kernel) | Exact SHA (ancestor of branch) |
| 1545 | ConnectX-8 steering and device support | `4d617b57574f` net/mlx5: DR, add support for ConnectX-8 steering | Included | Included | 4d617b57574f (base kernel) | Exact SHA (ancestor of branch) |
| 1546 | ConnectX-8 steering and device support | `aa90a30804a5` net/mlx5: DR, expand SWS STE callbacks and consolidate common structs | Included | Included | aa90a30804a5 (base kernel) | Exact SHA (ancestor of branch) |
| 1547 | ConnectX-8 steering and device support | `e799ac9dd3c4` net/mlx5: Add ConnectX-8 device to ifc | Included | Included | e799ac9dd3c4 (base kernel) | Exact SHA (ancestor of branch) |
| 1548 | ConnectX-8 steering and device support | `03ebae199255` net/mlx5: DR, use the right action structs for STEv3 | Included | Included | 03ebae199255 (base kernel) | Exact SHA (ancestor of branch) |

**ConnectX-9 NVSwitch bridge** (`nvswitch-cx9.txt`)

| # | Group | Required patch | Latest release 1028.29 | Next (main-next) | Kernel commit | Match confidence |
|---|---|---|---|---|---|---|
| 1549 | Enable configurations | `ad4f6df4f384` net/mlx5: Update the list of the PCI supported devices | Included | Included | ad4f6df4f384 (base kernel) | Exact SHA (ancestor of branch) |
| 1550 | ConnectX-9 support | `4897f9b7f8bd` ethtool: Add support for 200Gbps per lane link modes | Included | Included | 4897f9b7f8bd (base kernel) | Exact SHA (ancestor of branch) |
| 1551 | ConnectX-9 support | `ee0a4fc396f1` net/mlx5: Add support for 200Gbps per lane link modes | Included | Included | ee0a4fc396f1 (base kernel) | Exact SHA (ancestor of branch) |
| 1552 | ConnectX-9 support | `4e343c11efbb` net/mlx5e: Support FEC settings for 200G per lane link modes | Included | Included | 4e343c11efbb (base kernel) | Exact SHA (ancestor of branch) |
| 1553 | ConnectX-9 support | `d00d16bcbc25` RDMA/mlx5: Add support for 200Gbps per lane speeds | Included | Included | d00d16bcbc25 (base kernel) | Exact SHA (ancestor of branch) |

