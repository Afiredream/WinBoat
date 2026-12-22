<div align="left">
  <table>
    <tr>
      <td>
        <img src="icons/winboat_logo.svg" alt="WinBoat Logo" width="150">
      </td>
      <td>
        <h1 style="color: #7C86FF; margin: 0; font-size: 32px;">WinBoat</h1>
        <p style="color: oklch(90% 0 0); font-size: 14px; margin: 5px 0;">Windows for Penguins.<br>
        在 🐧 Linux 上运行 Windows 应用，享受 ✨ 无缝集成</p>
      </td>
    </tr>
  </table>
</div>

## 截图

<div align="center">
  <img src="gh_assets/features/feat_dash.png" alt="WinBoat Dashboard" width="45%">
  <img src="gh_assets/features/feat_apps.png" alt="WinBoat Apps" width="45%">
  <img src="gh_assets/features/feat_native.png" alt="Native Windows" width="45%">
</div>

## ⚠️ 开发中的工作 ⚠️

WinBoat 目前处于 beta 阶段，因此偶尔会遇到一些小故障和 bug。如果你决定尝试它，最好具备一定的问题排查能力，不过我们仍然鼓励你试一试。

## 功能特性

- **🎨 优雅的界面**：简洁直观的界面，无缝将 Windows 融入你的 Linux 桌面环境，带来原生般的体验
- **📦 自动化安装**：通过界面即可完成简单的安装流程——选择你的偏好和配置，其余的交给我们处理
- **🚀 运行任何应用**：只要能在 Windows 上运行，就能在 WinBoat 上运行。在 Linux 环境中以原生操作系统级窗口运行完整的 Windows 应用
- **🖥️ 完整的 Windows 桌面**：需要时可以访问完整的 Windows 桌面体验，也可以将单个应用无缝集成到你的 Linux 工作流中
- **📁 文件系统集成**：你的主目录会被挂载到 Windows 中，两个系统之间可以轻松共享文件
- **✨ 更多功能**：智能卡直通、资源监控，以及持续增加的其他功能

## 工作原理

