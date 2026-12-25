# DeepSeek Harness · macOS Intel 桌面版

DeepSeek Harness 官网与官方仓库目前均未提供 macOS Intel 桌面版。本仓库基于官方源码自行构建 macOS Intel（x86_64）桌面版，并在这里统一发布，方便 Intel Mac 用户下载安装。

- 官方仓库：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)

## 本仓库的功能

- 发布 DeepSeek Harness 的 macOS Intel（x86_64）桌面版 DMG 安装包，以及对应的 `SHA256SUMS.txt` 校验文件。
- 自动跟踪官方仓库新发布的版本：官方发布新版本后，本仓库会在下一次定时检查时自动构建并发布对应的 Release，已发布的版本不会重复构建。
- 仅托管构建产物，不包含 DeepSeek Harness 的源代码，也并非官方发布渠道。

## 下载

前往 [Releases](https://github.com/PretttyC/deepseek-harness-macos-intel/releases) 页面获取最新构建产物。

## 构建方式

构建由 GitHub Actions 自动完成：工作流 [`.github/workflows/build-macos-intel.yml`](.github/workflows/build-macos-intel.yml) 在 GitHub 托管的 `macos-15-intel`（x86_64）运行器上拉取官方源码，执行官方无签名打包命令 `pnpm run package:desktop:mac:x64:unsigned`，构建成功后把 DMG 与 `SHA256SUMS.txt` 上传为工作流产物，并自动创建对应的 GitHub Release。

在 Actions 页面选择 **Build macOS Intel (x86_64) desktop** → **Run workflow**，填写要构建的官方 tag（例如 `dsh-v0.4.0-alpha.1`）即可。

自动跟踪：工作流 [`.github/workflows/track-official-releases.yml`](.github/workflows/track-official-releases.yml) 每天检查一次（UTC 03:17，北京时间 11:17）官方仓库新发布的 Release，对发布时间不早于 `2026-12-23T08:32:45Z`（`dsh-v0.3.0-rc.5` 的发布时间）且本仓库尚未发布的版本，按发布时间从早到晚依次调用上面的构建工作流并创建 Release。已发布的版本不会重复构建。也可以在 Actions 页面手动运行 **Track official releases** 立即检查一次。

## 说明

- 构建产物基于 DeepSeek Harness 官方发布版本构建，仅面向 macOS Intel（x86_64）平台。
- 产物为无签名版本（ad-hoc 本地签名，未经 Apple Developer ID 签名与公证），首次打开需在「隐私与安全性」中放行。
