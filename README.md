<p align="center">
  <img src="assets/banner.svg" alt="Lyra Audio: free soundboard and voice changer" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-262626?style=flat-square&labelColor=0a0a0a" alt="Platform: Windows | Linux">
  <img src="https://img.shields.io/badge/built%20with-Rust%20%2B%20egui-262626?style=flat-square&labelColor=0a0a0a" alt="Built with Rust + egui">
  <img src="https://img.shields.io/badge/status-early%20stage-e8262d?style=flat-square&labelColor=0a0a0a" alt="Status: early stage">
  <img src="https://img.shields.io/badge/price-free-262626?style=flat-square&labelColor=0a0a0a" alt="Price: free">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-262626?style=flat-square&labelColor=0a0a0a" alt="License: GPL-3.0"></a>
</p>

<p align="center">
  <a href="#what-this-repo-is">About</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#status">Roadmap</a> ·
  <a href="docs/MCP.md">MCP</a> ·
  <a href="docs/PRD.md">PRD</a> ·
  <a href="docs/TECH.md">Tech design</a> ·
  <a href="#the-k--a--r--e--l--i-suite">Suite</a> ·
  <a href="#license">License</a>
</p>

---

A free, open-source soundboard and voice changer for Windows and Linux — written in native Rust with no browser or WebView runtime.

**Lyra Audio** *(formerly Kavox)* is named after Orpheus's enchanted lyre, and is the **L** in the **K · A · R · E · L · I** native desktop suite.

## Screenshots

<p align="center">
  <img src="docs/screenshots/soundboard-dark.png" alt="Lyra Audio soundboard in the dark theme with colored pads, hotkeys and the mixer strip">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/soundboard-light.png" alt="The same soundboard in the light theme"></td>
    <td width="50%"><img src="docs/screenshots/voice-dark.png" alt="Voice changer with the Chipmunk preset selected and the pitch dial at +10 semitones"></td>
  </tr>
  <tr>
    <td align="center">Soundboard, light theme</td>
    <td align="center">Voice changer: presets, pitch dial, hear myself</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/pad-editor-dark.png" alt="Pad editor drawer with name, color, volume, hotkey and trigger mode"></td>
    <td width="50%"><img src="docs/screenshots/voice-light.png" alt="Voice changer in the light theme"></td>
  </tr>
  <tr>
    <td align="center">Pad editor: color, volume, hotkey, trigger mode</td>
    <td align="center">Voice changer, light theme</td>
  </tr>
</table>

<sub>Rendered offscreen from Lyra's own UI code with made-up demo sounds (<code>LYRA_SNAPSHOT_DIR=docs/screenshots cargo test -p lyra render_readme_screenshots</code>); no window or audio device is opened.</sub>

## What this repo is

Most soundboard and voice changer apps keep their best features behind a subscription. Lyra Audio aims to give you the core features with no payment or account:

- **Soundboard**: play audio clips into calls, games and streams with global hotkeys.
- **Virtual microphone**: apps like Discord, OBS and games pick "Lyra Mic" as their mic and hear your real voice mixed with the clips.
- **Voice changer**: change the pitch of your voice live with fun presets (Chipmunk, Giant, Wobbly and more) or a pitch dial. Robot, reverb and echo come later.

## How it works

Lyra creates a virtual audio device, then mixes two things into it:

```mermaid
flowchart LR
    mic[Real mic] --> mixer((Lyra mixer))
    clips[Sound clips] --> mixer
    mixer --> vmic[Lyra virtual mic]
    vmic --> apps[Discord · OBS · games]
```

