# Nano 3S AI Helper

**v0.1.0-alpha** · Avalon Nano 3S 的非官方个人项目。[English](README.md)

如果 App 或机身不直接显示芯片温度，可以在电脑上通过局域网直接读取 Canaan Avalon Nano 3S 的芯片温度。指南中的脚本无第三方依赖，通过 TCP 4028 连接，使用原厂固件即可，无需刷机。

![Nano 3S AI Helper 演示预览](demo.gif)

- 在局域网发现矿机，读取芯片温度、算力、风扇转速和份额。
- 在 Eco / Standard / Super 间切换，夜间需要安静时可用 Eco 档。也可以调灯或恢复风扇自动控制。
- 用 `check-pool` 检查全部 3 个矿池槽位，确认后再同步备用槽或重启。

## 快速开始

1. 让电脑和矿机连接同一局域网。
2. 把[部署指南](NANO3S_AI_DEPLOY.md)交给能保存文件、运行本机命令的 AI。Windows 可以直接用自带的 PowerShell。
3. 发送指南里的初始化提示词，然后试试 `status` 或 `mode eco`。

可用 Windows 任务计划程序（Task Scheduler）或 cron 定时运行 CLI，按夜间或峰谷电价时段自动执行 `mode eco` 和 `mode standard` 来切换档位。

## 安全提醒

- 不在聊天里发助记词、私钥或密码。
- 仅在局域网使用，别把 4028 端口暴露到公网。
- 核对设备后，再确认改矿池或重启。
- 调灯或改风扇后，在设备旁确认效果。
- 试用结束后恢复日常设置。

核心流程已在 Windows 上使用 Python 对 `Nano3s-25021401_56abae7` 固件实测验证。PowerShell 已通过结构检查。
