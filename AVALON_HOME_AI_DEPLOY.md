# Avalon Home 全家桶日常控制 · v0.2.0

本版实测固件为 Nano 3S (`25021401_56abae7`)、Mini 3 (`25022401_cb28ba7`) 和 Avalon Q (`25052001_a17c396`)。设备能力以当前实测固件为准，后续官方新版固件如有新增支持，欢迎在 GitHub Discussions 反馈。

## 准备与首次摸底

- 电脑和矿机须在同一家庭局域网。将附录 A 保存为用户主目录下 `.avalon_home_poc/SKILL.md`，在同一目录保存附录 B 的 Python 3.8+ 标准库脚本或附录 C 的 Windows PowerShell 5.1 原生脚本。可用环境变量 `AVALON_HOME_DIR` 指定状态目录。PowerShell 脚本、状态文件和输出使用 UTF-8 无 BOM，Python 标准输出为 ASCII。
- `discover` 向 UDP 10001 广播，逐个查询候选地址的 `version`。没有识别结果时，回退扫描本地 RFC1918 IPv4 /24。也可用 `--subnet` 或 `-Subnet` 指定私网 /24。识别优先看 `MODEL`、`PROD`、`Type`，这些字段没有型号指纹时再看 `LVERSION`。查不到型号或身份字段互相冲突的设备使用 `unknown`。
- `devices.json` 保存每台机器的地址、型号、固件和配置档。发现只返回候选，不写登记表。核对归属后逐台用 `add IP [--name NAME]` 或 `add IP [-Name NAME]` 登记，`--all` / `-All` 仅操作已授权登记地址。控制前在官方 Avalon Family App 核对识别结果和目标，发现陌生设备时先核实授权。

可直接把本文件交给能保存文件和运行本机命令的 AI 助手，并发送以下提示词。

> 请按本指南部署 Avalon Home 控制脚本，先只读发现设备。列出候选设备和识别出的型号，等我确认设备归属后再登记，并运行一次只读状态检查。

## 日常用法

将表中的子命令接在 `python3 avalon_home_ctl.py` 或 `powershell -NoProfile -File .\avalon_home_ctl.ps1` 后。Python 把目标写作最后一个位置参数，PowerShell 可用 `-Target`。设备地址或别名均可。只登记一台设备时可省略目标。群控对每个已登记地址执行一次并逐台返回结果。

| 用途 | Python | PowerShell |
| --- | --- | --- |
| 只读发现、列表、授权登记 | `discover [--subnet CIDR]`、`list`、`add IP [--name NAME] [--profile nano3s\|mini3\|avalonq]` | `discover [-Subnet CIDR]`、`list`、`add IP [-Name NAME] [-Profile nano3s\|mini3\|avalonq]` |
| 硬件摸底 | `probe [target\|--all]` | `probe [-Target NAME\|-All]` |
| 状态和基线 | `status [target\|--all] [--save-baseline]` | `status [-Target NAME\|-All] [-SaveBaseline]` |
| 体检 | `doctor [target\|--all]` | `doctor [-Target NAME\|-All]` |
| 趋势 | `trend [target] [--limit N] [--html]` | `trend [-Target NAME] [-Limit N] [-Html]` |
| 情景 | `preset quiet\|cool\|balanced\|efficient\|boost [target\|--all]` | `preset quiet\|cool\|balanced\|efficient\|boost [-Target NAME\|-All]` |
| 档位 | `mode eco\|standard\|super [target]` | `mode eco\|standard\|super [-Target NAME]` |
| 风扇 | `fan auto\|15..100 [target]` | `fan auto\|15..100 [-Target NAME]` |
| 灯光 | `led off\|warm\|blue\|white\|green\|red [target]` | `led off\|warm\|blue\|white\|green\|red [-Target NAME]` |
| 实验性软关机与唤醒（不含 Nano 3S） | `power off [target] --confirm` 或 `power on [target]` | `power off [-Target NAME] -ConfirmAction` 或 `power on [-Target NAME]` |
| 定时预览 | `schedule [target\|--all] --night 22:30 --day 07:00 [--weekend-night 23:30 --weekend-day 09:00]` | `schedule [-Target NAME\|-All] -Night 22:30 -Day 07:00 [-WeekendNight 23:30 -WeekendDay 09:00]` |
| 查询矿池 | `check-pool [target]` | `check-pool [-Target NAME]` |
| 初始化矿池 | `init-pool [target] --url URL --user WORKER --confirm` | `init-pool [-Target NAME] -Url URL -User WORKER -ConfirmAction` |
| 重启 | `reboot [target] --confirm` | `reboot [-Target NAME] -ConfirmAction` |
| 原始查询 | `raw CMD [target]` | `raw CMD [-Target NAME]` |

`raw` 只接受 `version`、`summary`、`pools`、`estats`、`stats` 和 `devs`，状态类查询返回统一遥测。硬件摸底隐藏标识和矿池凭据，保留三槽状态和扩展字段清单。开机不足 10 分钟的冷机基线不用于温漂诊断，请在稳态后补存。基线包括档位、风扇设定（固件或本地记录可知时）、当前风扇读数与 Nano 3S 灯光状态。操作前对照 App 记录固件未提供的原设置，清楚区分手动风扇设定和实时转速百分比。

`status` 与 `doctor` 自动记录每台最近 200 条遥测。风扇保留 Fan1–Fan4 各路读数，代表转速取最小正转速，无正值时取首路。运行期间任何已报告风扇为零均提示 `FAN_ZERO_RPM`。趋势默认取最近 24 条，无历史时现场读一次。离线图仅含采样数值，`trend_chart.html` 每次生成时更新。为多台设备保留图表时，请在导出下一台之前保存当前图表。

`doctor` 也检查矿池份额。至少提交 20 份且拒绝率达到 5% 时提示检查 Wi-Fi 和矿池延迟。设备运行满 10 分钟仍有算力但接受份额为零时提示检查矿池配置和 Wi-Fi。

## 型号配置与安全边界

| 配置档 | 最高温度保护 | 手动风扇范围 | 灯光 |
| --- | --- | --- | --- |
| Nano 3S | 105°C | 15%–100% | 六种设置 |
| Mini 3 | 105°C | 50%–100% | 无 |
| Avalon Q、未知型号 | 90°C | 50%–100% | 无 |

- Mini 3 的芯片峰值温度达到 100°C 时，`doctor` 提示 `TEMP_HIGH`，达到 105°C 时提示 `TEMP_CRITICAL`。97–99°C 时可从节能档切回标准档。
- 任何机型的温度缺测或达到保护阈值时，仍可切节能档或从高功耗退至标准档。高功耗档要求风扇转速有效且大于零，手动风扇低于 50% 时双向联锁。恢复自动或设置至少 50% 并收到固件确认后，才能解除本地低风速记录。自动风扇由固件接管，查看后续状态确认转速变化。
- Nano 3S 的安静情景依次切节能档、恢复自动风扇并熄灯。降温情景先设 70% 风扇再切标准档。均衡情景切标准档、恢复自动风扇并设暖灯。其他型号的安静和均衡只切档，降温切标准档并尝试 70%，固件拒绝手动风扇时会注明。强劲情景切高功耗档。Nano 3S 灯光可能延迟 8–12 秒，约 10 秒后回读。如提示解锁灯光，请先在官方 Avalon Family App 调一次灯，再重试。
- 能效情景（`efficient`）使用 Nano 3S 社区实测设定，依次切标准档、设 54% 风扇并熄灯。Mini 3、Avalon Q 和未知型号切标准档并将风扇设为自动。
- 软关机须用户明确确认并有人在机旁。Nano 3S 当前实测固件不支持 TCP 4028 软开关机。其他配置档实验性探测先用矿机时间加 5 秒的格式，拒绝后尝试无时间戳格式。接收确认后等待 8 秒复查遥测，需核对固件返回与实际待机或唤醒。远程唤醒失败时用机身键或官方 App。若固件拒绝软关机，可用额定负载符合要求的智能插座作为现场备选。先退到节能档，并按设备手册完成散热与停机，确认后再切插座电源。
- 改矿池和重启须用户二次确认。初始化须能读取全部三槽，且尚未配置和锁定。备用槽同步用 `--fix-backup-slots` 或 `-FixBackupSlots`，沿用槽 0 的地址和账号。管理员口令在本机通过 `AVALON_PASSWORD` 提供，缺省采用出厂默认值。写入后重启并复查三槽。重启冷却期为 300 秒。
- 定时预览直接读取本机电脑系统时间与时区，无需 IP 定位或云端账号，也不会创建系统定时任务。对单台或全组预览时，每台返回 `weekdays`、`weekend` 及 `timezone_source`，并在 `local_time` 显示预览时的本机时间和 UTC 偏移。各组时间使用 24 小时制，同组夜间与日间时间须不同。周末参数须成对提供，省略时沿用工作日时间。`daily` 保留原格式并显示工作日时间。使用完毕后按需恢复设备和电脑原设置。

## 5G 远程中继

外出时可用手机通过 5G 接入已授权且受保护的 AI 会话，由家中常开的局域网电脑执行本指南的本机命令。控制前核对目标设备，勿把矿机控制端口暴露到公网。

## 附录 A · `SKILL.md`

```markdown
---
name: avalon-home-control
description: Inspect and control authorized Avalon Home devices on a private LAN.
---

# Avalon Home 全家桶控制

从同目录使用 `avalon_home_ctl.py` 或 `avalon_home_ctl.ps1`。discover 只读，不写 devices.json。核对归属后逐台用 `add IP [--name NAME]` 或 `add IP [-Name NAME]` 授权登记。用 list 复核，`--all` / `-All` 仅操作已登记设备。再用 `status --all --save-baseline` 或 `status -All -SaveBaseline` 保存原设置。对风扇和灯光信息缺失或只报告实时数据的设备，请在官方 App 核对并记录原来的开关和设定。用 `probe`、`doctor` 和 `check-pool` 进行只读摸底。首轮若开机不足 10 分钟，稳态后补存基线。冷机基线不触发 TEMP_DRIFT_UP。群控前确认整组归属和操作范围。
使用 quiet、cool、balanced、efficient、boost 情景前核对每台的安全边界。efficient 将 Nano 3S 切至标准档、设 54% 风扇并熄灯，其他型号使用标准档与自动风扇。未知温度、过热或风扇数据异常时停止升档。即使未知温度或过热也可切 eco 或从 super 退至 standard。Nano 3S 灯光可能延迟 8–12 秒，约 10 秒后回读。Nano 3S 当前实测固件不支持 TCP 4028 软开关机。
软关机、改矿池和重启均需用户明确确认，其中软关机需有人在机旁。记录软开关机的返回状态、编号、提示和现场观察。现场不能唤醒时引导用户使用机身键或官方 App。定时支持单台或全组预览，工作日与周末可分别设定安静和均衡时间。周末参数须成对提供，省略时沿用工作日时间。按本机电脑系统时间与时区解释，无需 IP 定位或云端账号，也不会创建系统定时任务。
需要恢复时按安全顺序逐台恢复原档位、风扇、灯光并复核。低于 50% 的原手动风扇设定仅在已核实恢复节能或标准档后恢复。若应用无法恢复自定义灯光，用官方 App 核对并恢复。如需留存趋势，运行 `trend` 导出本地离线图。
分享诊断结果前隐藏设备编号、硬件地址、网络地址、矿池地址、账号和口令。使用稳定的匿名设备编号对应同一台机器，保留型号、固件、脱敏后的观测与返回状态。
```

