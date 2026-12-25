# MLC — MinecraftLauncherCLI

[English](README.md) | **简体中文**

一个用 Rust 编写的跨平台 Minecraft 启动器，以轻量单文件命令行前端 `mlc` 为核心，适合桌面、服务器与无显示环境使用。早期的 C++/Qt 6 实现保留在 `cpp/` 下，作为冻结的行为基准。

## 目录结构（2026-11-14 交换）

仓库以 **Rust 为主**（Rust 在根目录），C++ 实现收进 `cpp/` 作为参考/过渡：

```
MLC/
├── Cargo.toml crates/       # Rust workspace（主开发线）：mlccore + mlc + mlccore-ffi
├── README.md release.sh     # 根层与 Rust 主线相关的文件
└── cpp/                     # C++/Qt 实现（迁移期保留，功能冻结）
    ├── sdk/ cli/ gui/       # 原 C++ 核心、CLI、QML GUI
    └── CMakeLists.txt Makefile
```

> 构建 C++ 版需先 `cd cpp`；Rust 版直接在根目录 `cargo build`。

## 特性

- **CLI 优先**：整合包导入、实例管理、版本下载、游戏启动全部可在终端完成；TTY 下有交互式选择器与向导（create-vite 风格）
- **整合包导入**：CurseForge / 压缩 `.minecraft` / 纯 Mod 包，自动完成游戏本体、Modloader（Forge / NeoForge / Fabric）与 Mod 下载；HMCL / MultiMC / MCBBS / Modrinth / LauncherPack 类型可检测，但安装器尚未移植到 Rust CLI
- **多实例隔离**：每个实例独立目录；`.incomplete` 标记 + 失败整体回滚，不留半成品
- **原版下载**：任意 MC 版本一键安装，不带参数下载最新正式版；重复执行即校验补齐
- **Java 管理**：自动检测系统 Java、按 MC 版本兼容矩阵选择；缺失时自动从 Adoptium 下载 JRE
- **多玩家档案**：多个离线玩家配置（名称 / 头像 / 皮肤类型），交互式增删改选；支持 authlib-injector 外置登录（如 LittleSkin，登录态加密持久化，启动自动在线刷新）
- **启动稳定性**：自动内存分配（可用内存 50%，上限 16G）、GC 档位、fcitx/ibus XIM 崩溃自动修复（GLFW 3.4 替换）、每次启动落盘完整日志
- **本地开服**：原版/Forge/Fabric/NeoForge 服务端一键安装与前台启动（`server-install`/`server-start`），控制台直通，headless 环境友好
- **GUI**（尚未开始）：`cpp/gui/` 下的 QML GUI 已冻结，作为行为基准保留；未来 GUI 将用 Rust + Reta 重写

> **GUI 状态（2026-11-14 决定）**
>
> 图形界面（`cpp/gui/` 下的 QML App，二进制名 `mlc-gui`）已**冻结**：不再新增功能，作为即将用 Rust 重写的 GUI 的行为与视觉基准保留。当前重心是 CLI 与 SDK。
>
> - **未进入发布流程**：`release.sh` / CI 只打包命令行版 `mlc`，预编译包里**没有** `mlc-gui`。
> - **Rust + Reta**：GUI 将用 Rust（框架 Reta）重写；Reta 仍在开发中，因此 GUI 排在最后，且须先过可行性 spike（X11/Wayland 起窗、中文渲染、复杂布局、静态链接）。
> - **零 Qt 依赖**：旧 QML 版无法随包分发——`bundle-dist.sh` 没有收编 Qt 平台插件、Wayland 集成插件或 QML 模块。
>
> 日常使用请走 CLI：`mlc help` 查看全部命令。

## 安装

### 一键安装（推荐）

官方预编译包：Linux x86_64（由本地 `release.sh` 构建，内嵌 CurseForge key，完整体验），以及由 CI 构建的 Linux aarch64、Windows x86_64 与 macOS（Apple Silicon / Intel）：

```bash
curl -fsSL https://github.com/recallrw80-afk/MLC/releases/latest/download/install.sh | bash
```

国内网络：下载源自动降级——GitHub 优先，不可用自动切 Gitee 镜像，无需参数（测试版加 `--beta`）。

> Gitee 镜像只提供预编译二进制（不提供源码包，也不支持从它源码构建）。源码构建请走 GitHub：`git clone https://github.com/recallrw80-afk/MLC.git`
>
> `install.sh` 自动识别平台：Linux x86_64 / aarch64 与 macOS Apple Silicon。**Intel Mac** 请到 Releases 手动下载 `mlc-macos-x86_64.tar.xz`，解压后把 `mlc` 放进 `PATH`。

