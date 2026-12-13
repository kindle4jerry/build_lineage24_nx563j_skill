[English](README.md) | 简体中文

# LineageOS 24.0 Build Skill — Nubia NX563J

面向 AI 的 LineageOS 24.0 / Nubia Z17 (`nx563j`) 编译 skill，也包含人类可读的完整编译指南。

## 目录内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | AI 执行入口：前置检查、编译流程、失败分流、验收标准、安全规则 |
| `build_CN.md` | 中文编译指南（环境、依赖、初始化、同步、编译、安装） |
| `build_EN.md` | 英文编译指南，内容与中文版对应 |
| `nx563j.xml` | 本地 manifest，提供 device tree、kernel、vendor 和 msm8998 CAF HAL 项目 |
| `0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` | 可选 WSL 专用 patch，原生 Ubuntu 不需要 |

## 使用方式

如果是 AI 执行，先阅读 `SKILL.md`，并按其中的 workspace 定位和 preflight 流程操作。

手动编译时参考 `build_CN.md` 或 `build_EN.md`。关键步骤如下：

```bash
# 1. 将 nx563j.xml 放入源码树
cp <skill-dir>/nx563j.xml <workspace>/.repo/local_manifests/

# 2. 设置环境
cd <workspace>
source build/envsetup.sh

# 3. 编译
breakfast nx563j
brunch nx563j
```

产物位于：

```text
out/target/product/nx563j/
```

## 前置条件

- 已初始化的 LineageOS 24.0 源码树，或按 `build_CN.md` / `build_EN.md` 从零初始化；
- 已安装编译依赖（见 build guide）；
- 足够的磁盘、内存和网络访问；
- 本地 manifest 已同步出 `device/nubia/nx563j`、`kernel/nubia/msm8998`、`vendor/nubia` 等项目。

如果缺少前置条件，skill 会给出需要用户执行的具体命令，并等待用户操作；不会自动安装软件、配置代理或刷机。

## WSL patch 说明

`0001-releasetools-Preserve-symlinks-in-non-A-B-OTA-packages.patch` 是 **WSL 环境专用**的修复，用于处理非 A/B OTA 打包时的符号链接问题。原生 Ubuntu Linux 编译通常不会遇到，**不是必须的**，不要自动应用；只有在 WSL 下遇到对应 OTA 打包错误或用户明确要求时才使用。

## 注意

- 本 skill **不会自动刷机**，`fastboot` / `adb sideload` 等需要用户单独确认。
- 不要在 NX563J 上执行 `adb remount`（retrofit super / dynamic partitions）。
- 不修改源码、device tree 或 manifest；唯一例外是经过用户确认的 WSL patch。
