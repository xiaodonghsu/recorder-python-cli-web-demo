# WiFi 直传协议（TYPE=6）

> 面向 **Python 桌面应用**（Windows / macOS）开发。设置设备连接的外部 WiFi、音频直传上传 URL、复位与查询直传状态。

| **文档项** | **内容** |
| --- | --- |
| 版本 | V1.0（2026-12-07） |
| 适用项目 | `pnote-web-win&Mac-demo` |
| 覆盖范围 | 直传 WiFi 设置 / 上传 URL 设置 / 直传参数复位 / 直传状态查询 |
| 协议依据 | pnote Android SDK AAR 逆向（字节码 + 原始 class 实跑）+ iOS `libPNote.a` 字符串交叉验证 + iOS/Android SDK 文档 |
| 逆向报告 | `reverse_engineering/WIFI_DIRECT_REVERSE_ENGINEERING.md` |
| 关联文档 | `docs/协议.md`（通用帧格式）、`docs/WiFi协议.md`（**热点模式**，与本文是**两件不同的事**） |

**一句话结论**

WiFi 直传是**独立命令族 TYPE=6**，纯 BLE、**无 TCP**。4 个接口是「发一条命令帧 → 等一条应答帧 → 解析 1 个结果码」的同步往返。

---

# 1\. 与「热点模式」的区别（先看这个）

| | 热点模式（`docs/WiFi协议.md`） | **WiFi 直传（本文）** |
| --- | --- | --- |
| 命令族 | TYPE=0（`0-19` ~ `0-24`） | **TYPE=6（`6-0` ~ `6-8`）** |
| 谁连谁 | **设备开热点，PC 连设备** | **设备连外部路由器** |
| 链路 | BLE 命令 + **TCP 192.168.1.1:27689** | **只有 BLE**，无 TCP |
| 设置的密码 | 设备**自己热点**的密码 | 设备**要连接的路由器**的密码 |

> ⚠️ `set_wifi_direct()` 与热点模式的 `set_wifi_password()` 是**完全不同的两个东西**，别混用。

---

# 2\. 命令总表

## 2.1 请求（App → 设备，BLE 写 0xAE21）

| **API** | **TYPE** | **CMD** | **DATA 载荷** | **帧长** |
| --- | --- | --- | --- | --- |
| `set_wifi_direct(ssid, pwd)` | 6 | **0** | `06 00 ‖ SSIDLEN(2B BE) ‖ SSID ‖ PWDLEN(2B BE) ‖ PWD` | `12 + len(ssid) + len(pwd)` |
| `set_remote_url(url)` | 6 | **3** | `06 03 ‖ URLLEN(2B BE) ‖ URL` | `10 + len(url)` |
| `reset_wifi_direct()` | 6 | **5** | `06 05` | 8 |
| `get_wifi_direct()` | 6 | **7** | `06 07` | 8 |

## 2.2 应答（设备 → App，BLE notify 0xAE22/23/24）

| **对应请求** | **TYPE** | **CMD** | **DATA 载荷** | **SDK JSON** |
| --- | --- | --- | --- | --- |
| `6-0` | 6 | **1** | `06 01 ‖ STATE(1B)` | `{"cmd":"27","state":"0","data":{"wifi_direct_state":"N"}}` |
| `6-3` | 6 | **4** | `06 04 ‖ STATE(1B)` | `{"cmd":"28","state":"0","data":{"wifi_direct_state":"N"}}` |
| `6-5` | 6 | **6** | `06 06`（**无 body**） | `{"cmd":"29","state":"0","data":{}}` |
| `6-7` | 6 | **8** | `06 08 ‖ SSIDLEN(2B BE) ‖ SSID ‖ STATUS(1B)` | `{"cmd":"30","state":"0","data":{"ssid":"…","status":"N"}}` |

**配对规律**：请求 CMD `N` → 应答 CMD `N+1`（0→1、3→4、5→6、7→8）。`6-2` 是协议空洞，未使用。

---

# 3\. 载荷字节布局

## 3.1 `6-0` 设置直传 WiFi

```
DATA = 06 00 | SSIDLEN_HI SSIDLEN_LO | SSID(UTF-8) | PWDLEN_HI PWDLEN_LO | PWD(UTF-8)
        ^TYPE ^CMD   \\__2B 大端__/               \\__2B 大端__/
```

