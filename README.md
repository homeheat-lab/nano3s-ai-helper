# Nano 3S AI Helper

**v0.2.0** · [简体中文](README_CN.md)

I use this hobby tool alongside the official Avalon Family App to read and adjust my Nano 3S from a computer on my home network.

![Nano 3S demo](demo.gif)

- Reach the home computer from your phone through a protected session or a private encrypted connection. Keep TCP 4028 on your LAN.
- Run `doctor` for a read-only device health check. Export up to 200 readings as an offline SVG chart in an HTML file.
- Preview separate weekday and weekend schedules for Python/cron or Windows PowerShell/Task Scheduler.

Start with [the deployment guide](NANO3S_AI_DEPLOY.md), then try `status` or `doctor`.

Tested on firmware `Nano3s-25021401_56abae7`. TCP 4028 soft shutdown is unavailable on that firmware. If newer official firmware adds support, please share what you find in GitHub Discussions.

Also have a Mini 3 or Avalon Q? [Avalon Home AI Helper](https://github.com/homeheat-lab/avalon-home-ai-helper)
