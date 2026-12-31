<p align="center">
  <img src="https://raw.githubusercontent.com/top-frame/top-frame/main/src-tauri/icons/128x128@2x.png" width="112" alt="Top Frame app icon">
</p>

<h1 align="center">Top Frame</h1>

<p align="center">
  <b>A lightweight macOS menu bar monitor and manager.</b><br>
  Hide menu bar icons, watch every stat, ping your hosts, and keep the Mac awake.<br>
  Free and open source, with idle RAM as low as 12 MB for the menu bar process.
</p>

<p align="center">
  <a href="https://github.com/top-frame/top-frame/releases/latest"><img alt="Download the latest release" src="https://img.shields.io/github/v/release/top-frame/top-frame?label=download&color=0a84ff"></a>
  <img alt="License: GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-green">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-blue">
  <img alt="As low as 12 MB of RAM at idle" src="https://img.shields.io/badge/RAM-from%2012%20MB%20idle-a284ff">
  <a href="https://github.com/top-frame/top-frame/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/top-frame/top-frame?color=ff9f0a"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/top-frame/top-frame/main/docs/screenshots/demo.gif" width="620" alt="Top Frame menu bar app demo">
</p>

## What it does

Top Frame replaces a stack of menu bar utilities with one native app:

- **Hide menu bar icons** on macOS 27, with hotkeys and hover reveal.
- **System stats** for CPU, GPU, memory, disk, network, Wi-Fi, battery and temperatures.
- **Network health**: ping, packet loss, jitter, DNS latency, a speed test and per-app data.
- **Power tools**: keep awake, charge limit, and an action when the lid closes.
- **Dashboard extras**: command palette, layouts, themes, history, alerts, plugins and a local MCP bridge.

The menu bar process is Rust and native AppKit status items. The 12 MB measurement used just the CPU item with the dashboard closed. The dashboard is a short-lived Tauri process that exits when you close it.

## Install

Homebrew is the recommended path and clears the download quarantine:

```bash
brew tap top-frame/top-frame https://github.com/top-frame/top-frame
brew trust top-frame/top-frame
brew install --cask top-frame/top-frame/top-frame
```

Prefer a direct download? Grab the DMG or ZIP from [releases](https://github.com/top-frame/top-frame/releases/latest). Windows and Linux preview builds are there too.

## Links

- [Website](https://top-frame.github.io/top-frame/)
- [Main repository](https://github.com/top-frame/top-frame)
- [Plugins](https://github.com/top-frame/Top-Frame-Plugins)
- [Report a bug or ask a question](https://github.com/top-frame/top-frame/issues)
- [How Top Frame compares to Bartender, Stats and iStat Menus](https://github.com/top-frame/top-frame/blob/main/docs/COMPARISON.md)
- [RAM measurements](https://github.com/top-frame/top-frame/blob/main/docs/RAM.md)

Top Frame is GPL-3.0, has no account, and sends no telemetry. If it is useful to you, a star on the main repository helps other Mac users find it.