- **两个长度字段都是大端**（高字节在前）。
- SSID / PWD 是 **UTF-8 字节**，长度按**字节数**算，不是字符数。

实测（SSID = 18 字节、PWD = 8 字节）：

```
5A 00 44 4C 20 00 06 00 00 12 E7 9B 9B E6 B5 B7 E6 B3 A2 E7 9A 84 69 50 68 6F 6E 65 00 08 31 31 32 32 33 33 34 34
└magic┘seq└─CRC─┘└LEN┘ └TYPE┘└CMD┘ └SSIDLEN┘└────── SSID (18B) ──────┘└PWDLEN┘└─── PWD (8B) ───┘
                          ↑大端 0x0012=18                          ↑大端 0x0008=8
```

## 3.2 `6-3` 设置上传 URL

```
DATA = 06 03 | URLLEN_HI URLLEN_LO | URL(UTF-8)
```

## 3.3 `6-8` 查询应答 —— 最容易写错的一处

```
DATA = 06 08 | SSIDLEN_HI SSIDLEN_LO | SSID(UTF-8) | STATUS(1B)
                                     └─长度大端─┘             ↑在帧的最末尾
```

```
5A 0A D3 E5 0F 00 06 08 00 0A 4F 66 66 69 63 65 57 69 46 69 00
                        └0x000A┘=10 └──── "OfficeWiFi" ────┘ ↑status=0
```

**STATUS 在帧末尾**，不在长度字段后面。顺序是「长度 → SSID → 状态」。

---

# 4\. Python 实现

## 4.1 常量（已加到 `recorder/protocol.py`）

```python
TYPE_WIFI_DIRECT = 6  # WiFi 直传（设备连外部路由器 + 音频上云）

WIFI_DIRECT_SET_REQ = 0      # App→Dev 设置直传 SSID+密码
WIFI_DIRECT_SET_RESP = 1     # Dev→App 设置结果: 1B 结果码
WIFI_DIRECT_URL_REQ = 3      # App→Dev 设置上传 URL
WIFI_DIRECT_URL_RESP = 4     # Dev→App URL 设置结果: 1B 结果码
WIFI_DIRECT_RESET_REQ = 5    # App→Dev 复位直传参数
WIFI_DIRECT_RESET_RESP = 6   # Dev→App 复位应答（无 body，无结果码）
WIFI_DIRECT_GET_REQ = 7      # App→Dev 查询直传 SSID/连接状态
WIFI_DIRECT_GET_RESP = 8     # Dev→App 查询应答: ssidLen:2B BE + ssid + status:1B

WIFI_DIRECT_MAX_FIELD = 65535  # 单字段最大字节数（UTF-8 字节，非字符）
```

## 4.2 帧构造（已加到 `recorder/protocol.py`）

```python
def _encode_wifi_field(text: str, label: str) -> bytes:
    """把直传字段编码为 UTF-8 字节并做本地校验。

    校验规则与 Android SDK 一致（c/e.a(String,String)）：
        - None → 报错「<label>不能为空」
        - UTF-8 字节数 > 65535 → 报错「<label>长度不能超过65535字节」

    注意长度按**字节数**判定，不是字符数：8 个汉字 = 8 码点但 24 字节。
    """
    if text is None:
        raise ValueError(f"{label}不能为空")
    raw = text.encode("utf-8")
    if len(raw) > WIFI_DIRECT_MAX_FIELD:
        raise ValueError(
            f"{label}长度不能超过{WIFI_DIRECT_MAX_FIELD}字节")
    return raw


def build_set_wifi_direct(seq: int, ssid: str, password: str) -> bytes:
    """构造 6-0 设置直传 Wi-Fi 帧。

    DATA = [0x06][0x00][SSIDLEN:2B BE][SSID][PWDLEN:2B BE][PWD]
    两个长度字段均为**大端**（高字节在前）。

    完整帧长 = 12 + len(ssid_utf8) + len(password_utf8)。
    """
    ssid_b = _encode_wifi_field(ssid, "Wifi SSID")
    pwd_b = _encode_wifi_field(password, "Wifi Password")
    params = (struct.pack(">H", len(ssid_b)) + ssid_b
              + struct.pack(">H", len(pwd_b)) + pwd_b)
    return build_command(seq, TYPE_WIFI_DIRECT, WIFI_DIRECT_SET_REQ, params)


def build_set_remote_url(seq: int, url: str) -> bytes:
    """构造 6-3 设置直传上传 URL 帧。

    DATA = [0x06][0x03][URLLEN:2B BE][URL]，长度字段大端。
    完整帧长 = 10 + len(url_utf8)。
    """
    url_b = _encode_wifi_field(url, "Remote URL")
    params = struct.pack(">H", len(url_b)) + url_b
    return build_command(seq, TYPE_WIFI_DIRECT, WIFI_DIRECT_URL_REQ, params)


def build_reset_wifi_direct(seq: int) -> bytes:
    """构造 6-5 复位直传参数帧：DATA = [0x06][0x05]（8B 整帧）。"""
    return build_command(seq, TYPE_WIFI_DIRECT, WIFI_DIRECT_RESET_REQ)


def build_get_wifi_direct(seq: int) -> bytes:
    """构造 6-7 查询直传 Wi-Fi 帧：DATA = [0x06][0x07]（8B 整帧）。"""
    return build_command(seq, TYPE_WIFI_DIRECT, WIFI_DIRECT_GET_REQ)
```

