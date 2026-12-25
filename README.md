# MLC — MinecraftLauncherCLI

**English** | [简体中文](README.zh-CN.md)

A cross-platform Minecraft launcher written in Rust, centered on the lightweight single-file command-line frontend `mlc` — suitable for desktops, servers, and headless environments. The earlier C++/Qt 6 implementation is kept under `cpp/` as a frozen behavioral reference.

## Repository layout (swapped 2026-11-14)

The repo is now **Rust-first** (Rust lives at the root); the C++ implementation moved into `cpp/` as reference / transition code:

```
MLC/
├── Cargo.toml crates/       # Rust workspace (main line): mlccore + mlc + mlccore-ffi
├── README.md release.sh     # root-level files for the Rust main line
└── cpp/                     # C++/Qt implementation (kept during migration, feature-frozen)
    ├── sdk/ cli/ gui/       # original C++ core, CLI, QML GUI
    └── CMakeLists.txt Makefile
```

> Building the C++ version requires `cd cpp` first; the Rust version builds from the repo root with `cargo build`.

## Features

- **CLI first**: modpack import, instance management, version download, and game launch all work in a terminal; interactive pickers and wizards on TTY (create-vite style)
- **Modpack import**: CurseForge / compressed `.minecraft` / plain mod packs, with automatic download of game files, modloaders (Forge / NeoForge / Fabric) and mods; HMCL / MultiMC / MCBBS / Modrinth / LauncherPack types are detected, but their installers are not yet ported to the Rust CLI
- **Isolated instances**: each instance gets its own directory; `.incomplete` marker + full rollback on failure — no half-installed instances
- **Vanilla download**: install any MC version with one command (latest release by default); re-running verifies and repairs
- **Java management**: detects system Java, picks per MC version compatibility matrix, auto-downloads JRE from Adoptium when missing
- **Player profiles**: multiple offline player profiles (name / avatar / skin type) with interactive add/edit/remove/select; authlib-injector external login (e.g. LittleSkin) with encrypted, persisted sessions auto-refreshed online at launch
- **Launch stability**: automatic memory sizing (50% of available RAM, capped at 16G), GC tiers, auto-fix for fcitx/ibus XIM crashes (GLFW 3.4 replacement), full launch logs on disk
- **Local server hosting**: install and run vanilla/Forge/Fabric/NeoForge servers with two commands (`server-install`/`server-start`), console attached, headless-friendly
- **GUI** (not started yet): the QML GUI under `cpp/gui/` is frozen as a behavioral baseline; the future GUI will be written in Rust with Reta

> **GUI status (2026-11-14 decision)**
>
> The graphical front-end (the QML app under `cpp/gui/`, binary name `mlc-gui`) is **frozen**: no new features, kept as the behavioral/visual baseline for the upcoming Rust GUI. Current focus is the CLI and the SDK.
>
> - **Not part of the release pipeline**: `release.sh` / CI only package the command-line `mlc`. Prebuilt packages do **not** contain `mlc-gui`.
> - **Rust + Reta**: the GUI will be rewritten in Rust (framework Reta), which is still under development — it is scheduled last and proceeds only after a feasibility spike (window creation on X11/Wayland, CJK rendering, complex layout, static linking).
> - **Zero Qt dependency**: the old QML build could not be packaged for release — `bundle-dist.sh` bundled no Qt platform plugins, Wayland integration plugins or QML modules.
>
> For everyday use, stick to the CLI: run `mlc help` for all commands.

## Install

### One-liner (recommended)

Official prebuilt packages: Linux x86_64 (built locally by `release.sh`, with embedded CurseForge key — the full experience), plus Linux aarch64, Windows x86_64 and macOS (Apple Silicon / Intel) built by CI:

```bash
curl -fsSL https://github.com/recallrw80-afk/MLC/releases/latest/download/install.sh | bash
```

In China, the source falls back automatically — GitHub first, Gitee mirror on failure; no flags needed (add `--beta` for pre-releases).

> The Gitee mirror ships prebuilt binaries only (no source archives, no source builds). To build from source, clone from GitHub: `git clone https://github.com/recallrw80-afk/MLC.git`
>
> `install.sh` auto-detects the platform: Linux x86_64 / aarch64 and macOS Apple Silicon. **Intel Macs** should download `mlc-macos-x86_64.tar.xz` from Releases manually and put `mlc` on `PATH`.

