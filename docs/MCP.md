# Lyra Audio MCP Server

Lyra includes a built-in [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) stdio server inside `lyractl`, allowing AI assistants and coding agents (Claude Desktop, Claude Code, Cursor, T3 Code, and any stdio MCP client) to control a running Lyra instance live.

## How it works

```mermaid
flowchart LR
    client[MCP client<br/>Claude · Cursor · agents] <-->|JSON-RPC 2.0 over stdio| mcp[lyractl mcp]
    mcp <-->|local socket / named pipe<br/>lyra-ipc| app[Lyra app]
    app --> audio[Virtual mic & monitor]
```

- **Zero extra runtime or dependencies:** `lyractl mcp` runs out of the same small native Rust binary already installed on your `PATH` by `./scripts/install.sh` or `scripts\install.ps1`.
- **Live GUI sync:** Every change made through MCP goes through Lyra's controller (`lyra-core`), so the desktop window, tray, active board, voice changer controls, mixer sliders, and pad indicators stay in sync immediately.
- **Protocol compatibility:** Implements newline-delimited JSON-RPC 2.0 over stdin/stdout with protocol version negotiation for `2025-06-18`, `2025-03-26`, and `2024-11-05`.

## Setup

1. Install or update Lyra so both `lyra` and `lyractl` are built and on your `PATH`:
   - **Linux:** `./scripts/install.sh`
   - **Windows:** `powershell -ExecutionPolicy Bypass -File scripts\install.ps1`
2. Start the **Lyra** desktop app. (`lyractl mcp` talks to the running app over its local IPC socket; if Lyra is closed, tool calls return a clear `isError: true` message asking you to launch it.)
3. Register `lyractl mcp` in your MCP client.

### Generic MCP client config (`mcpServers`)

Works with Claude Desktop, Cursor, Windsurf, and most MCP clients:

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

If your MCP client doesn't inherit `~/.local/bin` (Linux) or `%LOCALAPPDATA%\Programs\Lyra` (Windows) in its `PATH`, use the full path to `lyractl`:

- **Linux:** `/home/<user>/.local/bin/lyractl`
- **Windows:** `C:\\Users\\<user>\\AppData\\Local\\Programs\\Lyra\\lyractl.exe`

### Claude Code

```sh
claude mcp add lyra -- lyractl mcp
```

### Running from a source checkout

```json
{
  "mcpServers": {
    "lyra": {
      "command": "cargo",
      "args": ["run", "-q", "--manifest-path", "/path/to/lyra/Cargo.toml", "-p", "lyractl", "--", "mcp"]
    }
  }
}
```

## Tools

All sound and board `target` parameters accept an exact ID, a case-insensitive exact name, or a unique case-insensitive name prefix.

### Status & discovery

| Tool | Arguments | Description |
|---|---|---|
| `get_status` | *(none)* | Returns live Lyra state: active board, all boards, currently playing sounds (with progress), mic mute and mixer gains, voice changer state and available presets, virtual mic status, active streams, and audio devices. |
| `list_sounds` | `board?`: string<br/>`query?`: string<br/>`playing_only?`: boolean | Lists sounds across the library with IDs, boards, durations, volumes, hotkeys, loop/retrigger settings, and `playing` state. Optionally filter by board name/ID, name substring, or currently playing clips. |
| `list_boards` | *(none)* | Lists all boards with IDs, names, sound counts, and active indicator. |

### Playback & boards

| Tool | Arguments | Description |
|---|---|---|
| `play_sound` | `target`: string *(required)* | Plays a clip into the virtual mic and monitor, respecting the pad's retrigger mode (`restart`, `overlap`, or `toggle`). |
| `stop_sound` | `target`: string *(required)* | Stops all active playback instances of the matching sound. |
| `stop_all_sounds` | *(none)* | Immediately stops every currently playing sound. |
| `set_active_board` | `target`: string *(required)* | Switches the active soundboard in Lyra. |
| `show_window` | *(none)* | Shows and focuses the Lyra desktop window. |

### Microphone, voice changer & mixer

| Tool | Arguments | Description |
|---|---|---|
| `set_mic_mute` | `mode?`: `"on" \| "off" \| "toggle"` (default `"toggle"`) | Mutes, unmutes, or toggles microphone passthrough into the virtual mic. |
| `set_voice_changer` | `enabled?`: boolean<br/>`preset?`: `"normal" \| "custom" \| "chipmunk" \| "pixie" \| "deep" \| "giant" \| "monster" \| "wobbly" \| "drunk" \| "alien"`<br/>`semitones?`: number (`-12` to `12`)<br/>`hear_myself?`: boolean | Controls the live voice changer. Picking a named preset automatically enables the voice changer unless `enabled: false` is passed; picking `"normal"` disables it unless `enabled: true`. Passing `semitones` without `preset` switches to `"custom"` and enables it unless `enabled: false`. |
| `set_mixer` | `mic_muted?`: boolean<br/>`mic_passthrough?`: boolean<br/>`mic_gain?`: number (`0.0`–`2.0`)<br/>`sounds_to_mic_gain?`: number (`0.0`–`2.0`)<br/>`sounds_to_monitor_gain?`: number (`0.0`–`2.0`)<br/>`monitor_enabled?`: boolean<br/>`normalize?`: boolean<br/>`global_volume_override?`: boolean<br/>`global_sound_volume?`: number (`0.0`–`2.0`) | Patches any subset of live mixer gains and audio toggles (`1.0` = 100% unity gain). Unspecified fields are left unchanged. |

## Resources

| URI | MIME type | Description |
|---|---|---|
| `lyra://status` | `application/json` | Live Lyra status snapshot (same payload as `get_status`). |
| `lyra://sounds` | `application/json` | Full soundboard library listing (same payload as `list_sounds` with no filters). |

## CLI equivalents

The same expanded IPC commands are also available directly from `lyractl`:

```sh
lyractl play <name|id>
lyractl stop <name|id>
lyractl stop-all
lyractl mute [on|off|toggle]
lyractl list
lyractl boards
lyractl board <name|id>
lyractl voice on|off|<preset>
lyractl voice pitch <semitones>
lyractl status
lyractl mcp
```