## 附录 B · `avalon_home_ctl.py`

```python
#!/usr/bin/env python3
import argparse
from concurrent.futures import ThreadPoolExecutor
from contextlib import contextmanager
from datetime import datetime
import hashlib
import ipaddress
import json
import math
import os
from pathlib import Path
import re
import socket
import sys
import tempfile
import time

PORT = 4028
LAN = tuple(map(ipaddress.ip_network, ("10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")))
MODES = ("eco", "standard", "super")
MODE_IDS = {name: i for names in (MODES, ("low", "mid", "high")) for i, name in enumerate(names)}
READ_ONLY = {"version", "summary", "pools", "estats", "stats", "devs"}
BASE58 = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
SECRET_KEYS = {"DNA", "MAC", "URL", "USER", "PASSWORD", "PASS", "SERIAL", "SERIALNUMBER",
               "SN", "DEVICEID", "HARDWAREADDRESS", "WORKER", "TOKEN"}
BECH32 = "qpzry9x8gf2tvdw0s3jn54khce6mua7l"
SPARKLINE = "_.-:=+*#"


LED = {
    "off": "0-46-100-0-23-115",
    "warm": "1-46-100-115-92-61",
    "blue": "1-46-100-0-23-115",
    "white": "1-46-100-115-115-115",
    "green": "1-46-100-0-115-36",
    "red": "1-46-100-115-18-18",
}



NANO_PRESETS = {
    "quiet": (("mode", "eco"), ("fan", "auto"), ("led", "off")),
    "cool": (("fan", "70"), ("mode", "standard")),
    "balanced": (("mode", "standard"), ("fan", "auto"), ("led", "warm")),
    "efficient": (("mode", "standard"), ("fan", "54"), ("led", "off")),
    "boost": (("mode", "super"),),
}
STANDARD_PRESETS = {
    "quiet": (("mode", "eco"),),
    "cool": (("mode", "standard"), ("fan", "70")),
    "balanced": (("mode", "standard"),),
    "efficient": (("mode", "standard"), ("fan", "auto")),
    "boost": (("mode", "super"),),
}
PROFILES = {
    "nano3s": dict(max_safe_temp=105.0, min_fan=15, super_min_fan=50,
                   has_led=True, presets=NANO_PRESETS),
    "mini3": dict(max_safe_temp=105.0, min_fan=50, super_min_fan=50,
                  has_led=False, presets=STANDARD_PRESETS),
    "avalonq": dict(max_safe_temp=90.0, min_fan=50, super_min_fan=50,
                    has_led=False, presets=STANDARD_PRESETS),
    "unknown": dict(max_safe_temp=90.0, min_fan=50, super_min_fan=50,
                    has_led=False, presets=STANDARD_PRESETS),
}
MODELS = {"nano3s": "Avalon Nano 3S", "mini3": "Avalon Mini 3",
          "avalonq": "Avalon Q", "unknown": "Unknown"}
MODEL_PATTERNS = {
    "nano3s": r"(?<![a-z0-9])(?:avalon[ _-]*)?nano[ _-]*3s(?![a-z])",
    "mini3": r"(?<![a-z0-9])(?:avalon[ _-]*)?mini[ _-]*3(?![a-z0-9])",
    "avalonq": r"(?<![a-z0-9])avalon[ _-]*q(?![a-z])|^q(?:$|[ _-]|[0-9])",
}
GROUP_COMMANDS = {"probe", "status", "doctor", "preset", "schedule"}
DEVICE_WRITES = {"preset", "mode", "fan", "led", "power", "init-pool", "reboot"}


def state_dir():
    location = os.getenv("AVALON_HOME_DIR", "").strip()
    return Path(location).expanduser() if location else Path.home() / ".avalon_home_poc"


def load(name):
    try:
        return json.loads((state_dir() / name).read_text(encoding="utf-8-sig"))
    except FileNotFoundError:
        return {}


def save(name, value):
    write_local(name, json.dumps(value, ensure_ascii=False))


def write_local(name, content):
    directory = state_dir()
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=directory, delete=False) as stream:
        tmp = Path(stream.name)
        try:
            stream.write(content)
            stream.close()
            tmp.replace(directory / name)
        finally:
            tmp.unlink(missing_ok=True)


@contextmanager
def local_lock(name):
    directory = state_dir()
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)
    with (directory / name).open("a+b") as stream:
        # Both controllers use an exclusive OS lock on the first byte.
        stream.seek(0)
        if os.name == "nt":
            import msvcrt
            msvcrt.locking(stream.fileno(), msvcrt.LK_LOCK, 1)
        else:
            import fcntl
            fcntl.lockf(stream, fcntl.LOCK_EX, 1)
        yield


def lan(ip):
    if not isinstance(ip, str):
        return False
    try:
        addr = ipaddress.IPv4Address(ip)
    except ValueError:
        return False
    return str(addr) == ip and any(addr in net for net in LAN)


def entry_ip(entry):
    return entry.get("ip") if isinstance(entry, dict) else entry


def target(name):
    devices = load("devices.json")
    if name is None:
        ips = {entry_ip(entry) for entry in devices.values()}
        if len(ips) != 1:
            raise ValueError("Specify an IP or alias, or use --all for group commands.")
        name = next(iter(ips))
    ip = name if lan(name) else entry_ip(devices.get(name, name))
    if not lan(ip):
        raise ValueError("Target must be an RFC1918 IPv4 address or a registered alias.")
    return ip


def identity(version):
    fields = {key.upper(): str(value).strip() for key, value in version.items() if value is not None}
    detected = "unknown"
    for keys in (("MODEL", "PROD", "TYPE"), ("LVERSION",)):
        matches = {name for key in keys for name, pattern in MODEL_PATTERNS.items()
                   if re.search(pattern, fields.get(key, ""), re.I)}
        if matches:
            if len(matches) == 1:
                detected = matches.pop()
            break
    model = MODELS[detected]
    if detected == "unknown":
        model = next((fields[key] for key in ("MODEL", "PROD", "TYPE") if fields.get(key)), model)
    return dict(model=redact_message(model), firmware=redact_message(fields.get("LVERSION") or None),
                profile=detected)


def override_for(devices, ip):
    return next((entry["profile_override"] for entry in devices.values()
                 if isinstance(entry, dict) and entry.get("ip") == ip
                 and entry.get("profile_override") in PROFILES), None)


def device_info(ip, version=None):
    if version is None:
        version = read_version(ip)
    if not version:
        raise ValueError("No readable version response.")
    info = dict(ip=ip, **identity(version))
    override = override_for(load("devices.json"), ip)
    if override:
        info.update(profile=override, profile_override=override)
    return info


def probe_ip(ip):
    try:
        version = read_version(ip, timeout=0.5)
        if set(map(str.upper, version)) & {"TYPE", "PROD", "MODEL", "LVERSION"}:
            return dict(ip=ip, **identity(version))
    except (OSError, ValueError):
        pass
    return None


def register(devices, device, alias=None, override=None):
    ip = device["ip"]
    names = [name for name, entry in devices.items() if entry_ip(entry) == ip]
    override = override or override_for(devices, ip)
    if override:
        device.update(profile=override, profile_override=override)
    if alias is not None:
        names.append(alias)
        if ip in names and alias != ip:
            devices.pop(ip, None)
            names = [name for name in names if name != ip]
    for name in names or [ip]:
        devices[name] = device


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
            if chunk.endswith(b"\0"):
                break
    return b"".join(chunks).decode("utf-8", "replace")


PACKED_FIELD = re.compile(r"^MM ID0(?:$|:)|HBinfo", re.I)
PACKED_PAIR = re.compile(r"(\w+)\s*(?:\[\s*([^\[\]]*)\]|[=:]\s*'?([^\s,'\[\]]+))")


def parse_avalon_response(raw):
    raw = raw.rstrip("\x00\r\n ")
    try:
        reply = json.loads(raw, strict=False)
        if not isinstance(reply, dict):
            return {}
        if any(map(PACKED_FIELD.search, reply)):
            return {"STATS": [reply]}
        return {key.upper(): value for key, value in reply.items()}
    except json.JSONDecodeError:
        result = {}
        for section in raw.split("|"):
            fields = {k.strip(): v for k, sep, v in (item.partition("=") for item in section.split(",")) if sep}
            if not fields:
                continue
            keys = {key.upper() for key in fields}
            if any(map(PACKED_FIELD.search, keys)):
                group = "STATS"
            else:
                default = "VERSION" if keys & {"PROD", "MODEL", "TYPE", "LVERSION"} else "SUMMARY"
                group = next(("POOLS" if k == "POOL" else k for k in
                              ("STATUS", "POOL", "STATS", "SUMMARY", "VERSION") if k in keys), default)
            result.setdefault(group, []).append(fields)
        return result


def query(ip, command, parameter=None, timeout=5):
    return parse_avalon_response(send_cgminer(ip, command, parameter, timeout))


def first(reply, key):
    rows = reply.get(key)
    if isinstance(rows, dict):
        return rows
    if isinstance(rows, list) and rows and isinstance(rows[0], dict):
        return rows[0]
    return {}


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
             "user": "***" if pool_pair(slot)[1] else "", "status": redact_message(slot.get("Status"))}
            for i, slot in enumerate(slots)]


def number(value):
    try:
        result = float(str(value).rstrip("%"))
        return result if math.isfinite(result) else None
    except ValueError:
        return None


def secret_key(key):
    normalized = re.sub(r"[^A-Z0-9]", "", key.upper())
    return (normalized in SECRET_KEYS or normalized.startswith(("DNA", "MAC", "URL", "USER", "POOLURL"))
            or normalized.endswith(("PASSWORD", "TOKEN")))


def redact_message(value):
    if not isinstance(value, str):
        return value
    value = re.sub(r"\b(?:[a-z][a-z0-9+.-]*://)\S+", "***", value, flags=re.I)
    value = re.sub(r"(?i)(?<![0-9a-f])(?:[0-9a-f]{2}[:-]){5}[0-9a-f]{2}(?![0-9a-f])", "***", value)
    return re.sub(r"\b(DNA|MAC|URL|User|Password|Serial|SN)\s*(?:[:=]\s*\S+|\[[^\]]*\])",
                  r"\1=***", value, flags=re.I)


def redact_record(value):
    if isinstance(value, dict):
        return {key: "***" if secret_key(key) else redact_record(item) for key, item in value.items()}
    if isinstance(value, list):
        return [redact_record(item) for item in value]
    return redact_message(value)


def read_version(ip, timeout=5):
    reply = query(ip, "version", timeout=timeout)
    rows = reply.get("VERSION", [])
    if isinstance(rows, dict):
        return rows
    return {key: value for row in rows if isinstance(row, dict) for key, value in row.items()}


def temperature(value):
    temp = number(value)
    return None if temp == -273 else temp


def estats_record(ip):
    rows = query(ip, "estats").get("STATS", [])
    return unpack_stats([rows] if isinstance(rows, dict) else rows)


def unpack_stats(rows):
    mm = {}
    def merge(key, value):
        key = key.upper()
        if isinstance(value, str):
            value = value.strip(" '")
        if key in ("TMAX", "MTMAX") and key in mm:
            value = f"{mm[key]} {value}"
        mm[key] = value

    for row in rows or []:
        if not isinstance(row, dict):
            continue
        for key, value in row.items():
            if PACKED_FIELD.search(key):
                for field, bracket, scalar in PACKED_PAIR.findall(str(value)):
                    merge(field, bracket or scalar)
            else:
                merge(key, value)
    return mm


def telemetry(ip, stats=None, profile=None):
    mm = estats_record(ip) if stats is None else unpack_stats([stats])
    temps = [number(x) for key in ("TMAX", "MTMAX") for x in str(mm.get(key, "")).split()]
    peak = max((t for t in temps if t is not None and t > 0), default=temperature(mm.get("OTEMP")))
    mode = dict(zip("012", MODES)).get(str(mm.get("WORKMODE")))
    fan_rpms = {f"Fan{i}": number(mm[f"FAN{i}"]) for i in range(1, 5) if f"FAN{i}" in mm}
    active_rpms = [rpm for rpm in fan_rpms.values() if rpm is not None and rpm > 0]
    fan_rpm = min(active_rpms) if active_rpms else next(iter(fan_rpms.values()), None)
    softoff, rate = number(mm.get("SOFTOFF")), number(mm.get("GHSMM"))
    if rate is None:
        rate = number(mm.get("GHSSPD"))
    standby = softoff == 1 or (bool(softoff) and not rate)
    active = not standby and ((rate or 0) > 0 or mode is not None or softoff == 0)
    result = {
        "workmode": mode, "temp_max": peak, "standby": standby, "otemp": temperature(mm.get("OTEMP")),
        "temp_avg": temperature(mm.get("TAVG")), "temp_target": temperature(mm.get("TART")),
        "itemp": temperature(mm.get("ITEMP")), "fan_rpms": fan_rpms, "fan_rpm": fan_rpm,
        "fan_ratio": number(mm.get("FANR")), "softoff": softoff, "hashrate_ghs_mm": rate,
        "ps": redact_message(mm.get("PS")) if isinstance(mm.get("PS"), (str, int, float)) else None,
        "alerts": ["FAN_ZERO_RPM"] if active and 0 in fan_rpms.values() else [],
    }
    fan_setting = number(mm.get("FANSPD", mm.get("FAN_SPD")))
    result["fan_setting"] = "auto" if fan_setting == -1 else fan_setting
    if profile == "nano3s":
        result.update(led=redact_message(mm.get("LED")), led_user=redact_message(mm.get("LEDUSER")))
    return result


def hardware_probe(ip, version, profile):
    stats = estats_record(ip)
    keys = dict.fromkeys("***" if secret_key(key) else key for key in stats)
    return {"version": redact_record(version), "telemetry": telemetry(ip, stats, profile),
            "pools_summary": pool_summary(read_slots(ip)), "estats_keys": list(keys)}


def soft_power(ip, state, profile):
    if profile == "nano3s":
        return {"ok": False, "supported": False, "error": "Nano 3S stock firmware does not support soft power over TCP 4028. Use the official Avalon Family App, physical power button, a smart plug, or mode eco."}
    try:
        when = float(str(first(query(ip, "summary"), "STATUS").get("When")))
    except (OSError, ValueError):
        when = 0
    base_ts = int(when) if math.isfinite(when) and when >= 1000000000 else int(time.time())
    ts = base_ts + 5
    plain = f"0,soft{state},1"
    attempts = []
    for param in (f"{plain}:{ts}", plain):
        try:
            header = first(query(ip, "ascset", param), "STATUS")
            interrupted = False
        except OSError:
            header = {"Msg": "Connection interrupted before acknowledgement."}
            interrupted = True
        status = header.get("STATUS")
        attempts.append(dict(sent=param, status=status, code=header.get("Code"), msg=redact_message(header.get("Msg"))))
        accepted = status in {"S", "I"}
        if accepted or interrupted:
            time.sleep(8)
            try:
                stats = estats_record(ip)
                post_telemetry = telemetry(ip, stats, profile) if stats else None
            except OSError:
                post_telemetry = None
            expected = state == "off"
            observed = post_telemetry["standby"] if post_telemetry and post_telemetry["softoff"] is not None else None
            result = dict(ok=accepted and observed == expected, supported=True if accepted else None, state=state,
                          sent=param, attempts=attempts, state_verified=observed == expected,
                          reachable_after=post_telemetry is not None, post_telemetry=post_telemetry)
            if interrupted:
                result["error"] = "Soft power acknowledgement was unavailable. Check the device."
            elif not result["state_verified"]:
                result["error"] = "Soft power state could not be verified. Check the device or official App."
            return result
    return dict(ok=False, supported=False, state=state, attempts=attempts,
                error="Firmware rejected soft power over TCP 4028. Use the official App, physical power button, or mode eco.")


def fetch_device_status(ip, info, slots=None):
    summary = first(query(ip, "summary"), "SUMMARY")
    slots = slots if slots is not None else read_slots(ip)
    accepted, rejected = number(summary.get("Accepted")), number(summary.get("Rejected"))
    total_shares = accepted + rejected if accepted is not None and rejected is not None else 0
    result = dict(telemetry(ip, profile=info["profile"]), **info,
                  mhs_av=number(summary.get("MHS av")), accepted=accepted, rejected=rejected,
                  uptime_s=number(summary.get("Elapsed")),
                  reject_rate_pct=round(rejected / total_shares * 100, 2) if total_shares > 0 else None,
                  best_share=number(summary.get("Best Share")), backup_slot_mismatch=backup_mismatch(slots),
                  pools_summary=pool_summary(slots))
    tracked = load("state.json").get("manual_fan_pct", {}).get(ip)
    if result["fan_setting"] is None:
        result["fan_setting"] = tracked
    return result


COLD_NOTE = "Cold baseline: save another baseline after 10 minutes of stable operation."


def doctor(ip, info):
    slots = read_slots(ip)
    data = fetch_device_status(ip, info, slots)
    base = load("state.json").get("baseline", {}).get(ip, {})
    temp, rate = data["temp_max"], data["hashrate_ghs_mm"]
    threshold = PROFILES[info["profile"]]["max_safe_temp"]
    warnings = []

    def warn(code, message, severity="warning"):
        warnings.append(dict(code=code, severity=severity, message=message))

    if temp is None:
        warn("TEMP_UNKNOWN", "Check temperature sensor.")
    elif temp >= threshold:
        warn("TEMP_CRITICAL", "Let the device cool immediately.", "critical")
    elif temp >= threshold - 5:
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
    accepted, rejected = data["accepted"], data["rejected"]
    if (accepted is not None and rejected is not None
            and accepted + rejected >= 20 and data["reject_rate_pct"] >= 5.0):
        warn("POOL_HIGH_REJECT_RATE", "High pool rejection rate; check Wi-Fi stability and pool latency.")
    uptime = data["uptime_s"]
    if rate is not None and rate > 0 and accepted == 0 and uptime is not None and uptime >= 600:
        warn("POOL_NO_ACCEPTED_SHARES", "Device reports hashrate but 0 accepted shares after 10+ minutes; check pool config and Wi-Fi.")
    if "FAN_ZERO_RPM" in data["alerts"]:
        warn("FAN_ZERO_RPM", "Check fan immediately.", "critical")
    record_sample(ip, data)
    if base.get("cold_start_baseline"):
        data["notes"] = [COLD_NOTE]
    return dict(data, ok=True, healthy=not warnings, warnings=warnings)


def record_sample(ip, data):
    mode = data["workmode"]
    sample = {"ts": int(time.time()), "workmode": mode if mode in MODES else None}
    for key in ("temp_max", "hashrate_ghs_mm", "fan_rpm"):
        sample[key] = number(data[key])
    with local_lock("history.lock"):
        history = load("history.json")
        samples = [*history.get(ip, []), sample][-200:]
        history[ip] = samples
        save("history.json", history)
    return samples


def normalized(values, low, high):
    if low == high:
        return [0.5] * len(values)
    return [(value - low) / (high - low) for value in values]


def trend_panel(title, values, heights):
    caption, chart = "No readings.", ""
    if values:
        caption = f"Min {min(values):.6g} &middot; Max {max(values):.6g}"
        points = [(int(24 + 552 * i / max(1, len(values) - 1)), int(134 - 110 * height))
                  for i, height in enumerate(heights)]
        line = " ".join(f"{x},{y}" for x, y in points)
        x, y = points[-1]
        chart = f'''<polyline points="{line}" fill="none" stroke="#1659a5" stroke-width="3" stroke-linejoin="round"/>
<circle cx="{x}" cy="{y}" r="4" fill="#1659a5"/>'''
    return f'''<section><h2>{title}</h2>
<p>{caption}</p>
<svg viewBox="0 0 600 158" role="img" aria-label="{title} over successive readings">
<path d="M24 24H576 M24 79H576 M24 134H576" stroke="#d6e0ed" fill="none"/>
{chart}
</svg></section>'''


def write_trend_chart(panels):
    name = "trend_chart.html"
    write_local(name, """<!doctype html>
<html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width">
<title>Avalon Home trends</title>
<style>
body{font:16px system-ui,sans-serif;background:#eef3fa;color:#192f4c;margin:0}
main{max-width:740px;margin:32px auto;padding:0 16px}
section{background:white;padding:16px 20px;margin:16px 0;border-radius:12px}
h2{margin:0;font-size:18px}p{color:#384f69}svg{display:block;width:100%}
</style>
<main><h1>Avalon Home trends</h1><p>Valid readings in order, oldest first.</p>
""" + "\n".join(panels) + "\n</main></html>\n")
    return str(state_dir() / name)


def trend(ip, limit, html):
    with local_lock("history.lock"):
        samples = load("history.json").get(ip, [])
    if not samples:
        samples = record_sample(ip, fetch_device_status(ip, device_info(ip)))
    samples = samples[-max(1, min(200, limit)):]
    result = {"samples": len(samples)}
    panels = []
    for prefix, key, title in (("temp", "temp_max", "Chip temperature (C)"),
                               ("hashrate", "hashrate_ghs_mm", "Hashrate (GH/s)"),
                               ("fan_rpm", "fan_rpm", None)):
        values = [value for sample in samples if (value := number(sample.get(key))) is not None]
        low, high = min(values, default=None), max(values, default=None)
        result.update({prefix + "_min": low, prefix + "_max": high})
        if title is not None:
            heights = normalized(values, low, high)
            result[prefix + "_avg"] = sum(values) / len(values) if values else None
            result[prefix + "_sparkline"] = "".join(SPARKLINE[int(height * 7)] for height in heights)
            if html:
                panels.append(trend_panel(title, values, heights))
    if html:
        result["html_path"] = write_trend_chart(panels)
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
    return {"devices": found}


def change_state(ip, **updates):
    with local_lock("state.lock"):
        state = load("state.json")
        for key, value in updates.items():
            table = state.setdefault(key, {})
            if value is None:
                table.pop(ip, None)
            else:
                table[ip] = value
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
    if not all(slots):
        raise ValueError("Pool writes require all three slots to be reported.")
    active = pool_pair(slots[0])
    if args.fix_backup_slots:
        if args.url is not None or args.user is not None or pool_state(slots[0]) == "UNCONFIGURED":
            raise ValueError("Backup sync requires a configured slot 0 and uses its URL and worker.")
        url, user = active
        indexes = [i for i in (1, 2) if pool_pair(slots[i]) != active]
    else:
        if (state != "UNCONFIGURED" or any(bool(url) != bool(user) for url, user in map(pool_pair, slots))
                or load("state.json").get("pool_locked", {}).get(ip)):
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
            "pool_status": [redact_message(slot.get("Status")) for slot in slots],
            "note": "Check Accepted shares again in 1-2 minutes."}


def assert_temperature(data, profile):
    threshold = profile["max_safe_temp"]
    temp = data["temp_max"]
    if temp is None:
        raise ValueError("Temperature is unknown. Check the device before proceeding.")
    if temp >= threshold:
        raise ValueError(f"Device is at or above {threshold:g} C. Let it cool first.")


def switch_mode(ip, level, profile):
    notes = []
    mode = MODE_IDS[level]
    if mode != 0:
        data = telemetry(ip)
        if mode == 1 and data["workmode"] == "super":
            if profile["has_led"] and (data["temp_max"] or 0) >= 88:
                notes.append("To avoid temperature rebound, try fan 60 for 1-2 minutes before restoring fan auto.")
        else:
            assert_temperature(data, profile)
        if mode == 2:
            manual = load("state.json").get("manual_fan_pct", {}).get(ip)
            settings = (number(manual), number(data["fan_setting"]))
            if any(pct is not None and pct < profile["super_min_fan"] for pct in settings):
                raise ValueError("Super requires auto fan or a manual fan of at least 50%.")
            if not data["fan_rpms"] or any(rpm is None or rpm <= 0 for rpm in data["fan_rpms"].values()):
                raise ValueError("Super requires valid, positive fan RPM readings.")
    if not ack(query(ip, "ascset", f"0,workmode,set,{mode}")):
        raise ValueError("Device rejected workmode.")
    return {"ok": True, "workmode": MODES[mode], "notes": notes}


def set_fan(ip, value, profile):
    minimum = profile["min_fan"]
    if value.lower() == "auto":
        speed = -1
    elif re.fullmatch(r"[0-9]{2,3}", value) and minimum <= int(value) <= 100:
        speed = int(value)
    else:
        raise ValueError(f"Use auto or an integer fan percentage from {minimum} to 100.")
    if 0 <= speed < profile["super_min_fan"]:
        data = telemetry(ip)
        if data["workmode"] not in ("eco", "standard"):
            raise ValueError("Fan below 50% requires a verified Eco or Standard mode.")
        assert_temperature(data, profile)
        # Keep the interlock engaged if delivery succeeds but the acknowledgement is lost.
        change_state(ip, manual_fan_pct=speed)
    if not ack(query(ip, "ascset", f"0,fan-spd,{speed}")):
        return {"ok": False, "supported": False, "error": "Firmware rejected fan-spd."}
    setting = "auto" if speed == -1 else speed
    change_state(ip, manual_fan_pct=setting)
    return {"ok": True, "supported": True, "fan_pct": setting}


def light(ip, color, profile):
    if not profile["has_led"]:
        return {"ok": False, "supported": False, "error": "LED control is unavailable for this profile."}
    reply = query(ip, "ascset", "0,ledset," + LED[color])
    if ack(reply, "I", 118):
        return {"ok": True, "supported": True, "led": color, "notes": ["Lighting may take 8-12 seconds. Wait about 10 seconds before checking again."]}
    if re.search(r"not in \((?:day|dark|day\|dark)\)mode now",
                 str(first(reply, "STATUS").get("Msg", "")), re.I):
        return {"ok": False, "supported": True,
                "error": "Adjust the light once in the official Avalon Family App to unlock LED control."}
    return {"ok": False, "supported": False, "error": "Device rejected LED setting."}


def preset(ip, scene, profile_name):
    profile = PROFILES[profile_name]
    result = {"ok": True, "preset": scene, "steps": [], "notes": []}
    if scene == "efficient" and profile_name != "nano3s":
        result["notes"].append("The 54% efficiency setting applies only to Nano 3S. This profile uses auto fan.")
    for kind, value in profile["presets"][scene]:
        try:
            action = SETTERS[kind](ip, value, profile)
        except (ValueError, OSError) as error:
            action = error_result(error)
        result["notes"].extend(action.get("notes", []))
        result["steps"].append(dict(action=kind, value=value, **action))
        if action["ok"]:
            continue
        if kind == "led" or (kind == "fan" and scene == "cool" and profile_name != "nano3s"
                             and action.get("supported") is False):
            result["notes"].append(action["error"])
        else:
            result.update(ok=False, error=action["error"])
            break
    return result


SETTERS = {"mode": switch_mode, "fan": set_fan, "led": light}


def schedule(ip, args):
    if args.night == args.day:
        raise ValueError("Night and day must differ.")
    if (args.weekend_night is None) != (args.weekend_day is None):
        raise ValueError("Provide both weekend night and weekend day.")
    weekend_night, weekend_day = args.night, args.day
    if args.weekend_night is not None:
        weekend_night, weekend_day = args.weekend_night, args.weekend_day
        if weekend_night == weekend_day:
            raise ValueError("Weekend night and day must differ.")
    if not all(re.fullmatch(r"(?:[01][0-9]|2[0-3]):[0-5][0-9]", clock)
               for clock in (args.night, args.day, weekend_night, weekend_day)):
        raise ValueError("Use HH:MM in 24-hour time.")
    return {
        "ok": True, "preview": True, "ip": ip, "timezone_source": "local_system_clock",
        "local_time": datetime.now().astimezone().isoformat(timespec="seconds"),
        "daily": [{"time": args.night, "preset": "quiet"}, {"time": args.day, "preset": "balanced"}],
        "weekdays": {"days": ["mon", "tue", "wed", "thu", "fri"], "quiet": args.night, "balanced": args.day},
        "weekend": {"days": ["sat", "sun"], "quiet": weekend_night, "balanced": weekend_day},
    }


def run_device(ip, args):
    command = args.command
    if command == "schedule":
        return schedule(ip, args)
    if command == "trend":
        return trend(ip, args.limit, args.html)
    version = read_version(ip)
    info = device_info(ip, version)
    profile = PROFILES[info["profile"]]
    if command in SETTERS:
        return SETTERS[command](ip, args.value, profile)
    if command == "preset":
        return preset(ip, args.scene, info["profile"])
    if command == "probe":
        return dict(hardware_probe(ip, version, info["profile"]), **info)
    if command == "status":
        result = fetch_device_status(ip, info)
        if args.save_baseline:
            if result["uptime_s"] is not None and result["uptime_s"] < 600:
                result.update(cold_start_baseline=True, notes=[COLD_NOTE])
            change_state(ip, baseline=result)
        record_sample(ip, result)
        return result
    if command == "doctor":
        return doctor(ip, info)
    if command == "power":
        if info["profile"] != "nano3s" and args.state == "off" and not args.confirm:
            raise ValueError("This command requires --confirm.")
        return soft_power(ip, args.state, info["profile"])
    if command == "reboot":
        reboot_guard(ip)
        reboot(ip)
        return {"ok": True}
    if command in {"check-pool", "init-pool"}:
        slots = read_slots(ip)
        state = overall_pool_state(slots)
        if command == "init-pool":
            return init_pool(ip, args, slots, state)
        configured = state != "UNCONFIGURED"
        if configured:
            change_state(ip, pool_locked=True)
        locked = configured or bool(load("state.json").get("pool_locked", {}).get(ip))
        incomplete = not all(slots) or any(bool(url) != bool(user) for url, user in map(pool_pair, slots))
        return {"pool_state": state, "action": "SKIP" if locked or incomplete else "INIT_REQUIRED",
                "pool_locked": locked, "backup_slot_mismatch": backup_mismatch(slots),
                "pools_summary": pool_summary(slots)}
    raw = args.cmd.lower()
    if raw == "version":
        return redact_record(version)
    if raw == "pools":
        return {"pools_summary": pool_summary(read_slots(ip))}
    if raw in {"estats", "stats", "devs"}:
        return telemetry(ip, profile=info["profile"])
    return redact_record(first(query(ip, raw), raw.upper()))


def error_result(error):
    message = str(error) if isinstance(error, ValueError) else "Device communication or local state access failed."
    return {"ok": False, "error": message}


def run_target(ip, args):
    if args.command in DEVICE_WRITES:
        with local_lock(ip + ".lock"):
            return run_device(ip, args)
    return run_device(ip, args)


def run(args):
    command = args.command
    if command == "discover":
        return discover(args.subnet)
    if command == "list":
        return load("devices.json")
    if command == "add":
        if args.name is not None:
            if args.alias is not None:
                raise ValueError("Use add IP --name NAME.")
            args.alias = args.name
        if args.alias is None:
            args.alias = args.ip
        if not args.alias.strip() or not lan(args.ip) or (lan(args.alias) and args.alias != args.ip):
            raise ValueError("Use a nonempty alias and an RFC1918 IPv4 address.")
        device = probe_ip(args.ip) or dict(ip=args.ip, model="Unknown", firmware=None, profile="unknown")
        with local_lock("devices.lock"):
            devices = load("devices.json")
            register(devices, device, args.alias, args.profile)
            save("devices.json", devices)
        return device
    if command in {"init-pool", "reboot"} and not args.confirm:
        raise ValueError("This command requires --confirm.")
    if command == "raw" and args.cmd.lower() not in READ_ONLY:
        raise ValueError("Raw commands are limited to supported read-only queries.")
    if getattr(args, "all", False):
        if args.target is not None:
            raise ValueError("Use either a target or --all.")
        ips = sorted({entry_ip(entry) for entry in load("devices.json").values() if lan(entry_ip(entry))})
        outcomes = []
        for ip in ips:
            try:
                outcome = run_target(ip, args)
            except (ValueError, OSError) as error:
                outcome = error_result(error)
            outcomes.append({"ok": True, **outcome, "ip": ip})
        result = {"ok": bool(outcomes) and all(outcome["ok"] for outcome in outcomes), "devices": outcomes}
        if not outcomes:
            result["error"] = "No devices registered. Verify candidates and register each with add."
        if command == "doctor":
            result["all_healthy"] = result["ok"] and all(outcome.get("healthy", False) for outcome in outcomes)
        return result
    return run_target(target(args.target), args)


class AsciiParser(argparse.ArgumentParser):
    def _print_message(self, message, file=None):
        if message:
            message = message.encode("ascii", "backslashreplace").decode("ascii")
        super()._print_message(message, file)


def build_parser():
    parser = AsciiParser(prog="avalon_home_ctl.py", description="Control Avalon Home devices on your LAN.")
    commands = parser.add_subparsers(dest="command", required=True)
    commands.add_parser("discover").add_argument("--subnet")
    commands.add_parser("list")
    add = commands.add_parser("add")
    add.add_argument("alias", nargs="?")
    add.add_argument("--name")
    add.add_argument("ip")
    add.add_argument("--profile", choices=("nano3s", "mini3", "avalonq"))
    for name, position, choices in (
        ("status", None, None), ("check-pool", None, None), ("init-pool", None, None),
        ("mode", "value", MODE_IDS), ("probe", None, None), ("led", "value", LED),
        ("fan", "value", None), ("reboot", None, None), ("power", "state", ("on", "off")),
        ("raw", "cmd", None), ("preset", "scene", NANO_PRESETS),
        ("schedule", None, None), ("doctor", None, None), ("trend", None, None),
    ):
        command = commands.add_parser(name)
        if position:
            command.add_argument(position, choices=choices)
        command.add_argument("target", nargs="?")
        if name in {"init-pool", "reboot", "power"}:
            command.add_argument("--confirm", action="store_true")
        if name in GROUP_COMMANDS:
            command.add_argument("--all", action="store_true")
        if name == "schedule":
            command.add_argument("--night", required=True)
            command.add_argument("--day", required=True)
            command.add_argument("--weekend-night")
            command.add_argument("--weekend-day")
        if name == "status":
            command.add_argument("--save-baseline", action="store_true")
        if name == "trend":
            command.add_argument("--limit", type=int, default=24)
            command.add_argument("--html", action="store_true")
        if name == "init-pool":
            command.add_argument("--url")
            command.add_argument("--user")
            command.add_argument("--password", default="x")
            command.add_argument("--admin-user", default="admin")
            command.add_argument("--fix-backup-slots", action="store_true")
    return parser


def main():
    try:
        result = run(build_parser().parse_args())
    except (ValueError, OSError) as error:
        result = error_result(error)
    print(json.dumps(result, indent=2, ensure_ascii=True))
    return 0 if result.get("ok", True) else 1


if __name__ == "__main__":
    sys.exit(main())
```