To install the latest **pre-release** (Beta): `latest` never points at pre-releases, so fetch install.sh from the tag URL and pass `--beta`:

```bash
curl -fsSL https://github.com/recallrw80-afk/MLC/releases/download/v0.1.3-beta/install.sh | bash -s -- --beta
```

(Replace `v0.1.3-beta` with the latest pre-release tag.)

Or grab the tarball from [Releases](https://github.com/recallrw80-afk/MLC/releases/latest), put it next to `install.sh`, and run `bash install.sh mlc-linux-<arch>.tar.xz`.

### Build from source

For hacking/custom builds. Note: locally built binaries do not embed a CF key unless you put one in `.env` at the repo root (CurseForge falls back to the MCIM mirror); use the official package for the full experience.

```bash
git clone https://github.com/recallrw80-afk/MLC.git
cd MLC
cargo build --release -p mlc    # single-file binary: target/release/mlc
```

Requirements: Rust 1.100.0 (rustup selects it automatically via `rust-toolchain.toml`), CMake and a C compiler (the rustls provider `aws-lc-rs` builds C code). No Qt is needed. To build the frozen C++/Qt implementation instead, see `cpp/` (`cd cpp && make install`).

A binary built on another machine is a single `mlc` file — copy it onto your `PATH`. `mlc update` / `mlc uninstall` only act on copies installed under `~/.local/lib/mlc/` (by `install.sh`).

### Update & uninstall

```bash
mlc update         # check GitHub Releases and update in place (install.sh-installed copies only)
mlc uninstall      # uninstall (clears the game folder)
mlc uninstall -k   # uninstall but keep game folder contents (--keep)
```

### Common build targets

```bash
# Rust main line (repo root)
cargo build --release -p mlc   # release single-file binary: target/release/mlc
cargo test --workspace         # all tests (local HTTP mocks, no network)
./target/debug/mlc test        # offline full self-check

# Frozen C++/Qt implementation (reference only)
cd cpp
make cli            # build mlc + libmlccore.so (Debug)
make package-tar    # zero-dependency tarball at cpp/cli/dist/mlc-linux-<arch>.tar.xz
make run            # build & launch the QML GUI (frozen; binary name mlc-gui)
```

## Quick start

```bash
# Import a modpack (game folder defaults to ./mc/ next to the binary; change with set-folder)
mlc inpack ~/Downloads/some-modpack.zip

# List instances and pick one interactively to launch
mlc launch

# Or play vanilla
mlc mc-install        # latest release
mlc launch 1.20.1
```

Run `mlc help` for the command list; every command accepts `-h` for detailed parameter help (e.g. `mlc inpack -h`). The legacy C++-era command reference lives in [cpp/cli/README.md](cpp/cli/README.md) and only partly applies to the Rust CLI.

## Docs

- [CONTRIBUTING.md](CONTRIBUTING.md) — development conventions and contribution guide
- [cpp/cli/README.md](cpp/cli/README.md) — legacy C++-era CLI reference (frozen)

## Contributing

Issues and PRs are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

## Disclaimer

- This project is not an official Minecraft product and is not associated with, approved by, or endorsed by Mojang Studios / Microsoft. "Minecraft" is a trademark of Mojang Synergies AB.
- This project has no affiliation with or authorization from the official Plain Craft Launcher (PCL).
- This software is provided "as is"; the authors accept no liability for damages arising from its use (see sections 15–16 of the license).

## Credits

- [Plain Craft Launcher (PCL)](https://github.com/Hex-Dragon/PCL2) — implementation ideas reference
- [PCL Community Edition](https://github.com/PCL-Community/PCL2-CE) — selected solutions reference (e.g. the MCIM mirror)
- Rust crates (clap, tokio, reqwest/rustls, inquire, zip, …), Adoptium, BMCLAPI/MCIM mirrors, and other upstream projects
- Legacy C++ build: Qt, nlohmann-json, zlib

## License

[GNU General Public License v3.0](LICENSE)

Copyright (C) 2026 MLC authors. This program is free software: you may redistribute and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 3. Derivative works must be open-sourced under the same license.
