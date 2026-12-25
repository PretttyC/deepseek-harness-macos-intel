# DeepSeek Harness · macOS Intel 桌面版

本仓库专门用于发布 DeepSeek Harness 的 macOS Intel（x86_64）桌面版构建产物。

DeepSeek Harness 官网与官方仓库目前均未提供 macOS Intel 桌面版，因此这里托管自行构建的版本，方便 Intel Mac 用户下载安装。

## 下载

前往 [Releases](https://github.com/PretttyC/deepseek-harness-macos-intel/releases) 页面获取最新构建产物。

## 构建方式

构建由 GitHub Actions 自动完成：工作流 [`.github/workflows/build-macos-intel.yml`](.github/workflows/build-macos-intel.yml) 在 GitHub 托管的 `macos-15-intel`（x86_64）运行器上拉取官方源码，执行官方无签名打包命令 `pnpm run package:desktop:mac:x64:unsigned`，构建成功后把 DMG 与 `SHA256SUMS.txt` 上传为工作流产物，并自动创建对应的 GitHub Release。

在 Actions 页面选择 **Build macOS Intel (x86_64) desktop** → **Run workflow**，填写要构建的官方 tag（例如 `dsh-v0.4.0-alpha.1`）即可。

自动跟踪：工作流 [`.github/workflows/track-official-releases.yml`](.github/workflows/track-official-releases.yml) 每小时检查一次官方仓库新发布的 Release，对发布时间不早于 `2026-12-23T08:32:45Z`（`dsh-v0.3.0-rc.5` 的发布时间）且本仓库尚未发布的版本，依次调用上面的构建工作流并创建 Release。已发布的版本不会重复构建。

## 说明

- 本仓库仅用于发布构建产物，不包含 DeepSeek Harness 的源代码。
- 构建产物基于 DeepSeek Harness 官方发布版本构建，仅面向 macOS Intel（x86_64）平台。
- 产物为无签名版本（ad-hoc 本地签名，未经 Apple Developer ID 签名与公证），首次打开需在「隐私与安全性」中放行。