## 4.3 应答解析（已加到 `recorder/protocol.py`）

```python
def decode_wifi_direct_result(body: bytes) -> int:
    """解码 6-1 / 6-4 的 1B 结果码；0=成功，非 0=失败。

    body 是 Frame.body（已去掉 TYPE、CMD）。注意 SDK 外层 JSON 的
    "state" 恒为 "0"，真实结果只看这个结果码。
    """
    return body[0] if body else -1


def decode_wifi_direct_info(body: bytes) -> tuple:
    """解码 6-8 查询应答：(ssid, status)。

    body 布局 = [SSIDLEN:2B BE][SSID][STATUS:1B]。
    - SSIDLEN 为**大端**，与 0-60 设备名（小端）相反；
    - STATUS 在**末尾**，不是紧跟长度；
    - SSID 按 UTF-8 解码，尾随 NUL 一并保留（与 0-20 热点名不同，
      此处 SDK 未做裁剪，需要时自行 split("\\0", 1)[0]）。
    """
    if len(body) < 3:
        raise ValueError("6-8 应答过短，无法解析 SSID 长度")
    (ssid_len,) = struct.unpack_from(">H", body, 0)
    if len(body) != ssid_len + 3:
        raise ValueError(
            f"6-8 应答长度不符：声明 SSID {ssid_len}B，实际 body {len(body)}B")
    ssid = body[2:2 + ssid_len].decode("utf-8", errors="replace")
    status = body[-1]
    return ssid, status
```

## 4.4 设备层（已加到 `recorder/device.py`）

```python
    async def set_wifi_direct(self, ssid: str, password: str,
                              timeout: float = CMD_TIMEOUT) -> int:
        """6-0/6-1 设置设备直传网络的 SSID 与密码，返回结果码（0=成功）。

        与「热点模式」的 SetWifiPassword 完全不同：这里设的是**设备要连接的
        外部路由器**的 WiFi，不是设备自己开的热点。

        本地先校验参数（None / 超 65535 字节）并抛 ValueError，**不发帧**；
        校验通过后才发帧。变长帧必须整帧单写，拆包会让设备解析错乱。
        """
        frame = P.build_set_wifi_direct(self._seq.next(), ssid, password)
        resp = await self._wifi_direct_exchange(
            frame, P.WIFI_DIRECT_SET_RESP, timeout)
        return P.decode_wifi_direct_result(resp.body)

    async def set_remote_url(self, url: str,
                              timeout: float = CMD_TIMEOUT) -> int:
        """6-3/6-4 设置音频直传的服务器上传 URL，返回结果码（0=成功）。"""
        frame = P.build_set_remote_url(self._seq.next(), url)
        resp = await self._wifi_direct_exchange(
            frame, P.WIFI_DIRECT_URL_RESP, timeout)
        return P.decode_wifi_direct_result(resp.body)

    async def reset_wifi_direct(self,
                                 timeout: float = CMD_TIMEOUT) -> bool:
        """6-5/6-6 复位直传参数。

        注意：6-6 应答**没有结果码**（body 为空），无法区分成功/失败，
        因此这里只能返回「是否收到应答」。
        """
        frame = P.build_reset_wifi_direct(self._seq.next())
        await self._wifi_direct_exchange(
            frame, P.WIFI_DIRECT_RESET_RESP, timeout)
        return True

    async def get_wifi_direct(self,
                              timeout: float = CMD_TIMEOUT) -> tuple:
        """6-7/6-8 查询当前直传 SSID 与连接状态，返回 (ssid, status)。

        status：0=成功/已连接，1=失败（具体含义以固件为准）。
        """
        frame = P.build_get_wifi_direct(self._seq.next())
        resp = await self._wifi_direct_exchange(
            frame, P.WIFI_DIRECT_GET_RESP, timeout)
        return P.decode_wifi_direct_info(resp.body)

    async def _wifi_direct_exchange(self, frame: bytes, resp_cmd: int,
                                     timeout: float) -> Frame:
        """发送已构造好的 TYPE=6 帧并等待对应应答 CMD。

        Android SDK 靠 TYPE/CMD 天然路由、不做请求应答配对；Python 侧
        必须自己在 (6, resp_cmd) 上建立等待表。**必须先注册等待再发帧**，
        否则应答可能在等待表建立前就到了。
        """
        key = (P.TYPE_WIFI_DIRECT, resp_cmd)
        fut: asyncio.Future = asyncio.get_running_loop().create_future()
        self._waiters[key] = fut
        try:
            # 变长帧整帧单写：设备按整帧解析，拆包会错乱
            await self.transport.write_frame(frame, atomic=True)
            return await asyncio.wait_for(fut, timeout)
        finally:
            self._waiters.pop(key, None)
```

