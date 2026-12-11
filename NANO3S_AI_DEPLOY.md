# Avalon Nano 3S 日常控制

## 准备

1. 让电脑与矿机连接同一个家庭局域网（Wi-Fi 或网线）。
2. 使用能在电脑上保存文件和运行命令的 AI。Windows 自带 PowerShell，无需预装 Python。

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

## 六个日常用法

以下子命令放在 `python3 nano3s_ctl.py` 或 `powershell -File .\nano3s_ctl.ps1` 后面。多台设备时，Python 在子命令参数后加 IP，PowerShell 用 `-Target IP`。

| 想做什么 | 子命令 |
| --- | --- |
| 看温度、算力和风扇 | `status` |
| 调整功耗 | `mode eco`、`mode standard` 或 `mode super`。Super 约 100 秒进入稳态，芯片温度约 100°C。 |
| 调灯 | `led warm` 或 `led off`。如提示灯光门禁，先在官方 App 里调灯一次。 |
| 调整风扇 | `fan 50` 等约 15 秒让转速稳定。`fan auto` 在温度允许时先降低转速，再恢复自动控制。用 `fan_rpm` 判断实际转速，`FanR` 表示风扇百分比。 |
| 检查或同步备用矿池 | `check-pool`。确认后用 `init-pool --fix-backup-slots --confirm`（PowerShell 用 `init-pool -FixBackupSlots -ConfirmAction`）。同步完成会重启。 |
| 重启 | 确认后用 `reboot --confirm`（PowerShell 用 `reboot -ConfirmAction`）。两次重启至少间隔 5 分钟。`:4028` 通常约 20 秒恢复，矿池设置时最多轮询 60 秒。 |

全新设备可用 `init-pool --url URL --user WORKER --confirm`（PowerShell 用 `init-pool -Url URL -User WORKER -ConfirmAction`）。设备管理员口令通过本机环境变量 `AVALON_PASSWORD` 提供，未设置时使用出厂默认值。矿池如需专用口令，可用 `--password` 或 `-Password`。重启后等 1–2 分钟再看 Accepted 份额。远程软开关机请用官方 App，或到设备旁按电源键。

## 安全提醒

- 请勿在聊天中发送助记词、私钥或密码。
- 仅在家庭局域网内使用，别把 TCP 4028 映射到公网。
- 三个槽均未配置且未上锁时才可初始化矿池，地址须包含 1–65535 的端口。备用槽只能从已配置的槽 0 同步。
- 改矿池或重启前，请先核对设备并确认操作。
- 温度达到 105°C 或未知时，仍可切换 Eco 或将风扇设为 50%–100%。
- 调灯或改风扇后，请到设备旁确认效果。
- 试用结束后恢复原本的档位、灯光和风扇设置。

## 附录 A · `SKILL.md`

```markdown
---
name: nano3s-control
description: Read and control an Avalon Nano 3S on the local network.
---

# Nano 3S 控制

使用本目录的 `nano3s_ctl.py` 或 `nano3s_ctl.ps1`。先用 discover 和 status 核对目标设备。
改矿池或重启前请用户明确确认。只同步 slot 0 的地址和矿工名到备用槽。
设备管理员口令由用户在本机通过 AVALON_PASSWORD 提供，禁止在聊天或日志中记录。
调档时保留温度保护；调灯或改风扇后请用户现场确认，试用后恢复原设置。
```

## 附录 B · `nano3s_ctl.py`

