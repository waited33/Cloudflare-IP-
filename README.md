# Cloudflare IP 优选集成 ProxyIP 工具

一个带 Web UI 的 Cloudflare CDN IP 优选程序，支持**多端口扫描**、**TCPing 延迟测速**、**HTTP+TLS+Trace 三重验证**和**下载速度测速**。

灵感来源：[XIU2/CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest/)

---

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 🌐 **Web UI 界面** | 暗色主题，浏览器操作，实时进度展示 |
| 🔌 **多端口扫描** | 默认扫描 443、2053、2083、**2087**、2096、8443，可自定义端口 |
| 📡 **TCPing 延迟测速** | 高并发 TCP 连接测试，精确到毫秒 |
| 🔒 **三重 CF 身份验证** | HTTP HEAD 检查 `server: cloudflare` → TLS 证书颁发者检查 → `cdn-cgi/trace` 接口查询，任意一层通过即确认为 Cloudflare 节点（默认开启） |
| ⚡ **HTTP 延迟测速** | 测量到 `speed.cloudflare.com` 的 HTTP 延迟（仅供参考）；注意：它不等于 V2Ray 节点的实际延迟，后者取决于你的代理后端是否可达 |
| 🗺️ **地区码识别** | 自动提取 Cloudflare 数据中心三字码（如 LAX、NRT），失败时回退 cdn-cgi/trace |
| 📥 **下载速度测速** | 真实下载文件计算带宽（MB/s）；**测速失败（速度为 0）的 IP 自动剔除**，避免导出到 v2rayN 后出现延迟 -1 |
| 🔄 **SSE 实时推送** | 进度条、日志实时更新；迟连也能通过快照恢复进度与结果 |
| 🔗 **代理连通性测试** | 可选填入你的 Worker / 反代地址，逐 IP 验证「能否真正连上你的代理后端」，结果表中「ProxyIP」列标注 是/否（避免已认证却走不了的假阳性） |
| 🏷️ **代理池标注** | 自动识别 IP 是否属于 Cloudflare 官方段（ips-v4），结果表标注「官方段 / 第三方」供参考，不参与剔除 |
| 👆 **点击复制** | 点击结果行即可复制 `IP:端口` 到剪贴板，方便填入客户端 |
| 📊 **结果导出** | 一键导出 CSV 文件（含 HTTP 延迟、CF 验证状态、地区码、ProxyIP、是否官方段列），可用 Excel 打开 |
| 📥 **IP 数据库下载** | 支持从远程 URL 下载最新 IP 列表，无需手动维护本地文件 |
| ⚙️ **测速网址可替换** | 支持自建测速文件地址 |
| 🎛️ **灵活过滤** | 延迟上限、丢包率上限、下载速度下限 |
| 🗺️ **偏好数据中心** | 可选指定偏好的 Cloudflare 地区码（如 `hkg`），支持逗号分隔多地区（如 `hkg,sin`）、大小写不敏感、前缀匹配（`hk`↔`hkg`）；优先保留匹配地区节点，未知地区码的节点也会保留以免误删；关闭下载测速时同样生效 |
| 🔐 **代理地址脱敏** | 日志与界面中代理连通性测试的地址默认打码显示，避免泄露你的 Worker / 反代域名 |
| 🔗 **强制直连** | 程序启动时自动清除所有代理环境变量（`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` 等），所有 HTTP 客户端均设置 `Proxy: nil`，确保每项测试（CF 验证、延迟测速、下载测速、代理连通性）都基于本机到 CF IP 的真实直连数据，杜绝代理泄漏导致的误判 |
| 💻 **零依赖** | 仅使用 Go 标准库，无需安装任何第三方包 |

---

## 🚀 快速开始

### 方式一：直接运行（推荐）

双击运行已编译好的可执行文件：

```
CloudflareIPScanner.exe
```

然后在浏览器中打开：

```
http://localhost:8090
```

### 方式二：从源码编译

