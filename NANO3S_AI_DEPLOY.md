# Avalon Nano 3S 日常控制 · v0.2.0

实测固件为 `Nano3s-25021401_56abae7`。请配合官方 Avalon Family App 使用。若新版官方固件有新增支持，欢迎在 GitHub Discussions 反馈。

## 准备

1. 让电脑与矿机连接同一个家庭局域网（Wi-Fi 或网线）。
2. 使用能在电脑上保存文件和运行命令的 AI。Windows 可用自带的 Windows PowerShell 5.1，请以 UTF-8 BOM 保存 PowerShell 脚本。

## 一次性初始化

把这份文档交给 AI，并发送这段话：

> 检查本机是否有 Python 3.8+，有就用附录 B，否则在 Windows 用原生 PowerShell 和附录 C。把附录 A 保存为用户目录下 `.nano3s_poc/SKILL.md`，再把对应的脚本保存到同一目录。运行 `discover`，对发现的矿机运行 `status --save-baseline`（PowerShell 用 `status -SaveBaseline`），再运行 `check-pool`。发现多台设备时先让我选。总结档位、温度、风扇和矿池状态。

## 仅使用手机 App

1. 打开官方 Avalon Family App。
2. 在家庭 Wi-Fi 下添加并选择 Nano 3S。
3. 在设备页面查看温度、算力和风扇。
4. 用 App 调档或调灯。
5. 检查矿池页面显示的地址和矿工名。
6. 可以发脱敏截图给 AI，请它指引下一步。

## 远程控制（离家安全操作）

- 家里留一台与设备同网的常开电脑，接通电源并关闭自动休眠。
- 手机使用支持远程连接本机工作区的 AI 会话，或通过私有加密内网通道连接这台电脑。
- 开启多因素验证，限制可访问的账号。
- 先在家中电脑运行 `status` 核对 IP 和温度，再执行预设并复查。
- 严禁将 TCP 4028 暴露到公网。

当前实测固件 `25021401_56abae7` 不支持 TCP 4028 软关机。需要停机时请使用官方 Avalon Family App、机身电源键，或按设备手册完成散热与停机流程后使用符合额定负载的智能插座。只想降低功耗时用 `mode eco`。

## 日常用法

以下子命令放在 `python3 nano3s_ctl.py` 或 `powershell -File .\nano3s_ctl.ps1` 后面。多台设备时，Python 在子命令参数后加 IP，PowerShell 用 `-Target IP`。

| 想做什么 | 子命令 |
| --- | --- |
| 场景 | `preset quiet` 节能、自动风扇、关灯；`preset cool` 风扇 70%、标准档；`preset balanced` 标准档、自动风扇、暖灯。灯光受限时查看 `led_skipped`。 |
| 只读体检 | `doctor` 或 `doctor --all`（PowerShell 用 `doctor -All`）。稳定后用 `status --save-baseline` 或 `status -SaveBaseline` 更新同档对比基线。开机不足 600 秒保存时标记 `cold_start_baseline: true`，该基线不触发温漂提醒。 |
| 定时预览 | `schedule --night 22:30 --day 07:00` 或 `schedule -Night 22:30 -Day 07:00`。默认夜间 quiet、白天 balanced。用 `--night-action`、`--day-action`（`-NightAction`、`-DayAction`）指定带引号的动作，如 `"fan auto"`。 |
| 看温度、算力和风扇 | `status` |
| 看温度、算力和风扇趋势 | `trend [target] [--limit N] [--html]`（PowerShell 用 `trend [-Target IP] [-Limit N] [-Html]`）。默认看最近 24 条，可选 1–200 条。加导出选项可在状态目录生成离线图表 `trend_chart.html`。 |
| 调整功耗 | `mode eco`、`mode standard` 或 `mode super`。Super 约 100 秒进入稳态，芯片温度约 100°C。 |
| 调灯 | `led warm` 或 `led off`。如提示灯光门禁，先在官方 App 里调灯一次。 |
| 调整风扇 | `fan 50` 等约 15 秒让转速稳定。`fan auto` 在温度允许时先降低转速，再恢复自动控制。用 `fan_rpm` 判断实际转速，`FanR` 表示风扇百分比。 |
| 检查或同步备用矿池 | `check-pool`。确认后用 `init-pool --fix-backup-slots --confirm`（PowerShell 用 `init-pool -FixBackupSlots -ConfirmAction`）。同步完成会重启。 |
| 重启 | 确认后用 `reboot --confirm`（PowerShell 用 `reboot -ConfirmAction`）。两次重启至少间隔 5 分钟。`:4028` 通常约 20 秒恢复，矿池设置时最多轮询 60 秒。 |
| 远程软开关机（实验性） | `power off --confirm` 或 `power on`（PowerShell 用 `power off -ConfirmAction` 或 `power on`）。当前实测固件不支持 TCP 4028 软关机，停机与降功耗方式见上文。 |

Python 和 PowerShell 返回相同的定时预览结构。按实际使用的脚本选择输出：Python 用 `cron`，Windows PowerShell 用 `schtasks_create` 和 `schtasks_delete`。默认每天使用同一组日间与夜间时间。成对提供 `--weekend-night 23:30 --weekend-day 09:00` 或 `-WeekendNight 23:30 -WeekendDay 09:00` 可单独设置周末。日间和夜间动作适用于两组。

预览只生成文本。以执行定时任务的电脑本地时间为准。使用前请确认脚本位于命令中的路径，任务账户可访问同一状态目录。将解码后的命令用于用户 crontab 或 Windows cmd.exe。

全新设备可用 `init-pool --url URL --user WORKER --confirm`（PowerShell 用 `init-pool -Url URL -User WORKER -ConfirmAction`）。设备管理员口令通过本机环境变量 `AVALON_PASSWORD` 提供，未设置时使用出厂默认值。矿池如需专用口令，可用 `--password` 或 `-Password`。重启后等 1–2 分钟再看 Accepted 份额。修改矿池、重启或远程软关机前，请先取得用户明确确认。固件接受软开关机请求后，请核实机器是否实际进入待机或恢复运行。

## 安全提醒

- 请勿在聊天中发送助记词、私钥或密码。
- 仅在家庭局域网内使用，别把 TCP 4028 映射到公网。
- 三个槽均未配置且未上锁时才可初始化矿池，地址须包含 1–65535 的端口。备用槽只能从已配置的槽 0 同步。
- 改矿池、重启或远程软关机前，请先核对设备并请用户明确确认。
- 温度达到 105°C 或未知时，仍可切换 Eco 或将风扇设为 50%–100%。
- Super 禁用低于 50% 的手动风扇。先用 `fan auto` 或 `fan 50` 解锁。请在同一电脑串行控制。
- 灯光状态可能有 8–12 秒延迟生效，建议稍等约 10 秒后再回读。调灯或改风扇后，请到设备旁确认效果。
- 试用结束后恢复原本的档位、灯光和风扇设置。

## 附录 A · `SKILL.md`

```markdown
---
name: nano3s-control
description: Read and control an Avalon Nano 3S on the local network.
---

# Nano 3S 控制

使用本目录的 `nano3s_ctl.py` 或 `nano3s_ctl.ps1`。先用 discover 和 status 核对目标设备。
用 doctor 或 doctor --all（PowerShell 用 doctor -All）只读体检，同档比较基线。
status 和 doctor 每次成功后会在 history.json 中为每台设备保留最近 200 条读数。用 trend [target] [--limit N] [--html]（PowerShell 用 trend [-Target IP] [-Limit N] [-Html]）汇总最近 24 条读数，可选 1–200 条。没有历史时先只读采样一次。加导出选项可生成脱敏离线图表，输出中的 html_path 是本机文件路径。
按需使用 preset quiet、cool 或 balanced，请转述返回的 notes。若 led_skipped 为真也请转述 led_note。
schedule 只生成定时命令，不安装。离家仅通过受保护的家中工作区或私有加密通道操作，禁止公网开放 4028。
改矿池、重启或远程软关机前请用户明确确认。只同步 slot 0 的地址和矿工名到备用槽。
当前实测固件 25021401_56abae7 不支持 TCP 4028 软关机。实验性软开关机取决于固件支持。确认后用 power off --confirm（PowerShell 用 power off -ConfirmAction），用 power on 唤醒。核实待机或唤醒结果。固件拒绝时指引用户使用官方 App 或机身电源键。
设备管理员口令由用户在本机通过 AVALON_PASSWORD 提供，禁止在聊天或日志中记录。
调档时保留温度保护；调灯或改风扇后请用户现场确认，试用后恢复原设置。
```

## 附录 B · `nano3s_ctl.py`

