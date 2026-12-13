# Nubia Z17 (nx563j) — LineageOS 24.0 Build Guide

This document explains how to build LineageOS 24.0 (Android 17) for the Nubia Z17
(codename `nx563j`).

The workflow is based on the official LineageOS nx563j build guide; the device is
currently officially supported only up to `lineage-22.2` (Android 15). The device
tree, kernel, vendor images, and msm8998 CAF HALs for 24.0 are not part of the
official manifest, so the `nx563j.xml` local manifest supplied with this document
is required.

> The examples below use `~/android/lineage` as the source directory. Replace it
> with your actual path.

## 1. Build Environment

- x86_64 Linux; Ubuntu 22.04 / 24.04 LTS recommended (the official test environment is Ubuntu 20.04);
- RAM: 64 GB recommended for lineage-21 and newer; 32 GB also works, but lower the parallelism or enable zram;
- Disk: at least 400 GB free (source + `out` + ccache);
- SSD, stable network, and stable power.

## 2. Install Dependencies

```bash
sudo apt update
sudo apt install -y \
    bc bison build-essential ccache curl erofs-utils flex g++-multilib \
    gcc-multilib git git-lfs gnupg gperf imagemagick kmod \
    protobuf-compiler python3-protobuf lib32readline-dev lib32z1-dev \
    libdw-dev libelf-dev libgnutls28-dev lz4 libsdl1.2-dev libssl-dev \
    libxml2 libxml2-utils lzop pngcrush rsync schedtool \
    squashfs-tools xsltproc xxd zip zlib1g-dev python-is-python3
```

Notes:

- On Ubuntu 26.04 and newer, replace `libxml2` with `libxml2-16`;
- LineageOS 18.1 and newer include a prebuilt JDK in the source tree, so there is no need to install OpenJDK manually;
- Python 3 is used (`python-is-python3`).

### 2.1 Install repo

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
source ~/.profile
```

### 2.2 Configure Git and ccache

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Repositories such as the Chromium WebView prebuilt use Git LFS
git lfs install

# Avoid duplicate Change-Id trailers when cherry-picking
git config --global trailer.changeid.key "Change-Id"
```

ccache is optional. The build works without it; enabling it accelerates
subsequent incremental builds. If you do not need it, skip the ccache
configuration below.

```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G
```

Adding the two `export` lines to `~/.bashrc` is recommended.

## 3. Initialize the Source Tree

```bash
mkdir -p ~/android/lineage
cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
```

Parameter details:

- `-b lineage-24.0`: the LineageOS 24.0 branch;
- `--git-lfs`: required because repositories such as the Chromium WebView prebuilt use Git LFS;
- `--depth=1`: shallow clone to save disk space and sync time; remove this parameter if you need the full commit history.

## 4. Add the Local Manifest

Copy the `nx563j.xml` supplied with this document into the source tree's
`.repo/local_manifests/` directory:

```bash
mkdir -p .repo/local_manifests
cp /path/to/nx563j.xml .repo/local_manifests/
```

If `nx563j.xml` is already in the current directory:

```bash
cp nx563j.xml .repo/local_manifests/
```

Verify that repo recognizes the local projects:

```bash
repo list -a | grep -E 'nubia|qcom-caf/msm8998'
```

## 5. Sync the Source

```bash
repo sync
```

Notes:

- The default parallelism is 4; use `repo sync -j8` if your network allows it, or `-j2` if your network is poor;
- The first sync downloads a large amount of source code and Git LFS objects, so it takes a long time;
- Run `repo sync` again to update the source later.

## 6. Build

```bash
cd ~/android/lineage
source build/envsetup.sh
breakfast nx563j
brunch nx563j
```

Notes:

- `breakfast nx563j` loads the device configuration;
- `brunch nx563j` automatically builds the kernel and generates the recovery/system images and the OTA package;
- With ccache enabled, subsequent incremental builds are noticeably faster.

## 7. Build Outputs

After the build completes:

```bash
cd $OUT
ls -lh
```

Main files:

| File | Description |
|---|---|
| `boot.img` | Kernel and ramdisk boot image |
| `recovery.img` | LineageOS Recovery |
| `super_empty.img` | Empty dynamic-partition super image |
| `lineage-24.0-YYYYMMDD-UNOFFICIAL-nx563j.zip` | OTA installation package |

## 8. Install on the Device

NX563J is a non-A/B device, so it is installed using recovery and `adb sideload`.

```bash
adb reboot bootloader
fastboot oem nubia_unlock NUBIA_NX563J
fastboot flash recovery recovery.img
fastboot reboot recovery
```

In recovery:

1. Perform **Factory reset → Format data** (required when switching from another system for the first time);
2. Select **Apply update → Apply from ADB**;
3. On your computer:

```bash
adb sideload lineage-24.0-YYYYMMDD-UNOFFICIAL-nx563j.zip
```

For day-to-day installation, only `recovery.img` and the OTA zip are usually
needed; `boot.img` and `super_empty.img` are not required for normal installation.

Note: NX563J uses retrofit super / dynamic partitions. **Do not run `adb remount`**;
it may break the super partition layout.

## 9. References

- Official LineageOS nx563j build guide (lineage-22.2):
  <https://wiki.lineageos.org/devices/nx563j/build/>
- LineageOS manifest repository:
  <https://github.com/LineageOS/android>
- Local manifest: `nx563j.xml`
