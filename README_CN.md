# Nano 3S AI Helper

**v0.2.0** · [English](README.md)

这是我自用的小工具，配合官方 Avalon Family App，在家庭局域网电脑上查看和调整 Nano 3S。

![Nano 3S 演示](demo.gif)

- 手机可通过受保护的会话或私有加密通道连接家中电脑。TCP 4028 留在局域网内。
- 用 `doctor` 做设备只读体检，最多导出 200 条读数到含 SVG 趋势图的离线 HTML。
- 分别预览工作日和周末定时，按脚本选用 Python/cron 或 Windows PowerShell/任务计划程序。

从[部署指南](NANO3S_AI_DEPLOY.md)开始，先试 `status` 或 `doctor`。

实测固件为 `Nano3s-25021401_56abae7`，该版本不支持 TCP 4028 软关机。若官方新版固件有新增支持，欢迎到 GitHub Discussions 反馈。

也有 Mini 3 或 Avalon Q？[Avalon Home AI Helper](https://github.com/homeheat-lab/avalon-home-ai-helper)
