# RustySalamander-SCP

SCP (SSH servers): a plugin for [RustySalamander](https://github.com/nocturneop15/RustySalamander). Connects to servers over SSH and works with their files through the SCP protocol.

## Install

In RustySalamander 0.9.23-beta or later: Settings → Plugins, select **SCP (SSH servers)**, **Install**. The program's update check offers newer releases.

By hand: close RustySalamander and unzip `scp-<version>-api<interface>.zip` from a release into the `plugins` folder next to `rustysalamander.exe` (it holds the folder `scp`).

## Build

Windows, the GNU Rust toolchain and WinLibs MinGW-w64 (as RustySalamander; `rust-toolchain.toml` picks the target). The program's shared crates (`sal-plugin-api`) come from the RustySalamander repository, at the release tag named in `Cargo.toml`.

```powershell
. .\env.ps1
cargo test
.\package.ps1        # target\release\dist: the plugin folder and its release zip
```

Releases are tagged `scp-v<version>`, with the zip `scp-<version>-api<interface>.zip` attached; the changes are in [CHANGELOG.md](CHANGELOG.md).

## License

GNU General Public License, version 2 or (at your option) any later version. See [LICENSE](LICENSE).
