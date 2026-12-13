# Nano 3S AI Helper

**v0.1.0-alpha** · An unofficial hobby project for the Avalon Nano 3S. [简体中文](README_CN.md)

Read chip temperature directly from your computer over the LAN when the app or miner doesn't show it. This guide uses dependency-free scripts to control the Canaan Avalon Nano 3S on stock firmware over TCP 4028, with no firmware changes.

![Nano 3S AI Helper Demo Preview](demo.gif)

- Find the miner on your LAN and read chip temperature, hashrate, fan speed and shares.
- Switch between Eco, Standard and Super, including quiet Eco mode at night. You can also change the light and return the fan to Auto.
- Use `check-pool` to check all three pool slots. Confirm before syncing backup slots or rebooting.

## Quick start

1. Connect your computer and miner to the same LAN.
2. Open [the deployment guide](NANO3S_AI_DEPLOY.md) and give it to an assistant that can save files and run local commands. Windows can use its built-in PowerShell.
3. Run the guide’s setup prompt, then try `status` or `mode eco`.

Use Windows Task Scheduler or cron to run the CLI automatically, switching between `mode eco` and `mode standard` at night or around peak and off-peak electricity rates.

## Safety

- Keep seed phrases, private keys and passwords out of chat.
- Use the tool on your LAN and keep port 4028 off the public internet.
- Confirm pool changes and reboots after checking the target.
- Check light and fan changes at the device.
- Restore your preferred settings after trying the controls.

Core workflows were verified on Windows with Python against firmware `Nano3s-25021401_56abae7`. PowerShell passed structural checks.
