# GRings — AI Quota Rings for the Windows Taskbar

[中文](README.md) | **English**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows x64](https://img.shields.io/badge/Platform-Windows%20x64-0078D6.svg)](https://github.com/gwanting/GRings/releases)

> **Ring design and implementation: Wanting.** Author: [Wanting / @gwanting](https://github.com/gwanting)

A lightweight Windows desktop usage monitor: a single-file program, **`GRings.exe`**, that shows three transparent dual-layer rings for **Antigravity**, **DeepSeek**, and **Codex** side by side to the left of the taskbar notification area. No extra runtime to install.

Current release: **[v0.4.0](https://github.com/gwanting/GRings/releases/tag/v0.4.0)**. Download `GRings.exe` from [Releases](https://github.com/gwanting/GRings/releases).

## Preview

![GRings Taskbar Rings Preview](assets/preview-taskbar.png)

![GRings Detail Cards Preview](assets/preview-panels.png)

![GRings Themes and Digit Styles](assets/preview-themes.png)

## Features

| View | Center number | Outer ring | Inner ring |
| --- | --- | --- | --- |
| Codex | 5-hour remaining % | 5-hour remaining ratio | Weekly remaining ratio (detail card includes reset-credit count) |
| DeepSeek | Integer at ≥ ¥1, two decimals below ¥1 | Balance / full-ring reference; color signals balance level | Time remaining until the next peak/off-peak switch; red at peak, green off-peak |
| Antigravity | Gemini 5-hour remaining % | Gemini 5-hour remaining ratio | Gemini weekly remaining ratio (right-click to switch color schemes) |

### Interaction and details
- **Single file, three rings**: double-click `GRings.exe` to launch three 60×60 px transparent rings that dock side by side to the left of the notification area and auto-hide when a full-screen app is in the foreground.
- **Unified controls**: click a ring to expand its detail card; click the ring again or click elsewhere to collapse. Double-click toggles black/white center numbers. Right-click any ring to close that ring or quit all three; "About" shows author and copyright.
- **Codex detail card**: pixel-accurate high-DPI layout with no clipping, showing 5-hour and weekly remaining quota, reset countdowns, pace-based budget, and **available reset-credit count**.
- **DeepSeek frosted panel**: dark/light frosted styles with 0%–100% continuous opacity and high-frame-rate vsync expand/collapse animation. The outer ring defaults to **¥20 as a full ring** (changeable via right-click), with color warnings by balance (< ¥5 red, ¥5–10 yellow, ¥10–20 blue, > ¥20 green). The inner ring counts down peak/off-peak periods in Beijing time (built-in 2026 statutory holiday table). Includes "Top up" and "Log in to view usage" for today's spend and tokens.
- **Antigravity detail card**: shows remaining quota for Gemini (5h / weekly), Claude / GPT (5h / weekly), and Gemini 4 Argon (weekly). Right-click menu switches between color schemes or customizes inner/outer ring colors with a palette.

## Quick start (recommended)

1. Download `GRings.exe` from [Releases](https://github.com/gwanting/GRings/releases) (verify with `SHA256SUMS.txt` on the same page) and double-click to run. No extra runtime needed.
2. **Codex**: install and sign in to OpenAI Codex (desktop app or CLI) locally; GRings reads it automatically (including auto-locating the Microsoft Store build and passing through the Windows system proxy).
3. **Antigravity**: install and sign in to the official `agy` CLI (`irm https://antigravity.google/cli/install.ps1 | iex`); GRings reads it automatically.
4. **DeepSeek**: right-click the DeepSeek ring → **"Set DeepSeek API key…"** and enter your API key (encrypted locally with Windows DPAPI, never uploaded). To see "today's spend / today's tokens", use "Log in to view usage" in the detail panel.

## Build from source

Only the .NET Framework 4.x C# compiler bundled with Windows 10 / 11 is required (`Framework64\v4.0.30319\csc.exe`):

```powershell
# Build the single-file three-ring GRings.exe (recommended)
powershell -NoProfile -ExecutionPolicy Bypass -File .\GRings\build.ps1
.\GRings\build\GRings.exe
```

To build individual modules or the DeepSeek platform usage helper (`DeepSeekPlatformUsage.exe`, requires WebView2 Runtime):

```powershell
.\DeepSeekBalance\build-platform.ps1
.\scripts\Test.ps1
```

## Data sources and privacy

- **Codex**: calls the local `codex app-server` (`account/rateLimits/read`) combined with `CODEX_HOME/sessions` metadata for live updates, passing through the Windows system proxy (it never switches proxy nodes for you). Stale or already-reset data shows `--`; no quota is ever fabricated.
- **DeepSeek**: queries the official `https://api.deepseek.com/user/balance` (about every 60 seconds, retrying every 15 seconds on failure). The API key is encrypted with Windows DPAPI at `%LOCALAPPDATA%\GRings\deepseek-key.dat`; the full-ring reference is stored alongside as `balance-reference.json`.
- **DeepSeek daily usage**: a separate WebView2 window queries read-only inside the official platform page, aggregated by Beijing time. Login state lives in `%LOCALAPPDATA%\DeepSeekQuotaUsage\WebProfile`, the aggregate cache in `today.json`, appearance settings in `appearance.json`.
- **Antigravity**: reads remaining quota via the official headless read-only command `agy -p "/usage" --output-format json`, consuming zero tokens. Color configuration is stored in `%LOCALAPPDATA%\GRings\theme.txt`.
- All keys, login state, configuration, and logs stay in your local user directory and are never distributed with the repository or release packages.

## Repository layout

- `GRings/`: single-file three-ring source, multi-resolution dual-ring icons, build script
- `DualQuotaBar/`: standalone Codex dual-ring module
- `DeepSeekBalance/`: standalone DeepSeek balance and platform usage module
- `AntigravityQuotaBar/`: standalone Antigravity dual-ring module
- `Shared/`: shared full-screen auto-hide, ring-arc rendering, and click/double-click detection
- `third_party/`: third-party dependency list and license notices

## Feedback

Please file usage problems and feature requests in [Issues](https://github.com/gwanting/GRings/issues) with your Windows version, program version, reproduction steps, and redacted screenshots. Do not upload API keys, login tokens, verification codes, or unredacted account files.

## Copyright and license

Ring design and implementation: **Wanting**.

Copyright © 2026 Wanting ([gwanting](https://github.com/gwanting)).

License: [MIT License](LICENSE). Third-party components: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Changelog: [CHANGELOG.md](CHANGELOG.md).

## Disclaimer

This software is provided "as is", without express or implied warranty as described in the MIT License; see [LICENSE](LICENSE) for limitation of liability. Quota, balance, and spend figures may differ from official pages due to network, caching, official reporting delays, or API changes; the respective provider's account records prevail.

This is an independent third-party tool with no official affiliation with or endorsement by OpenAI, DeepSeek, Google, Microsoft, or related upstream projects. Product names and trademarks belong to their respective owners.