## 4.5 使用示例

```python
from recorder.device import Recorder

rec = Recorder()

# 扫描并连接（scan() 返回设备列表）
devices = await rec.scan()
await rec.connect(devices[0])

# 设置设备要连接的外部路由器
code = await rec.set_wifi_direct("OfficeWiFi", "pw123456")
if code == 0:
    print("直传 WiFi 设置成功")

# 设置音频直传的服务器上传 URL
code = await rec.set_remote_url("https://example.com/audio/upload")

# 查询当前直传状态
ssid, status = await rec.get_wifi_direct()
print(f"当前直传 SSID={ssid!r} status={status}")

# 复位直传参数
await rec.reset_wifi_direct()
```

---

# 5\. 验收清单

| **检查项** | **通过标准** |
| --- | --- |
| `6-0` 请求帧 | `set_wifi_direct("盛海波的iPhone", "11223344")` → `5A 00 44 4C 20 00 06 00 00 12 …`，与 Android SDK **逐字节一致** |
| `6-3` 请求帧 | `set_remote_url("https://example.com/audio/upload")` → `… 06 03 00 20 …` |
| `6-5` / `6-7` 请求帧 | 8B 整帧，`… 06 05` / `… 06 07` |
| 长度字段字节序 | SSID 16 字符 → 长度字段 `00 10`（**大端**）；小端读会得到 4096 |
| URL 长度字段 | URL 59 字节 → `00 3B`（大端） |
| 长度跨 255 | SSID 300 字符 → `01 2C`（大端），帧长 314B |
| 按字节而非字符计长 | 8 个汉字 → 长度字段 `00 18`（24 字节） |
| 参数校验 | `None` / 超 65535 字节 → 本地抛 `ValueError`，**不发帧** |
| `6-1` 应答 | 收到 `06 01 00` → 返回码 0；`06 01 01` → 返回码 1 |
| `6-4` 应答 | 收到 `06 04 00` → 返回码 0 |
| `6-6` 应答 | 收到 `06 06`（无 body）→ `reset_wifi_direct()` 返回 `True` |
| `6-8` 应答 | 收到 `06 08 00 0A "OfficeWiFi" 00` → `("OfficeWiFi", 0)` |
| `6-8` 状态位置 | STATUS 在**帧末尾**（`frame[-1]`），不是长度字段后 |
| 应答配对 | 设备发 `6-1` 不能唤醒等待 `6-4` 的调用 |
| 超时处理 | 设备不应答 → 抛 `asyncio.TimeoutError`，等待表被清理 |
| 整帧单写 | 变长帧以 `atomic=True` 写入，不拆包 |

---

# 6\. 坑清单