```python
#!/usr/bin/env python3
import argparse
from concurrent.futures import ThreadPoolExecutor
from contextlib import contextmanager
import hashlib
import ipaddress
import json
import math
import os
from pathlib import Path
import re
import socket
from statistics import mean
import sys
import tempfile
import time

PORT = 4028
MAX_SAFE_TEMP = 105.0
LAN = tuple(map(ipaddress.ip_network, ("10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")))
MODES = ("eco", "standard", "super")
MODE_IDS = {name: i for names in (MODES, ("low", "mid", "high")) for i, name in enumerate(names)}
LED = {
    "off": "0-46-100-0-23-115",
    "warm": "1-46-100-115-92-61",
    "blue": "1-46-100-0-23-115",
    "white": "1-46-100-115-115-115",
    "green": "1-46-100-0-115-36",
    "red": "1-46-100-115-18-18",
}
BLOCKED_RAW_TOKENS = frozenset("""
addpool switchpool removepool enablepool disablepool poolpriority poolquota
setconfig save quit restart zero reboot workmode fan-spd ascdisable ascenable
debug privileged voltage freq smart-speed ledmode setpool nightlamp
""".split())
READ_ONLY = {"version", "summary", "pools", "estats", "stats", "devs"}
BASE58 = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
BECH32 = "qpzry9x8gf2tvdw0s3jn54khce6mua7l"
HISTORY_CAP = 200
SPARKLINE = "_.-:=+*#"


def state_dir():
    location = os.getenv("NANO3S_HOME", "").strip()
    return Path(location).expanduser() if location else Path.home() / ".nano3s_poc"


def load(name):
    try:
        return json.loads((state_dir() / name).read_text(encoding="utf-8-sig"))
    except FileNotFoundError:
        return {}


def save(name, value, *, as_text=False):
    directory = state_dir()
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=directory, delete=False) as stream:
        tmp = Path(stream.name)
        try:
            stream.write(value if as_text else json.dumps(value))
            stream.close()
            tmp.replace(directory / name)
        finally:
            tmp.unlink(missing_ok=True)


@contextmanager
def history_lock():
    directory = state_dir()
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)
    # Lock a separate file because saving history replaces the JSON file.
    with (directory / "history.lock").open("a+b") as stream:
        stream.seek(0)
        if os.name == "nt":
            import msvcrt
            msvcrt.locking(stream.fileno(), msvcrt.LK_LOCK, 1)
        else:
            import fcntl
            fcntl.flock(stream, fcntl.LOCK_EX)
        yield


def append_history(ip, data):
    sample = {key: data[key] for key in ("workmode", "temp_max", "hashrate_ghs_mm", "fan_rpm")}
    sample["ts"] = int(time.time())
    with history_lock():
        history = load("history.json")
        history[ip] = (history.get(ip, []) + [sample])[-HISTORY_CAP:]
        save("history.json", history)
    return sample


def lan(ip):
    if not isinstance(ip, str):
        return False
    try:
        addr = ipaddress.IPv4Address(ip)
    except ValueError:
        return False
    return str(addr) == ip and any(addr in net for net in LAN)


def target(name):
    devices = load("devices.json")
    if name is None:
        if len(devices) != 1:
            raise ValueError("Specify a target IP or alias. Run discover to find devices.")
        name = next(iter(devices))
    entry = devices.get(name, name)
    ip = entry["ip"] if isinstance(entry, dict) else entry
    if not lan(ip):
        raise ValueError("Target must be an RFC1918 IPv4 address.")
    return ip


def send_cgminer(ip, command, parameter=None, timeout=5):
    if not lan(ip):
        raise ValueError("Target must be an RFC1918 IPv4 address.")
    request = {"command": command}
    if parameter is not None:
        request["parameter"] = parameter
    chunks = []
    with socket.create_connection((ip, PORT), timeout) as connection:
        connection.sendall(json.dumps(request, separators=(",", ":")).encode())
        while True:
            chunk = connection.recv(65536)
            if not chunk:
                break
            chunks.append(chunk)
    return b"".join(chunks).decode("utf-8", "replace")


def parse_avalon_response(raw):
    raw = raw.rstrip("\x00\r\n ")
    try:
        return json.loads(raw, strict=False)
    except json.JSONDecodeError:
        result = {}
        for section in raw.split("|"):
            fields = dict(item.split("=", 1) for item in section.split(",") if "=" in item)
            for key, group in (("STATUS", "STATUS"), ("POOL", "POOLS"), ("STATS", "STATS"),
                               ("SUMMARY", "SUMMARY"), ("VERSION", "VERSION")):
                if key in fields:
                    result.setdefault(group, []).append(fields)
                    break
            else:
                if fields:
                    group = "STATS" if "MM ID0" in fields else "VERSION" if "PROD" in fields else "SUMMARY"
                    result.setdefault(group, []).append(fields)
        return result


def query(ip, command, parameter=None, timeout=5):
    return parse_avalon_response(send_cgminer(ip, command, parameter, timeout))


def first(reply, key):
    return (reply.get(key) or [{}])[0]


def ack(reply, status="S", code=119):
    header = first(reply, "STATUS")
    return header.get("STATUS") == status and str(header.get("Code")) == str(code)


def read_slots(ip, timeout=5):
    reply = query(ip, "pools", timeout=timeout)
    if first(reply, "STATUS").get("STATUS") != "S" or not reply.get("POOLS"):
        raise ValueError("Could not read pool slots.")
    slots = {str(row.get("POOL")): row for row in reply["POOLS"]}
    return [slots.get(str(i), {}) for i in range(3)]


def pool_pair(slot):
    return slot.get("URL") or "", slot.get("User") or ""


def backup_mismatch(slots):
    return any(value and value != active for slot in slots[1:]
               for value, active in zip(pool_pair(slot), pool_pair(slots[0])))


def pool_state(slot):
    url, user = pool_pair(slot)
    placeholders = ("example.com", "0.0.0.0", "127.0.0.1", "localhost", "your_pool", "pool.example")
    if not url or not user or any(host in url.lower() for host in placeholders) or user.lower() in {
        "default", "test", "user", "worker", "your_worker", "none", "null"
    }:
        return "UNCONFIGURED"
    return "CONFIGURED_ALIVE" if str(slot.get("Status")).lower() == "alive" else "CONFIGURED_NOT_ALIVE"


def overall_pool_state(slots):
    states = {pool_state(slot) for slot in slots}
    if "CONFIGURED_ALIVE" in states:
        return "CONFIGURED_ALIVE"
    if "CONFIGURED_NOT_ALIVE" in states:
        return "CONFIGURED_NOT_ALIVE"
    return "UNCONFIGURED"


def pool_summary(slots):
    return [{"slot": i, "url": "***" if pool_pair(slot)[0] else "",
             "user": "***" if pool_pair(slot)[1] else "", "status": slot.get("Status")}
            for i, slot in enumerate(slots)]


def number(value):
    try:
        result = float(str(value).rstrip("%"))
        return result if math.isfinite(result) else None
    except ValueError:
        return None


def telemetry(ip):
    stats = first(query(ip, "estats"), "STATS")
    mm = dict(re.findall(r"([A-Za-z0-9_]+)\[([^\]]*)\]", stats.get("MM ID0", "")))
    mode = mm.get("WORKMODE")
    return {
        "workmode": dict(zip("012", MODES)).get(mode),
        "temp_max": number(mm.get("TMax")),
        "itemp": None if number(mm.get("ITemp")) == -273 else number(mm.get("ITemp")),
        "fan_rpm": number(mm.get("Fan1")),
        "fan_ratio": number(mm.get("FanR")),
        "led": mm.get("LED"),
        "led_user": mm.get("LEDUser"),
        "softoff": number(mm.get("SoftOFF")),
        "hashrate_ghs_mm": number(mm.get("GHSmm")),
    }


def soft_power(ip, state):
    try:
        when = float(str(first(query(ip, "summary"), "STATUS").get("When")))
    except (OSError, ValueError):
        when = 0
    base_ts = int(when) if math.isfinite(when) and when >= 1000000000 else int(time.time())
    ts = base_ts + 5
    plain = f"0,soft{state},1"
    attempts = []
    for param in (f"{plain}:{ts}", plain):
        header = first(query(ip, "ascset", param), "STATUS")
        status = header.get("STATUS")
        attempts.append(dict(sent=param, status=status, code=header.get("Code"), msg=header.get("Msg")))
        if status in {"S", "I"}:
            time.sleep(8)
            try:
                post_telemetry = telemetry(ip)
            except OSError:
                post_telemetry = None
            return dict(ok=True, supported=True, state=state, sent=param, attempts=attempts,
                        reachable_after=post_telemetry is not None, post_telemetry=post_telemetry)
    return dict(ok=False, supported=False, state=state, attempts=attempts,
                error="Firmware rejected soft power over TCP 4028. Use the official App, physical power button, or mode eco.")


def fetch_device_status(ip, slots=None):
    version = first(query(ip, "version"), "VERSION")
    summary = first(query(ip, "summary"), "SUMMARY")
    slots = slots or read_slots(ip)
    return dict(telemetry(ip), product=version.get("PROD"), firmware=version.get("LVERSION"),
                mhs_av=number(summary.get("MHS av")), accepted=number(summary.get("Accepted")),
                uptime_s=number(summary.get("Elapsed")),
                best_share=summary.get("Best Share"), backup_slot_mismatch=backup_mismatch(slots),
                pools_summary=pool_summary(slots))


def trend_chart(title, values, low, high):
    marks = ""
    if values:
        points = [(36 + round(546 * i / max(1, len(values) - 1)),
                   140 - round(112 * relative_value(value, low, high)))
                  for i, value in enumerate(values)]
        coordinates = " ".join(f"{x},{y}" for x, y in points)
        marks = f'<polyline points="{coordinates}"/>'
        if len(points) == 1:
            x, y = points[0]
            marks = f'<circle cx="{x}" cy="{y}" r="4"/>'
    detail = f"Min {low:.6g} | Max {high:.6g}" if values else "No readings"
    return (f'<section><h2>{title}</h2><p>{detail}</p>'
            f'<svg viewBox="0 0 600 160" role="img" aria-label="{title}">'
            '<path d="M36 28H582 M36 84H582 M36 140H582"/>'
            f'{marks}</svg></section>')


def relative_value(value, low, high):
    if low == high:
        return 0.5
    if math.isinf(high - low):
        return (value / 2 - low / 2) / (high / 2 - low / 2)
    return (value - low) / (high - low)


def trend(ip, limit, html):
    with history_lock():
        readings = load("history.json").get(ip, [])[-max(1, min(HISTORY_CAP, limit)):]
    if not readings:
        readings = [append_history(ip, fetch_device_status(ip))]
    result = {"samples": len(readings)}
    charts = []
    for key, name, title in (("temp_max", "temp", "Chip temperature (C)"),
                             ("hashrate_ghs_mm", "hashrate", "Hashrate (GH/s)"),
                             ("fan_rpm", "fan_rpm", None)):
        values = [number(sample.get(key)) for sample in readings]
        values = [value for value in values if value is not None]
        low, high = min(values, default=None), max(values, default=None)
        result[name + "_min"], result[name + "_max"] = low, high
        if title:
            result[name + "_avg"] = mean(values) if values else None
            result[name + "_sparkline"] = "".join(
                SPARKLINE[int((len(SPARKLINE) - 1) * relative_value(value, low, high))] for value in values)
            if html:
                charts.append(trend_chart(title, values, low, high))
    if html:
        page = ('<!doctype html><html lang="en"><meta charset="utf-8">'
                '<meta name="viewport" content="width=device-width, initial-scale=1">'
                '<title>Nano 3S readings</title><style>'
                'body{max-width:48rem;margin:2rem auto;padding:0 1rem;font:16px system-ui;color:#14243a;background:#f2f6fa}'
                'section{background:white;border:1px solid #d7e1ec;border-radius:12px;margin:1rem 0;padding:1rem}'
                'h2,p{margin:.25rem 0 .5rem}svg{display:block;width:100%;height:auto}'
                'path{stroke:#d7e1ec}polyline{fill:none;stroke:#007c80;stroke-width:3;stroke-linejoin:round}'
                'circle{fill:#007c80}</style><h1>Nano 3S readings</h1>'
                '<p>Available readings, oldest to newest.</p>')
        with history_lock():
            save("trend_chart.html", page + "".join(charts) + "</html>", as_text=True)
        result["html_path"] = str((state_dir() / "trend_chart.html").resolve())
    return result


def test_btc_address(address):
    if address.startswith(("1", "3")):
        if not 26 <= len(address) <= 35 or any(char not in BASE58 for char in address):
            return False
        value = 0
        for char in address:
            value = value * 58 + BASE58.index(char)
        data = b"\0" * (len(address) - len(address.lstrip("1")))
        data += value.to_bytes((value.bit_length() + 7) // 8, "big")
        return len(data) == 25 and data[0] in (0, 5) and hashlib.sha256(
            hashlib.sha256(data[:-4]).digest()).digest()[:4] == data[-4:]
    if not (address == address.lower() or address == address.upper()):
        return False
    address = address.lower()
    if not address.startswith("bc1") or not 14 <= len(address) <= 90:
        return False
    values = [BECH32.find(c) for c in address[3:]]
    if -1 in values or values[0] > 16:
        return False
    checksum = 1
    generators = (0x3B6A57B2, 0x26508E6D, 0x1EA119FA, 0x3D4233DD, 0x2A1462B3)
    for value in [3, 3, 0, 2, 3] + values:
        top = checksum >> 25
        checksum = ((checksum & 0x1FFFFFF) << 5) ^ value
        for i, generator in enumerate(generators):
            if (top >> i) & 1:
                checksum ^= generator
    version, *program = values[:-6]
    size, padding = divmod(len(program) * 5, 8)
    return (checksum == (1 if version == 0 else 0x2BC830A3) and padding < 5
            and not (program[-1] & ((1 << padding) - 1))
            and (size in (20, 32) if version == 0 else 2 <= size <= 40))


def validate_fields(url, user, password, admin, secret):
    if any(not field or re.search(r"[,|=;\s\x00-\x1f\x7f]", field)
           for field in (url, user, password, admin, secret)):
        raise ValueError("Pool fields must be nonempty and free of delimiters and whitespace.")
    match = re.fullmatch(r"stratum(?:2)?\+(?:tcp|ssl|tls)://[^/:]+:([0-9]{1,5})", url)
    if not match or not 1 <= int(match[1]) <= 65535:
        raise ValueError("Enter a Stratum pool URL with a port from 1 to 65535.")
    account = user.split(".", 1)[0]
    address_shaped = (account.lower().startswith("bc1") and len(account) >= 14
                      or re.fullmatch(r"[13][0-9A-Za-z]{25,34}", account))
    if address_shaped and not test_btc_address(account):
        raise ValueError("Worker Bitcoin address checksum is invalid.")


def probe_ip(ip):
    try:
        version = first(query(ip, "version", timeout=0.5), "VERSION")
        if re.search(r"nano\s*3s", str(version.get("PROD", "")), re.I):
            return ip
    except (OSError, ValueError):
        pass
    return None


def broadcast_ips():
    result = set()
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
        sock.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
        sock.sendto(b"get_ip$$$$", ("255.255.255.255", 10001))
        deadline = time.monotonic() + 1.5
        while time.monotonic() < deadline:
            sock.settimeout(max(0.001, deadline - time.monotonic()))
            try:
                _, (ip, _) = sock.recvfrom(4096)
            except socket.timeout:
                break
            if lan(ip):
                result.add(ip)
    return result


def local_subnet():
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
        # Selecting a route with UDP connect sends no packets.
        sock.connect(("192.0.2.1", 1))
        return sock.getsockname()[0] + "/24"


def discover(subnet):
    with ThreadPoolExecutor(max_workers=48) as pool:
        found = []
        if not subnet:
            try:
                found = list(filter(None, pool.map(probe_ip, sorted(broadcast_ips()))))
            except OSError:
                pass
        if not found:
            network = ipaddress.ip_network(subnet or local_subnet(), strict=False)
            if network.prefixlen != 24 or not all(lan(str(ip)) for ip in
                                                  (network.network_address, network.broadcast_address)):
                raise ValueError("Discovery requires an RFC1918 IPv4 /24.")
            found = list(filter(None, pool.map(probe_ip, map(str, network.hosts()))))
    devices = load("devices.json")
    for ip in found:
        if ip not in [value.get("ip") if isinstance(value, dict) else value for value in devices.values()]:
            devices[ip] = {"ip": ip}
    save("devices.json", devices)
    return {"devices": found}


def change_state(ip, **updates):
    state = load("state.json")
    for key, value in updates.items():
        if value is None:
            state.get(key, {}).pop(ip, None)
        else:
            state.setdefault(key, {})[ip] = value
    save("state.json", state)


def reboot_guard(ip):
    previous = load("state.json").get("last_reboot_ts", {}).get(ip, 0)
    if time.time() - previous < 300:
        raise ValueError("Wait 300 seconds between reboots.")


def reboot(ip):
    change_state(ip, last_reboot_ts=time.time())
    if not ack(query(ip, "ascset", "0,reboot,1")):
        raise ValueError("Reboot acknowledgement was unavailable. Check the device before continuing.")


def wait_for_pool_slots(ip):
    deadline = time.monotonic() + 60
    time.sleep(15)
    while (started := time.monotonic()) < deadline:
        next_poll = min(started + 3, deadline)
        try:
            return read_slots(ip, timeout=next_poll - started)
        except (OSError, ValueError):
            time.sleep(max(0, next_poll - time.monotonic()))
    raise ValueError("Timed out after 60 seconds waiting for port 4028. Run check-pool once the miner is back online.")


def init_pool(ip, args, slots, state):
    if not args.confirm:
        raise ValueError("Pool writes require --confirm.")
    active = pool_pair(slots[0])
    if args.fix_backup_slots:
        if args.url is not None or args.user is not None or pool_state(slots[0]) == "UNCONFIGURED":
            raise ValueError("Backup sync requires a configured slot 0 and uses its URL and worker.")
        url, user = active
        indexes = [i for i in (1, 2) if pool_pair(slots[i]) != active]
    else:
        if state != "UNCONFIGURED" or load("state.json").get("pool_locked", {}).get(ip):
            raise ValueError("A pool slot is configured or pool settings are locked.")
        url, user = args.url, args.user
        indexes = [0, 1, 2]
    secret = os.environ.get("AVALON_PASSWORD", "admin")
    validate_fields(url, user, args.password, args.admin_user, secret)
    if indexes:
        reboot_guard(ip)
        for i in indexes:
            parameter = ",".join((args.admin_user, secret, str(i), url, user, args.password))
            reply = query(ip, "setpool", parameter)
            message = str(first(reply, "STATUS").get("Msg", "")).lower()
            if "userpass err" in message or "username err" in message:
                raise ValueError("Device rejected administrator credentials. Check them before trying again.")
            if not ack(reply, "S", 133):
                raise ValueError(f"Device did not acknowledge pool slot {i}. Check the slots before retrying.")
        reboot(ip)
        slots = wait_for_pool_slots(ip)
    verified = all(pool_pair(slot) == (url, user) for slot in slots)
    if verified:
        change_state(ip, pool_locked=True)
    return {"ok": verified, "slots_verified": verified, "pool_locked": verified,
            "pool_status": [slot.get("Status") for slot in slots],
            "note": "Check Accepted shares again in 1-2 minutes."}


def set_fan(ip, speed):
    if not ack(query(ip, "ascset", f"0,fan-spd,{speed}")):
        raise ValueError("Device rejected fan setting.")
    change_state(ip, manual_fan_pct=None if speed == -1 else speed)


def assert_temperature(reading, force_unknown):
    temp = reading["temp_max"]
    if temp is None and not (force_unknown or os.getenv("NANO3S_ALLOW_UNKNOWN_TEMP") == "1"):
        raise ValueError("Temperature is unknown. Use --force-unknown-temp to explicitly proceed.")
    if temp is not None and temp >= MAX_SAFE_TEMP:
        raise ValueError("Device is at or above 105 C. Let it cool first.")


ACTIONS = ("preset quiet", "preset cool", "preset balanced", "mode eco", "mode standard",
           "mode super", "led off", "led warm", "fan auto")


def schedule(ip, args):
    if (args.weekend_night is None) != (args.weekend_day is None):
        raise ValueError("Provide both weekend night and weekend day.")
    groups = [("", "*", "DAILY", args.night, args.day)]
    if args.weekend_night is not None:
        groups = [
            ("weekdays-", "1-5", "WEEKLY /D MON,TUE,WED,THU,FRI", args.night, args.day),
            ("weekend-", "0,6", "WEEKLY /D SAT,SUN", args.weekend_night, args.weekend_day),
        ]
    result = {"ok": True, "cron": [], "schtasks_create": [], "schtasks_delete": []}
    for prefix, days, frequency, night, day in groups:
        if night == day:
            raise ValueError("Night and day must differ.")
        for label, clock, action in (("night", night, args.night_action), ("day", day, args.day_action)):
            if not re.fullmatch(r"(?:[01][0-9]|2[0-3]):[0-5][0-9]", clock) or action not in ACTIONS:
                raise ValueError("Use HH:MM and a supported action.")
            hour, minute = map(int, clock.split(":"))
            name = f"Nano3S-{ip}-{prefix}{label}"
            task = (r"powershell.exe -NoProfile -Command & (Join-Path $HOME '.nano3s_poc\nano3s_ctl.ps1') "
                    f"{action} -Target {ip}")
            result["cron"].append(f'{minute} {hour} * * {days} python3 "$HOME/.nano3s_poc/nano3s_ctl.py" {action} {ip}')
            result["schtasks_create"].append(f'schtasks /Create /SC {frequency} /ST {clock} /TN {name} /TR "{task}"')
            result["schtasks_delete"].append(f"schtasks /Delete /TN {name}")
    return result


def doctor(ip):
    slots = read_slots(ip)
    data = fetch_device_status(ip, slots)
    base = load("state.json").get("baseline", {}).get(ip, {})
    temp, rate = data["temp_max"], data["hashrate_ghs_mm"]
    warnings = []

    def warn(code, message, severity="warning"):
        warnings.append(dict(code=code, severity=severity, message=message))

    if temp is None:
        warn("TEMP_UNKNOWN", "Check temperature sensor.")
    elif temp >= MAX_SAFE_TEMP:
        warn("TEMP_CRITICAL", "Let the device cool immediately.", "critical")
    elif temp >= 98:
        warn("TEMP_HIGH", "Check ventilation.")
    if data["workmode"] and base.get("workmode") == data["workmode"]:
        old_temp, old_rate = number(base.get("temp_max")), number(base.get("hashrate_ghs_mm"))
        if not base.get("cold_start_baseline") and temp is not None and old_temp is not None and temp - old_temp >= 8:
            warn("TEMP_DRIFT_UP", "Clean the dust filter and check airflow.")
        if rate is not None and (old_rate or 0) > 0 and rate <= old_rate * 0.88:
            warn("HASHRATE_DROP", "Check the dust filter, power supply and pool.")
    state = overall_pool_state(slots)
    if state == "UNCONFIGURED":
        warn("POOL_UNCONFIGURED", "Configure a pool.")
    elif state == "CONFIGURED_NOT_ALIVE":
        warn("POOL_NOT_ALIVE", "Check pool connectivity.")
    if data["backup_slot_mismatch"]:
        warn("POOL_BACKUP_MISMATCH", "Review backup slots.")
    if data["fan_rpm"] == 0 and ((rate or 0) > 0 or (data["workmode"] and not data["softoff"])):
        warn("FAN_ZERO_RPM", "Check fan immediately.", "critical")
    append_history(ip, data)
    return dict(data, ip=ip, ok=True, healthy=not warnings, warnings=warnings)


def inspect_all():
    devices = []
    for name in load("devices.json"):
        ip = None
        try:
            ip = target(name)
            devices.append(doctor(ip))
        except (ValueError, OSError):
            devices.append(dict(ip=ip, ok=False, healthy=False, warnings=[], error="Inspection failed."))
    return dict(ok=True, all_healthy=all(d["healthy"] for d in devices), devices=devices)


def run(args):
    command = args.command
    if command == "discover":
        return discover(args.subnet)
    if command == "list":
        return load("devices.json")
    if command == "add":
        if not args.alias or not lan(args.ip):
            raise ValueError("Target must be an RFC1918 IPv4 address.")
        devices = load("devices.json")
        devices[args.alias] = {"ip": args.ip}
        save("devices.json", devices)
        return {"ip": args.ip}
    if command == "power" and args.state == "off" and not args.confirm:
        raise ValueError("Soft power off requires --confirm.")
    if command == "doctor" and args.all:
        return inspect_all()
    ip = target(args.target)
    if command == "power":
        return soft_power(ip, args.state)
    if command == "doctor":
        return doctor(ip)
    if command == "trend":
        return trend(ip, args.limit, args.html)
    if command == "schedule":
        return schedule(ip, args)
    if command == "preset":
        return preset(ip, args.scene, args.force_unknown_temp)
    if command == "status":
        result = fetch_device_status(ip)
        if args.save_baseline:
            uptime = result.get("uptime_s")
            if uptime is not None and uptime < 600:
                result["cold_start_baseline"] = True
            change_state(ip, baseline=result)
        append_history(ip, result)
        return result
    if command in {"check-pool", "init-pool"}:
        slots = read_slots(ip)
        state = overall_pool_state(slots)
        if command == "init-pool":
            return init_pool(ip, args, slots, state)
        configured = state != "UNCONFIGURED"
        mismatch = backup_mismatch(slots)
        if configured:
            change_state(ip, pool_locked=True)
        return {"pool_state": state, "action": "SKIP" if configured else "INIT_REQUIRED",
                "pool_locked": configured or bool(load("state.json").get("pool_locked", {}).get(ip)),
                "backup_slot_mismatch": mismatch, "pools_summary": pool_summary(slots)}
    if command == "raw":
        raw = args.cmd.lower()
        if raw in BLOCKED_RAW_TOKENS or raw not in READ_ONLY:
            raise ValueError("Raw commands are limited to supported read-only queries.")
        if raw == "pools":
            return {"pools_summary": pool_summary(read_slots(ip))}
        if raw in {"estats", "stats", "devs"}:
            return telemetry(ip)
        record = dict(first(query(ip, raw), raw.upper()))
        for key, value in record.items():
            if key.upper() in {"DNA", "MAC", "URL", "USER"} and value:
                record[key] = "***"
        return record
    if command == "reboot":
        if not args.confirm:
            raise ValueError("Reboot requires --confirm.")
        reboot_guard(ip)
        reboot(ip)
        return {"ok": True}
    if command == "led":
        return light(ip, args.preset, args.raw_args)
    if command == "mode":
        return switch_mode(ip, args.level, args.force_unknown_temp)
    return fan(ip, args.value, args.force_unknown_temp)


def preset(ip, scene, force):
    if scene == "cool":
        assert_temperature(telemetry(ip), force)
        fan(ip, "70", force)
    mode_result = switch_mode(ip, "eco" if scene == "quiet" else "standard", force)
    result = {"ok": True}
    notes = mode_result.get("notes", [])
    if scene != "cool":
        fan(ip, "auto", force)
        result.update(light(ip, "off" if scene == "quiet" else "warm", optional=True))
        notes.extend(result.get("notes", []))
    if notes:
        result["notes"] = notes
    return dict(result, **telemetry(ip))


def light(ip, name, raw=None, optional=False):
    value = LED.get(name, raw)
    if not value or not re.fullmatch(r"[0-9A-Za-z_\-]+", value):
        raise ValueError("Use only letters, digits, underscores and hyphens for raw LED values.")
    reply = query(ip, "ascset", f"0,ledset,{value}")
    if re.search(r"not in \((?:day|dark|day\|dark)\)mode now", str(first(reply, "STATUS").get("Msg", "")), re.I):
        note = "Adjust light once in the official Avalon Family App to unlock remote LED control."
        if optional:
            return {"led_skipped": True, "led_note": note}
        raise ValueError(note)
    if not ack(reply, "I", 118):
        raise ValueError("Device rejected LED setting.")
    return {"ok": True, "notes": ["灯光状态可能有 8–12 秒延迟生效，建议稍等约 10 秒后再回读"]}


def switch_mode(ip, level, force):
    mode = MODE_IDS[level]
    if mode == 2 and load("state.json").get("manual_fan_pct", {}).get(ip, 100) < 50:
        raise ValueError("Manual fan is currently set below 50%. Run fan auto or fan 50-100 before switching to Super.")
    if mode != 0:
        before = telemetry(ip)
        assert_temperature(before, force)
    if not ack(query(ip, "ascset", f"0,workmode,set,{mode}")):
        raise ValueError("Device rejected workmode.")
    result = {"ok": True, "workmode": MODES[mode]}
    if mode == 1 and before["workmode"] == "super" and (before["temp_max"] or 0) >= 88:
        result["notes"] = ["高温退档建议先手动 fan 60 降温 1–2 分钟再恢复自动风扇"]
    if mode == 2:
        result["note"] = "Super reaches about 100 C and takes about 100 seconds to stabilize."
    return result


def fan(ip, value, force):
    raw_value = value.strip().lower()
    if raw_value == "auto":
        speed = -1
    elif re.fullmatch(r"[0-9]+", raw_value) and 15 <= int(raw_value) <= 100:
        speed = int(raw_value)
    else:
        raise ValueError("Use auto or a fan percentage from 15 to 100.")
    result = {"ok": True}
    if 15 <= speed < 50:
        reading = telemetry(ip)
        if reading["workmode"] == "super":
            raise ValueError("Manual fan below 50% is blocked in Super mode to protect the chip. Switch to eco/standard or use auto/50-100.")
        assert_temperature(reading, force)
    if speed == -1:
        before = telemetry(ip)
        temp = before["temp_max"] if before["workmode"] in ("eco", "standard") else None
        rpm = number(before["fan_rpm"])
        result["fan_rpm_before"] = rpm
        if temp is not None and temp < 85.0 and (rpm is None or rpm > 900):
            set_fan(ip, 15)
            time.sleep(10)
        elif temp is not None and temp < MAX_SAFE_TEMP and rpm is not None and rpm > 1800:
            set_fan(ip, 40)
            time.sleep(6)
    set_fan(ip, speed)
    time.sleep(6 if speed == -1 else 15)
    reading = telemetry(ip)
    return {**result, "fan_rpm": reading["fan_rpm"], "fan_ratio": reading["fan_ratio"]}


def build_parser():
    parser = argparse.ArgumentParser(description="Control an Avalon Nano 3S on your LAN.")
    commands = parser.add_subparsers(dest="command", required=True)
    commands.add_parser("discover").add_argument("--subnet")
    commands.add_parser("list")
    add = commands.add_parser("add")
    add.add_argument("alias")
    add.add_argument("ip")
    for name, position, choices in (
        ("status", None, None), ("check-pool", None, None), ("init-pool", None, None),
        ("mode", "level", MODE_IDS), ("led", "preset", (*LED, "raw")),
        ("fan", "value", None), ("reboot", None, None), ("power", "state", ("on", "off")),
        ("raw", "cmd", None), ("preset", "scene", ("quiet", "cool", "balanced")),
        ("schedule", None, None), ("doctor", None, None), ("trend", None, None),
    ):
        command = commands.add_parser(name)
        if position:
            command.add_argument(position, choices=choices)
        command.add_argument("target", nargs="?")
        if name in {"init-pool", "reboot", "power"}:
            command.add_argument("--confirm", action="store_true")
        if name == "doctor":
            command.add_argument("--all", action="store_true")
        if name == "trend":
            command.add_argument("--limit", type=int, default=24)
            command.add_argument("--html", action="store_true")
        if name == "schedule":
            command.add_argument("--weekend-night")
            command.add_argument("--weekend-day")
            for label, default in (("night", "preset quiet"), ("day", "preset balanced")):
                command.add_argument("--" + label, required=True)
                command.add_argument("--" + label + "-action", default=default)
        if name in {"mode", "fan", "preset"}:
            command.add_argument("--force-unknown-temp", action="store_true")
        if name == "status":
            command.add_argument("--save-baseline", action="store_true")
        if name == "led":
            command.add_argument("--raw-args")
        if name == "init-pool":
            command.add_argument("--url")
            command.add_argument("--user")
            command.add_argument("--password", default="x", help="Pool password")
            command.add_argument("--admin-user", default="admin")
            command.add_argument("--fix-backup-slots", action="store_true")
    return parser


def main():
    try:
        result = run(build_parser().parse_args())
    except ValueError as error:
        result = {"ok": False, "error": str(error)}
    except OSError:
        result = {"ok": False, "error": "Device communication or local state access failed."}
    print(json.dumps(result, indent=2))
    return 0 if result.get("ok", True) else 1


if __name__ == "__main__":
    sys.exit(main())
```

