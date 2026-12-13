---
name: lineage-nx563j-build
description: Build or validate LineageOS 24.0 for the Nubia NX563J (nx563j) from an existing LineageOS source tree, or initialize a fresh tree only when the user explicitly asks. Verifies build outputs and triages build failures. Use when the user explicitly asks to build/re-build nx563j, reproduce the LOS 24.0 build, or diagnose a build failure. Defaults to inspection and reporting; does not modify device trees, manifests, or source code except for the optional WSL-only build/make patch when explicitly approved, and never flashes the device without explicit approval.
---

# LineageOS 24.0 Build Skill — Nubia NX563J

## 0. Required reading (relative to this `SKILL.md` directory)

Read these before running any command:

- `build_CN.md` — Chinese human runbook, full dependency/init/sync/install details;
- `build_EN.md` — English human runbook, same content;
- `nx563j.xml` — local manifest for the nx563j device tree, kernel, vendor, and msm8998 CAF HALs;
- `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` — optional WSL-only build/make patch (see section 5.1; not required on native Ubuntu Linux).

The human guides remain the source of truth for host dependencies, `repo init`,
`repo sync`, and installation. This skill adds state detection, execution modes,
failure triage, permission gates, and verification.

## 0.1 Why this is a skill, not just `build_CN.md`

`build_CN.md` / `build_EN.md` are **human runbooks**: a linear list of commands a
person follows. A skill is an **agent-facing operational contract**. It adds:

| Human build guide | This skill |
|---|---|
| Linear instructions | Entry conditions + decision tree |
| Assumes the workspace is ready | Inspects workspace state before acting |
| Lists commands | Defines commands, expected results, exit-code handling |
| No failure branches | Triage rules for sync/env/build failures |
| No permission model | Confirmation gates for sync/clean/flash |
| Ends with "build starts" | Verification checklist and structured report |
| One-off document | Reusable across sessions and machines |

The human guide remains the source of truth for prerequisites and commands. This
skill tells the agent **when to act, what to check first, when to stop, and how to
report**.

## 1. When to use / when not to use

Use this skill when the user asks to:

- "帮我编译 nx563j" / "重新编译 nx563j" / "build nx563j"
- build or re-build LineageOS 24.0 for the Nubia NX563J
- verify that a build produced a usable OTA / recovery / boot image
- diagnose why the last `brunch nx563j` or `repo sync` failed

Do **not** use this skill for:

- answering "how do I build?" — answer from `build_CN.md` / `build_EN.md`, do not execute a build;
- installing/flashing/unlocking the device — require a separate explicit request and confirmation;
- developing device tree/kernel/vendor changes — report the error, do not patch code;
- signing/releasing builds — separate workflow;
- device health checks — use the `device-health-check` skill instead.

## 2. Inputs and assumptions

- Workspace: a LineageOS 24.0 repo checkout, e.g. `~/android/lineage` or
  `/root/los24`. Use the workspace-discovery step below; never assume the
  current directory is the source root.
- `<skill-dir>`: the directory containing this `SKILL.md`; resolve it before
  using the `cp`/`git am` commands below. For this repo layout, an example is
  `"$workspace/build_lineage24_nx563j_skill"`; do not copy the literal
  `<skill-dir>` placeholder.
- Local manifest: the `nx563j.xml` in this skill directory is the canonical copy.
  Copy it into `<workspace>/.repo/local_manifests/nx563j.xml`; do **not** edit its
  contents. If the workspace already has an identical file, leave it untouched.
- Device: `nx563j`, product `lineage_nx563j`.
- Branch: `lineage-24.0`.
- Output dir: `out/target/product/nx563j/`.
- Expected local projects after sync: device tree, kernel, vendor, and the
  msm8998 CAF audio/display/media HALs (7 projects total).
