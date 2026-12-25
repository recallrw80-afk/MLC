# 贡献指南

> **⚠️ 迁移公告（2026-11-14 更新）：** 目录已交换——Rust workspace 现在是仓库根（`crates/mlccore`、`crates/mlc`、`crates/mlccore-ffi`），是**唯一主开发线**；原 C++/Qt 实现整体移入 `cpp/` 并**功能冻结**（只接受 bug 修复）。GUI 路线改为 Rust + Reta：`cpp/gui/` 的 QML 版暂停开发，仅作行为基准保留。新功能一律贡献到 Rust 核心；完整计划见 [docs/rust-rewrite-plan.md](docs/rust-rewrite-plan.md)（本地文档，被 git 忽略）。本文其余规则（中文注释/提交信息、整体回滚、驱动红线、文档同步）继续有效。

感谢你的兴趣！提交代码前请花两分钟读完本文。

## 基本规则

- 提交信息、代码注释使用中文（变量/函数等标识符保持英文）
- 核心库（`crates/mlccore`）新增功能必须公开为库 API 并同时提供 CLI 命令；`crates/mlc` 只做参数解析、TUI 与输出渲染，不写业务逻辑
- 新增 CLI 命令：在 `crates/mlc/src/main.rs` 的 `CliCommand` 里加子命令，`///` doc 注释写中英双语（clap 自动生成总表帮助与 `<命令> -h` 详解），实现在对应的 `fn` 中
- 整合包导入不是解压复制：必须包含游戏本体 / Modloader / Mod 下载；任一步骤失败 = 整体回滚，不留半成品实例
- 代码改动涉及命令、目录结构、使用方式时，必须同步更新 README 文档
- 排查游戏崩溃（含 native 层 SIGSEGV）禁止归因或建议改动显卡驱动——这类问题一律在启动器侧解决（环境变量、JVM 参数、mod 配置）

## 构建与验证

```bash
cd MLC
cargo build --workspace                          # 构建 mlccore + mlc + mlccore-ffi
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace                           # 本地 HTTP mock，零外网
./target/debug/mlc test                          # 全系统自检（11 项，必须全绿）
```

工具链由 `rust-toolchain.toml` 锁定为 1.100.0，依赖在根 `Cargo.toml` 中精确 pin（`=x.y.z`），与 CI 保持一致。

- 改了 QML（仅限冻结的 `cpp/gui/`）：对每个 QML 文件跑 qmllint 并消除全部警告（无法消除的加注释说明原因），不允许带警告提交
- 以上 fmt / clippy / test 与 `mlc test` 必须全部通过
- 改动 C++ 侧必须先 `cd cpp`（见 `cpp/` 下的构建与 QML 规则）

## 提交规范

- 提交信息用中文，简要说明"做了什么 + 为什么"
- 一个提交只做一件事；重构与功能修改分开
- 不要顺手格式化无关代码——保持 diff 可审

## 方向性改动先讨论

以下情况请先开 Issue 讨论再动手：

- 新增命令或改变现有命令语义
- 改动导入管线、启动管线等核心路径
- 引入新的第三方依赖（默认不引入；现有依赖及其存在理由见根 `Cargo.toml` 注释与 `docs/rust-rewrite-plan.md` 依赖表）

## 报告 Bug

请附上：

- `mc/logs/mlc-launch-*.log`（启动类问题）或命令的完整输出
- 游戏自己的日志 `<实例>/logs/latest.log`（游戏内问题）
- 系统信息：发行版、桌面环境、显卡型号（驱动本身不接受修改建议，见红线）

## CF API key 轮换（发布维护者）

发布版内嵌的 CurseForge API key 来自 GitHub Secret `MLC_CURSEFORGE_API_KEY`（CI 在编译期嵌入，fork PR 读不到）。key 泄露或被吊销时按以下流程轮换：

1. 到 <https://console.curseforge.com/> 后台重新生成 key（旧 key 作废）
2. 更新仓库的 GitHub Secret `MLC_CURSEFORGE_API_KEY`
3. 打新 tag 发版，CI 会用新 key 构建

注意：已发布二进制里的旧 key 无法召回，只能靠第 1 步作废它。key 失效期间用户侧无感——客户端遇 401/403/429 会自动回退 MCIM 镜像。