装最新**预发布版**（Beta）：注意 `latest` 地址不含预发布，install.sh 需从 tag 地址下载：

```bash
curl -fsSL https://github.com/recallrw80-afk/MLC/releases/download/v0.1.3-beta/install.sh | bash -s -- --beta
```

（把 `v0.1.3-beta` 换成最新预发布 tag；`--beta` 让脚本走列表接口找到预发布包。）

也可到 [Releases](https://github.com/recallrw80-afk/MLC/releases/latest) 手动下载压缩包，与 `install.sh` 放一起后 `bash install.sh mlc-linux-<arch>.tar.xz`。

### 源码编译安装

适合改代码/自定义构建。注意：除非在仓库根 `.env` 里配置了 key，本地编译的二进制默认不内嵌 CF key（CurseForge 自动走 MCIM 镜像），完整体验请用官方包。

```bash
git clone https://github.com/recallrw80-afk/MLC.git
cd MLC
cargo build --release -p mlc    # 单文件产物：target/release/mlc
```

依赖：Rust 1.100.0（rustup 会按 `rust-toolchain.toml` 自动选用）、CMake 与 C 编译器（rustls 的 provider `aws-lc-rs` 需要编译 C 代码）。不再需要 Qt。如需构建冻结的 C++/Qt 实现，见 `cpp/`（`cd cpp && make install`）。

其他电脑编译的产物是单文件 `mlc`，拷到本机放进 `PATH` 即可。`mlc update` / `mlc uninstall` 只作用于 `~/.local/lib/mlc/` 下由 `install.sh` 安装的副本。

### 更新与卸载

```bash
mlc update         # 检查 GitHub Releases 新版本并原地更新（仅 install.sh 安装的副本）
mlc uninstall      # 卸载（清空游戏目录）
mlc uninstall -k   # 卸载但保留游戏目录内容（--keep）
```

### 常用构建命令

```bash
# Rust 主线（仓库根）
cargo build --release -p mlc   # 发布单文件：target/release/mlc
cargo test --workspace         # 全部测试（本地 HTTP mock，零外网）
./target/debug/mlc test        # 离线全系统自检

# 冻结的 C++/Qt 实现（仅作对照）
cd cpp
make cli            # 构建 mlc + libmlccore.so（Debug）
make package-tar    # 生成零依赖发布包 cpp/cli/dist/mlc-linux-<arch>.tar.xz
make run            # 构建并启动 QML GUI（已冻结，二进制名 mlc-gui）
```

## 快速上手

```bash
# 导入整合包（游戏目录默认程序旁的 ./mc/，可用 set-folder 修改）
mlc inpack ~/Downloads/某某整合包.zip

# 列出实例并交互式选择启动
mlc launch

# 或者玩原版
mlc mc-install        # 最新正式版
mlc launch 1.20.1
```

`mlc help` 查看命令总表；任何命令加 `-h` 可打印该命令的参数详解（如 `mlc inpack -h`）。旧 C++ 时代的命令参考在 [cpp/cli/README.md](cpp/cli/README.md)，仅部分适用于 Rust CLI。

## 文档

- [CONTRIBUTING.md](CONTRIBUTING.md) — 开发约定与贡献指南
- [cpp/cli/README.md](cpp/cli/README.md) — 旧 C++ 版 CLI 参考（已冻结）

## 贡献

欢迎 Issue 与 PR。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 免责声明

- 本项目不是 Minecraft 官方产品，与 Mojang Studios / Microsoft 没有任何关联，亦未获得其认可或授权。"Minecraft" 是 Mojang Synergies AB 的商标。
- 本项目与 Plain Craft Launcher (PCL) 官方无隶属或授权关系。
- 本软件按"原样"提供，作者不对使用本软件造成的任何损失承担责任（详见许可证第 15、16 条）。

## 致谢

- [Plain Craft Launcher (PCL)](https://github.com/Hex-Dragon/PCL2) — 实现思路参考
- [PCL Community Edition](https://github.com/PCL-Community/PCL2-CE) — 部分方案参考（如 MCIM 镜像）
- Rust crates（clap、tokio、reqwest/rustls、inquire、zip 等）、Adoptium、BMCLAPI/MCIM 镜像等上游项目
- 旧 C++ 构建：Qt、nlohmann-json、zlib

## 许可证

[GNU General Public License v3.0](LICENSE)

版权所有 (C) 2026 MLC 作者。本程序为自由软件：你可以在自由软件基金会发布的 GNU 通用公共许可证第 3 版条款下再分发和/或修改它。衍生作品必须以相同许可证开源。
