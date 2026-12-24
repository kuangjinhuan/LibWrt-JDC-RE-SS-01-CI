# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库定位

本仓库只保存京东云 RE-SS-01 的 LiBwrt 固件编译配置，不保存 OpenWrt 源码。可修改的实质文件只有根目录 `.config` 和 `.github/workflows/build-openwrt.yml`；`README.md` 说明使用方式和可调变量。

仓库内没有本地 build、lint 或 test 命令。不要在这里运行 `make`；验证配置要等 GitHub Actions 编译。

## 常用命令

```sh
# 本地查看改动是否在预期范围内
git status --short
git diff --check
git diff -- .config .github/workflows/build-openwrt.yml

# 在上游 LiBwrt 源码目录生成配置，再复制回本仓库（不要在本仓库执行 make）
git clone --depth 1 --single-branch -b 25.12-nss https://github.com/LiBwrt/LibWrt.git libwrt
cd libwrt
make menuconfig
make defconfig
cp .config /path/to/LibWrt-JDC-RE-SS-01-CI/.config

# 手动触发一次完整 CI；默认会更新 Release
gh workflow run build-openwrt.yml --ref main
# 调试编译环境：勾选 tmate SSH 会话
gh workflow run build-openwrt.yml --ref main -f ssh=true
gh run list --workflow build-openwrt.yml
gh run view --log <run-id>
```

只想验证编译、不想更新 Release 时，临时把 workflow 的 `FIRMWARE_RELEASE` 改为 `false`，固件就只上传为 Actions artifact。没有单测可单独运行；一次手动 workflow 运行就是完整的端到端验证。

## 架构与关键约束

- 触发与串行：`push` 只在 `main` 且改动 `.config` 或 workflow 时触发；`schedule` 每周一 00:00 UTC 检查；`workflow_dispatch` 可带 `ssh` 输入。`concurrency` 保证同一 ref 的编译不并行、也不取消正在运行的编译。
- 隔周闸门：`prepare` job 对 push/手动运行直接返回 `true`；定时运行以 `2026-01-05`（UTC 周一）为锚点，按 604800 秒取模判断单双周，只在“单周”编译。改锚点会改变哪几周执行。
- 编译流水线：清理磁盘 → checkout → 安装依赖 → shallow clone 上游到 `FILE_PATH`（`github.workspace/libwrt`）→ 记录上游 24 小时日志 → 更新/安装 feeds → 用仓库根 `.config` 覆盖上游配置并执行 `make defconfig` → 从 `.config` 读取 `CONFIG_TARGET_BOARD` / `CONFIG_TARGET_SUBTARGET` → 设置缓存 → 关闭 Rust LLVM CI 下载并清理 rust host → `make download` → `make -j$(nproc)`，失败后 `make -j1 V=s` → 收集固件和 manifest → 上传 artifact → 更新 Release。
- `.config` 必须能被上游 Kconfig 解析；目标平台由 `.config` 推导，不要只在 workflow 里改目标变量。`FIRMWARE_TAG` 决定 Release 条目：默认 `LiBwrt-OpenWrt` 会被反复更新；改成新值会创建新条目。
- 固件来自 `bin/targets/$DEVICE_TARGET/$DEVICE_SUBTARGET`；收集时会删除 `packages` 目录、复制 `build.config`，并从 manifest 提取 Kernel/LuCI/Base 版本写入 Release 说明。
- 工具链缓存键是 `REPO_BRANCH-DEVICE_TARGET-DEVICE_SUBTARGET`；改上游分支或目标会自然切换缓存。完整编译上限 360 分钟。