需要安装 [Go](https://go.dev/dl/) 1.18+。

```bash
# 克隆或复制项目
cd CloudflareIPScanner

# 编译
go build -o CloudflareIPScanner.exe .

# 运行
./CloudflareIPScanner.exe
```

---

## 📖 使用说明

### 1. 启动程序

运行 `CloudflareIPScanner.exe`，终端会显示：

```
===========================================
  Cloudflare IP 优选工具 (带 UI)
  端口扫描: 443, 2053, 2083, 2087, 2096, 8443
===========================================
启动 Web 服务器...
请在浏览器中打开: http://localhost:8090
```

### 2. 打开 Web UI

浏览器访问 `http://localhost:8090`，你会看到如下配置面板：

![界面示意]

- **IP 段范围**：优先使用文本框内输入的 CIDR 网段（逗号或换行分隔均可）；留空则自动读取同目录下的 `ip.txt` 文件
- **IP 数据库下载地址（可选）**：可填入一个返回 IP 列表的 URL（每行一个 IP 或 CIDR），程序会优先下载并解析该列表作为扫描范围（留空则使用上方「IP 段范围」或 `ip.txt`）
- **扫描端口**：默认勾选 443、2053、2083、**2087**、2096、8443，支持点击切换或自定义添加端口
- **偏好数据中心（可选）**：填入偏好的 Cloudflare 地区码（如 `hkg`），可逗号分隔指定多个地区（如 `hkg,sin`），大小写不敏感并支持前缀匹配（`hk` 可匹配 `hkg`）。程序优先保留匹配地区的节点，colo 未知（测速失败）的节点也会保留以免误删；**无论是否开启下载测速，偏好筛选都会生效**
- **测速网址**：默认使用 Cloudflare 官方测速地址，可替换为自建文件
- **严格验证 CF 节点身份**：默认勾选。开启时使用**三重验证**（HTTP HEAD → TLS 证书 → cdn-cgi/trace），任意一层通过即确认为 Cloudflare 节点。验证方式列会标注实际通过的层级（HTTP / TLS / Trace）。⚠️ 注意：这只能确认「IP 归 Cloudflare 所有」，**并不代表它能当代理用**——能否访问 YouTube 取决于你的 Worker / 反代后端是否可达，请用下方「代理连通性测试地址」进一步验证
- **代理连通性测试地址（可选）**：填入你的 Worker / 反代地址后，工具会逐 IP 验证「能否真正连上你的代理后端」；该地址在日志与界面中**默认脱敏显示**（如 `https://x***.workers.dev`），避免泄露你的域名
- **线程数**：默认 200，范围 1~1000
- **延迟测速次数**：默认每个 IP 测 4 次

> 💡 想扫描官方 Cloudflare 网段，可直接使用仓库自带的 `ip-cf-official.txt`（15 条官方 v4 网段）。将其内容粘贴进「IP 段范围」文本框，或复制替换 `ip.txt` 即可。

### 3. 开始扫描

点击 **🚀 开始扫描** 按钮，扫描分五个阶段自动进行：

1. **延迟测速阶段（TCPing）**：程序并发 TCP 连接到所有 IP:Port 组合，实时显示进度
2. **三重 CF 身份验证阶段**：依次尝试三种验证方式，任意一层通过即确认为 Cloudflare 节点：
   - **第一层 · HTTP HEAD**：检查 `server: cloudflare` 响应头（最可靠，同时获取 colo 地区码和 HTTP 延迟）
   - **第二层 · TLS 证书**：检查 TLS 握手后服务器证书颁发者是否包含 Cloudflare 标识（可识别 HTTP 头未返回 cloudflare 但确实由 CF 签发证书的第三方 IP）
   - **第三层 · cdn-cgi/trace**：通过 Cloudflare 网络访问 trace 接口获取 colo 地区码（最可靠的 CF 网络标志）
3. **代理连通性测试阶段**（可选）：若配置了「代理连通性测试地址」，逐 IP 发起真实 WebSocket 握手验证能否打通到你的 Worker / 反代后端
4. **下载测速阶段**：从延迟最低且验证通过的 IP 中选取前 N 个进行真实下载测速；**速度为 0 的 IP（测速失败、无法承载流量）会被自动剔除**，避免导出到 v2rayN 后出现延迟 -1
5. **结果展示**：按下载速度排序（如禁用下载则按延迟排序）；若设置了「偏好数据中心」，则优先展示匹配地区的节点，其次为地区码未知的节点。表格中显示 **TCP 延迟、HTTP 延迟、CF 验证状态、验证方式、地区码、下载速度、IP 来源（官方段/第三方）、ProxyIP** 等列

### 4. 导出结果

点击 **📥 导出CSV** 按钮，自动下载 CSV 文件，可用 Excel 打开。

### 5. 关于「已认证却走不了 / 延迟 -1 / YouTube 不通」

本工具扫出的「CF 验证 ✓」只代表 **该 IP 确实属于 Cloudflare**（每个 Cloudflare 边缘节点对 `speed.cloudflare.com` 都会返回 `server: cloudflare` 响应头），**并不等于它能当代理用**。而且 `server: cloudflare` 这个响应头**可以被任意服务器伪造**，所以仅凭它判定的「已认证」会出现假阳性——这正是「已认证却走不了、V2Ray 显示延迟 -1」的根因。

裸的 Cloudflare CDN IP 本身不是代理，要借它访问 YouTube 等，你必须有：

1. 一个部署好的 **Cloudflare Worker / 反代后端**；
2. 在客户端（v2rayN 等）把该节点的 **地址** 设为优选出的 CF IP，同时把 **SNI / Host（伪装域名）设为你的 Worker 域名**，Cloudflare 才会把流量路由到你的后端。

客户端显示 **延迟 -1** 或 `read/write on closed pipe`，根因几乎都是 **该 IP 连不上你的后端**（SNI/Host 没设对、或 Worker 本身挂了），与「IP 是不是 Cloudflare 的」无关。

> 💡 **正确做法**：在「代理连通性测试地址」里填入你的 Worker 地址（如 `https://xxx.workers.dev`），工具会对每个「已认证」的 CF IP 额外做一次真实连通性测试（以你的域名为 SNI 连到该 IP）。结果表「ProxyIP」列会标注 **是 / 否**：所有通过 CF 验证的优选 IP 都会保留并在结果中标注（不会因 ProxyIP=否 而被剔除），由你自行判断是否选用——`ProxyIP=否` 的 IP 在 V2Ray 里多半会延迟 -1 或连不上（连不上你的后端），`ProxyIP=是` 才是真正能打通后端的可用 ProxyIP。若未配置该地址，工具只能确认「IP 属于 Cloudflare」，ProxyIP 列显示「未测」，请勿直接当作可用代理导出。

### 5.1 为什么 ProxyIP=是 但 V2rayN 延迟仍然很大 / 半天没反应

`ProxyIP=是` 只验证了一件事：**用该 IP 当前端、以你的 Worker 域名为 SNI，能否 TLS 连到 Worker 根路径**（`https://你的域名/`）。它**不等于端到端延迟**。

V2rayN 节点的真实总延迟由四跳组成：

1. **你 → 前端 CF IP**：本工具的 `ProxyIP` 连通性测的就是这一跳；
2. **前端 IP → 你的 Worker**：走 Cloudflare 骨干网，**取决于前端 IP 与 Worker 是否同区域**；
3. **Worker → 后端 `/proxyip=xxx`**：若你的 Worker 走 proxyip 转发，这一跳**取决于后端 IP 与 Worker 的距离**；
4. **后端 → 目标网站**（YouTube 等）。

所以即便第 1 跳很小，只要第 2/3 跳跨大洲，V2rayN 照样显示几百~上千毫秒甚至超时——这正是「可代理 ✓ 却延迟太大 / 半天没反应」的典型表现。

**两个最常见的「延迟大」根因：**

- **A. 前端 IP 与 Worker 不同区域**。例如你的 Worker 在欧洲，而你扫到的却是 SIN/HKG 的 IP，流量要从亚洲绕到欧洲再回来，延迟必然爆炸。
  - ✅ 解决：在「🏢 数据中心」填写与 Worker 同区域的 colo，例如 `FRA,CDG,AMS`（欧洲）。扫描后挑 **「可代理 ✓」且延迟最小** 的 IP 使用。
- **B. `/proxyip=xxx` 后端离 Worker 太远**。前端选得再好，若后端 IP 与 Worker 不在同一区域，第 3 跳照样慢。
  - ✅ 解决：把 proxyip 后端也换成与 Worker 同区域（或就近）的 IP；或换一个后端就在 Worker 同区的 Worker。

> ⚠️ **结论**：本工具的「可代理」延迟 ≈ 第 1 跳延迟，只能用来在**同区域** IP 里挑最快的前端。端到端最终速度还取决于 Worker 与后端的位置——这部分工具测不到，需要你保证 **Worker 和 proxyip 后端尽量同区、且都离你近**。若你在亚洲，最干净的做法是把 Worker 也部署在亚洲区（或选用亚洲的 proxyip Worker），让前端 + 后端都在你附近，延迟才下得来。

### 5.2 V2rayN 字段对照（以 VLESS + ws + tls 为例）

| V2rayN 字段 | 填什么 | 说明 |
|------|------|------|
| 地址 (address) | 扫描结果里的 **CF IP**（必须「已认证 ✓」） | 前端 IP，必须是真实 Cloudflare 边缘节点，否则 SNI 无法路由到 Worker |
| 端口 | `443` | |
| 用户 ID | 你的 UUID | |
| 传输协议 | `ws` | |
| Host / SNI | **你的 Worker 域名**（如 `xxx.workers.dev`） | 关键：必须设为 Worker 域名，Cloudflare 才会把流量转给你的后端 |
| 路径 | 如 `/proxyip=后端IP:端口` | 仅当你的 Worker 需要 proxyip 转发时填，按 Worker 要求来 |
| 传输层安全 | `tls` | |
| 跳过证书验证 | 关 | 正式环境建议关闭 |

> ⚠️ **易错点**：地址填成了非 Cloudflare 的 IP → TLS 握手失败 → 延迟 -1 / 半天没反应。务必从扫描结果（**已认证 ✓**）里点击复制 IP，不要手敲。

---

## ⚙️ 配置参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| IP 段范围 | `ip.txt` | CIDR 格式，逗号或换行分隔。文本框有内容时优先使用，留空使用 ip.txt |
| 扫描端口 | `443,2053,2083,2096,8443` | 点击选择或自定义添加 |
| 线程数 | `200` | 并发 TCP 连接数，建议 100~500 |
| 延迟测速次数 | `4` | 每个 IP 测几次 TCPing |
| 严格验证 CF 节点身份 | `开启` | 仅导出通过 `server: cloudflare` 或 `cdn-cgi/trace` 验证的**真实 CF 节点**（确认 IP 归属，不代表可代理；若同时配置了代理连通性测试地址，则最终仅导出「已认证且可代理」的 IP） |
| 代理连通性测试地址 | `空` | **可选，强烈建议填写**。填入你的 Cloudflare Worker / 反代地址后，会对每个 CF IP 额外做**真实的 WebSocket 握手验证**（必须返回 `101` 才判「可代理 ✓」），结果表显示「可代理 ✓/✗」；**并且只有「可代理 ✓」的 IP 才会被导出 / 写入 CSV**，从根本上避免「已认证却走不了、V2Ray 延迟 -1」的假优选。若 WS 路径不是根路径 `/`，请在地址里带上路径（如 `https://x.workers.dev/vless`） |
| 测速网址 | `https://speed.cloudflare.com/__down?bytes=10000000` | 下载测速的文件地址 |
| 下载测速时间 | `10` 秒 | 单个 IP 最长下载测速时间 |
| 下载测速数量 | `10` | 从延迟排序结果中取多少个进行下载测速 |
| 延迟上限 | `0`（不限） | 只输出延迟低于此值的 IP |
| 丢包上限 | `1`（不限） | 只输出丢包率 ≤ 此值的 IP |
| 禁用下载测速 | `否` | 禁用后仅按延迟排序 |

---

## 📁 项目结构

```
CloudflareIPScanner/
├── CloudflareIPScanner.exe   # 编译好的可执行文件
├── go.mod                    # Go 模块定义（零外部依赖）
├── ip.txt                    # Cloudflare IPv4 段数据（用户自定义）
├── ipv6.txt                  # Cloudflare IPv6 段数据
├── ip-cf-official.txt        # Cloudflare 官方 IPv4 网段（15 条，供扫描使用）
├── main.go                   # 入口：Web 服务器 + REST API
├── scanner/
│   ├── ip.go                 # IP 段解析（CIDR、随机选取，支持逗号/换行分隔）
│   ├── scanner.go            # 核心扫描引擎（多端口 TCPing + CF 身份验证 + 并发控制）
│   └── speed.go              # 下载测速 + CF 身份验证（server 头 / cdn-cgi/trace）
└── static/
    └── index.html            # Web UI（内嵌到二进制文件中）
```

---

## 🔧 API 接口

程序启动后提供以下 HTTP API，也可以用于二次开发：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | Web UI 页面 |
| POST | `/api/scan` | 启动扫描任务 |
| POST | `/api/stop` | 停止当前扫描 |
| GET | `/api/status` | 查询扫描状态 |
| GET | `/api/events` | SSE 实时事件流 |

### 启动扫描示例

```bash
curl -X POST http://localhost:8090/api/scan \
  -H "Content-Type: application/json" \
  -d '{
    "ipRanges": "104.16.0.0/12",
    "ports": "443,2053,2083",
    "threads": 200,
    "pingTimes": 4,
    "speedTestURL": "https://speed.cloudflare.com/__down?bytes=10000000",
    "speedTimeout": 10,
    "dlCount": 10,
    "disableDL": false,
    "verifyCFIP": true,
    "ipDownloadURL": "",
    "preferredColo": "hkg,sin"
  }'
```

### SSE 事件类型

| 事件类型 | 说明 |
|----------|------|
| `snapshot` | 连接 `/api/events` 时立即回发当前状态（进度/是否完成/最终结果），保障迟连不丢结果（取决于 `running`、`finished`、`results` 字段） |
| `progress_start` | 扫描开始，包含总数 |
| `progress` | 进度更新 |
| `ping_result` | 单个 IP:Port 延迟结果 |
| `ping_done` | 延迟测速 / CF 验证阶段完成 |
| `speed_start` | 下载测速开始 |
| `speed_progress` | 下载测速进度 |
| `speed_result` | 单个 IP 下载测速结果 |
| `done` | 全部完成，包含最终结果 |
| `error` | 错误信息 |
| `info` | 提示信息 |

> 📌 `POST /api/scan` 可选参数：
> - `verifyCFIP`（布尔值，缺省 `true`）：是否开启严格的 CF 身份验证（使用 HTTP+TLS+Trace 三重验证确认 IP 真实归属 Cloudflare）。
> - `proxyTestURL`（字符串，可选）：填入你的 Cloudflare Worker / 反代地址（如 `https://xxx.workers.dev`）。程序会对每个「已认证」的 CF IP **发起一次真实的 WebSocket 握手（Upgrade: websocket），只有 Worker 返回 `101 Switching Protocols`（即真正把隧道打通到你的后端）才判为「可代理 ✓」**——这能彻底避免「标了可代理、V2Ray 却连不上（established connection was aborted）」的假阳性。该地址在日志与界面中默认脱敏显示，不会泄露你的域名。**若你的 Worker 不是用根路径 `/` 作 WS 路径，请在地址里带上路径，例如 `https://xxx.workers.dev/vless`；留路径时程序会自动探测 `/`、`/vless`、`/vmess`、`/ray`、`/ws` 等常见路径。**
> - **关于 ProxyIP 列为什么偶尔不准**：本工具用「扫描机此刻以你的域名为 SNI 拨到该 IP、能否 `101` 打通 WS 隧道」来判定 `ProxyIP=是`。它代表**从扫描机、此刻**连通，并不等于部署环境里永远稳定可用——若你的客户端处于受限网络 / 经 Worker 出网，Cloudflare 官方文档规定「从 Worker 出网连到 Cloudflare 官方 IP 段会被阻断」，此时直连 CF 段的 IP 在真实环境会打不通。**ProxyIP 本指「能代你转发到 Cloudflare 服务的第三方 IP」，往往并不在 Cloudflare 官方段里**。因此结果「ProxyIP」列只做中性标注：`是(CF段)` / `是(第三方)` / `否` / `未测`（第三方恰恰是典型可靠的 ProxyIP），绝不按是否命中官方段来剔除结果；所有通过 CF 验证的优选 IP 都保留，遇到偶发不稳时，请优先选用「CF验证=未认证、ProxyIP=是」的第三方 IP，并在客户端正确配置 SNI/Host 与 WS 路径。
> - `ipDownloadURL`（字符串，可选）：填入返回 IP 列表的 URL（每行一个 IP 或 CIDR），程序会优先下载并解析该列表作为扫描范围；留空则使用 `ipRanges` / `ipFile` 或同目录 `ip.txt`。
> - `preferredColo`（字符串，可选）：偏好数据中心地区码，如 `hkg`；支持逗号分隔多地区（如 `hkg,sin`）、大小写不敏感、前缀匹配（`hk`↔`hkg`）。程序优先保留匹配地区的节点，colo 未知（测速失败）的节点也会保留；**无论是否开启下载测速（`disableDL`）都会生效**。

---

## 🌏 关于多端口扫描

Cloudflare 为不同的 CDN 套餐/计划分配了不同的端口：

| 端口 | 说明 |
|------|------|
| **443** | HTTPS 标准端口（所有计划） |
| **2053** | 非标准 HTTPS 端口（Pro 及以上） |
| **2083** | 非标准 HTTPS 端口（Pro 及以上） |
| **2087** | 非标准 HTTPS 端口（Pro 及以上） |
| **2096** | 非标准 HTTPS 端口（Pro 及以上） |
| **8443** | 非标准 HTTPS 端口（Pro 及以上） |

通过同时测试多个端口，可以找到**对你可用的、速度最快的 IP + 端口组合**。

---

## 📝 IP 段文件格式

每行一个 CIDR 段（文本框中输入时逗号或换行分隔均可）：

```
173.245.48.0/20
103.21.244.0/22
104.16.0.0/13
172.64.0.0/13
131.0.72.0/22
```

**网段展开策略**：
- `/24` ~ `/31`：遍历该网段内的**全部** IP 逐一测试
- `/8` ~ `/23`：在每个 `/24` 子网内**随机采样 1 个 IP**（控制总数量）。例如 `104.16.0.0/13` 会生成约 2048 个采样 IP

也支持 IPv6 段，程序会自动识别。同目录下已有 `ip.txt`（IPv4）、`ipv6.txt`（IPv6），以及官方网段文件 `ip-cf-official.txt`（15 条官方 v4 网段，可直接使用）。

> ### 📡 如何扫描 IPv6？
>
> 程序**原生支持 IPv6**，无需修改任何设置，只需把 IPv6 网段喂进去：
>
> **方法一（推荐）：粘贴到「IP 段范围」文本框**
> 1. 打开 `ipv6.txt`（内含 CF 官方 IPv6 网段），复制内容
> 2. 粘贴到 Web UI 的「IP 段范围」文本框中（可与 IPv4 段混在一起）
> 3. 点击开始扫描即可
>
> **方法二：合并到 `ip.txt`**
> 将 `ipv6.txt` 的内容直接追加到 `ip.txt` 末尾，程序启动时会自动加载
>
> **方法三：通过「IP 数据库下载地址」**
> 填入一个返回 IPv6 段的 URL，程序会自动下载并识别
>
> ⚠️ 注意：IPv6 地址空间极大，程序采用**随机采样**策略，每个 /48 子网内随机取 IP 测试，避免数量爆炸。

---

## 🛠️ 自建测速文件

建议自建测速文件以获得更准确的结果。在你的服务器上放一个大文件（如 10MB+），然后在 UI 的「测速网址」中填入该文件地址即可。

可选方案：
- Nginx / Caddy 静态文件
- Cloudflare Workers（利用免费流量）
- GitHub Raw 文件

---

## ⚠️ 注意事项

1. 本工具仅用于**个人网络优化**，请遵守当地法律法规
2. 线程数过高可能导致系统资源占用，请根据设备性能调整
3. 建议在稳定的网络环境下使用，WiFi 建议降低线程数
4. 把「CF 优选 IP」写进 V2Ray 后显示延迟 `-1`，**根因几乎都不是「IP 不是 Cloudflare 的」，而是该 IP 连不上你的代理后端（Worker / 反代）**——最常见原因是客户端没把 SNI/Host 设成你的 Worker 域名，或 Worker 本身挂了。本工具已内置两层防护：① **下载测速失败（速度为 0）的 IP 会自动剔除**，不会出现在导出结果中；② 请用「代理连通性测试地址」进一步筛选出真正「可代理 ✓」的 IP，并在客户端正确配置 SNI/Host
5. Cloudflare 官方 IP 段可能随时间变化，可从 <https://www.cloudflare.com/ips-v4> 获取最新列表
6. **三重验证的局限性**：HTTP HEAD（`server: cloudflare` 头）、TLS 证书检查和 `cdn-cgi/trace` 只能确认「IP 属于 Cloudflare」，但 **CF 官方段 IP（如 104.16.x.x）从 Worker 出网访问时会被 CF 自身阻断**——这意味着如果客户端经 Worker 出网再连回 CF 段 IP，反而打不通。因此 ProxyIP 列标注「第三方」的 IP 反而可能更适合作为代理后端
7. **代理连通性测试是最佳保障**：强烈建议在「代理连通性测试地址」中填入你的 Worker 地址（如 `https://xxx.workers.dev`），只有通过真实 WebSocket 握手（101 Switching Protocols）的 IP 才能确保在 v2rayN 中延迟正常

---

## 📄 开源协议

MIT License

## 🙏 致谢

- [XIU2/CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest/) — 核心扫描逻辑的灵感来源
