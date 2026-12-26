# mod_data 客户端说明

## 1. 服务地址

| 服务 | 默认地址 | 配置（`config.toml`） | 用途 |
| --- | --- | --- | --- |
| WebSocket | `ws://127.0.0.1:8765` | `[server] host`、`port` | 请求、订阅、推送（只传小消息） |
| HTTP | `http://<主机>:8790/data/` | `[http]`、`[data] uri` | 只读下载数据文件 |

- WebSocket 默认只监听本机。远程客户端需把 `[server] host` 改为 `0.0.0.0`。
- 两个端口都没有鉴权，只应在可信网络中开放。
- 消息里只给 URI（如 `/data/csv/....csv.gz`），客户端自己拼上 HTTP 服务地址。
- 抓取周期默认 3 秒，只在工作日交易时段进行（`task.toml`），没有节假日历。

## 2. 推荐用法：DataReceiver

依赖 `websockets` 和 `numpy`。

```python
import asyncio
from mod_data.datar import DataReceiver
from mod_data.tasks.sina_stock import binfmt


async def run(commander):
    datar = DataReceiver("ws://127.0.0.1:8765")
    while True:
        try:
            data = await datar.realtime_npy()     # float32 (N, 14)
            commander.update(data)                # 例如 data[:, binfmt.C_PRICE]
        except OSError:                           # 含 ConnectionError、TimeoutError、下载失败
            await asyncio.sleep(3)                # 下次调用自动重连
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `uri` | `ws://127.0.0.1:8765` | WebSocket 地址 |
| `task` | `sina_stock` | 任务名 |
| `data_dir` | `/var/tmp/data` | 本机数据目录 |
| `data_uri` | `/data` | 与服务端 `[data] uri` 一致 |
| `http_base` | `uri` 的主机、8790 端口 | 用 nginx 等时指定 |
| `download_timeout` | `10.0` | 下载超时（秒） |
| `history` | `True` | 启动或重连后先补齐当日数据 |

- `http_base` 的主机是 `127.0.0.1`、`localhost` 或 `::1` 时直接读本地文件，否则走 HTTP。经 SSH 隧道连接远端时不适用。
- `realtime_npy()`：逐次返回有变化的记录。`realtime_csv()`：返回最新周期的 CSV 文本，处理慢时跳过旧周期，不补历史。
- 没有新数据时调用会一直等待。
- `datar.last` 是最近一次返回数据的信息（`timestamp`、`count` 等），历史数据带 `history: True`。
- 用完调用 `await datar.close()`，或使用 `async with`。

### 历史补齐

- 需要服务端 `persist_bin = true`。
- 本机：按时间顺序逐个返回当日周期文件。远端：下载当日 BIN，作为一个大数组返回。
- 之后接实时数据，按 BIN 行号去掉重叠部分。
- “当日”按客户端本地日期判断，客户端与服务端应在同一时区。
- 个别周期写入异常时会缺数据，但不会重复或错位。

命令行检查：`python3 -m mod_data.datar [--uri URI] [--data-dir DIR] [--http-base URL] [--csv]`

## 3. WebSocket 协议（版本 1）

任何 WebSocket 客户端都可使用。每条消息是一个 JSON 对象（文本帧）。

请求字段：`action`（必填）、`task`、`resource`、`id`（可选，原样带回）。
响应字段：`ok`、`v`、`id`；失败时带 `error`。

```text
→ {"id": 1, "action": "subscribe", "task": "sina_stock", "resource": "/realtime/npy"}
← {"ok": true, "action": "subscribe", "task": "sina_stock", "resource": "/realtime/npy",
   "timestamp": "20261225093325", "fetched_at": 1798162405.8, "count": 3865,
   "pages_total": 59, "pages_failed": 0,
   "urls": {"npy": "/data/npy/20261225093325_0_3865.npy.gz"}, "v": 1, "id": 1}
```

| action | 请求字段 | 说明 |
| --- | --- | --- |
| `ping` | 无 | 返回 `pong` |
| `get` | `task`、`resource` | 取一次资源 |
| `subscribe` | `task`、`resource` | 返回当前数据，之后推送 |
| `unsubscribe` | 可选 `task`、`resource` | 不带 `resource` 时取消全部订阅 |
| `tasks` | 无 | 任务列表及在线状态 |
| `deploy`、`undeploy`、`config` | `task` | 上线、下线、查看配置 |
| `task_settings`、`save_task_settings` | `task`（保存时另需 `version`、`values`） | 读写 `task.toml` |

| 资源 | 方式 | `urls` | 说明 |
| --- | --- | --- | --- |
| `/realtime/npy` | get、subscribe | `npy` | 最近一次有变化的记录；无变化的周期不推送 |
| `/realtime/csv` | get、subscribe | `csv`，`persist_json` 时另有 `json` | 本周期全部记录 |
| `/<code>/<date>` | get | `npy` | 单股当日 NPY，需 `persist_bin` |
| `/<code>/<date>/csv` | get | `csv` | 单股当日 CSV，需 `persist_bin` |

实时资源字段：`timestamp`（周期开始时间，服务端本地时间）、`fetched_at`（Unix 秒）、`count`（行数）、`pages_total`、`pages_failed`（大于 0 表示本周期缺页）、`urls`。尚无数据时 `timestamp`、`urls` 为 `null` 并带 `message`。
单股资源字段：`code`、`date`、`count`、`urls`。