- Host tools: `repo`, `git`, `git-lfs`, `curl`, and the build packages listed in
  `build_CN.md` / `build_EN.md`. `ccache` is optional. Missing host tools are a
  blocker; report them and point the user to the build guide instead of
  installing packages automatically.
- Optional WSL patch: `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch`
  in this skill directory. It is a WSL-only workaround and is **not required on
  native Ubuntu Linux**; see section 5.1.
- Host dependencies are listed in `build_CN.md` / `build_EN.md`; read them if the
  environment is not already prepared.

## 2.1 External prerequisites — what to tell the user

The agent must **not** install system packages, configure proxies, unlock the
bootloader, or flash the device. When a prerequisite is missing, stop and explain
the relevant steps below, then wait for the user to run them.

### Build packages

Relay the exact `sudo apt install` command from section 2 of `build_EN.md` /
`build_CN.md`. Do not abbreviate the package list or guess package names.

### `repo` tool

If `repo` is missing, give the user these steps:

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
source ~/.profile
repo --version
```

If the download fails, ask the user to configure their own network/proxy or use
a mirror; do not embed a proxy configuration in this skill.

### Git LFS

If `git-lfs` is missing or LFS is not initialized:

```bash
sudo apt install -y git-lfs
git lfs install
```

### GitHub / LineageOS network access

The build needs access to `github.com` (LineageOS, kindle4jerry repos) and Git
LFS. If access is unavailable, ask the user to set up their own proxy/mirror and
then retry; do not hardcode proxy URLs.

### Unlock / flash / install

The agent must not run `fastboot` or `adb sideload`. If the user asks about
installation, point them to section 8 of `build_CN.md` / `build_EN.md`, explain
that the bootloader unlock command can wipe data, and require explicit user
confirmation before providing/executing any commands.

### Signing / release

Signing is a separate workflow. Point the user to the official LineageOS signing
guide; do not generate or use signing keys automatically.

When blocked, the report must include:

- what is missing;
- the exact commands the user should run;
- which document/section to follow;
- a request for the user to run them and report back.

## 3. Preflight checks (always run before acting)

Run these before any build or sync. Do not skip them just because a previous
session succeeded.

0. **Locate the workspace root**

   Start from the current directory and walk upward until a directory containing
   `.repo` is found:

   ```bash
   workspace="$(pwd)"
   while [ "$workspace" != "/" ] && [ ! -d "$workspace/.repo" ]; do
       workspace="$(dirname "$workspace")"
   done

   if [ ! -d "$workspace/.repo" ]; then
       echo "NO_LINEAGE_WORKSPACE"
   else
       echo "workspace: $workspace"
       cd "$workspace"
   fi
   ```

   If no workspace is found, do **not** build. Switch to Mode D (fresh tree
   initialization) only if the user explicitly asks to create one; otherwise
   report that there is no initialized LineageOS workspace.

1. **Workspace sanity and host tools**

   ```bash
   test -d .repo && test -f build/envsetup.sh && echo "workspace OK"
   test -d device/nubia/nx563j && echo "device tree OK"
   test -f .repo/local_manifests/nx563j.xml && echo "local manifest OK"

   command -v repo || echo "missing: repo"
   command -v git || echo "missing: git"
   git lfs version >/dev/null 2>&1 || echo "missing: git-lfs"
   ```

   If a host tool is missing, report it and follow the user-facing steps in
   section 2.1; do not install packages automatically.

   If the local manifest is missing, copy the supplied file from this skill
   directory:

   ```bash
   mkdir -p "$workspace/.repo/local_manifests"
   cp <skill-dir>/nx563j.xml "$workspace/.repo/local_manifests/nx563j.xml"
   ```

   If `device/nubia/nx563j` is missing, the tree has not been synced with the
   local manifest; report it instead of editing the device tree.

2. **Local projects recognized**

   ```bash
   repo list -a | grep -E 'nubia|qcom-caf/msm8998'
   ```

   Expected output (7 projects):

   ```text
   device/nubia/msm8998-common : android_device_nubia_msm8998-common
   device/nubia/nx563j : android_device_nubia_nx563j
   hardware/qcom-caf/msm8998/audio : android_hardware_qcom_audio
   hardware/qcom-caf/msm8998/display : android_hardware_qcom_display
   hardware/qcom-caf/msm8998/media : android_hardware_qcom_media
   kernel/nubia/msm8998 : android_kernel_nubia_msm8998
   vendor/nubia : android_vendor_nubia
   ```

   Missing projects usually mean `nx563j.xml` was not added before `repo sync`;
   report it instead of editing the manifest.

3. **Working tree state**

   ```bash
   repo status
   ```

   - If there are uncommitted changes or local commits outside the known
     workflow, ask before syncing/building over them.
   - Never run `repo sync` with dirty local projects just to "clean things up".
   - Do not discard local commits. If a sync would be destructive, stop and report.

4. **Resources**

   ```bash
   df -h .
   free -h
   nproc
   ```

   The official recommendation is 64 GB RAM and at least 400 GB free for modern
   LineageOS. If resources are clearly insufficient, warn the user before
   starting a long build.

5. **No concurrent build/sync**

   Check for an already-running `repo sync`, `brunch`, `m`, `ninja`, or `soong`.
   If one is running, do not start a second one; report the existing job instead.

## 4. Execution modes

Choose the mode from the user's request; do not silently pick the most expensive
one.

### Mode A — Guidance only

The user asks "怎么编译", "命令是什么", "how to build". Answer from
`build_CN.md` / `build_EN.md`. Do not run `repo sync`, `brunch`, or `make`.

### Mode B — Build current checkout (explicit build request)

The user asks to build/re-build and does **not** ask to update source:
1. Run the preflight checks.
2. Set up the build environment.
3. Build from the current checkout.
4. Verify outputs and report.

### Mode C — Update source, then build

Only when the user explicitly asks to `repo sync` / update before building:
1. Run preflight checks.
2. Confirm no local work would be overwritten.
3. Run `repo sync` (see section 5.2).
4. Re-check local projects.
5. Build and verify.

### Mode D — Fresh source tree initialization

Only when the user explicitly asks to create a new LineageOS 24.0 workspace
(for example on a new machine) and accepts the disk/network cost:
1. Read the host requirements and dependency list in `build_CN.md` / `build_EN.md`.
2. Verify the host tools before downloading anything:

   ```bash
   command -v repo || echo "missing: repo"
   command -v git || echo "missing: git"
   git lfs version >/dev/null 2>&1 || echo "missing: git-lfs"
   ```

   If any tool is missing, stop and follow the user-facing steps in section 2.1;
   do not install packages automatically.
3. Choose a workspace, e.g. `~/android/lineage`, and confirm free disk space:

   ```bash
   workspace="$HOME/android/lineage"   # change this if needed
   df -h "$HOME"
   ```

4. Initialize the repo from the workspace root:

   ```bash
   mkdir -p "$workspace"
   cd "$workspace"
   repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
   ```

5. Copy `nx563j.xml` from this skill directory into
   `.repo/local_manifests/nx563j.xml`:

   ```bash
   skill_dir="$workspace/build_lineage24_nx563j_skill"   # adjust if this skill was moved
   mkdir -p "$workspace/.repo/local_manifests"
   cp "$skill_dir/nx563j.xml" "$workspace/.repo/local_manifests/"
   ```

6. Run `repo sync`.
7. Re-check `repo list -a | grep -E 'nubia|qcom-caf/msm8998'`, then continue with
   Mode B.

Do **not** initialize a new tree when the user only says "build" and no
workspace exists; report `NO_LINEAGE_WORKSPACE` and ask first.

## 5. Build workflow

### 5.1 Optional: WSL-only build/make patch

The file `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` in
this skill directory is a **WSL-only fix**: it works around a symlink-handling
problem when packaging non-A/B OTA zips under WSL. On native Ubuntu Linux this
problem is normally not encountered, so **this patch is not required for a
normal Ubuntu build**.

Do not apply it automatically. Apply it only when one of these is true:

- the build is running under WSL and fails during non-A/B OTA packaging with a
  zip/symlink error;
- the user explicitly asks to apply it.

```bash
cd "$workspace"
git -C build/make log -1 --oneline    # skip if it already shows 4ca9acbc81
git -C build/make am "<skill-dir>/0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch"
```

If the tree already contains commit `4ca9acbc81`, the patch is already applied;
do not apply it twice.

### 5.2 Sync the source

Only in Mode C and Mode D.

```bash
repo sync
```

- Use the default parallelism first; adjust with `-j8`/`-j2` only if the user
  asks or the network is clearly struggling.
- Capture output to a log:

  ```bash
  mkdir -p .analysis/build/<timestamp>
  repo sync 2>&1 | tee .analysis/build/<timestamp>/repo-sync.log
  ```

- Do not interrupt a sync and immediately retry blindly. If it fails, inspect
  the tail/error and classify it before retrying.

### 5.3 Prepare and build (single shell)

Important: each Bash tool call may start a new shell. `source build/envsetup.sh`,
`breakfast nx563j`, and `brunch nx563j` must run in the **same shell
invocation**. If your tool cannot keep a shell alive, use this combined block;
otherwise `brunch` will be reported as `command not found`.

```bash
cd "$workspace"
source build/envsetup.sh