## 附录 C · `avalon_home_ctl.ps1`

```powershell
param(
    [Parameter(Position=0)][string]$Command = "help",
    [Parameter(Position=1)][string]$Arg1,
    [Parameter(Position=2)][string]$Arg2,
    [string]$Target, [string]$Subnet, [Alias("Name")][string]$DeviceName,
    [Alias("Profile")][ValidateSet("nano3s", "mini3", "avalonq")][string]$ProfileOverride,
    [string]$Url, [string]$User, [string]$Password = "x", [string]$AdminUser = "admin",
    [switch]$SaveBaseline, [switch]$ConfirmAction, [switch]$FixBackupSlots,
    [switch]$All, [int]$Limit = 24, [switch]$Html,
    [string]$Night, [string]$Day,
    [string]$WeekendNight, [string]$WeekendDay
)
$HasWeekendNight = $PSBoundParameters.ContainsKey("WeekendNight")
$HasWeekendDay = $PSBoundParameters.ContainsKey("WeekendDay")
$ErrorActionPreference = "Stop"
$Root = if ($env:AVALON_HOME_DIR) { $env:AVALON_HOME_DIR } else { Join-Path $HOME ".avalon_home_poc" }
$OutputEncoding = [Text.UTF8Encoding]::new($false)
[Console]::OutputEncoding = $OutputEncoding
$Modes = @("eco", "standard", "super")
$ModeIds = @{ eco=0; low=0; standard=1; mid=1; super=2; high=2 }
$SecretKeys = @("DNA", "MAC", "URL", "USER", "PASSWORD", "PASS", "SERIAL", "SERIALNUMBER",
    "SN", "DEVICEID", "HARDWAREADDRESS", "WORKER", "TOKEN")
$ReadOnly = @("version", "summary", "pools", "estats", "stats", "devs")
$Sparkline = "_.-:=+*#"
$LedValues = @{
    off="0-46-100-0-23-115"; warm="1-46-100-115-92-61"; blue="1-46-100-0-23-115"
    white="1-46-100-115-115-115"; green="1-46-100-0-115-36"; red="1-46-100-115-18-18"
}
$StandardPresets = @{
    quiet=@(@{kind="mode"; value="eco"})
    cool=@(@{kind="mode"; value="standard"}, @{kind="fan"; value="70"})
    balanced=@(@{kind="mode"; value="standard"})
    efficient=@(@{kind="mode"; value="standard"}, @{kind="fan"; value="auto"})
    boost=@(@{kind="mode"; value="super"})
}
$NanoPresets = @{
    quiet=@(@{kind="mode"; value="eco"}, @{kind="fan"; value="auto"}, @{kind="led"; value="off"})
    cool=@(@{kind="fan"; value="70"}, @{kind="mode"; value="standard"})
    balanced=@(@{kind="mode"; value="standard"}, @{kind="fan"; value="auto"}, @{kind="led"; value="warm"})
    efficient=@(@{kind="mode"; value="standard"}, @{kind="fan"; value="54"}, @{kind="led"; value="off"})
    boost=@(@{kind="mode"; value="super"})
}
$Profiles = @{
    nano3s=@{max_safe_temp=105.0; min_fan=15; super_min_fan=50; has_led=$true; presets=$NanoPresets}
    mini3=@{max_safe_temp=105.0; min_fan=50; super_min_fan=50; has_led=$false; presets=$StandardPresets}
    avalonq=@{max_safe_temp=90.0; min_fan=50; super_min_fan=50; has_led=$false; presets=$StandardPresets}
    unknown=@{max_safe_temp=90.0; min_fan=50; super_min_fan=50; has_led=$false; presets=$StandardPresets}
}
$ModelNames = @{nano3s="Avalon Nano 3S"; mini3="Avalon Mini 3"; avalonq="Avalon Q"; unknown="Unknown"}
$ModelPatterns = @{
    nano3s='(?<![a-z0-9])(?:avalon[ _-]*)?nano[ _-]*3s(?![a-z])'
    mini3='(?<![a-z0-9])(?:avalon[ _-]*)?mini[ _-]*3(?![a-z0-9])'
    avalonq='(?<![a-z0-9])avalon[ _-]*q(?![a-z])|^q(?:$|[ _-]|[0-9])'
}
$ColdNote = "Cold baseline: save another baseline after 10 minutes of stable operation."
$GroupCommands = @("probe", "status", "doctor", "preset", "schedule")
$DeviceWrites = @("preset", "mode", "fan", "led", "power", "init-pool", "reboot")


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

function Save-Local([string]$Name, $Value) {
    Write-LocalText $Name ($Value | ConvertTo-Json -Depth 12)
}

function Write-LocalText([string]$Name, [string]$Content) {
    [void][IO.Directory]::CreateDirectory($Root)
    $path = Join-Path $Root $Name
    $temp = "$path.$([guid]::NewGuid()).tmp"
    try {
        [IO.File]::WriteAllText($temp, $Content, [Text.UTF8Encoding]::new($false))
        if ([IO.File]::Exists($path)) { [IO.File]::Replace($temp, $path, [System.Management.Automation.Language.NullString]::Value) }
        else { [IO.File]::Move($temp, $path) }
    } finally { [IO.File]::Delete($temp) }
}

function Set-State([string]$Key, [string]$IP, $Value) {
    $lock = Lock-Local "state.lock"
    try {
        $state = Read-Local "state.json"
        if (-not $state.ContainsKey($Key)) { $state[$Key] = @{} }
        if ($null -eq $Value) { $state[$Key].Remove($IP) }
        else { $state[$Key][$IP] = $Value }
        Save-Local "state.json" $state
    } finally { $lock.Dispose() }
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
        if (-not $json.TrimStart().StartsWith("{")) { throw "Pipe response" }
        $reply = $json | ConvertFrom-Json
        if ($reply.PSObject.Properties.Name -match '^MM ID0(:|$)|HBinfo') { return @{STATS=@($reply)} }
        return $reply
    } catch {
        $result = @{}
        $groups = [ordered]@{ STATUS="STATUS"; POOL="POOLS"; STATS="STATS"; SUMMARY="SUMMARY"; VERSION="VERSION" }
        foreach ($section in ($Raw -split '\|')) {
            $fields = @{}
            foreach ($item in ($section -split ',')) {
                $pair = $item -split '=', 2
                if ($pair.Count -eq 2) { $fields[$pair[0].Trim()] = $pair[1] }
            }
            if (!$fields.Count) { continue }
            $group = "SUMMARY"
            if ($fields.PROD -or $fields.MODEL -or $fields.TYPE -or $fields.LVERSION) { $group = "VERSION" }
            foreach ($key in $groups.Keys) {
                if ($fields.ContainsKey($key)) { $group = $groups[$key]; break }
            }
            if ($fields.Keys -match '^MM ID0(:|$)|HBinfo') { $group = "STATS" }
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
            if ($bytes[$count - 1] -eq 0) { break }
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
        if ($null -eq $slot) { @{} } elseif ($slot -is [hashtable]) { $slot } else { Convert-Map $slot }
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
            slot=$i; status=(Protect-Message $slot.Status)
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

function Test-SecretKey([string]$Key) {
    $normalized = $Key.ToUpperInvariant() -replace '[^A-Z0-9]', ''
    return ($normalized -in $SecretKeys -or $normalized -match '^(DNA|MAC|URL|USER|POOLURL)|(?:PASSWORD|TOKEN)$')
}

function Protect-Message($Value) {
    if ($Value -isnot [string]) { return $Value }
    $Value = $Value -replace '\b(?:[a-z][a-z0-9+.-]*://)\S+', '***'
    $Value = $Value -replace '(?<![0-9a-f])(?:[0-9a-f]{2}[:-]){5}[0-9a-f]{2}(?![0-9a-f])', '***'
    return ($Value -replace '\b(DNA|MAC|URL|User|Password|Serial|SN)\s*(?:[:=]\s*\S+|\[[^\]]*\])', '$1=***')
}

function Protect-Record($Value) {
    if ($Value -is [pscustomobject]) { $Value = Convert-Map $Value }
    if ($Value -is [hashtable]) {
        $result = @{}
        foreach ($key in $Value.Keys) {
            $result[$key] = if (Test-SecretKey $key) { "***" } else { Protect-Record $Value[$key] }
        }
        return $result
    }
    if ($Value -is [array]) {
        $items = @(foreach ($item in $Value) { Protect-Record $item })
        return ,$items
    }
    return Protect-Message $Value
}

function Get-Version([string]$IP, [int]$Timeout = 5000) {
    $version = @{}
    foreach ($row in (Invoke-Query $IP "version" -Timeout $Timeout).VERSION) {
        if ($null -eq $row) { continue }
        if ($row -isnot [hashtable]) { $row = Convert-Map $row }
        foreach ($key in $row.Keys) { $version[$key] = $row[$key] }
    }
    return $version
}


function Get-EntryIP($Entry) {
    if ($Entry -is [hashtable]) { return $Entry.ip }
    return $Entry
}

function Get-Target([string]$Name) {
    $devices = Read-Local "devices.json"
    if (!$Name) {
        $ips = @($devices.Values | ForEach-Object { Get-EntryIP $_ } | Sort-Object -Unique)
        if ($ips.Count -ne 1) { throw "Specify an IP or alias, or use -All for group commands." }
        $Name = $ips[0]
    }
    if (Test-Lan $Name) { return $Name }
    $ip = Get-EntryIP $devices[$Name]
    if (!(Test-Lan $ip)) { throw "Target must be an RFC1918 IPv4 address or a registered alias." }
    return $ip
}

function Get-ModelMatches($Values) {
    foreach ($name in $ModelPatterns.Keys) {
        if (@($Values | Where-Object { ([string]$_).Trim() -match $ModelPatterns[$name] }).Count) {
            $name
        }
    }
}

function Get-Identity($Version) {
    $matchesFound = @(Get-ModelMatches @($Version.MODEL, $Version.PROD, $Version.Type))
    if (!$matchesFound.Count) { $matchesFound = @(Get-ModelMatches @($Version.LVERSION)) }
    $detected = if ($matchesFound.Count -eq 1) { $matchesFound[0] } else { "unknown" }
    $model = $ModelNames[$detected]
    if ($detected -eq "unknown") {
        foreach ($field in @($Version.MODEL, $Version.PROD, $Version.Type)) {
            if (([string]$field).Trim()) { $model = ([string]$field).Trim(); break }
        }
    }
    return @{
        model=(Protect-Message $model); profile=$detected
        firmware=$(if ($Version.LVERSION) { Protect-Message (([string]$Version.LVERSION).Trim()) })
    }
}

function Get-Override($Devices, [string]$IP) {
    foreach ($entry in $Devices.Values) {
        if ($entry -is [hashtable] -and $entry.ip -eq $IP -and $entry.profile_override -and
            $Profiles.ContainsKey($entry.profile_override)) { return $entry.profile_override }
    }
}

function Get-DeviceInfo([string]$IP, $Version) {
    if ($null -eq $Version) { $Version = Get-Version $IP }
    if (!$version.Count) { throw "No readable version response." }
    $info = Get-Identity $version
    $info.ip = $IP
    $override = Get-Override (Read-Local "devices.json") $IP
    if ($override) {
        $info.profile = $override
        $info.profile_override = $override
    }
    return $info
}

function Find-DeviceAt([string]$IP) {
    try {
        $version = Get-Version $IP -Timeout 500
        if (@($version.Keys | Where-Object { $_ -in @("TYPE", "PROD", "MODEL", "LVERSION") }).Count) {
            $info = Get-Identity $version
            $info.ip = $IP
            return $info
        }
    } catch {
        # An open port may close before returning version.
    }
}

function Register-Device($Devices, $Device, [string]$Alias, [string]$Override) {
    $ip = $Device.ip
    $names = @($Devices.Keys | Where-Object { (Get-EntryIP $Devices[$_]) -eq $ip })
    if (!$Override) { $Override = Get-Override $Devices $ip }
    if ($Override) {
        $Device.profile = $Override
        $Device.profile_override = $Override
    }
    if ($Alias) {
        $names += $Alias
        if ($Alias -ne $ip -and $ip -in $names) {
            $Devices.Remove($ip)
            $names = @($names | Where-Object { $_ -ne $ip })
        }
    }
    if (!$names.Count) { $names = @($ip) }
    foreach ($name in $names) { $Devices[$name] = $Device }
}

function Get-Temperature($Value) {
    $temp = Get-Number $Value
    if ($temp -ne -273) { return $temp }
    return $null
}

function Add-EstatsField($Map, $Key, $Value) {
    if ($Value -is [string]) { $Value = $Value.Trim(" '") }
    if ($Key -in @("TMAX", "MTMAX") -and $Map.ContainsKey($Key)) {
        $Value = "$($Map[$Key]) $Value"
    }
    $Map[$Key] = $Value
}

function Expand-Estats($Rows) {
    $mm = @{}
    $pattern = "(\w+)\s*(?:\[\s*([^\[\]]*)\]|[=:]\s*'?([^\s,'\[\]]+))"
    foreach ($row in $Rows) {
        if ($null -eq $row) { continue }
        $fields = if ($row -is [hashtable]) { $row } else { Convert-Map $row }
        foreach ($key in $fields.Keys) {
            $value = $fields[$key]
            if ($key -match '^MM ID0(:|$)|HBinfo') {
                foreach ($pair in [regex]::Matches([string]$value, $pattern)) {
                    Add-EstatsField $mm $pair.Groups[1].Value ($pair.Groups[2].Value + $pair.Groups[3].Value)
                }
            } else {
                Add-EstatsField $mm $key $value
            }
        }
    }
    return $mm
}

function Get-EstatsRecord([string]$IP) {
    $reply = Invoke-Query $IP "estats"
    return Expand-Estats $reply.STATS
}

function Get-Telemetry([string]$IP, $Stats, [string]$Profile) {
    $mm = if ($null -eq $Stats) { Get-EstatsRecord $IP } else { Expand-Estats $Stats }
    $temps = @(foreach ($value in @($mm.TMAX, $mm.MTMAX)) {
        foreach ($part in ([string]$value -split '\s+')) {
            $t = Get-Number $part
            if ($t -gt 0) { $t }
        }
    })
    $peak = if ($temps.Count) { ($temps | Measure-Object -Maximum).Maximum } else { Get-Temperature $mm.OTEMP }
    $mode = if ([string]$mm.WORKMODE -match '\A[0-2]\z') { $Modes[[int]$mm.WORKMODE] }
    $fan_rpms = [ordered]@{}
    foreach ($i in 1..4) {
        $key = "Fan$i"
        if ($mm.ContainsKey($key)) { $fan_rpms[$key] = Get-Number $mm[$key] }
    }
    $positive = @($fan_rpms.Values | Where-Object { $_ -gt 0 } | Sort-Object)
    $fan_rpm = if ($positive.Count) { $positive[0] } elseif ($fan_rpms.Count) { @($fan_rpms.Values)[0] }
    $softoff = Get-Number $mm.SOFTOFF
    $rate = Get-Number $mm.GHSmm
    if ($null -eq $rate) { $rate = Get-Number $mm.GHSSPD }
    $standby = $softoff -eq 1 -or ($softoff -and !$rate)
    $active = !$standby -and ($rate -gt 0 -or $mode -or $softoff -eq 0)
    $alerts = @(if ($active -and 0 -in $fan_rpms.Values) { "FAN_ZERO_RPM" })
    $result = @{
        workmode=$mode; temp_max=$peak; standby=$standby; otemp=(Get-Temperature $mm.OTEMP); temp_avg=(Get-Temperature $mm.TAvg)
        temp_target=(Get-Temperature $mm.TarT); itemp=(Get-Temperature $mm.ITemp)
        fan_rpms=$fan_rpms; fan_rpm=$fan_rpm; fan_ratio=(Get-Number $mm.FanR)
        softoff=$softoff; hashrate_ghs_mm=$rate; alerts=$alerts
        ps=$(if ($mm.PS -is [string] -or $mm.PS -is [ValueType]) { Protect-Message $mm.PS })
    }
    $fanSetting = Get-Number $mm.FANSPD
    if ($null -eq $fanSetting) { $fanSetting = Get-Number $mm.FAN_SPD }
    $result.fan_setting = if ($fanSetting -eq -1) { "auto" } else { $fanSetting }
    if ($Profile -eq "nano3s") {
        $result.led = Protect-Message $mm.LED
        $result.led_user = Protect-Message $mm.LEDUSER
    }
    return $result
}

function Get-HardwareProbe([string]$IP, $Version, [string]$Profile) {
    $stats = Get-EstatsRecord $IP
    $keys = @(foreach ($key in $stats.Keys) {
        if (Test-SecretKey $key) { "***" } else { $key }
    })
    return @{
        version=(Protect-Record $Version); telemetry=(Get-Telemetry $IP $stats $Profile)
        pools_summary=@(Get-PoolSummary @(Get-Slots $IP)); estats_keys=@($keys | Select-Object -Unique)
    }
}

function Invoke-SoftPower([string]$IP, [string]$State, [string]$Profile) {
    if ($Profile -eq "nano3s") {
        return @{ok=$false; supported=$false; error="Nano 3S stock firmware does not support soft power over TCP 4028. Use the official Avalon Family App, physical power button, a smart plug, or mode eco."}
    }
    $baseTs = $null
    try {
        $header = (Invoke-Query $IP "summary").STATUS | Select-Object -First 1
        $when = 0.0
        if ([double]::TryParse([string]$header.When, [Globalization.NumberStyles]::Float,
                [Globalization.CultureInfo]::InvariantCulture, [ref]$when) -and
                $when -ge 1000000000 -and ![double]::IsInfinity($when)) {
            $baseTs = [long][Math]::Truncate($when)
        }
    } catch { $baseTs = $null }
    if ($null -eq $baseTs) { $baseTs = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() }
    $ts = $baseTs + 5
    $plain = "0,soft${State},1"
    $attempts = @()
    foreach ($parameter in ("${plain}:$ts", $plain)) {
        $interrupted = $false
        try {
            $header = (Invoke-Query $IP "ascset" $parameter).STATUS | Select-Object -First 1
        } catch {
            $header = @{Msg="Connection interrupted before acknowledgement."}
            $interrupted = $true
        }
        $status = $header.STATUS
        $attempts += @{sent=$parameter; status=$status; code=$header.Code; msg=(Protect-Message $header.Msg)}
        $accepted = $status -cin @("S", "I")
        if ($accepted -or $interrupted) {
            Start-Sleep -Seconds 8
            try {
                $stats = Get-EstatsRecord $IP
                $postTelemetry = if ($stats.Count) { Get-Telemetry $IP $stats $Profile }
            } catch {
                $postTelemetry = $null
            }
            $verified = $null -ne $postTelemetry.softoff -and $postTelemetry.standby -eq ($State -eq "off")
            $result = @{
                state_verified=($verified)
                ok=($accepted -and $verified); supported=$(if ($accepted) { $true }); state=$State; sent=$parameter; attempts=$attempts
                reachable_after=($null -ne $postTelemetry); post_telemetry=$postTelemetry
            }
            if ($interrupted) { $result.error = "Soft power acknowledgement was unavailable. Check the device." }
            elseif (!$result.state_verified) { $result.error = "Soft power state could not be verified. Check the device or official App." }
            return $result
        }
    }
    return @{
        ok=$false; supported=$false; state=$State; attempts=$attempts
        error="Firmware rejected soft power over TCP 4028. Use the official App, physical power button, or mode eco."
    }
}


function Find-Devices {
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
        $found = @($candidates.Keys | Sort-Object | ForEach-Object { Find-DeviceAt $_ })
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
                if ($connected) {
                    $device = Find-DeviceAt $entry.ip
                    if ($null -ne $device) { $found += $device }
                }
            }
        }
    }


    return @{devices=@($found)}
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


function Assert-RebootReady([string]$IP) {
    $now = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
    if (($now - [double](Get-State "last_reboot_ts" $IP)) -lt 300) { throw "Wait 300 seconds between reboots." }
}

function Restart-Device([string]$IP) {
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
    if (@($Slots | Where-Object { $_.Count -gt 0 }).Count -ne 3) {
        throw "Pool writes require all three slots to be reported."
    }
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
        $partial = @($Slots | Where-Object { [bool]$_.URL -ne [bool]$_.User })
        if ($PoolState -ne "UNCONFIGURED" -or $partial.Count -or (Get-State "pool_locked" $IP)) {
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
        Restart-Device $IP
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


function Lock-Local([string]$Name, [int]$Retries = 100) {
    [void][IO.Directory]::CreateDirectory($Root)
    $lock = [IO.File]::Open((Join-Path $Root $Name), [IO.FileMode]::OpenOrCreate,
        [IO.FileAccess]::ReadWrite, [IO.FileShare]::ReadWrite)
    try {
        # The Python controller uses the same OS lock on the first byte.
        for ($attempt = 0; ; $attempt++) {
            try { $lock.Lock(0, 1); break }
            catch [IO.IOException] {
                if ($attempt -ge $Retries) { throw }
                Microsoft.PowerShell.Utility\Start-Sleep -Milliseconds 100
            }
        }
        return $lock
    } catch {
        $lock.Dispose()
        throw
    }
}

function Add-HistorySample([string]$IP, $Data) {
    $sample = @{
        ts=[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
        workmode=$(if ($Data.workmode -cin $Modes) { $Data.workmode })
        temp_max=(Get-Number $Data.temp_max)
        hashrate_ghs_mm=(Get-Number $Data.hashrate_ghs_mm)
        fan_rpm=(Get-Number $Data.fan_rpm)
    }
    $lock = Lock-Local "history.lock"
    try {
        $history = Read-Local "history.json"
        $samples = @(if ($history.ContainsKey($IP)) { $history[$IP] }) + @($sample)
        $history[$IP] = @($samples | Select-Object -Last 200)
        Save-Local "history.json" $history
        return $history[$IP]
    } finally { $lock.Dispose() }
}

function Get-TrendPanel($Title, $Values, $Heights, $Stats) {
    $caption = "No readings."
    $chart = ""
    if ($Values.Count) {
        $points = @(for ($i = 0; $i -lt $Heights.Count; $i++) {
            $x = [Math]::Floor(24 + 552.0 * $i / [Math]::Max(1, $Heights.Count - 1))
            $y = [Math]::Floor(134 - 110 * $Heights[$i])
            "$x,$y"
        })
        $line = $points -join " "
        $x, $y = $points[-1].Split(',')
        $culture = [Globalization.CultureInfo]::InvariantCulture
        $low = $Stats.Minimum.ToString("G6", $culture)
        $high = $Stats.Maximum.ToString("G6", $culture)
        $caption = "Min $low &middot; Max $high"
        $chart = @"
<polyline points="$line" fill="none" stroke="#1659a5" stroke-width="3" stroke-linejoin="round"/>
<circle cx="$x" cy="$y" r="4" fill="#1659a5"/>
"@
    }
    return @"
<section><h2>$Title</h2>
<p>$caption</p>
<svg viewBox="0 0 600 158" role="img" aria-label="$Title over successive readings">
<path d="M24 24H576 M24 79H576 M24 134H576" stroke="#d6e0ed" fill="none"/>
$chart
</svg></section>
"@
}

function Write-TrendChart($Panels) {
    $name = "trend_chart.html"
    $charts = $Panels -join [Environment]::NewLine
    Write-LocalText $name @"
<!doctype html>
<html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width">
<title>Avalon Home trends</title>
<style>
body{font:16px system-ui,sans-serif;background:#eef3fa;color:#192f4c;margin:0}
main{max-width:740px;margin:32px auto;padding:0 16px}
section{background:white;padding:16px 20px;margin:16px 0;border-radius:12px}
h2{margin:0;font-size:18px}p{color:#384f69}svg{display:block;width:100%}
</style>
<main><h1>Avalon Home trends</h1><p>Valid readings in order, oldest first.</p>
$charts
</main></html>
"@
    return Join-Path $Root $name
}

function Get-Trend([string]$IP) {
    $lock = Lock-Local "history.lock"
    try { $history = Read-Local "history.json" }
    finally { $lock.Dispose() }
    $samples = @(if ($history.ContainsKey($IP)) { $history[$IP] })
    if (!$samples.Count) {
        $data = Get-Status $IP (Get-DeviceInfo $IP)
        $samples = @(Add-HistorySample $IP $data)
    }
    $samples = @($samples | Select-Object -Last ([Math]::Max(1, [Math]::Min(200, $Limit))))
    $result = @{samples=$samples.Count}
    $panels = @()
    foreach ($metric in @(@{prefix="temp"; key="temp_max"; title="Chip temperature (C)"},
                          @{prefix="hashrate"; key="hashrate_ghs_mm"; title="Hashrate (GH/s)"},
                          @{prefix="fan_rpm"; key="fan_rpm"})) {
        $key = $metric.key
        $prefix = $metric.prefix
        $values = @(foreach ($sample in $samples) {
            $value = Get-Number $sample.$key
            if ($null -ne $value) { $value }
        })
        $stats = if ($values.Count) { $values | Measure-Object -Minimum -Maximum -Average }
        $result[$prefix + "_min"] = $stats.Minimum
        $result[$prefix + "_max"] = $stats.Maximum
        if ($metric.title) {
            $result[$prefix + "_avg"] = $stats.Average
            $heights = @(foreach ($value in $values) {
                if ($stats.Maximum -eq $stats.Minimum) { 0.5 }
                else { ($value - $stats.Minimum) / ($stats.Maximum - $stats.Minimum) }
            })
            $result[$prefix + "_sparkline"] = @(foreach ($height in $heights) {
                $Sparkline[[int][Math]::Floor($height * 7)]
            }) -join ""
            if ($Html) { $panels += Get-TrendPanel $metric.title $values $heights $stats }
        }
    }
    if ($Html) { $result.html_path = Write-TrendChart $panels }
    return $result
}


function Get-Status([string]$IP, $Info, $Slots) {
    $summary = (Invoke-Query $IP "summary").SUMMARY | Select-Object -First 1
    if ($null -eq $Slots) { $Slots = @(Get-Slots $IP) }
    $data = Get-Telemetry $IP $null $Info.profile
    foreach ($key in $Info.Keys) { $data[$key] = $Info[$key] }
    $data.mhs_av = Get-Number $summary.'MHS av'
    $data.accepted = Get-Number $summary.Accepted
    $data.rejected = Get-Number $summary.Rejected
    $data.uptime_s = Get-Number $summary.Elapsed
    $data.reject_rate_pct = $null
    if ($null -ne $data.accepted -and $null -ne $data.rejected) {
        $totalShares = $data.accepted + $data.rejected
        if ($totalShares -gt 0) {
            $data.reject_rate_pct = [Math]::Round($data.rejected / $totalShares * 100, 2)
        }
    }
    $data.best_share = Get-Number $summary.'Best Share'
    $data.backup_slot_mismatch = Test-BackupMismatch $Slots
    $data.pools_summary = @(Get-PoolSummary $Slots)
    if ($null -eq $data.fan_setting) { $data.fan_setting = Get-State "manual_fan_pct" $IP }
    return $data
}

function Get-Diagnosis([string]$IP, $Info) {
    $slots = @(Get-Slots $IP)
    $data = Get-Status $IP $Info $slots
    $baseline = Get-State "baseline" $IP
    $temp = $data.temp_max
    $rate = $data.hashrate_ghs_mm
    $threshold = $Profiles[$Info.profile].max_safe_temp
    $warnings = @(
        if ($null -eq $temp) { @{code="TEMP_UNKNOWN"; severity="warning"; message="Check temperature sensor."} }
        elseif ($temp -ge $threshold) { @{code="TEMP_CRITICAL"; severity="critical"; message="Let the device cool immediately."} }
        elseif ($temp -ge ($threshold - 5)) { @{code="TEMP_HIGH"; severity="warning"; message="Check ventilation."} }
        if ($data.workmode -and $baseline.workmode -eq $data.workmode) {
            $oldTemp = Get-Number $baseline.temp_max
            $oldRate = Get-Number $baseline.hashrate_ghs_mm
            if (!$baseline.cold_start_baseline -and $null -ne $temp -and $null -ne $oldTemp -and ($temp - $oldTemp) -ge 8) {
                @{code="TEMP_DRIFT_UP"; severity="warning"; message="Clean the dust filter and check airflow."}
            }
            if ($null -ne $rate -and $oldRate -gt 0 -and $rate -le ($oldRate * 0.88)) {
                @{code="HASHRATE_DROP"; severity="warning"; message="Check the dust filter, power supply and pool."}
            }
        }
        switch (Get-OverallPoolState $slots) {
            "UNCONFIGURED" { @{code="POOL_UNCONFIGURED"; severity="warning"; message="Configure a pool."} }
            "CONFIGURED_NOT_ALIVE" { @{code="POOL_NOT_ALIVE"; severity="warning"; message="Check pool connectivity."} }
        }
        if ($data.backup_slot_mismatch) {
            @{code="POOL_BACKUP_MISMATCH"; severity="warning"; message="Review backup slots."}
        }
        if ($null -ne $data.accepted -and $null -ne $data.rejected -and
            ($data.accepted + $data.rejected) -ge 20 -and $data.reject_rate_pct -ge 5.0) {
            @{code="POOL_HIGH_REJECT_RATE"; severity="warning"; message="High pool rejection rate; check Wi-Fi stability and pool latency."}
        }
        if ($rate -gt 0 -and $data.accepted -eq 0 -and $null -ne $data.uptime_s -and $data.uptime_s -ge 600) {
            @{code="POOL_NO_ACCEPTED_SHARES"; severity="warning"; message="Device reports hashrate but 0 accepted shares after 10+ minutes; check pool config and Wi-Fi."}
        }
        if ("FAN_ZERO_RPM" -in $data.alerts) {
            @{code="FAN_ZERO_RPM"; severity="critical"; message="Check fan immediately."}
        }
    )
    [void](Add-HistorySample $IP $data)
    $data.ok = $true
    if ($baseline.cold_start_baseline) { $data.notes = @($ColdNote) }
    $data.healthy = !$warnings.Count
    $data.warnings = $warnings
    return $data
}

function Assert-Temperature($Data, $Safety) {
    if ($null -eq $Data.temp_max) { throw "Temperature is unknown. Check the device before proceeding." }
    if ($Data.temp_max -ge $Safety.max_safe_temp) {
        throw "Device is at or above $($Safety.max_safe_temp) C. Let it cool first."
    }
}

function Set-Workmode([string]$IP, [string]$Level, $Safety) {
    if (!$ModeIds.ContainsKey($Level)) { throw "Use eco, standard or super." }
    $notes = @()
    $mode = $ModeIds[$Level]
    if ($mode -ne 0) {
        $data = Get-Telemetry $IP
        if ($mode -eq 1 -and $data.workmode -eq "super") {
            if ($Safety.has_led -and $data.temp_max -ge 88) {
                $notes += "To avoid temperature rebound, try fan 60 for 1-2 minutes before restoring fan auto."
            }
        } else { Assert-Temperature $data $Safety }
        if ($mode -eq 2) {
            $manual = Get-Number (Get-State "manual_fan_pct" $IP)
            $reported = Get-Number $data.fan_setting
            foreach ($pct in @($manual, $reported)) {
                if ($null -ne $pct -and $pct -lt $Safety.super_min_fan) {
                    throw "Super requires auto fan or a manual fan of at least 50%."
                }
            }
            if (!$data.fan_rpms.Count -or @($data.fan_rpms.Values | Where-Object { $null -eq $_ -or $_ -le 0 }).Count) {
                throw "Super requires valid, positive fan RPM readings."
            }
        }
    }
    if (!(Test-Ack (Invoke-Query $IP "ascset" "0,workmode,set,$mode"))) { throw "Device rejected workmode." }
    return @{ok=$true; workmode=$Modes[$mode]; notes=$notes}
}

function Set-FanSpeed([string]$IP, [string]$Value, $Safety) {
    $minimum = $Safety.min_fan
    if ($Value -eq "auto") { $speed = -1 }
    elseif ($Value -match '\A[0-9]{2,3}\z' -and [int]$Value -ge $minimum -and [int]$Value -le 100) {
        $speed = [int]$Value
    } else { throw "Use auto or an integer fan percentage from $minimum to 100." }
    if ($speed -ge 0 -and $speed -lt $Safety.super_min_fan) {
        $data = Get-Telemetry $IP
        if ($data.workmode -notin @("eco", "standard")) { throw "Fan below 50% requires a verified Eco or Standard mode." }
        Assert-Temperature $data $Safety
        # Keep the interlock engaged if delivery succeeds but the acknowledgement is lost.
        Set-State "manual_fan_pct" $IP $speed
    }
    if (!(Test-Ack (Invoke-Query $IP "ascset" "0,fan-spd,$speed"))) {
        return @{ok=$false; supported=$false; error="Firmware rejected fan-spd."}
    }
    $setting = if ($speed -eq -1) { "auto" } else { $speed }
    Set-State "manual_fan_pct" $IP $setting
    return @{ok=$true; supported=$true; fan_pct=$setting}
}

function Set-Light([string]$IP, [string]$Color, $Safety) {
    if (!$LedValues.ContainsKey($Color)) { throw "Use off, warm, blue, white, green or red." }
    if (!$Safety.has_led) {
        return @{ok=$false; supported=$false; error="LED control is unavailable for this profile."}
    }
    $reply = Invoke-Query $IP "ascset" "0,ledset,$($LedValues[$Color])"
    if (Test-Ack $reply "I" 118) { return @{ok=$true; supported=$true; led=$Color.ToLowerInvariant(); notes=@("Lighting may take 8-12 seconds. Wait about 10 seconds before checking again.")} }
    $header = $reply.STATUS | Select-Object -First 1
    if ($header.Msg -match 'not in \((?:day|dark|day\|dark)\)mode now') {
        return @{ok=$false; supported=$true; error="Adjust the light once in the official Avalon Family App to unlock LED control."}
    }
    return @{ok=$false; supported=$false; error="Device rejected LED setting."}
}

function Invoke-Setting([string]$IP, [string]$Kind, [string]$Value, $Safety) {
    switch ($Kind) {
        "mode" { return Set-Workmode $IP $Value $Safety }
        "fan" { return Set-FanSpeed $IP $Value $Safety }
        "led" { return Set-Light $IP $Value $Safety }
    }
}

function Invoke-Preset([string]$IP, [string]$Scene, [string]$ProfileName) {
    $safety = $Profiles[$ProfileName]
    if (!$safety.presets.ContainsKey($Scene)) { throw "Use quiet, cool, balanced, efficient or boost." }
    $result = @{ok=$true; preset=$Scene.ToLowerInvariant(); steps=@(); notes=@()}
    if ($Scene -eq "efficient" -and $ProfileName -ne "nano3s") {
        $result.notes += "The 54% efficiency setting applies only to Nano 3S. This profile uses auto fan."
    }
    foreach ($step in $safety.presets[$Scene]) {
        try { $action = Invoke-Setting $IP $step.kind $step.value $safety }
        catch { $action = Get-ControlError $_ }
        $action.action = $step.kind
        $action.value = $step.value
        if ($action.notes) { $result.notes += $action.notes }
        $result.steps += $action
        if ($action.ok) { continue }
        if ($step.kind -eq "led" -or ($step.kind -eq "fan" -and $Scene -eq "cool" -and
            $ProfileName -ne "nano3s" -and $action.supported -eq $false)) {
            $result.notes += $action.error
        } else {
            $result.ok = $false
            $result.error = $action.error
            break
        }
    }
    return $result
}

function Get-Schedule([string]$IP) {
    if ($Night -eq $Day) { throw "Night and day must differ." }
    if ($HasWeekendNight -ne $HasWeekendDay) { throw "Provide both weekend night and weekend day." }
    $weekendQuiet = $Night
    $weekendBalanced = $Day
    if ($HasWeekendNight) {
        $weekendQuiet = $WeekendNight
        $weekendBalanced = $WeekendDay
        if ($weekendQuiet -eq $weekendBalanced) { throw "Weekend night and day must differ." }
    }
    $clock = '\A(?:[01][0-9]|2[0-3]):[0-5][0-9]\z'
    if ($Night -notmatch $clock -or $Day -notmatch $clock -or
        $weekendQuiet -notmatch $clock -or $weekendBalanced -notmatch $clock) {
        throw "Use HH:MM in 24-hour time."
    }
    return @{
        ok=$true; preview=$true; ip=$IP; timezone_source="local_system_clock"
        local_time=[DateTimeOffset]::Now.ToString("yyyy-MM-dd'T'HH:mm:sszzz", [Globalization.CultureInfo]::InvariantCulture)
        daily=@(@{time=$Night; preset="quiet"}, @{time=$Day; preset="balanced"})
        weekdays=@{days=@("mon", "tue", "wed", "thu", "fri"); quiet=$Night; balanced=$Day}
        weekend=@{days=@("sat", "sun"); quiet=$weekendQuiet; balanced=$weekendBalanced}
    }
}

function Get-ControlError($Failure) {
    $message = "Device communication or local state access failed."
    if ($Failure.FullyQualifiedErrorId -eq $Failure.Exception.Message) {
        # String exceptions in this script use fixed messages with no wire payload.
        $message = $Failure.Exception.Message
    }
    return @{ok=$false; error=$message}
}

function Invoke-Device([string]$IP) {
    if ($Command -eq "schedule") { return Get-Schedule $IP }
    if ($Command -eq "trend") { return Get-Trend $IP }
    $version = Get-Version $IP
    $info = Get-DeviceInfo $IP $version
    $safety = $Profiles[$info.profile]
    switch ($Command) {
        "mode" { return Invoke-Setting $IP $Command $Arg1 $safety }
        "fan" { return Invoke-Setting $IP $Command $Arg1 $safety }
        "led" { return Invoke-Setting $IP $Command $Arg1 $safety }
        "preset" { return Invoke-Preset $IP $Arg1 $info.profile }
        "probe" {
            $result = Get-HardwareProbe $IP $version $info.profile
            foreach ($key in $info.Keys) { $result[$key] = $info[$key] }
            return $result
        }
        "status" {
            $data = Get-Status $IP $info
            if ($SaveBaseline) {
                if ($null -ne $data.uptime_s -and $data.uptime_s -lt 600) {
                    $data.cold_start_baseline = $true
                    $data.notes = @($ColdNote)
                }
                Set-State "baseline" $IP $data
            }
            [void](Add-HistorySample $IP $data)
            return $data
        }
        "doctor" { return Get-Diagnosis $IP $info }
        "power" {
            if ($info.profile -ne "nano3s" -and $Arg1 -eq "off" -and !$ConfirmAction) {
                throw "This command requires -ConfirmAction."
            }
            return Invoke-SoftPower $IP ($Arg1.ToLowerInvariant()) $info.profile
        }
        "reboot" {
            Assert-RebootReady $IP
            Restart-Device $IP
            return @{ok=$true}
        }
        { $_ -in @("check-pool", "init-pool") } {
            $slots = @(Get-Slots $IP)
            $state = Get-OverallPoolState $slots
            if ($Command -eq "init-pool") { return Initialize-Pool $IP $slots $state }
            $configured = $state -ne "UNCONFIGURED"
            if ($configured) { Set-State "pool_locked" $IP $true }
            $locked = $configured -or (Get-State "pool_locked" $IP)
            $incomplete = @($slots | Where-Object { !$_.Count -or [bool]$_.URL -ne [bool]$_.User }).Count -gt 0
            return @{
                pool_state=$state; action=$(if ($locked -or $incomplete) { "SKIP" } else { "INIT_REQUIRED" })
                pool_locked=$locked; backup_slot_mismatch=(Test-BackupMismatch $slots)
                pools_summary=@(Get-PoolSummary $slots)
            }
        }
        "raw" {
            switch ($Arg1) {
                "version" { return Protect-Record $version }
                "pools" { return @{pools_summary=@(Get-PoolSummary @(Get-Slots $IP))} }
                { $_ -in @("estats", "stats", "devs") } { return Get-Telemetry $IP $null $info.profile }
                "summary" {
                    $row = (Invoke-Query $IP "summary").SUMMARY | Select-Object -First 1
                    if ($null -eq $row) { return @{} }
                    return Protect-Record $row
                }
            }
        }
    }
}

function Invoke-Target([string]$IP) {
    if ($Command -in $DeviceWrites) {
        $lock = Lock-Local "$IP.lock" -Retries 100
        try { return Invoke-Device $IP }
        finally { $lock.Dispose() }
    }
    return Invoke-Device $IP
}

function Invoke-Control {
    switch ($Command) {
        "help" { return @{commands=@("discover", "list", "add", "probe", "status", "doctor", "trend",
            "preset", "mode", "fan", "led", "power", "schedule", "check-pool", "init-pool", "reboot", "raw")} }
        "discover" { return Find-Devices }
        "list" { return Read-Local "devices.json" }
        "add" {
            if (!$Arg2) {
                $Arg2 = $Arg1
                $Arg1 = if ($null -ne $DeviceName -and $DeviceName.Length) { $DeviceName } else { $Arg2 }
            } elseif ($DeviceName) { throw "Use add IP -Name NAME." }
            if (!$Arg1.Trim() -or !(Test-Lan $Arg2) -or ((Test-Lan $Arg1) -and $Arg1 -ne $Arg2)) {
                throw "Use a nonempty alias and an RFC1918 IPv4 address."
            }
            $device = Find-DeviceAt $Arg2
            if (!$device) { $device = @{ip=$Arg2; model="Unknown"; firmware=$null; profile="unknown"} }
            $lock = Lock-Local "devices.lock"
            try {
                $devices = Read-Local "devices.json"
                Register-Device $devices $device $Arg1 $ProfileOverride
                Save-Local "devices.json" $devices
            } finally { $lock.Dispose() }
            return $device
        }
    }

    $takesValue = $Command -in @("mode", "fan", "led", "preset", "power", "raw")
    if (!$takesValue -and $Command -notin @("probe", "status", "doctor", "trend", "schedule", "check-pool", "init-pool", "reboot")) {
        throw "Unknown command. Use help for the command list."
    }
    if ($takesValue -and !$Arg1) { throw "This command requires a value." }
    $positionalTarget = if ($takesValue) { $Arg2 } else { $Arg1 }
    if (($positionalTarget -and $Target) -or (!$takesValue -and $Arg2)) { throw "Use one target." }
    $name = if ($Target) { $Target } else { $positionalTarget }
    if ($Command -eq "power" -and $Arg1 -notin @("on", "off")) { throw "Use power on or power off." }
    if ($Command -in @("init-pool", "reboot") -and !$ConfirmAction) {
        throw "This command requires -ConfirmAction."
    }
    if ($Command -eq "raw" -and $Arg1 -notin $ReadOnly) { throw "Raw commands are limited to supported read-only queries." }
    if ($All) {
        if ($Command -notin $GroupCommands -or $name) { throw "Use -All only for a group command without a target." }
        $devices = Read-Local "devices.json"
        $ips = @($devices.Values | ForEach-Object { Get-EntryIP $_ } |
            Where-Object { Test-Lan $_ } | Sort-Object -Unique)
        $outcomes = @(foreach ($ip in $ips) {
            try { $outcome = Invoke-Target $ip }
            catch { $outcome = Get-ControlError $_ }
            if (!$outcome.ContainsKey("ok")) { $outcome.ok = $true }
            $outcome.ip = $ip
            $outcome
        })
        $result = @{ok=($outcomes.Count -gt 0 -and !($outcomes | Where-Object { !$_.ok })); devices=$outcomes}
        if (!$outcomes.Count) { $result.error = "No devices registered. Verify candidates and register each with add." }
        if ($Command -eq "doctor") {
            $result.all_healthy = $result.ok -and !($outcomes | Where-Object { !$_.healthy })
        }
        return $result
    }
    return Invoke-Target (Get-Target $name)
}

try { $result = Invoke-Control }
catch { $result = Get-ControlError $_ }
$result | ConvertTo-Json -Depth 12
if ($result.ok -eq $false) { exit 1 }
```