WinBoat 是一个 Electron 应用，通过容器化方式让你在 Linux 上运行 Windows 应用。Windows 作为虚拟机运行在 Docker/Podman 容器中，我们通过 [WinBoat Guest Server](https://github.com/TibixDev/winboat/tree/main/guest_server) 与它通信，获取所需的 Windows 数据。为了将应用合成到原生操作系统级窗口，我们使用 FreeRDP 以及 Windows 的 RemoteApp 协议。

## 环境要求

在运行 WinBoat 之前，请确保你的系统满足以下要求：

- **内存**：至少 4 GB 内存
- **CPU**：至少 2 个 CPU 线程
- **存储**：与你所选安装文件夹对应的磁盘至少需要 32 GB 可用空间
- **虚拟化**：在 BIOS/UEFI 中启用 KVM
    - [如何启用虚拟化](https://duckduckgo.com/?t=h_&q=how+to+enable+virtualization+in+%3Cmotherboard+brand%3E+bios&ia=web)
- **使用 Docker 时：**
  - **Docker**：容器化所必需
      - [安装指南](https://docs.docker.com/engine/install/)
      - **⚠️ 注意：** 不支持 Docker Desktop，使用它会导致问题
  - **Docker Compose v2**：兼容 docker-compose.yml 文件所必需
      - [安装指南](https://docs.docker.com/compose/install/#plugin-linux-only)
  - **Docker 用户组**：将你的用户加入 `docker` 组
      - [设置说明](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
- **使用 Podman 时：**
  - **Podman**：容器化所必需
      - [安装指南](https://podman.io/docs/installation#installing-on-linux)
      - 在 Debian/Ubuntu 及其衍生版上，通过 `apt install` 安装的 Podman 版本可能过旧。请确保版本为 **4.x.x** 或更高，以保证安装顺利完成。
  - **Podman Compose**：兼容 podman-compose.yml 文件所必需
      - [安装指南](https://github.com/containers/podman-compose?tab=readme-ov-file#installation)
- **FreeRDP**：远程桌面连接所必需（请确保安装 **3.x.x** 版本并包含音频支持）
    - [安装指南](https://github.com/FreeRDP/FreeRDP/wiki/PreBuilds)
- [可选] **内核模块**：可以加载 `iptables` / `nftables` 内核模块以获得更好的网络性能，但在较新版本的 WinBoat 中并非必须
    - [模块加载说明](https://rentry.org/rmfq2e5e)

## 下载

你可以在 [Releases](https://github.com/TibixDev/winboat/releases) 页面下载最新的 Linux 构建版本。目前提供以下四种变体：

- **AppImage：** 一种流行且便携的应用格式，在大多数发行版上都能正常运行
- **Unpacked：** 未打包的原始文件，直接运行可执行文件即可（`linux-unpacked/winboat`）
- **.deb：** 面向基于 Debian 发行版的格式
- **.rpm：** 面向基于 Fedora 发行版的格式
- **Nix (Nixpkgs)**
    1. 将 winboat 包添加到你的配置中（请确保使用 nixpkgs-unstable）
    使用 `environment.systemPackages = [pkgs.winboat];`，如果使用 home manager 则使用 `home.packages = [pkgs.winboat];`。
    2. 在你的 Nix 配置中添加以下几行
    ```nix
    virtualisation.docker.enable = true;
    users.users.{yourUser}.extraGroups = ["docker"];
    ```
## 容器运行时的已知问题

- 目前**不支持** Docker Desktop
- 目前通过 Podman 的 USB 直通**不支持**

## 构建 WinBoat

- 构建需要你的系统上安装 Bun 和 Go
- 克隆仓库（`git clone https://github.com/TibixDev/WinBoat`）
- 安装依赖（`bun i`）
- 使用 `bun run build:linux-gs` 构建应用和 guest server
- 现在你可以在 `dist` 下找到构建好的应用，包含 AppImage 和 Unpacked 两种变体

## 在开发模式下运行 WinBoat

- 确保你满足[环境要求](#环境要求)
- 此外，开发时你需要在系统上安装 Bun 和 Go
- 克隆仓库（`git clone https://github.com/TibixDev/WinBoat`）
- 安装依赖（`bun i`）
- 构建 guest server（`bun run build:gs`）
- 运行应用（`bun run dev`）

## 贡献

欢迎贡献！无论是 bug 修复、功能改进还是文档更新，我们都感谢你帮助 WinBoat 变得更好。

**请注意**：我们只专注于技术贡献。包含政治/色情内容或其他敏感/有争议话题的 Pull Request 将不会被接受。让我们把注意力集中在打造优秀的软件上！🚀

欢迎：

- 报告 bug 和问题
- 提交功能请求
- 贡献代码改进
- 帮助改进文档
- 分享反馈和建议

请查看我们的 issues 页面开始，或者如果你发现了需要关注的问题，欢迎打开新的 issue。

## 许可证

WinBoat 基于 [MIT](https://github.com/TibixDev/winboat/blob/main/LICENSE) 许可证授权

## 灵感 / 替代项目

过去几年出现了一些概念相似的很酷的项目，我们也从中获得了一些灵感。\
它们非常棒，值得你去看看：

- [WinApps](https://github.com/winapps-org/winapps)
- [Cassowary](https://github.com/casualsnek/cassowary)
- [dockur/windows](https://github.com/dockur/windows)（🌟 也用于 WinBoat）

## 社交媒体与联系

- [![Website](https://img.shields.io/badge/Website-winboat.app-blue?style=flat&logo=googlechrome&logoColor=white)](https://www.winboat.app/)
- [![Twitter](https://img.shields.io/badge/Twitter-@winboat__app-1DA1F2?style=flat&logo=x&logoColor=white)](https://x.com/winboat_app)
- [![Mastodon](https://img.shields.io/badge/Mastodon-@winboat-6364FF?style=flat&logo=mastodon&logoColor=white)](https://fosstodon.org/@winboat)
- [![Bluesky](https://img.shields.io/badge/Bluesky-winboat.app-00A8E8?style=flat&logo=bluesky&logoColor=white)](http://bsky.app/profile/winboat.app)
- [![Discord](https://img.shields.io/badge/Discord-Join_Community-5865F2?style=flat&logo=discord&logoColor=white)](http://discord.gg/MEwmpWm4tN)
- [![Email](https://img.shields.io/badge/Email-staff@winboat.app-D14836?style=flat&logo=gmail&logoColor=white)](mailto:staff@winboat.app)
- [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/TibixDev/winboat)

## Star 历史

<a href="https://www.star-history.com/?repos=winboat-org%2Fwinboat&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=winboat-org/winboat&type=date&theme=dark&legend=top-left&sealed_token=bMIy5NDp7D4DUsG7zQUN_tW3YCQ1pcix4e57mGEWIyinzijqfFnulFEG28I9kiBgtj7vcLKPjXCDrXwrmLxgTSWosjR3x7v9spNBc04CeYHspXMlmgnsQe9CV6YWtv33fUPY3F5AM_Y1k5z4tqh7Y9W6Z-4ysZOs7yKiWJIBzVYPXulAv_TrnMyAgQtQ" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=winboat-org/winboat&type=date&legend=top-left&sealed_token=bMIy5NDp7D4DUsG7zQUN_tW3YCQ1pcix4e57mGEWIyinzijqfFnulFEG28I9kiBgtj7vcLKPjXCDrXwrmLxgTSWosjR3x7v9spNBc04CeYHspXMlmgnsQe9CV6YWtv33fUPY3F5AM_Y1k5z4tqh7Y9W6Z-4ysZOs7yKiWJIBzVYPXulAv_TrnMyAgQtQ" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=winboat-org/winboat&type=date&legend=top-left&sealed_token=bMIy5NDp7D4DUsG7zQUN_tW3YCQ1pcix4e57mGEWIyinzijqfFnulFEG28I9kiBgtj7vcLKPjXCDrXwrmLxgTSWosjR3x7v9spNBc04CeYHspXMlmgnsQe9CV6YWtv33fUPY3F5AM_Y1k5z4tqh7Y9W6Z-4ysZOs7yKiWJIBzVYPXulAv_TrnMyAgQtQ" />
 </picture>
</a>