## 附录 C · `nano3s_ctl.ps1`

```powershell
param(
    [Parameter(Position=0)][string]$Command = "help",
    [Parameter(Position=1)][string]$Arg1,
    [Parameter(Position=2)][string]$Arg2,
    [string]$Target, [string]$Subnet, [string]$Url, [string]$User,
    [string]$Password = "x", [string]$AdminUser = "admin", [string]$RawArgs,
    [switch]$SaveBaseline, [switch]$ConfirmAction, [switch]$ForceUnknownTemp,
    [switch]$FixBackupSlots, [switch]$All,
    [int]$Limit = 24, [switch]$Html,
    [string]$Night, [string]$Day,
    [string]$WeekendNight, [string]$WeekendDay,
    [string]$NightAction = "preset quiet", [string]$DayAction = "preset balanced"
)
$ErrorActionPreference = "Stop"
$HasWeekendNight = $PSBoundParameters.ContainsKey("WeekendNight")
$HasWeekendDay = $PSBoundParameters.ContainsKey("WeekendDay")
$Root = if ($env:NANO3S_HOME) { $env:NANO3S_HOME } else { Join-Path $HOME ".nano3s_poc" }
$MaxSafeTemp = 105.0
$HistoryCap = 200
$Sparkline = "_.-:=+*#"
$Modes = @("eco", "standard", "super")
$ModeIds = @{ eco=0; low=0; standard=1; mid=1; super=2; high=2 }
$LedPresets = @{
    off="0-46-100-0-23-115"; warm="1-46-100-115-92-61"; blue="1-46-100-0-23-115"
    white="1-46-100-115-115-115"; green="1-46-100-0-115-36"; red="1-46-100-115-18-18"
}
$BlockedRawTokens = ("addpool switchpool removepool enablepool disablepool poolpriority poolquota " +
    "setconfig save quit restart zero reboot workmode fan-spd ascdisable ascenable debug privileged " +
    "voltage freq smart-speed ledmode setpool nightlamp").Split(" ")

function Convert-Map($Object) {
    $map = @{}
    foreach ($property in $Object.PSObject.Properties) {
        $map[$property.Name] = if ($property.Value -is [pscustomobject]) {
            Convert-Map $property.Value
        } else { $property.Value }
    }
    return $map
}

function Read-Local([string]$Name) {
    $path = Join-Path $Root $Name
    if (Test-Path -LiteralPath $path) { return Convert-Map ([IO.File]::ReadAllText($path, [Text.UTF8Encoding]::new($false)) | ConvertFrom-Json) }
    return @{}
}

function Save-Local([string]$Name, $Value, [switch]$AsText) {
    [void][IO.Directory]::CreateDirectory($Root)
    $path = Join-Path $Root $Name
    $temp = "$path.$([guid]::NewGuid()).tmp"
    try {
        $content = if ($AsText) { $Value } else { $Value | ConvertTo-Json -Depth 12 }
        [IO.File]::WriteAllText($temp, $content, [Text.UTF8Encoding]::new($false))
        if ([IO.File]::Exists($path)) { [IO.File]::Replace($temp, $path, [System.Management.Automation.Language.NullString]::Value) }
        else { [IO.File]::Move($temp, $path) }
    } finally { [IO.File]::Delete($temp) }
}

function Use-HistoryLock([scriptblock]$Action) {
    [void][IO.Directory]::CreateDirectory($Root)
    # Lock a separate file because saving history replaces the JSON file.
    $path = Join-Path $Root "history.lock"
    $windows = $env:OS -eq "Windows_NT"
    # Match Python's byte-range lock on Windows and flock on Unix.
    $share = if ($windows) { [IO.FileShare]::ReadWrite } else { [IO.FileShare]::None }
    $stream = $null
    try {
        for ($attempt = 0; ; $attempt++) {
            try {
                $stream = [IO.File]::Open($path, [IO.FileMode]::OpenOrCreate, [IO.FileAccess]::ReadWrite, $share)
                if ($windows) { $stream.Lock(0, 1) }
                break
            } catch [IO.IOException] {
                if ($null -ne $stream) { $stream.Dispose(); $stream = $null }
                if ($attempt -ge 100) { throw }
                Start-Sleep -Milliseconds 50
            }
        }
        & $Action
    } finally { if ($null -ne $stream) { $stream.Dispose() } }
}

function Add-History([string]$IP, $Data) {
    $sample = @{
        ts=[DateTimeOffset]::UtcNow.ToUnixTimeSeconds(); workmode=$Data.workmode
        temp_max=$Data.temp_max; hashrate_ghs_mm=$Data.hashrate_ghs_mm; fan_rpm=$Data.fan_rpm
    }
    Use-HistoryLock {
        $history = Read-Local "history.json"
        $previous = if ($history.ContainsKey($IP)) { $history[$IP] }
        $samples = @(if ($null -ne $previous) { $previous }; $sample)
        $history[$IP] = @($samples | Select-Object -Last $HistoryCap)
        Save-Local "history.json" $history
    }
    return $sample
}

function Set-State([string]$Key, [string]$IP, $Value) {
    $state = Read-Local "state.json"
    if (-not $state.ContainsKey($Key)) { $state[$Key] = @{} }
    if ($null -eq $Value) { $state[$Key].Remove($IP) }
    else { $state[$Key][$IP] = $Value }
    Save-Local "state.json" $state
}

function Get-State([string]$Key, [string]$IP) {
    $state = Read-Local "state.json"
    if ($state.ContainsKey($Key)) { return $state[$Key][$IP] }
}

function Test-Lan([string]$IP) {
    if ($IP -notmatch '\A(?:0|[1-9][0-9]{0,2})(?:\.(?:0|[1-9][0-9]{0,2})){3}\z') { return $false }
    $address = $null
    if (-not [Net.IPAddress]::TryParse($IP, [ref]$address)) { return $false }
    $b = $address.GetAddressBytes()
    return ($b[0] -eq 10 -or ($b[0] -eq 192 -and $b[1] -eq 168) -or
        ($b[0] -eq 172 -and $b[1] -ge 16 -and $b[1] -le 31))
}

function Get-Target([string]$Name) {
    $devices = Read-Local "devices.json"
    if (-not $Name) {
        if ($devices.Count -ne 1) { throw "Specify a target IP or alias. Run discover to find devices." }
        $Name = @($devices.Keys)[0]
    }
    $entry = $devices[$Name]
    $ip = if ($entry -is [hashtable]) { $entry.ip } elseif ($entry) { $entry } else { $Name }
    if (-not (Test-Lan $ip)) { throw "Target must be an RFC1918 IPv4 address." }
    return $ip
}

function Read-Reply([string]$Raw) {
    $Raw = $Raw.TrimEnd([char[]]@(0, 13, 10, 32))
    try {
        # Escape literal controls only inside JSON strings, leaving formatting whitespace intact.
        $json = [regex]::Replace($Raw, '(?s)"(?:[^"\\]|\\.)*"', {
            param($match)
            [regex]::Replace($match.Value, '[\x00-\x1f]', {
                param($control)
                '\u{0:x4}' -f [int][char]$control.Value
            })
        })
        if (-not $json.StartsWith("{")) { throw "Pipe response" }
        return ($json | ConvertFrom-Json)
    } catch {
        $result = @{}
        $groups = [ordered]@{ STATUS="STATUS"; POOL="POOLS"; STATS="STATS"; SUMMARY="SUMMARY"; VERSION="VERSION" }
        foreach ($section in ($Raw -split '\|')) {
            $fields = @{}
            foreach ($item in ($section -split ',')) {
                $pair = $item -split '=', 2
                if ($pair.Count -eq 2) { $fields[$pair[0]] = $pair[1] }
            }
            if (!$fields.Count) { continue }
            $group = "SUMMARY"
            if ($fields.ContainsKey("MM ID0")) { $group = "STATS" }
            elseif ($fields.ContainsKey("PROD")) { $group = "VERSION" }
            foreach ($key in $groups.Keys) {
                if ($fields.ContainsKey($key)) { $group = $groups[$key]; break }
            }
            $result[$group] = @($result[$group] | Where-Object { $null -ne $_ }) + @($fields)
        }
        return $result
    }
}

function Invoke-Query([string]$IP, [string]$Name, [string]$Parameter, [int]$Timeout = 5000) {
    if (-not (Test-Lan $IP)) { throw "Target must be an RFC1918 IPv4 address." }
    $request = [ordered]@{ command=$Name }
    if ($PSBoundParameters.ContainsKey("Parameter")) { $request.parameter = $Parameter }
    $wire = [Text.Encoding]::UTF8.GetBytes(($request | ConvertTo-Json -Compress))
    $client = New-Object Net.Sockets.TcpClient
    $buffer = New-Object IO.MemoryStream
    try {
        $pending = $client.ConnectAsync($IP, 4028)
        if (-not $pending.Wait($Timeout)) { throw "TCP timeout" }
        $stream = $client.GetStream()
        $stream.ReadTimeout = $Timeout
        $stream.Write($wire, 0, $wire.Length)
        $bytes = New-Object byte[] 65536
        while (($count = $stream.Read($bytes, 0, $bytes.Length)) -gt 0) {
            $buffer.Write($bytes, 0, $count)
        }
        return Read-Reply ([Text.Encoding]::UTF8.GetString($buffer.ToArray()))
    } catch {
        throw "Device communication failed."
    } finally {
        $client.Dispose()
        $buffer.Dispose()
    }
}

function Test-Ack($Reply, [string]$Status = "S", [int]$Code = 119) {
    $header = $Reply.STATUS | Select-Object -First 1
    return ($header.STATUS -ceq $Status -and [string]$header.Code -eq [string]$Code)
}

function Get-Slots([string]$IP, [int]$Timeout = 5000) {
    $reply = Invoke-Query $IP "pools" -Timeout $Timeout
    $header = $reply.STATUS | Select-Object -First 1
    if ($header.STATUS -cne "S" -or !$reply.POOLS) { throw "Could not read pool slots." }
    for ($i = 0; $i -lt 3; $i++) {
        $slot = $reply.POOLS | Where-Object { [string]$_.POOL -eq [string]$i } | Select-Object -First 1
        if ($null -eq $slot) { @{} } else { $slot }
    }
}

function Test-SlotMatch($Slot, $Active) {
    return ([string]$Slot.URL -ceq [string]$Active.URL -and [string]$Slot.User -ceq [string]$Active.User)
}

function Test-BackupMismatch($Slots) {
    foreach ($slot in $Slots[1..2]) {
        if (($slot.URL -and $slot.URL -cne $Slots[0].URL) -or
            ($slot.User -and $slot.User -cne $Slots[0].User)) { return $true }
    }
    return $false
}

function Get-PoolState($Slot) {
    if (!$Slot.URL -or !$Slot.User -or $Slot.URL -match 'example\.com|0\.0\.0\.0|127\.0\.0\.1|localhost|your_pool|pool\.example' -or
        $Slot.User -in @("default", "test", "user", "worker", "your_worker", "none", "null")) { return "UNCONFIGURED" }
    if ($Slot.Status -eq "Alive") { return "CONFIGURED_ALIVE" }
    return "CONFIGURED_NOT_ALIVE"
}

function Get-OverallPoolState($Slots) {
    $states = @($Slots | ForEach-Object { Get-PoolState $_ })
    if ("CONFIGURED_ALIVE" -in $states) { return "CONFIGURED_ALIVE" }
    if ("CONFIGURED_NOT_ALIVE" -in $states) { return "CONFIGURED_NOT_ALIVE" }
    return "UNCONFIGURED"
}

function Get-PoolSummary($Slots) {
    for ($i = 0; $i -lt 3; $i++) {
        $slot = $Slots[$i]
        @{
            slot=$i; status=$slot.Status
            url=$(if ($slot.URL) { "***" } else { "" })
            user=$(if ($slot.User) { "***" } else { "" })
        }
    }
}

function Get-Number($Value) {
    $result = 0.0
    if ([double]::TryParse(([string]$Value).TrimEnd('%'), [Globalization.NumberStyles]::Float,
            [Globalization.CultureInfo]::InvariantCulture, [ref]$result) -and
            ![double]::IsNaN($result) -and ![double]::IsInfinity($result)) { return $result }
    return $null
}

function Get-Telemetry([string]$IP) {
    $stats = (Invoke-Query $IP "estats").STATS | Select-Object -First 1
    $mm = @{}
    foreach ($match in [regex]::Matches([string]$stats.'MM ID0', '([A-Za-z0-9_]+)\[([^\]]*)\]')) {
        $mm[$match.Groups[1].Value] = $match.Groups[2].Value
    }
    return @{
        workmode=$(if ($mm.WORKMODE -match '\A[0-2]\z') { $Modes[[int]$mm.WORKMODE] })
        temp_max=(Get-Number $mm.TMax); itemp=$(if ((Get-Number $mm.ITemp) -ne -273) { Get-Number $mm.ITemp })
        fan_rpm=(Get-Number $mm.Fan1); fan_ratio=(Get-Number $mm.FanR); led=$mm.LED
        led_user=$mm.LEDUser; softoff=(Get-Number $mm.SoftOFF); hashrate_ghs_mm=(Get-Number $mm.GHSmm)
    }
}

function Invoke-SoftPower([string]$IP, [string]$State) {
    $baseTs = $null
    try {
        $header = (Invoke-Query $IP "summary").STATUS | Select-Object -First 1
        $when = 0.0
        if ([double]::TryParse([string]$header.When, [Globalization.NumberStyles]::Float,
                [Globalization.CultureInfo]::InvariantCulture, [ref]$when) -and
                $when -ge 1000000000 -and ![double]::IsInfinity($when)) {
            $baseTs = [long][Math]::Truncate($when)
        }
    } catch {
        $baseTs = $null
    }
    if ($null -eq $baseTs) { $baseTs = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() }
    $ts = $baseTs + 5
    $plain = "0,soft${State},1"
    $attempts = @()
    foreach ($parameter in ("${plain}:$ts", $plain)) {
        $header = (Invoke-Query $IP "ascset" $parameter).STATUS | Select-Object -First 1
        $status = $header.STATUS
        $attempts += @{sent=$parameter; status=$status; code=$header.Code; msg=$header.Msg}
        if ($status -cin @("S", "I")) {
            Start-Sleep -Seconds 8
            try {
                $postTelemetry = Get-Telemetry $IP
            } catch {
                $postTelemetry = $null
            }
            return @{
                ok=$true; supported=$true; state=$State; sent=$parameter; attempts=$attempts
                reachable_after=($null -ne $postTelemetry); post_telemetry=$postTelemetry
            }
        }
    }
    return @{
        ok=$false; supported=$false; state=$State; attempts=$attempts
        error="Firmware rejected soft power over TCP 4028. Use the official App, physical power button, or mode eco."
    }
}

function Test-BtcAddress([string]$Address) {
    if ($Address -match '^[13]') {
        $alphabet = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
        if ($Address.Length -lt 26 -or $Address.Length -gt 35) { return $false }
        # Accumulate base58 directly into the 25-byte Base58Check payload.
        $bytes = New-Object byte[] 25
        foreach ($character in $Address.ToCharArray()) {
            $carry = $alphabet.IndexOf($character)
            if ($carry -lt 0) { return $false }
            for ($i = 24; $i -ge 0; $i--) {
                $carry += 58 * [int]$bytes[$i]
                $bytes[$i] = $carry -band 255
                $carry = $carry -shr 8
            }
            if ($carry) { return $false }
        }
        $zeroes = 0
        while ($zeroes -lt 25 -and $bytes[$zeroes] -eq 0) { $zeroes++ }
        if ($zeroes -ne ($Address.Length - $Address.TrimStart('1').Length) -or $bytes[0] -notin @(0, 5)) { return $false }
        $sha = [Security.Cryptography.SHA256]::Create()
        try { $hash = $sha.ComputeHash($sha.ComputeHash([byte[]]$bytes[0..20])) }
        finally { $sha.Dispose() }
        return ([BitConverter]::ToString($hash, 0, 4) -eq [BitConverter]::ToString($bytes, 21, 4))
    }
    if ($Address -cne $Address.ToLowerInvariant() -and $Address -cne $Address.ToUpperInvariant()) { return $false }
    $Address = $Address.ToLowerInvariant()
    if (!$Address.StartsWith("bc1") -or $Address.Length -lt 14 -or $Address.Length -gt 90) { return $false }
    $alphabet = "qpzry9x8gf2tvdw0s3jn54khce6mua7l"
    $values = @($Address.Substring(3).ToCharArray() | ForEach-Object { $alphabet.IndexOf($_) })
    if (-1 -in $values -or $values[0] -gt 16) { return $false }
    $generators = @(0x3B6A57B2, 0x26508E6D, 0x1EA119FA, 0x3D4233DD, 0x2A1462B3)
    $checksum = 1
    foreach ($value in (@(3, 3, 0, 2, 3) + $values)) {
        $top = $checksum -shr 25
        $checksum = (($checksum -band 0x1FFFFFF) -shl 5) -bxor $value
        for ($i = 0; $i -lt 5; $i++) {
            if (($top -shr $i) -band 1) { $checksum = $checksum -bxor $generators[$i] }
        }
    }
    $bits = ($values.Count - 7) * 5
    $padding = $bits % 8
    $size = [math]::Floor($bits / 8)
    if ($padding -ge 5 -or ($values[$values.Count - 7] -band ((1 -shl $padding) - 1))) { return $false }
    if ($values[0] -eq 0) { return ($checksum -eq 1 -and $size -in @(20, 32)) }
    return ($checksum -eq 0x2BC830A3 -and $size -ge 2 -and $size -le 40)
}

function Test-Nano([string]$IP) {
    try {
        $version = (Invoke-Query $IP "version" -Timeout 500).VERSION | Select-Object -First 1
        return ($version.PROD -match 'nano\s*3s')
    } catch { return $false }
}

function Find-Nano {
    $found = @()
    if (!$Subnet) {
        $udp = New-Object Net.Sockets.UdpClient
        $watch = [Diagnostics.Stopwatch]::StartNew()
        $candidates = @{}
        try {
            $udp.EnableBroadcast = $true
            $probe = [Text.Encoding]::ASCII.GetBytes('get_ip$$$$')
            [void]$udp.Send($probe, $probe.Length, "255.255.255.255", 10001)
            while ($watch.ElapsedMilliseconds -lt 1500) {
                $udp.Client.ReceiveTimeout = [math]::Max(1, 1500 - $watch.ElapsedMilliseconds)
                $endpoint = [Net.IPEndPoint]::new([Net.IPAddress]::Any, 0)
                [void]$udp.Receive([ref]$endpoint)
                $candidate = $endpoint.Address.ToString()
                if (Test-Lan $candidate) { $candidates[$candidate] = $true }
            }
        } catch {
            # TCP discovery also works when broadcasts are filtered.
        } finally { $udp.Dispose() }
        $found = @($candidates.Keys | Where-Object { Test-Nano $_ })
    }
    if (!$found.Count) {
        $network = $Subnet
        if (!$network) {
            $route = New-Object Net.Sockets.UdpClient
            try {
                $route.Connect("192.0.2.1", 1)
                $network = $route.Client.LocalEndPoint.Address.ToString() + "/24"
            } finally { $route.Dispose() }
        }
        if ($network -notmatch '\A(.+)/24\z' -or !(Test-Lan $Matches[1])) { throw "Discovery requires an RFC1918 IPv4 /24." }
        $prefix = $Matches[1] -replace '\.[0-9]+$', ''
        # Connect in parallel batches, then identify devices on open ports.
        for ($start = 1; $start -le 254; $start += 48) {
            $batch = @($start..([math]::Min($start + 47, 254)) | ForEach-Object {
                $client = New-Object Net.Sockets.TcpClient
                $ip = "$prefix.$_"
                @{ ip=$ip; client=$client; task=$client.ConnectAsync($ip, 4028) }
            })
            try { [void][Threading.Tasks.Task]::WaitAll([Threading.Tasks.Task[]]@($batch.task), 500) }
            catch [AggregateException] {}
            foreach ($entry in $batch) {
                $connected = $entry.client.Connected
                $entry.client.Dispose()
                if ($connected -and (Test-Nano $entry.ip)) { $found += $entry.ip }
            }
        }
    }
    $devices = Read-Local "devices.json"
    foreach ($ip in $found) {
        $known = @($devices.Values | Where-Object { $_ -eq $ip -or $_.ip -eq $ip })
        if (!$known.Count) { $devices[$ip] = @{ip=$ip} }
    }
    Save-Local "devices.json" $devices
    return @{devices=@($found)}
}

function Assert-RebootReady([string]$IP) {
    $now = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
    if (($now - [double](Get-State "last_reboot_ts" $IP)) -lt 300) { throw "Wait 300 seconds between reboots." }
}

function Restart-Nano([string]$IP) {
    Set-State "last_reboot_ts" $IP ([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())
    if (!(Test-Ack (Invoke-Query $IP "ascset" "0,reboot,1"))) {
        throw "Reboot acknowledgement was unavailable. Check the device before continuing."
    }
}

function Wait-PoolSlots([string]$IP) {
    $clock = [Diagnostics.Stopwatch]::StartNew()
    Start-Sleep -Seconds 15
    while (($remaining = 60000 - $clock.ElapsedMilliseconds) -gt 0) {
        $timeout = [Math]::Min(3000, $remaining)
        $nextPoll = 60000 - $remaining + $timeout
        try {
            return Get-Slots $IP -Timeout $timeout
        } catch {
            if ($_.Exception.Message -notin @("Device communication failed.", "Could not read pool slots.")) { throw }
            Start-Sleep -Milliseconds ([Math]::Max(0, $nextPoll - $clock.ElapsedMilliseconds))
        }
    }
    throw "Timed out after 60 seconds waiting for port 4028. Run check-pool once the miner is back online."
}

function Initialize-Pool([string]$IP, $Slots, [string]$PoolState) {
    if (!$ConfirmAction) { throw "Pool writes require -ConfirmAction." }
    $poolUrl = $Url
    $worker = $User
    if ($FixBackupSlots) {
        if ($Url -or $User -or (Get-PoolState $Slots[0]) -eq "UNCONFIGURED") {
            throw "Backup sync requires a configured slot 0 and uses its URL and worker."
        }
        $poolUrl = $Slots[0].URL
        $worker = $Slots[0].User
        $indexes = @(1..2 | Where-Object { !(Test-SlotMatch $Slots[$_] $Slots[0]) })
    } else {
        if ($PoolState -ne "UNCONFIGURED" -or (Get-State "pool_locked" $IP)) {
            throw "A pool slot is configured or pool settings are locked."
        }
        $indexes = @(0, 1, 2)
    }
    $secret = [Environment]::GetEnvironmentVariable("AVALON_PASSWORD")
    if ($null -eq $secret) { $secret = "admin" }
    foreach ($field in @($poolUrl, $worker, $Password, $AdminUser, $secret)) {
        if (!$field -or $field -match '[,|=;\s\x00-\x1f\x7f]') {
            throw "Pool fields must be nonempty and free of delimiters and whitespace."
        }
    }
    if ($poolUrl -cnotmatch '\Astratum(?:2)?\+(?:tcp|ssl|tls)://[^/:]+:([0-9]{1,5})\z' -or
        [int]$Matches[1] -lt 1 -or [int]$Matches[1] -gt 65535) {
        throw "Enter a Stratum pool URL with a port from 1 to 65535."
    }
    $account = ($worker -split '\.', 2)[0]
    $addressShaped = ($account -match '^bc1' -and $account.Length -ge 14) -or $account -cmatch '^[13][0-9A-Za-z]{25,34}$'
    if ($addressShaped -and !(Test-BtcAddress $account)) { throw "Worker Bitcoin address checksum is invalid." }
    if ($indexes.Count) {
        Assert-RebootReady $IP
        foreach ($index in $indexes) {
            $wire = @($AdminUser, $secret, $index, $poolUrl, $worker, $Password) -join ','
            $reply = Invoke-Query $IP "setpool" $wire
            $header = $reply.STATUS | Select-Object -First 1
            if ($header.Msg -match 'userpass err|username err') {
                throw "Device rejected administrator credentials. Check them before trying again."
            }
            if (!(Test-Ack $reply "S" 133)) { throw "Device did not acknowledge pool slot $index. Check the slots before retrying." }
        }
        Restart-Nano $IP
        $Slots = @(Wait-PoolSlots $IP)
    }
    $expected = @{URL=$poolUrl; User=$worker}
    $verified = @($Slots | Where-Object { Test-SlotMatch $_ $expected }).Count -eq 3
    if ($verified) { Set-State "pool_locked" $IP $true }
    return @{
        ok=$verified; slots_verified=$verified; pool_locked=$verified
        pool_status=@(Get-PoolSummary $Slots | ForEach-Object { $_.status })
        note="Check Accepted shares again in 1-2 minutes."
    }
}

function Assert-Temperature($reading) {
    if ($null -eq $reading.temp_max -and !$ForceUnknownTemp -and $env:NANO3S_ALLOW_UNKNOWN_TEMP -ne "1") {
        throw "Temperature is unknown. Use -ForceUnknownTemp to explicitly proceed."
    }
    if ($null -ne $reading.temp_max -and $reading.temp_max -ge $MaxSafeTemp) {
        throw "Device is at or above 105 C. Let it cool first."
    }
}

function Get-Status($ip, $slots) {
    $version = (Invoke-Query $ip "version").VERSION | Select-Object -First 1
    $summary = (Invoke-Query $ip "summary").SUMMARY | Select-Object -First 1
    $result = Get-Telemetry $ip
    $result.product = $version.PROD
    $result.firmware = $version.LVERSION
    $result.mhs_av = Get-Number $summary.'MHS av'
    $result.uptime_s = Get-Number $summary.Elapsed
    $result.accepted = Get-Number $summary.Accepted
    $result.best_share = $summary.'Best Share'
    $result.backup_slot_mismatch = Test-BackupMismatch $slots
    $result.pools_summary = @(Get-PoolSummary $slots)
    return $result
}

function Get-RelativeValue([double]$Value, [double]$Low, [double]$High) {
    if ($Low -eq $High) { return 0.5 }
    if ([double]::IsInfinity($High - $Low)) {
        return ($Value / 2 - $Low / 2) / ($High / 2 - $Low / 2)
    }
    return ($Value - $Low) / ($High - $Low)
}

function New-TrendChart([string]$Title, [double[]]$Values, $Low, $High) {
    $marks = ""
    $detail = "No readings"
    if ($Values.Count -gt 0) {
        $culture = [Globalization.CultureInfo]::InvariantCulture
        $detail = "Min $($Low.ToString('G6', $culture)) | Max $($High.ToString('G6', $culture))"
        $points = for ($i = 0; $i -lt $Values.Count; $i++) {
            $x = 36 + [math]::Round(546 * $i / [math]::Max(1, $Values.Count - 1))
            $y = 140 - [math]::Round(112 * (Get-RelativeValue $Values[$i] $Low $High))
            "$x,$y"
        }
        $marks = '<polyline points="{0}"/>' -f ($points -join ' ')
        if ($Values.Count -eq 1) {
            $x, $y = $points -split ','
            $marks = '<circle cx="{0}" cy="{1}" r="4"/>' -f $x, $y
        }
    }
    return ('<section><h2>{0}</h2><p>{1}</p><svg viewBox="0 0 600 160" role="img" aria-label="{0}">' +
        '<path d="M36 28H582 M36 84H582 M36 140H582"/>{2}</svg></section>') -f $Title, $detail, $marks
}

function Get-Trend([string]$IP) {
    $count = [math]::Max(1, [math]::Min($HistoryCap, $Limit))
    $readings = @(Use-HistoryLock {
        $history = Read-Local "history.json"
        if ($history.ContainsKey($IP)) { $history[$IP] | Select-Object -Last $count }
    })
    if (!$readings.Count) {
        $readings = @(Add-History $IP (Get-Status $IP @(Get-Slots $IP)))
    }
    $result = @{samples=$readings.Count}
    $charts = @()
    foreach ($metric in @(
        @{key="temp_max"; name="temp"; title="Chip temperature (C)"}
        @{key="hashrate_ghs_mm"; name="hashrate"; title="Hashrate (GH/s)"}
        @{key="fan_rpm"; name="fan_rpm"}
    )) {
        $key = $metric.key
        $name = $metric.name
        $values = @(foreach ($reading in $readings) { Get-Number $reading.$key })
        # Explicit null returns can enter the pipeline. Keep zeros as valid readings.
        $values = @($values | Where-Object { $null -ne $_ })
        $stats = if ($values.Count) { $values | Measure-Object -Minimum -Maximum -Average }
        $result["${name}_min"] = $stats.Minimum
        $result["${name}_max"] = $stats.Maximum
        if ($metric.title) {
            $result["${name}_avg"] = $stats.Average
            $result["${name}_sparkline"] = -join @(foreach ($value in $values) {
                $fraction = Get-RelativeValue $value $stats.Minimum $stats.Maximum
                $Sparkline[[int][math]::Floor(($Sparkline.Length - 1) * $fraction)]
            })
            if ($Html) { $charts += New-TrendChart $metric.title $values $stats.Minimum $stats.Maximum }
        }
    }
    if ($Html) {
        $page = @'
<!doctype html><html lang="en"><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nano 3S readings</title><style>
body{max-width:48rem;margin:2rem auto;padding:0 1rem;font:16px system-ui;color:#14243a;background:#f2f6fa}
section{background:white;border:1px solid #d7e1ec;border-radius:12px;margin:1rem 0;padding:1rem}
h2,p{margin:.25rem 0 .5rem}svg{display:block;width:100%;height:auto}
path{stroke:#d7e1ec}polyline{fill:none;stroke:#007c80;stroke-width:3;stroke-linejoin:round}
circle{fill:#007c80}</style><h1>Nano 3S readings</h1>
<p>Available readings, oldest to newest.</p>
'@
        Use-HistoryLock { Save-Local "trend_chart.html" ($page + ($charts -join '') + '</html>') -AsText }
        $result.html_path = [IO.Path]::GetFullPath((Join-Path $Root "trend_chart.html"))
    }
    return $result
}

function Get-Diagnosis($ip) {
    $slots = @(Get-Slots $ip)
    $data = Get-Status $ip $slots
    $base = Get-State "baseline" $ip
    $temp = $data.temp_max
    $rate = $data.hashrate_ghs_mm
    function New-Warning($code, $message, $severity="warning") {
        return @{code=$code; message=$message; severity=$severity}
    }
    $warnings = @(
        if ($null -eq $temp) { New-Warning TEMP_UNKNOWN "Check temperature sensor." }
        elseif ($temp -ge $MaxSafeTemp) { New-Warning TEMP_CRITICAL "Let the device cool immediately." critical }
        elseif ($temp -ge 98) { New-Warning TEMP_HIGH "Check ventilation." }
        if ($data.workmode -and $base.workmode -eq $data.workmode) {
            $oldTemp = Get-Number $base.temp_max
            $oldRate = Get-Number $base.hashrate_ghs_mm
            if (!$base.cold_start_baseline -and $null -ne $temp -and $null -ne $oldTemp -and ($temp - $oldTemp) -ge 8) {
                New-Warning TEMP_DRIFT_UP "Clean the dust filter and check airflow."
            }
            if ($null -ne $rate -and $oldRate -gt 0 -and $rate -le ($oldRate * 0.88)) {
                New-Warning HASHRATE_DROP "Check the dust filter, power supply and pool."
            }
        }
        switch (Get-OverallPoolState $slots) {
            "UNCONFIGURED" { New-Warning POOL_UNCONFIGURED "Configure a pool." }
            "CONFIGURED_NOT_ALIVE" { New-Warning POOL_NOT_ALIVE "Check pool connectivity." }
        }
        if ($data.backup_slot_mismatch) { New-Warning POOL_BACKUP_MISMATCH "Review backup slots." }
        if ($data.fan_rpm -eq 0 -and ($rate -gt 0 -or ($data.workmode -and !$data.softoff))) {
            New-Warning FAN_ZERO_RPM "Check fan immediately." critical
        }
    )
    [void](Add-History $ip $data)
    return $data + @{ip=$ip; ok=$true; healthy=($warnings.Count -eq 0); warnings=$warnings}
}

function Get-Inspections {
    $items = @(foreach ($aliasName in (Read-Local "devices.json").Keys) {
        $ip = $null
        try {
            $ip = Get-Target $aliasName
            Get-Diagnosis $ip
        } catch {
            @{ip=$ip; ok=$false; healthy=$false; warnings=@(); error="Inspection failed."}
        }
    })
    return @{ok=$true; all_healthy=($false -notin $items.healthy); devices=$items}
}

function Get-Schedule($ip) {
    $actions = @("preset quiet", "preset cool", "preset balanced", "mode eco", "mode standard",
                 "mode super", "led off", "led warm", "fan auto")
    if ($HasWeekendNight -ne $HasWeekendDay) { throw "Provide both weekend night and weekend day." }
    $groups = @(@{prefix=""; days="*"; frequency="DAILY"; night=$Night; day=$Day})
    if ($HasWeekendNight) {
        $groups = @(
            @{prefix="weekdays-"; days="1-5"; frequency="WEEKLY /D MON,TUE,WED,THU,FRI"; night=$Night; day=$Day}
            @{prefix="weekend-"; days="0,6"; frequency="WEEKLY /D SAT,SUN"; night=$WeekendNight; day=$WeekendDay}
        )
    }
    $result = @{ok=$true; cron=@(); schtasks_create=@(); schtasks_delete=@()}
    foreach ($group in $groups) {
        if ($group.night -eq $group.day) { throw "Night and day must differ." }
        foreach ($label in "night", "day") {
            $clock = $group[$label]
            $action = if ($label -eq "night") { $NightAction } else { $DayAction }
            if ($clock -cnotmatch '\A(?:[01][0-9]|2[0-3]):[0-5][0-9]\z' -or
                [Array]::IndexOf($actions, $action) -lt 0) { throw "Use HH:MM and a supported action." }
            $hour, $minute = [int[]]($clock.Split(':'))
            $name = "Nano3S-$ip-$($group.prefix)$label"
            $task = "powershell.exe -NoProfile -Command & (Join-Path `$HOME '.nano3s_poc\nano3s_ctl.ps1') $action -Target $ip"
            $result.cron += "$minute $hour * * $($group.days) python3 `"`$HOME/.nano3s_poc/nano3s_ctl.py`" $action $ip"
            $result.schtasks_create += "schtasks /Create /SC $($group.frequency) /ST $clock /TN $name /TR `"$task`""
            $result.schtasks_delete += "schtasks /Delete /TN $name"
        }
    }
    return $result
}

function Set-FanSpeed($ip, $speed) {
    if (!(Test-Ack (Invoke-Query $ip "ascset" "0,fan-spd,$speed"))) { throw "Device rejected fan setting." }
    if ($speed -eq -1) { Set-State "manual_fan_pct" $ip $null }
    else { Set-State "manual_fan_pct" $ip $speed }
}

function Invoke-Preset($ip, $scene) {
    if ($scene -notin @("quiet", "balanced", "cool")) { throw "Use quiet, balanced or cool." }
    if ($scene -eq "cool") {
        Assert-Temperature (Get-Telemetry $ip)
        $null = Invoke-Setting $ip fan 70
    }
    $level = if ($scene -eq "quiet") { "eco" } else { "standard" }
    $modeResult = Invoke-Setting $ip mode $level
    $result = @{ok=$true}
    if ($scene -ne "cool") {
        $null = Invoke-Setting $ip fan auto
        $light = if ($scene -eq "quiet") { "off" } else { "warm" }
        $result = Invoke-Setting $ip led $light $true
    }
    if ($modeResult.notes) {
        $result.notes = @($modeResult.notes) + @($result.notes | Where-Object { $_ })
    }
    return $result + (Get-Telemetry $ip)
}

function Invoke-Setting($ip, $kind, [string]$Arg1, $optional=$false) {
    switch ($kind) {
        "mode" {
            if (!$ModeIds.ContainsKey($Arg1)) { throw "Use eco, standard or super." }
            $mode = $ModeIds[$Arg1]
            if ($mode -eq 2) {
                $manual = Get-State "manual_fan_pct" $ip
                if ($null -ne $manual -and $manual -lt 50) { throw "Manual fan is currently set below 50%. Run fan auto or fan 50-100 before switching to Super." }
            }
            $before = $null
            if ($mode -ne 0) {
                $before = Get-Telemetry $ip
                Assert-Temperature $before
            }
            if (!(Test-Ack (Invoke-Query $ip "ascset" "0,workmode,set,$mode"))) { throw "Device rejected workmode." }
            $result = @{ok=$true; workmode=$Modes[$mode]}
            if ($mode -eq 1 -and $before.workmode -eq "super" -and $before.temp_max -ge 88) {
                $result.notes = @("高温退档建议先手动 fan 60 降温 1–2 分钟再恢复自动风扇")
            }
            if ($mode -eq 2) { $result.note = "Super reaches about 100 C and takes about 100 seconds to stabilize." }
            return $result
        }
        "led" {
            $value = if ($Arg1 -eq "raw") { $RawArgs } else { $LedPresets[$Arg1] }
            if ($value -cnotmatch '\A[0-9A-Za-z_\-]+\z') {
                throw "Use a listed LED preset or raw letters, digits, underscores and hyphens."
            }
            $reply = Invoke-Query $ip "ascset" "0,ledset,$value"
            $header = $reply.STATUS | Select-Object -First 1
            if ($header.Msg -match 'not in \((?:day|dark|day\|dark)\)mode now') {
                $note = "Adjust light once in the official Avalon Family App to unlock remote LED control."
                if ($optional) { return @{ok=$true; led_skipped=$true; led_note=$note} }
                throw $note
            }
            if (!(Test-Ack $reply "I" 118)) { throw "Device rejected LED setting." }
            return @{ok=$true; notes=@("灯光状态可能有 8–12 秒延迟生效，建议稍等约 10 秒后再回读")}
        }
        "fan" {
            $result = @{ok=$true}
            $Arg1 = $Arg1.Trim()
            if ($Arg1 -eq "auto") {
                $before = Get-Telemetry $ip
                $temp = if ($before.workmode -in @("eco", "standard")) { $before.temp_max }
                $rpm = Get-Number $before.fan_rpm
                $result.fan_rpm_before = $rpm
                if ($null -ne $temp -and $temp -lt 85.0 -and ($null -eq $rpm -or $rpm -gt 900)) {
                    Set-FanSpeed $ip 15
                    Start-Sleep -Seconds 10
                } elseif ($null -ne $temp -and $temp -lt $MaxSafeTemp -and $null -ne $rpm -and $rpm -gt 1800) {
                    Set-FanSpeed $ip 40
                    Start-Sleep -Seconds 6
                }
                $speed = -1
                $delay = 6
            } else {
                $speed = 0
                if ($Arg1 -notmatch '\A[0-9]+\z' -or !([int]::TryParse($Arg1, [ref]$speed)) -or $speed -lt 15 -or $speed -gt 100) {
                    throw "Use auto or a fan percentage from 15 to 100."
                }
                if ($speed -lt 50) {
                    $reading = Get-Telemetry $ip
                    if ($reading.workmode -eq "super") { throw "Manual fan below 50% is blocked in Super mode to protect the chip. Switch to eco/standard or use auto/50-100." }
                    Assert-Temperature $reading
                }
                $delay = 15
            }
            Set-FanSpeed $ip $speed
            Start-Sleep -Seconds $delay
            $reading = Get-Telemetry $ip
            $result.fan_rpm = $reading.fan_rpm
            $result.fan_ratio = $reading.fan_ratio
            return $result
        }
    }
}

function Invoke-Control {
    switch ($Command) {
        "discover" { return Find-Nano }
        "list" { return Read-Local "devices.json" }
        "add" {
            if (!$Arg1 -or !(Test-Lan $Arg2)) { throw "Provide an alias and RFC1918 IPv4 address." }
            $devices = Read-Local "devices.json"
            $devices[$Arg1] = @{ip=$Arg2}
            Save-Local "devices.json" $devices
            return @{ip=$Arg2}
        }
    }
    if ($Command -eq "power" -and $Arg1 -eq "off" -and !$ConfirmAction) {
        throw "Soft power off requires -ConfirmAction."
    }
    if ($Command -eq "doctor" -and $All) { return Get-Inspections }
    $name = if ($Target) { $Target } elseif ($Command -in @("mode", "fan", "led", "raw", "preset", "power")) { $Arg2 } else { $Arg1 }
    $ip = Get-Target $name
    switch ($Command) {
        "power" {
            if ($Arg1 -notin @("on", "off")) { throw "Power state must be on or off." }
            return Invoke-SoftPower $ip ($Arg1.ToLowerInvariant())
        }
        "status" {
            $result = Get-Status $ip @(Get-Slots $ip)
            if ($SaveBaseline) {
                if ($null -ne $result.uptime_s -and $result.uptime_s -lt 600) {
                    $result.cold_start_baseline = $true
                }
                Set-State "baseline" $ip $result
            }
            [void](Add-History $ip $result)
            return $result
        }
        "trend" { return Get-Trend $ip }
        { $_ -in @("check-pool", "init-pool") } {
            $slots = @(Get-Slots $ip)
            $poolState = Get-OverallPoolState $slots
            if ($Command -eq "init-pool") { return Initialize-Pool $ip $slots $poolState }
            $configured = $poolState -ne "UNCONFIGURED"
            if ($configured) { Set-State "pool_locked" $ip $true }
            return @{
                pool_state=$poolState; action=$(if ($configured) { "SKIP" } else { "INIT_REQUIRED" })
                pool_locked=($configured -or (Get-State "pool_locked" $ip))
                backup_slot_mismatch=(Test-BackupMismatch $slots); pools_summary=@(Get-PoolSummary $slots)
            }
        }
        "doctor" { return Get-Diagnosis $ip }
        "schedule" { return Get-Schedule $ip }
        "preset" { return Invoke-Preset $ip $Arg1 }
        { $_ -in @("mode", "led", "fan") } { return Invoke-Setting $ip $Command $Arg1 }
        "reboot" {
            if (!$ConfirmAction) { throw "Reboot requires -ConfirmAction." }
            Assert-RebootReady $ip
            Restart-Nano $ip
            return @{ok=$true}
        }
        "raw" {
            if ($Arg1 -in $BlockedRawTokens -or $Arg1 -notin @("version", "summary", "pools", "estats", "stats", "devs")) {
                throw "Raw commands are limited to supported read-only queries."
            }
            if ($Arg1 -eq "pools") { return @{pools_summary=@(Get-PoolSummary @(Get-Slots $ip))} }
            if ($Arg1 -in @("estats", "stats", "devs")) { return Get-Telemetry $ip }
            $reply = Invoke-Query $ip ($Arg1.ToLowerInvariant())
            $record = $reply.($Arg1.ToUpperInvariant()) | Select-Object -First 1
            foreach ($key in @("DNA", "MAC", "URL", "User")) {
                if ([string]$record.$key -cne "") { $record.$key = "***" }
            }
            return $record
        }
        default { throw "Unknown command. Run help for available commands." }
    }
}

if ($Command -in @("help", "--help", "-h")) {
    Write-Output "Commands: discover [-Subnet], add ALIAS IP, list, status [-SaveBaseline], check-pool, init-pool [-ConfirmAction] [-FixBackupSlots], mode LEVEL, led PRESET, fan VALUE, preset quiet|cool|balanced, doctor [-All], trend [-Target IP] [-Limit N] [-Html], schedule -Night HH:MM -Day HH:MM [-NightAction ACTION] [-DayAction ACTION] [-WeekendNight HH:MM -WeekendDay HH:MM], reboot [-ConfirmAction], power on|off [-ConfirmAction], raw COMMAND. Trend uses the latest 24 samples by default (range 1-200). Use -Target for an IP or alias."
    exit 0
}

try {
    $result = Invoke-Control
} catch {
    $message = if ($_.Exception.GetType() -eq [System.Management.Automation.RuntimeException]) {
        $_.Exception.Message
    } else { "Device communication or local state access failed." }
    $result = @{ok=$false; error=$message}
}
$result | ConvertTo-Json -Depth 12
if ($result.ok -eq $false) { exit 1 }
```