if ! breakfast nx563j; then
    echo "BREAKFAST_FAILED"
    exit 1
fi

get_build_var TARGET_PRODUCT
# Expected: lineage_nx563j

mkdir -p .analysis/build/<timestamp>
set -o pipefail
brunch nx563j 2>&1 | tee .analysis/build/<timestamp>/brunch.log
status=${PIPESTATUS[0]}
echo "BRUNCH_EXIT=$status"
exit "$status"
```

If `breakfast` fails:
- check that `device/nubia/nx563j` and `nx563j.xml` are present;
- do not edit the device tree or local manifest to "make it build";
- report the exact error and stop.

If `brunch` runs:
- this is a long-running job; run it in the background or with a generous timeout;
- keep the log path;
- do not start a second build while one is running;
- do not cancel the build unless the user asks, or unless it is clearly hung
  with no output for an extended period; report before killing;
- never claim success until the command exits 0 **and** the outputs are
  verified.

## 6. Failure triage

Classify the failure first; do not blindly retry.

### 6.1 `repo sync` failures

| Symptom | Action |
|---|---|
| Missing nubia/CAF projects | Check `nx563j.xml` placement; report, do not edit manifest |
| `unsupported checkout state` | Explain that standalone `.git` dirs cannot be adopted; ask before backing up/migrating |
| `hooks is different` | Report the affected project; only run `repo sync --force-sync <path>` after checking the project is clean and the user approves |
| Git LFS slow / interrupted | Check for stale `index.lock`; only remove if no git/repo process is active; restore missing `webview.apk` with `git checkout -- webview.apk`; retry once |
| Network timeout | Report, suggest retrying; do not hammer multiple times |

### 6.2 Environment failures

- `breakfast nx563j` reports unknown product → local manifest/device tree
  missing or not synced; report.
- Missing apt package / tool → follow section 2.1 and tell the user what to run;
  do not install system packages without approval.
- Low disk/RAM → warn before starting; do not modify the system.

### 6.3 Build failures

- **OOM / killed process** → recommend lowering parallelism or enabling zram;
  do not silently change system settings.
- **Missing dependency / module error** → report the first real error, not the
  whole log.
- **Device tree / kernel / vendor compile error** → preserve the log; do not
  patch source code unless the user explicitly asks for a fix.
- **Build-manifest stale** (only if the user asks about it) → explain that
  `out/target/product/nx563j/product/etc/build-manifest.xml` may be stale and
  needs deletion or `make -B build-manifest.xml`; do not modify build rules.
- **Non-A/B OTA zip/symlink error under WSL** → only under WSL: apply the
  optional `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch`
  from this skill directory after user approval (see section 5.1). On native
  Ubuntu Linux this patch is not required.

Retry policy: at most one safe retry for a transient issue; if it fails again,
stop and report.

## 7. Verification / acceptance criteria

A successful build must satisfy all of:

1. `brunch nx563j` exited 0.
2. These files exist under `out/target/product/nx563j/` and are non-empty:

   ```bash
   cd "$workspace"
   OUT=out/target/product/nx563j
   ls -lh "$OUT"/boot.img "$OUT"/recovery.img "$OUT"/super_empty.img
   ls -lh "$OUT"/lineage-24.0-*-UNOFFICIAL-nx563j.zip
   ```

3. The OTA zip is valid (optional but recommended):

   ```bash
   unzip -tq "$OUT"/lineage-24.0-*-UNOFFICIAL-nx563j.zip
   ```

4. No source/manifest changes were made by the agent, except the optional WSL
   patch in section 5.1 when explicitly approved.
5. Build log and artifact paths are recorded.

If any criterion fails, report **FAILED** with evidence; do not report partial
success as success.

## 8. Safety rules (must follow)

1. **Default to inspection.** Do not edit `nx563j.xml`, device trees, kernel,
   vendor, or build files to fix errors. Report first; wait for instructions.
   The only exception is the optional WSL-only build/make patch in section 5.1,
   and only after the user approves it.
2. **Ask before expensive/state-changing actions**: `repo sync`, `repo sync
   --force-sync`, `make clean`, `m installclean`, deleting `out`, or deleting
   stale locks from a non-obvious state.
3. **Never flash or unlock the device.** Do not run `fastboot flash`, `fastboot
   oem nubia_unlock`, `adb sideload`, or format commands. These require an
   explicit, separate user request and confirmation. The commands in the human
   guide are for the user, not for automatic execution.
4. **Never run `adb remount`** on this retrofit-super/dynamic-partition device.
5. **Do not delete build outputs or logs**; preserve evidence under
   `.analysis/build/<timestamp>/`.
6. **Do not start concurrent heavy jobs** (build, sync, clean) in the same tree.
7. **No fabricated results.** If a command was not run, say so. If it failed,
   include the exit status and the relevant error lines.

## 9. Report format

After a build or diagnosis, report in this structure:

```text
Status: SUCCESS | FAILED | BLOCKED | GUIDANCE_ONLY

