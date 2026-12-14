# Task: Generate Customer Release & Hardware Support Report (Ubuntu linux-nvidia)

## Inputs
- **Kernel repo path:** `resolute` (resolute repo)
- **Verification repo path:** `nvidia-kernel-patches-verification`
- **Target kernel series:** `7.0`
- **Output file:** `./nvidia-7.0-customer-report.md`

## Operating Rules
1. **Read-only:** Do NOT modify, checkout, pull, fetch, or write inside either git repository. Use read-only `git` commands and file inspection only.
2. **Manage context:** `debian.master/changelog` and `debian.nvidia/changelog` can be very large. Read only the relevant top sections and targeted `git log` ranges rather than dumping entire files.
3. **No guessing:** Base every version, change, and hardware support claim strictly on git tags, commit history, changelogs, and files in the verification repo. If a match is uncertain or data is missing, state it explicitly.

---

## Step 1: Discover Versions & Changes in `linux-nvidia`
Inspect the repository at the kernel repo path for the `7.0` tree:
1. Identify the relevant branch/ref for the `7.0` tree (`git branch -a`, `git status`, `git log -n 5 --oneline`).
2. List tags for the `7.0` series sorted by date (e.g., `git tag --list '*7.0*' --sort=-creatordate | head -n 30`) and determine:
   - **Previous release tag** (`PREV_TAG`)
   - **Latest released tag** (`LATEST_TAG`)
   - **Next / upcoming release state** (commits in `LATEST_TAG..HEAD`, or an unreleased/candidate tag if one exists)
3. Inspect the top entries of both `debian.nvidia/changelog` and `debian.master/changelog` corresponding to `LATEST_TAG` and the next release (`UNRELEASED` or newer entries). Note:
   - Exact Ubuntu package version strings and release dates/statuses
   - Upstream base kernel version (e.g., `7.0.x`) and master rebase details
   - Launchpad bug IDs (`LP: #...`) and CVEs
4. Inspect the commit logs for both windows:
   - **Latest release changes:** `git log --no-merges --stat` / `--oneline` for `PREV_TAG..LATEST_TAG`
   - **Next release changes:** `git log --no-merges --stat` / `--oneline` for `LATEST_TAG..HEAD`
   - Separate **NVIDIA-specific changes** (`UBUNTU: SAUCE:`, NVIDIA driver/platform/config/packaging changes) from **upstream/Ubuntu master** changes.

## Step 2: Extract Hardware Requirements from `nvidia-kernel-patches-verification`
Inspect the verification repository:
1. Explore the directory structure, `README`, scripts, and metadata/patch lists to see how supported hardware and required patches are organized for the `7.0` kernel (or the closest matching kernel version/branch).
2. Extract:
   - Which **hardware platforms / silicon / subsystems** must be supported
   - The list of **required patches, commit hashes, series, or config requirements** mapped to each hardware platform
3. If the repo contains a verification script, read it to understand its matching logic (e.g., upstream commit SHA matching, Change-Id, patch subject matching, or kconfig checks). Only execute it if it is strictly read-only and supports pointing at the local kernel path.

## Step 3: Cross-Reference Kernel Tree vs. Hardware Verification Requirements
For every hardware platform and required patch/feature from Step 2, check its status in `linux-nvidia`:
- Search git history by upstream SHA (`git log --grep`), subject line, and touched files to classify each requirement as:
  - **Included in Latest Release** (present at or before `LATEST_TAG`)
  - **Planned for Next Release** (present in `LATEST_TAG..HEAD`)
  - **Missing / Not Found** (not found in `HEAD`)
  - **Uncertain / Needs Manual Check** (partial subject match or backport ambiguity)
- Record the matching commit hash or evidence for every item.

---

## Step 4: Write the Report
Write a clear, structured Markdown report to the output file and print a concise summary in chat.

### Part A: Customer-Facing Report
Use clear, professional language suitable for a customer. Group technical commits into meaningful themes rather than dumping raw `git log` lines.

1. **Executive Summary**
   - Latest released version (tag, version string, base kernel)
   - Next upcoming version (target version/status, commit count since latest tag, note that unreleased content is subject to change)
   - High-level summary of hardware enablement readiness

2. **Hardware Support Matrix**
   A table with columns:
   `Hardware / Platform | Required Scope | Status in Latest Release | Status in Next Release | Notes`

3. **What Is in the Latest Release (`<LATEST_TAG>`)**
   - Hardware enablement & NVIDIA-specific updates (from `debian.nvidia/changelog` and NVIDIA commits)
   - Upstream / base kernel updates & key fixes (from `debian.master/changelog`)
   - Notable bug fixes (`LP: #...`) and security/CVE fixes

4. **What Is Coming in the Next Release (`<NEXT_VERSION / HEAD>`)**
   - New hardware enablement & NVIDIA-specific patches queued
   - Upstream / master updates queued
   - Known gaps or items still pending before full hardware verification passes

### Part B: Internal Engineering Appendix (Not for Customer Distribution)
Keep this clearly separated at the bottom so I can strip it before sending:
- **Exact Git References Used:** branch/HEAD commit SHA, `PREV_TAG`, `LATEST_TAG`, verification repo commit SHA
- **Patch-by-Patch Verification Table:** Required patch/ID, target hardware, status, matched kernel commit SHA, and match confidence (Exact SHA / Subject match / Missing)
- **Missing or Ambiguous Items:** Exact patches missing from `HEAD` or requiring engineer verification