- **Windows:** Lyra writes into a virtual audio cable ([VB-CABLE](https://vb-audio.com/Cable/), free) and your voice app uses "CABLE Output" as its mic. Windows has no way for a normal app to create a mic device, so the cable is a one-time install.
- **Linux:** Lyra creates its own "Lyra Mic" through PipeWire/PulseAudio when it starts and removes it when it quits.

Details are in the [technical design](docs/TECH.md).

## Performance & footprint

Lyra runs as a single native Rust process (`egui`/`eframe` + OpenGL) instead of embedding a WebView runtime. Measured head-to-head on Linux Wayland (`niri`) with the same board and settings:

| Metric | Previous (Tauri 2 + WebKitGTK) | Native Rust (`egui`/`eframe`) | Change |
|---|---:|---:|---:|
| Total RAM (full process tree, RSS) | 478.4 MiB | **79.2 MiB** | **-83.4% (6.0× less)** |
| OS processes | 3 (app + 2 WebKit) | **1** | **-66.7%** |
| Cold startup to IPC ready | 646 ms | **204 ms** | **3.2× faster** |
| Release binary (`lyra`) | 15.87 MiB | **12.35 MiB** | **-22.2%** |
| Linked shared libraries (`ldd`) | 157 | **23** | **-85.4%** |
| External WebView runtime | WebKitGTK / WebView2 | **None** | **Eliminated** |
| Build dependencies | Rust + Node.js + 93 npm pkgs | **Rust only** | **-100% npm** |

## Status

**v0.1 is built** and runs on Linux. Windows builds but still needs testing on real hardware. See the [PRD](docs/PRD.md) and [technical design](docs/TECH.md).

Done:

- **v0.1:** native Rust UI (`egui`/`eframe`), pads with drag-to-reorder, global hotkeys, mic passthrough with clock-drift correction, headphone monitor, setup wizard, tray, `lyractl` CLI (with [MCP server](docs/MCP.md))
- **Voice changer:** pitch presets and dial, hear-myself monitoring, a hotkey per voice, tray toggle
- **From v0.2:** multiple boards, loudness normalization, loop mode, launch on login

Next:

1. Push-to-talk assist (Windows), Wayland global shortcuts portal, board export/import, auto-update
2. Installers and code signing
3. More voice effects (robot, reverb, echo)
4. AI voice conversion (maybe, needs a GPU)

## Install

There are no downloadable installers yet. The install scripts build Lyra Audio from source and install it for your user only, with no admin rights needed. The first build takes about a minute.

### Windows 10 and 11

1. Install [VB-CABLE](https://vb-audio.com/Cable/), the free virtual cable Lyra plays into so Discord and games can hear your sounds. Unzip it, right-click `VBCABLE_Setup_x64.exe`, choose **Run as administrator**, click **Install Driver**, and restart if asked.
2. Open PowerShell and run:

   ```powershell
   git clone https://github.com/Aitemaa/Kavox.git
   cd Kavox
   powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -InstallDeps
   ```

   `-InstallDeps` uses winget to install whatever is missing: Rust and the Visual Studio C++ build tools. If it installs anything, open a new PowerShell window, `cd` back into the repo folder, and run the same command without `-InstallDeps`.

   No git? On GitHub, choose **Code → Download ZIP**, unzip it, and run the script from that folder.
3. Lyra Audio opens when the install finishes and walks you through setup. Next time, start it from the Start menu.

Lyra goes into `%LOCALAPPDATA%\Programs\Lyra`, and `lyractl` is on your PATH in new terminal windows.

To uninstall:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Uninstall
```

### Linux

```sh
git clone https://github.com/Aitemaa/Kavox.git
cd Kavox
./scripts/install.sh --deps
```

`--deps` installs build dependencies with pacman, apt or dnf, and asks for your password. Leave it off if you already have Rust 1.95+ and the development packages for `libpulse` and `libxkbcommon`.

This puts `lyra` and `lyractl` in `~/.local/bin` and adds Lyra Audio to your app launcher. Set `PREFIX` to install somewhere else. Lyra needs PulseAudio, or PipeWire with pipewire-pulse. It creates its own "Lyra Mic" while it runs, so there's no driver to install.

To uninstall, run `./scripts/install.sh --uninstall`. Your sounds and settings stay in `~/.config/io.github.aitemaa.lyra` and `~/.local/share/io.github.aitemaa.lyra` until you delete them.

### Updating

To update on either platform, run `git pull` in the repo folder and run the install script again.

## Development

You only need Rust 1.95+.

- **Linux:** `libpulse` (PulseAudio, or PipeWire with pipewire-pulse) and `libxkbcommon`.
- **Windows:** [VB-CABLE](https://vb-audio.com/Cable/) to hear sounds in voice apps.

```sh
cargo run -p lyra             # run the app
cargo test --workspace        # engine, library, persistence, controller and UI tests
cargo build --release         # optimized binaries in target/release/
```

Other tools:

- `cargo run -p lyractl -- play airhorn` controls a running Lyra instance (see Settings → Hotkeys for compositor bindings).
- `lyractl mcp` exposes Lyra over stdio as an MCP (Model Context Protocol) server for AI assistants (playback, boards, mic mute, voice changer, mixer levels, and live status). See [docs/MCP.md](docs/MCP.md) for the full tool and resource reference. Example MCP client config:

  ```json
  {
    "mcpServers": {
      "lyra": {
        "command": "lyractl",
        "args": ["mcp"]
      }
    }
  }
  ```

- `cargo run -p lyra-core --example spike -- probe` measures how long a sound takes to reach the virtual mic.

## The K · A · R · E · L · I Suite

Lyra Audio is part of a six-app native Rust desktop suite by Ignatius Karel:

| | App | CLI | Role |
|---|---|---|---|
| **K** | [Klio Pad](https://github.com/Aitemaa/Kadex) | `klio` | Instant native notepad & sticky notes |
| **A** | [Argus Snap](https://github.com/Aitemaa/Kapix) | `argus` | Instant screenshot, annotation & OCR |
| **R** | [Rhea Reel](https://github.com/Aitemaa/Karec) | `rhea` | Instant native replay & game clip recorder |
| **E** | [Enki Darkroom](https://github.com/Aitemaa/Kalab) | `enki` | Instant native non-destructive photo editor |
| **L** | **Lyra Audio** *(this repo)* | `lyra` | Free native soundboard & voice changer |
| **I** | [Iris Loupe](https://github.com/Aitemaa/Kalux) | `iris` | Instant native image viewer |

## Not a goal

- Paid tiers, accounts or telemetry
- Replacing a full DAW or audio router

## Related tools

If you want something that works today on Linux: Soundux (soundboard), EasyEffects (mic effects) and qpwgraph/Helvum (routing).

## License

Lyra Audio is free software. You can use, change and share it under the [GNU General Public License v3.0 or later](LICENSE). If you share a changed version, you have to publish its source code under the same license.

Copyright © 2026 Ignatius Karel.

Discord, OBS, VB-CABLE, VoiceMeeter and other product names mentioned here are trademarks of their owners. Lyra Audio is an independent project and isn't affiliated with or endorsed by any of them.