Workspace:
Build target:
Mode: build / update+build / diagnose

Checks:
- workspace:
- local manifest:
- local projects:
- estimated resources:

Commands / results:
1. ... → ...
2. ... → ...

Artifacts (if success):
| File | Size | Path |

Warnings / errors:
- ...

Files changed by agent: none / listed explicitly
Log: .analysis/build/<timestamp>/brunch.log

User action required (when blocked):
- missing prerequisite:
- exact commands to run:
- document/section to follow:

Next step:
- ...
```

Keep the chat report concise; put detailed logs in the log file.

## 10. References

- Skill directory: this directory (contains `SKILL.md`, `build_CN.md`, `build_EN.md`, `nx563j.xml`, and the optional WSL patch)
- Human guide (Chinese): `build_CN.md`
- Human guide (English): `build_EN.md`
- Local manifest: `nx563j.xml` (copy into `<workspace>/.repo/local_manifests/`)
- Optional WSL-only patch: `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch`
- Device tree: `device/nubia/nx563j`
- Kernel: `kernel/nubia/msm8998`
- Vendor: `vendor/nubia`
- Official LineageOS nx563j build guide:
  <https://wiki.lineageos.org/devices/nx563j/build/>
- LineageOS manifest repository:
  <https://github.com/LineageOS/android>