| # | **坑** | **说明** |
| --- | --- | --- |
| 1 | **长度字段是大端** | `6-0` 的 SSID/PWD 长度、`6-8` 的 SSID 长度都高字节在前。同族 `0-60` 设备名却是**小端**，别照抄 |
| 2 | **TYPE=6 不是 TYPE=0** | 厂商 docx 的 TYPE 表只有 0/1/2/3，本族是 pnote 系 SDK 扩展；固件不支持时**超时**而非报错 |
| 3 | **`cmd=29` 没有结果码** | ResetWifi 应答无 body，无法区分成功/失败 |
| 4 | **外层 `state` 恒为 `"0"`** | 判断结果只看 `data.wifi_direct_state`（cmd 27/28）或 `data.status`（cmd 30） |
| 5 | **`6-2` 是空洞** | 请求 CMD 0/3/5/7，应答 CMD 1/4/6/8，跳过 2 |
| 6 | **STATUS 在帧末尾** | `6-8` 布局是「长度 → SSID → 状态」，状态不是紧跟长度 |
| 7 | **长度按字节不按字符** | 「8 个汉字」= 8 码点但 24 字节，长度字段填 24 |
| 8 | **别和热点模式混** | `set_wifi_direct()` 设的是**设备要连的路由器**；`set_wifi_password()` 设的是**设备自己的热点** |
| 9 | **无自动应答配对** | Android SDK 靠 CMD 天然路由；Python 侧要自己按 `(6, CMD)` 建等待表 |
| 10 | **必须整帧单写** | URL 60 字符就 70B，可能超 MTU-3。**拆包会让设备解析错乱**，故用 `atomic=True` |
| 11 | **接收侧不校验 CRC** | 与热点模式同源，设备发坏 CRC 不会报错 |
| 12 | **`6-8` 的 SSID 可能带尾随 NUL** | SDK 未裁剪；需要干净名字时 `ssid.split("\0", 1)[0]` |

---

# 附录 A\. 协议依据（逆向证据）

| **项** | **事实** |
| --- | --- |
| 枚举 → case | `WindBluetoothService$a0.a[]`：`c/d.h0→53`、`i0→54`、`j0→55`、`k0→56` |
| case → 帧构造 | `onMessageEvent(c.c)` tableswitch：53 → `c/e.b(String,String)`；54 → `c/e.b(String)`；55 → `c/e.C()`；56 → `c/e.v()` |
| `6-0` 布局 | `c/e.b(String,String)` 字节码：`buf[0]=6`、`buf[1]=0`、`buf[2..3]=SSIDLEN(大端)`、`buf[4..]=SSID`、`buf[4+lenS..]=PWDLEN(大端)`、`buf[6+lenS..]=PWD` |
| `6-3` 布局 | `c/e.b(String)`：`buf[0]=6`、`buf[1]=3`、`buf[2..3]=URLLEN(大端)`、`buf[4..]=URL` |
| `6-5` / `6-7` | `c/e.C()` → `{0x06,0x05}`；`c/e.v()` → `{0x06,0x07}` |
| 应答分派 | `WindBluetoothService.e(byte[])` tableswitch on `c/a.d()`（= `frame[6]`，TYPE）case 6 → 偏移 135：CMD 1→`g/a.p`、4→`g/a.o`、6→`g/a.a()`、8→`f/n` |
| `6-8` 解析 | `f/n` 构造：`payload[1]<<8 \| payload[2]` = SSIDLEN（**大端**）、`new String(payload,3,len,UTF_8)` = SSID、`payload[len-1]` = STATUS；校验 `payload.length == SSIDLEN+4` |
| JSON 格式 | `g/a.p(int)`/`g/a.o(int)`/`g/a.a()`/`g/a.a(String,int)` 的格式串常量 |
| iOS 一致性 | `libPNote.a` 内嵌 `{"cmd":"27"…}` / `{"cmd":"30"…}` 格式串，与 Android 逐字节一致 |

**验证脚本**：
- `reverse_engineering/runtime/src/WifiDirectVerify.java` —— Android SDK 原始 class 实跑（4 个请求帧 + 4 类应答 + JSON + 参数校验 + 大端判定）。
- `pnote-web-win&Mac-demo/tests/check_wifi_direct.py` —— Python 帧与 SDK 帧逐字节对拍。
- `pnote-web-win&Mac-demo/tests/check_wifi_direct_device.py` —— device 层往返（桩件，含配对 / 超时 / 清理）。
- `pnote-web-win&Mac-demo/tests/test_protocol.py::TestWifiDirectFrames` —— 单元测试。
