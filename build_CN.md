# Nubia Z17 (nx563j) — LineageOS 24.0 编译指南

本文档说明如何为 Nubia Z17（代号 `nx563j`）编译 LineageOS 24.0（Android 17）。

流程参考 LineageOS 官方 nx563j 编译教程；官方目前只支持到 `lineage-22.2`（Android 15）。
24.0 的 device tree、kernel、vendor 和 msm8998 CAF HAL 不在官方 manifest 中，
需要使用随本文档提供的 `nx563j.xml` local manifest。

> 下文以 `~/android/lineage` 作为源码目录示例，请按自己的实际路径替换。

## 1. 编译环境

- x86_64 Linux，建议 Ubuntu 22.04 / 24.04 LTS（官方测试环境为 Ubuntu 20.04）；
- 内存：官方建议 64 GB（lineage-21 及以上）；32 GB 也可以编译，但建议降低并行度或启用 zram；
- 磁盘：至少 400 GB 空闲空间（源码 + `out` + ccache）；
- SSD、稳定的网络和电源。

## 2. 安装依赖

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

说明：

- Ubuntu 26.04 及以上，把 `libxml2` 换成 `libxml2-16`；
- LineageOS 18.1 及以上源码自带预编译 JDK，不需要手动安装 OpenJDK；
- Python 使用 Python 3（`python-is-python3`）。

### 2.1 安装 repo

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
source ~/.profile
```

### 2.2 配置 Git 与 ccache

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Chromium WebView prebuilt 等仓库使用 Git LFS
git lfs install

# 避免 cherry-pick 时出现重复的 Change-Id trailer
git config --global trailer.changeid.key "Change-Id"
```

ccache 为选配，不启用也能正常编译；启用后可以加快后续的增量编译。如果不需要，可以跳过下面的 ccache 配置。

```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G
```

建议把两个 `export` 写入 `~/.bashrc`。

## 3. 初始化源码树

```bash
mkdir -p ~/android/lineage
cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
```

参数说明：

- `-b lineage-24.0`：LineageOS 24.0 分支；
- `--git-lfs`：Chromium WebView prebuilt 等仓库使用 Git LFS，必须启用；
- `--depth=1`：浅克隆，节省磁盘和同步时间；如果需要完整提交历史，可以去掉这个参数。

## 4. 添加 local manifest

将随本文档提供的 `nx563j.xml` 放到源码树的 `.repo/local_manifests/` 目录：

```bash
mkdir -p .repo/local_manifests
cp /path/to/nx563j.xml .repo/local_manifests/
```

如果 `nx563j.xml` 就在当前目录：

```bash
cp nx563j.xml .repo/local_manifests/
```

验证 repo 是否识别到本地项目：

```bash
repo list -a | grep -E 'nubia|qcom-caf/msm8998'
```

## 5. 同步源码

```bash
repo sync
```

说明：

- 默认并行度是 4；网络允许时可以用 `repo sync -j8`，网络较差时可以用 `-j2`；
- 首次同步会下载大量源码和 Git LFS 对象，耗时较长；
- 之后更新源码同样执行 `repo sync`。

## 6. 编译

```bash
cd ~/android/lineage
source build/envsetup.sh
breakfast nx563j
brunch nx563j
```

说明：

- `breakfast nx563j` 加载设备配置；
- `brunch nx563j` 会自动编译 kernel、生成 recovery/系统镜像和 OTA 安装包；
- 启用了 ccache 后，后续增量编译会明显加快。

## 7. 构建产物

编译完成后：

```bash
cd $OUT
ls -lh
```

主要文件：

| 文件 | 说明 |
|---|---|
| `boot.img` | 内核与 ramdisk 启动镜像 |
| `recovery.img` | LineageOS Recovery |
| `super_empty.img` | 动态分区 super 空镜像 |
| `lineage-24.0-YYYYMMDD-UNOFFICIAL-nx563j.zip` | OTA 安装包 |

## 8. 安装到设备

NX563J 是非 A/B 设备，使用 recovery + `adb sideload` 安装。

```bash
adb reboot bootloader
fastboot oem nubia_unlock NUBIA_NX563J
fastboot flash recovery recovery.img
fastboot reboot recovery
```

在 recovery 中：

1. 执行 **Factory reset → Format data**（首次从其他系统切换时必须）；
2. 选择 **Apply update → Apply from ADB**；
3. 电脑上执行：

```bash
adb sideload lineage-24.0-YYYYMMDD-UNOFFICIAL-nx563j.zip
```

日常安装通常只需要 `recovery.img` 和 OTA zip；`boot.img` 和 `super_empty.img` 不是日常安装必需。

注意：NX563J 使用 retrofit super / dynamic partitions，**不要执行
`adb remount`**，它可能破坏 super 分区布局。

## 9. 参考

- LineageOS 官方 nx563j 编译教程（lineage-22.2）：
  <https://wiki.lineageos.org/devices/nx563j/build/>
- LineageOS manifest 仓库：
  <https://github.com/LineageOS/android>
- 本机 local manifest：`nx563j.xml`
