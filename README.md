English | [简体中文](README.zh-CN.md)

# LineageOS 24.0 Build Skill — Nubia NX563J

An AI-oriented build skill for LineageOS 24.0 on the Nubia Z17 (`nx563j`), including human-readable build guides.

## Contents

| File | Description |
|---|---|
| `SKILL.md` | AI entry point: preflight checks, build workflow, failure triage, acceptance criteria, safety rules |
| `build_CN.md` | Chinese build guide (environment, dependencies, initialization, sync, build, install) |
| `build_EN.md` | English build guide, corresponding to the Chinese version |
| `nx563j.xml` | Local manifest providing the device tree, kernel, vendor, and msm8998 CAF HAL projects |
| `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` | Optional WSL-only patch; not needed on native Ubuntu |

## Usage

For AI: read `SKILL.md` first and follow its workspace-discovery and preflight steps.

For manual builds, see `build_CN.md` or `build_EN.md`. Key steps:

```bash
# 1. Copy nx563j.xml into the source tree
cp <skill-dir>/nx563j.xml <workspace>/.repo/local_manifests/

# 2. Set up the environment
cd <workspace>
source build/envsetup.sh

# 3. Build
breakfast nx563j
brunch nx563j
```

Outputs:

```text
out/target/product/nx563j/
```

## Prerequisites

- An initialized LineageOS 24.0 source tree, or initialize one from scratch following `build_CN.md` / `build_EN.md`;
- Build dependencies installed (see the build guides);
- Enough disk space, RAM, and network access;
- The local manifest synced projects including `device/nubia/nx563j`, `kernel/nubia/msm8998`, and `vendor/nubia`.

If any prerequisite is missing, the skill explains the exact commands to run and waits for the user; it does not install packages, configure proxies, or flash the device automatically.

## WSL Patch

`0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` is a **WSL-only fix** for a symlink-handling issue when packaging non-A/B OTA zips. It is normally not encountered on native Ubuntu Linux and is **not required**; do not apply it automatically. Use it only when you hit the corresponding OTA packaging error under WSL or when explicitly requested.

## Notes

- This skill **does not flash the device automatically**; `fastboot` / `adb sideload` require separate user confirmation.
- Do not run `adb remount` on NX563J (retrofit super / dynamic partitions).
- Do not modify the source, device tree, or manifest; the only exception is the user-approved WSL patch.
