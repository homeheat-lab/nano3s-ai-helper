# Nano 3S AI Helper

**v0.1.0-alpha** · An unofficial hobby project for the Avalon Nano 3S. [简体中文](README_CN.md)

I wanted Avalon Nano 3S remote control from my computer so I could check my miner and switch it to quiet Eco mode. This guide uses small, dependency-free scripts for local LAN automation.

![Nano 3S AI Helper Demo Preview](demo.gif)

- Find the miner on your LAN and read temperature, hashrate, fan speed and shares.
- Switch Eco, Standard or Super, change the light and return the fan to Auto.
- Check all three pool slots, sync backup slots and reboot with confirmation.

## Quick start

1. Connect your computer and miner to the same LAN.
2. Open [the deployment guide](NANO3S_AI_DEPLOY.md) and give it to an assistant that can save files and run local commands. Windows can use its built-in PowerShell.
3. Run the guide’s setup prompt, then try `status` or `mode eco`.

## Safety

- Keep seed phrases, private keys and passwords out of chat.
- Use the tool on your LAN and keep port 4028 off the public internet.
- Confirm pool changes and reboots after checking the target.
- Check light and fan changes at the device.
- Restore your preferred settings after trying the controls.

Core workflows were verified on Windows with Python against firmware `Nano3s-25021401_56abae7`. PowerShell passed structural checks.
