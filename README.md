# Nano 3S / Avalon Home AI Helper

**v0.2.0** · An unofficial hobby companion to the official Avalon Family App for **Avalon Nano 3S**, **Mini 3**, and **Avalon Q**. [简体中文](README_CN.md)

Read chip temperature, check miner health, and switch modes over your local LAN using dependency-free scripts on stock firmware (TCP 4028), with no firmware changes.

![Nano 3S AI Helper Demo Preview](demo.gif)

## Choose your guide

- **All-in-one (Nano 3S, Mini 3 & Avalon Q)**: [AVALON_HOME_AI_DEPLOY.md](AVALON_HOME_AI_DEPLOY.md) — auto-detects models, protects model-specific temperature/fan limits, and supports registered group controls (`--all`).
- **Nano 3S only**: [NANO3S_AI_DEPLOY.md](NANO3S_AI_DEPLOY.md) — single-model guide with RGB light presets and Nano 3S safety defaults.

## What's new in v0.2.0

- **Phone remote relay**: trigger local commands from your phone via a protected AI session on an always-on home LAN computer (without opening router ports).
- **Read-only health check (`doctor`) & offline trends (`trend`)**: detect high pool rejection rates, 0-share stalls, and export up to 200 readings to a local offline SVG chart (`trend_chart.html`).
- **Weekday / weekend schedule preview**: preview separate `schedule` plans using your local computer clock (never writes system scheduled tasks without your explicit action).
- **Real-device calibrations**: skips temperature-drift false alerts on cold-start baselines (`<10 min`), adds a fan cooldown reminder on hot Super-to-Standard downshifts, and notes 8–12s LED readback delay.

## Quick start

1. Connect your computer and miner(s) to the same LAN.
2. Give [AVALON_HOME_AI_DEPLOY.md](AVALON_HOME_AI_DEPLOY.md) (or [NANO3S_AI_DEPLOY.md](NANO3S_AI_DEPLOY.md)) to an AI assistant that can save files and run local commands (Python 3.8+ or built-in Windows PowerShell 5.1).
3. Run the setup prompt, verify device ownership, and try `status` or `doctor`.

## Tested firmware & safety

- Verified on Windows with Python against stock builds: **Nano 3S** (`25021401_56abae7`), **Mini 3** (`25022401_cb28ba7`), and **Avalon Q** (`25052001_a17c396`); PowerShell passed structural checks.
- The tested Nano 3S firmware does not support soft shutdown over TCP 4028 (use the official Avalon Family App, physical button, smart plug, or `mode eco`). Reports from newer official firmware builds are welcome in [Discussions](https://github.com/homeheat-lab/nano3s-ai-helper/discussions/1).
- Keep seed phrases, private keys, and passwords out of chat; keep port 4028 off the public internet.