推送（没有 `ok` 和 `id`）：

- `{"event": "data", "task": ..., "resource": ..., <资源字段>, "v": 1}`
- `{"event": "offline", "task": ..., "v": 1}`：任务下线，订阅失效，需重新订阅。

接收过慢（单条发送超过 5 秒）的连接会被关闭。

### 使用 ModDataClient

```python
from mod_data.client_lib import ModDataClient

async with ModDataClient("ws://127.0.0.1:8765", http_base="http://127.0.0.1:8790") as client:
    messages = client.messages()                      # 先创建，避免漏掉推送
    await client.subscribe("sina_stock", "/realtime/npy")
    async for message in messages:
        if message.get("event") == "data":
            content = await client.download(message["urls"]["npy"])
```

## 4. 数据文件（`/data/`）

| 路径 | 内容 | 保留 |
| --- | --- | --- |
| `npy/YYYYMMDDHHMMSS_起_止.npy.gz` | 周期增量，float32 | `persist_bin` 时全部保留 |
| `npy/YYYYMMDDHHMMSS.npy.gz` | 同上，无行号（未开 `persist_bin`） | 最新 `csv_keep` 个 |
| `csv/YYYYMMDDHHMMSS.csv.gz` | 周期全量 CSV | `persist_csv` 时全部，否则最新 `csv_keep` 个 |
| `raw/YYYYMMDDHHMMSS.json.gz` | 原始 JSON，仅 `persist_json` | 全部保留 |
| `sina_stock_YYYYMMDD.bin`、`.idx` | 当日增量记录及代码索引 | 全部保留 |
| `npy/<code>/<code>-YYYYMMDD.npy`、`.csv` | 单股当日数据，按请求生成 | 不自动清理 |

命名：`YYYYMMDDHHMMSS` 为周期开始时间；`YYYYMMDD` 为日期；`<code>` 为 6 位股票代码；`起_止` 为本批记录在当日 BIN 中的行号（从 0 起，含起不含止）。

### 4.1 字段

| 列 | 含义 | BIN 类型 × 倍数 | NPY 单位 | CSV 单位 |
| --- | --- | --- | --- | --- |
| `code` | 股票代码 | uint32 × 1 | 整数值 | 文本 |
| `dura` | 交易秒数 | uint16 × 1 | 秒 | 秒 |
| `price` | 现价 | uint32 × 0.01 | 元 | 元 |
| `yest` | 昨收 | uint32 × 0.01 | 元 | 元 |
| `open` | 开盘 | uint32 × 0.01 | 元 | 元 |
| `high` | 最高 | uint32 × 0.01 | 元 | 元 |
| `low` | 最低 | uint32 × 0.01 | 元 | 元 |
| `vol` | 累计成交量 | uint32 × 1（股） | 手 | 股 |
| `amt` | 累计成交额 | uint64 × 0.01（元） | 万元 | 元 |
| `zd` | 涨跌额 | int32 × 0.01 | 元 | 元 |
| `zf` | 涨跌幅 | int32 × 0.01 | % | % |
| `hs` | 换手率 | uint32 × 0.01 | % | % |
| `buy` | 买一价 | uint32 × 0.01 | 元 | 元 |
| `sell` | 卖一价 | uint32 × 0.01 | 元 | 元 |
| `time` | 行情时间 `HH:MM:SS` | 无 | 无 | 仅 CSV |

`dura`：09:30:00–11:30:00 为 0–7200，13:00:01–15:00:05 为 7201–14405。其他时间的记录不保存。
BIN 和 NPY 中空值、无效值和超出类型范围的值为 0。

### 4.2 周期 NPY

gzip 压缩的 `.npy`，`float32` 二维数组 `(N, 14)`，列序为上表 `code` 到 `sell`，下标常量 `binfmt.C_CODE` 至 `binfmt.C_SELL`。批内按代码排序。只含相对上次保存 `dura` 或 `amt` 有变化的记录。

```python
import gzip, io
import numpy as np
data = np.load(io.BytesIO(gzip.decompress(content)), allow_pickle=False)
```

### 4.3 单股 NPY 和 CSV

- NPY 不压缩，`float32` `(N, 13)`，没有 `code` 列，下标常量 `binfmt.I_DURA` 至 `binfmt.I_SELL`。比周期 NPY 的下标小 1，两套不要混用。
- CSV 不压缩，表头同周期 CSV；`code`、`dura`、`vol` 为整数，其余两位小数。
- 当天的文件每次请求重新生成，历史日期已存在则直接返回。

### 4.4 周期 CSV

表头 `code,dura,price,yest,open,high,low,vol,amt,zd,zf,hs,buy,sell,time`。值取自原始 JSON，不做换算和舍入；不去重，不按代码排序。

### 4.5 BIN 和索引

BIN 为定长记录，每条 58 字节，小端，无文件头；`.idx` 每行一个 `uint32` 股票代码，与 BIN 行对应。

```python
from mod_data.tasks.sina_stock import binfmt
rows = np.fromfile("/var/tmp/data/sina_stock_20261225.bin", dtype=binfmt.DTYPE)   # 存储值
values = binfmt.decode_float64(rows)          # 还原倍数，单位：股、元
array = binfmt.decode_cycle_npy(rows)         # 与周期 NPY 相同：手、万元
```

精度：`float32` 的累计成交额在 100–200 亿元时间隔约 625–1250 元。