```python
#!/usr/bin/env python3
import argparse
from concurrent.futures import ThreadPoolExecutor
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


def state_dir():
    location = os.getenv("NANO3S_HOME", "").strip()
    return Path(location).expanduser() if location else Path.home() / ".nano3s_poc"


def load(name):
    try:
        return json.loads((state_dir() / name).read_text(encoding="utf-8-sig"))
    except FileNotFoundError:
        return {}


def save(name, value):
    directory = state_dir()
    directory.mkdir(mode=0o700, parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile(mode="w", dir=directory, delete=False) as stream:
        tmp = Path(stream.name)
        try:
            json.dump(value, stream)
            stream.close()
            tmp.replace(directory / name)
        finally:
            tmp.unlink(missing_ok=True)


def lan(ip):
    return any(ipaddress.ip_address(ip) in net for net in LAN)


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
        "itemp": None if mm.get("ITemp") == "-273" else number(mm.get("ITemp")),
        "fan_rpm": number(mm.get("Fan1")),
        "fan_ratio": number(mm.get("FanR")),
        "led": mm.get("LED"),
        "led_user": mm.get("LEDUser"),
        "softoff": number(mm.get("SoftOFF")),
        "hashrate_ghs_mm": number(mm.get("GHSmm")),
    }


def fetch_device_status(ip):
    version = first(query(ip, "version"), "VERSION")
    summary = first(query(ip, "summary"), "SUMMARY")
    slots = read_slots(ip)
    return dict(telemetry(ip), product=version.get("PROD"), firmware=version.get("LVERSION"),
                mhs_av=number(summary.get("MHS av")), accepted=number(summary.get("Accepted")),
                best_share=summary.get("Best Share"), backup_slot_mismatch=backup_mismatch(slots),
                pools_summary=pool_summary(slots))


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


def assert_temperature(ip, force_unknown):
    temp = telemetry(ip)["temp_max"]
    if temp is None and not (force_unknown or os.getenv("NANO3S_ALLOW_UNKNOWN_TEMP") == "1"):
        raise ValueError("Temperature is unknown. Use --force-unknown-temp to explicitly proceed.")
    if temp is not None and temp >= MAX_SAFE_TEMP:
        raise ValueError("Device is at or above 105 C. Let it cool first.")


def run(args):
    command = args.command
    if command == "discover":
        return discover(args.subnet)
    if command == "list":
        return load("devices.json")
    if command == "add":
        if not lan(args.ip):
            raise ValueError("Target must be an RFC1918 IPv4 address.")
        devices = load("devices.json")
        devices[args.alias] = {"ip": args.ip}
        save("devices.json", devices)
        return {"ip": args.ip}
    if command == "power":
        return {"ok": False, "supported": False,
                "error": "Stock firmware has no remote soft power over TCP 4028. Use the official App or physical power button, or use mode eco for quieter operation."}
    ip = target(args.target)
    if command == "status":
        result = fetch_device_status(ip)
        if args.save_baseline:
            change_state(ip, baseline=result)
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
        if raw == "version":
            for key, value in record.items():
                if key.upper() in {"DNA", "MAC"} and value is not None and value != "":
                    record[key] = "***"
        return record
    if command == "reboot":
        if not args.confirm:
            raise ValueError("Reboot requires --confirm.")
        reboot_guard(ip)
        reboot(ip)
        return {"ok": True}
    if command == "led":
        value = LED.get(args.preset, args.raw_args)
        if not value or not re.fullmatch(r"[0-9A-Za-z_\-]+", value):
            raise ValueError("Use only letters, digits, underscores and hyphens for raw LED values.")
        reply = query(ip, "ascset", f"0,ledset,{value}")
        if re.search(r"not in \((day|dark)\)mode now", str(first(reply, "STATUS").get("Msg", "")), re.I):
            raise ValueError("Adjust the light once in the official Avalon Family App to unlock remote LED control.")
        if not ack(reply, "I", 118):
            raise ValueError("Device rejected LED setting.")
        return {"ok": True}
    if command == "mode":
        mode = MODE_IDS[args.level]
        if mode != 0:
            assert_temperature(ip, args.force_unknown_temp)
        if not ack(query(ip, "ascset", f"0,workmode,set,{mode}")):
            raise ValueError("Device rejected workmode.")
        result = {"ok": True, "workmode": MODES[mode]}
        if mode == 2:
            result["note"] = "Super reaches about 100 C and takes about 100 seconds to stabilize."
        return result
    raw_value = args.value.strip().lower()
    if raw_value == "auto":
        speed = -1
    elif re.fullmatch(r"[0-9]+", raw_value) and 15 <= int(raw_value) <= 100:
        speed = int(raw_value)
    else:
        raise ValueError("Use auto or a fan percentage from 15 to 100.")
    result = {"ok": True}
    if 15 <= speed < 50:
        assert_temperature(ip, args.force_unknown_temp)
    if speed == -1:
        before = telemetry(ip)
        temp = before["temp_max"]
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
        ("raw", "cmd", None),
    ):
        command = commands.add_parser(name)
        if position:
            command.add_argument(position, choices=choices)
        command.add_argument("target", nargs="?")
        if name in {"init-pool", "reboot"}:
            command.add_argument("--confirm", action="store_true")
        if name in {"mode", "fan"}:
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
    [switch]$FixBackupSlots
)
$ErrorActionPreference = "Stop"
$Root = if ($env:NANO3S_HOME) { $env:NANO3S_HOME } else { Join-Path $HOME ".nano3s_poc" }
$MaxSafeTemp = 105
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

function Save-Local([string]$Name, $Value) {
    [void][IO.Directory]::CreateDirectory($Root)
    $path = Join-Path $Root $Name
    $temp = "$path.$([guid]::NewGuid()).tmp"
    try {
        [IO.File]::WriteAllText($temp, ($Value | ConvertTo-Json -Depth 12), [Text.UTF8Encoding]::new($false))
        if ([IO.File]::Exists($path)) { [IO.File]::Replace($temp, $path, $null) }
        else { [IO.File]::Move($temp, $path) }
    } finally { [IO.File]::Delete($temp) }
}

function Set-State([string]$Key, [string]$IP, $Value) {
    $state = Read-Local "state.json"
    if (-not $state.ContainsKey($Key)) { $state[$Key] = @{} }
    $state[$Key][$IP] = $Value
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
        temp_max=(Get-Number $mm.TMax); itemp=$(if ($mm.ITemp -ne "-273") { Get-Number $mm.ITemp })
        fan_rpm=(Get-Number $mm.Fan1); fan_ratio=(Get-Number $mm.FanR); led=$mm.LED
        led_user=$mm.LEDUser; softoff=(Get-Number $mm.SoftOFF); hashrate_ghs_mm=(Get-Number $mm.GHSmm)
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

function Assert-Temperature([string]$IP) {
    $reading = Get-Telemetry $IP
    if ($null -eq $reading.temp_max -and !$ForceUnknownTemp -and $env:NANO3S_ALLOW_UNKNOWN_TEMP -ne "1") {
        throw "Temperature is unknown. Use -ForceUnknownTemp to explicitly proceed."
    }
    if ($null -ne $reading.temp_max -and $reading.temp_max -ge $MaxSafeTemp) {
        throw "Device is at or above 105 C. Let it cool first."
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
        "power" {
            return @{ok=$false; supported=$false; error="Stock firmware has no remote soft power over TCP 4028. Use the official App or physical power button, or use mode eco for quieter operation."}
        }
    }
    $name = if ($Target) { $Target } elseif ($Command -in @("mode", "fan", "led", "raw")) { $Arg2 } else { $Arg1 }
    $ip = Get-Target $name
    switch ($Command) {
        "status" {
            $version = (Invoke-Query $ip "version").VERSION | Select-Object -First 1
            $summary = (Invoke-Query $ip "summary").SUMMARY | Select-Object -First 1
            $slots = @(Get-Slots $ip)
            $result = Get-Telemetry $ip
            $result.product = $version.PROD
            $result.firmware = $version.LVERSION
            $result.mhs_av = Get-Number $summary.'MHS av'
            $result.accepted = Get-Number $summary.Accepted
            $result.best_share = $summary.'Best Share'
            $result.backup_slot_mismatch = Test-BackupMismatch $slots
            $result.pools_summary = @(Get-PoolSummary $slots)
            if ($SaveBaseline) { Set-State "baseline" $ip $result }
            return $result
        }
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
        "mode" {
            if (!$ModeIds.ContainsKey($Arg1)) { throw "Use eco, standard or super." }
            $mode = $ModeIds[$Arg1]
            if ($mode -ne 0) { Assert-Temperature $ip }
            if (!(Test-Ack (Invoke-Query $ip "ascset" "0,workmode,set,$mode"))) { throw "Device rejected workmode." }
            $result = @{ok=$true; workmode=$Modes[$mode]}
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
            if ($header.Msg -match 'not in \((day|dark)\)mode now') {
                throw "Adjust the light once in the official Avalon Family App to unlock remote LED control."
            }
            if (!(Test-Ack $reply "I" 118)) { throw "Device rejected LED setting." }
            return @{ok=$true}
        }
        "fan" {
            $result = @{ok=$true}
            if ($Arg1 -eq "auto") {
                $before = Get-Telemetry $ip
                $temp = $before.temp_max
                $rpm = Get-Number $before.fan_rpm
                $result.fan_rpm_before = $rpm
                if ($null -ne $temp -and $temp -lt 85.0 -and ($null -eq $rpm -or $rpm -gt 900)) {
                    if (!(Test-Ack (Invoke-Query $ip "ascset" "0,fan-spd,15"))) { throw "Device rejected fan setting." }
                    Start-Sleep -Seconds 10
                } elseif ($null -ne $temp -and $temp -lt $MaxSafeTemp -and $null -ne $rpm -and $rpm -gt 1800) {
                    if (!(Test-Ack (Invoke-Query $ip "ascset" "0,fan-spd,40"))) { throw "Device rejected fan setting." }
                    Start-Sleep -Seconds 6
                }
                $wire = "0,fan-spd,-1"
                $delay = 6
            } else {
                $speed = 0
                if (!([int]::TryParse($Arg1, [ref]$speed)) -or $speed -lt 15 -or $speed -gt 100) {
                    throw "Use auto or a fan percentage from 15 to 100."
                }
                if ($speed -lt 50) { Assert-Temperature $ip }
                $wire = "0,fan-spd,$speed"
                $delay = 15
            }
            if (!(Test-Ack (Invoke-Query $ip "ascset" $wire))) { throw "Device rejected fan setting." }
            Start-Sleep -Seconds $delay
            $reading = Get-Telemetry $ip
            $result.fan_rpm = $reading.fan_rpm
            $result.fan_ratio = $reading.fan_ratio
            return $result
        }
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
            if ($Arg1 -eq "version") {
                foreach ($key in @("DNA", "MAC")) {
                    if ([string]$record.$key -cne "") { $record.$key = "***" }
                }
            }
            return $record
        }
        default { throw "Unknown command. Run help for available commands." }
    }
}

if ($Command -in @("help", "--help", "-h")) {
    Write-Output "Commands: discover [-Subnet], add ALIAS IP, list, status [-SaveBaseline], check-pool, init-pool [-ConfirmAction] [-FixBackupSlots], mode LEVEL, led PRESET, fan VALUE, reboot [-ConfirmAction], power STATE, raw COMMAND. Use -Target for an IP or alias."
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
