# Nano 3S / Avalon Home AI 助手

**v0.2.0** · 配合官方 Avalon Family App 使用的非官方家用矿机局域网辅助工具，现已支持 **Avalon Nano 3S**、**Mini 3** 与 **Avalon Q**。[English](README.md)

基于原厂固件 TCP 4028 局域网接口实现，无需改固件、无需安装第三方依赖，可直接在电脑端读取芯片温度、做健康体检、导出离线趋势图并切换运行档位。

![Nano 3S AI Helper 演示预览](demo.gif)

## 选择部署指南

- **三合一全系版（Nano 3S / Mini 3 / Avalon Q）**：[AVALON_HOME_AI_DEPLOY.md](AVALON_HOME_AI_DEPLOY.md) — 自动识别机型并应用各自温控/风速保护线，支持已授权设备一键群控（`--all`）。
- **Nano 3S 单机版**：[NANO3S_AI_DEPLOY.md](NANO3S_AI_DEPLOY.md) — 专注 Nano 3S 单机控制与 RGB 灯光情景。

## v0.2.0 主要更新

- **手机远程中继**：通过家中局域网常开电脑的受保护 AI 会话，手机出门在外也能直接控机（无需开放路由器公网端口）。
- **只读体检（`doctor`）与离线趋势图（`trend`）**：自动排查矿池高拒绝率、有算力 0 提交等异常，并将最近 200 条遥测导出为本地离线 SVG 图表（`trend_chart.html`）。
- **工作日 / 周末分日定时预览**：直接按本机系统时间预览分日切换方案，不擅自写入系统定时任务。
- **真机细节校准**：冷机基线（开机不满 10 分钟）跳过积灰误报；Nano 3S 高温退档附带风扇降温提醒；灯光切换增加 8–12 秒延迟回读提示。

## 快速开始

1. 让电脑与矿机接入同一局域网。
2. 将 [AVALON_HOME_AI_DEPLOY.md](AVALON_HOME_AI_DEPLOY.md)（或 [NANO3S_AI_DEPLOY.md](NANO3S_AI_DEPLOY.md)）交给能保存文件、运行本机命令的 AI 助手（支持 Python 3.8+ 或 Windows 自带 PowerShell 5.1）。
3. 发送指南中的初始化提示词，核对设备归属后即可使用 `status` 或 `doctor`。

## 实测固件与安全提醒

- 核心流程已在 Windows + Python 实测通过：**Nano 3S**（`25021401_56abae7`）、**Mini 3**（`25022401_cb28ba7`）、**Avalon Q**（`25052001_a17c396`）；PowerShell 已通过结构检查。
- 实测固件下 Nano 3S 不支持 TCP 4028 软关机（请使用官方 App、机身按键、智能插座或 `mode eco`）。如官方新版固件有变化，欢迎在 [Discussions](https://github.com/homeheat-lab/nano3s-ai-helper/discussions/1) 反馈。
- 请勿在聊天中发送助记词、私钥或密码；切勿将 4028 端口暴露到公网。
