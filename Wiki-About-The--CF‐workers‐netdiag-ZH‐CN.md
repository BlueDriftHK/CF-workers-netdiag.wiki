# NetSight Pro · 极光网络诊断工具

[![Cloudflare Worker](https://img.shields.io/badge/Cloudflare-Worker-F38020?logo=cloudflare)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-4.1--security-brightgreen)]()

> **NetSight Pro** 是一款部署在 Cloudflare Workers 上的全功能网络诊断工具。它提供了**20+ 项诊断能力**，涵盖实时延迟监控、带宽测速、CPU 性能测试、WebSocket 延迟、TTFB 分阶段分析、WebRTC 泄漏检测、多节点对比等，并支持三语言国际化（English/简体中文/繁體中文）和深色/浅色主题切换。


## 📋 目录

- [项目简介](#-项目简介)
- [功能特性](#-功能特性)
- [技术架构](#-技术架构)
- [快速开始](#-快速开始)
- [详细部署指南](#-详细部署指南)
- [API 端点文档](#-api-端点文档)
- [使用指南](#-使用指南)
- [配置与自定义](#-配置与自定义)
- [安全说明](#-安全说明)
- [故障排查](#-故障排查)
- [贡献指南](#-贡献指南)
- [常见问题](#-常见问题)


## 📖 项目简介

### 概述

NetSight Pro 是一个专为 Cloudflare Workers 环境优化的网络诊断工具。它以单页应用（SPA）的形式提供直观的图形界面，将复杂的网络诊断能力封装为简单的一键测试按钮，适合开发人员、系统管理员和普通用户快速评估网络质量。

### 核心特性一览

| 类别 | 功能 | 说明 |
|------|------|------|
| 📡 网络质量 | 实时 RTT 监控 | 每 2 秒 HEAD 请求，绘制趋势图，计算抖动/丢包率 |
| | 带宽测速（下载/上传） | 多档位测试，计算平均速度 |
| | 并发下载测试 | 模拟 4/6/8 路并发请求 |
| | 流式传输吞吐量 | 流式读取大文件（最大 10MB） |
| | TTFB 分阶段分析 | DNS/TCP/TLS/等待/下载各阶段耗时 |
| 🔒 协议与安全 | HTTP/2 / HTTP/3 检测 | 显示协议版本、ALPN 信息 |
| | TLS 信息 | 版本、加密套件、ECH 状态 |
| | 客户端指纹 | JA3 / JA4 指纹 |
| | 机器人评分 | Cloudflare Bot Management 评分 |
| 🌍 IP 与位置 | 双栈 IP 检测 | 同时获取 IPv4 和 IPv6 |
| | 地理位置 | 通过 ipapi.co 获取真实地理位置 |
| | 距离计算 | 客户端到边缘节点的直线距离 |
| | IP 欺诈评分 | Scamalytics API 检测代理/VPN/Tor/托管 |
| 💻 客户端环境 | 硬件信息 | 屏幕、CPU、时区、语言、平台 |
| | WebRTC 泄漏检测 | 检测本地/公网 IP 泄露 |
| | 流媒体连通性 | Netflix/Disney+/YouTube/ChatGPT 可达性 |
| 📊 对比与历史 | 多节点对比 | 并行测试多个 Worker 节点延迟 |
| | 测速历史 | 存储最近 5 条记录（需 KV） |
| | API 用量统计 | 端点调用统计（需 KV） |
| 🎨 用户交互 | 一键复制报告 | 生成纯文本诊断报告 |
| | 主题切换 | 深色/浅色/跟随系统 |
| | 语言切换 | English / 简体中文 / 繁體中文 |

### 版本信息

- **当前版本**：4.1-security
- **许可证**：MIT
- **最后更新**：2026 年 8 月


## 🧱 技术架构

### 后端（Cloudflare Worker）

| 组件 | 技术 |
|------|------|
| 运行时 | Cloudflare Workers（V8 引擎） |
| 语言 | JavaScript（ES2020） |
| 存储 | 可选 KV（`SPEED_HISTORY` / `CACHE_KV`） |
| API 风格 | RESTful（JSON / 二进制流） |
| 并发控制 | 自定义 `pLimit` 函数 |
| 限流 | 内存 Map（per-isolate），可扩展 KV/DO |
| 安全头 | HSTS、X-Frame-Options、CSP、CORS 白名单 |

### 前端（原生 SPA）

| 组件 | 技术 |
|------|------|
| 框架 | 纯原生 JavaScript（无第三方依赖） |
| 图表 | Canvas 2D 绘制实时折线图 |
| WebSocket | 原生 WebSocket API（`wss://`） |
| 响应式 | CSS Grid + Flexbox |
| 存储 | localStorage（语言/主题偏好） |

### 外部服务依赖

| 服务 | 用途 |
|------|------|
| ipapi.co | 地理位置、ISP 信息 |
| api4.ipify.org / api6.ipify.org | IPv4 / IPv6 地址检测 |
| ipv4.icanhazip.com / ip4.seeip.org | IPv4 备用检测 |
| scamalytics.com | IP 欺诈评分 |
| Google Fonts（Inter） | 字体 |
| Font Awesome 6 | 图标库 |


## 🚀 快速开始

### 前置要求

| 条件 | 说明 | 是否必需 |
|------|------|----------|
| Cloudflare 账号 | 用于部署 Worker | ✅ 必需 |
| 域名（可选） | 自定义访问地址 | ❌ 可选 |
| Node.js 16+ | 使用 Wrangler CLI | ❌ 可选（Dashboard 方式不需要） |

### 一分钟快速部署

```bash
# 1. 安装 Wrangler CLI
npm install -g wrangler

# 2. 克隆项目
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# 3. 登录 Cloudflare
wrangler login

# 4. 创建 KV（可选，推荐）
wrangler kv:namespace create "SPEED_HISTORY"

# 5. 配置 wrangler.toml（填入 KV ID 和账号 ID）

# 6. 部署
wrangler publish
```

部署完成后，访问 `https://你的 Worker 域名.workers.dev` 即可使用。


## 🛠️ 详细部署指南

### 方式一：使用 Wrangler CLI（推荐）

#### Step 1: 安装 Wrangler

```bash
npm install -g wrangler
```

#### Step 2: 克隆项目

```bash
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag
```

#### Step 3: 登录 Cloudflare

```bash
wrangler login
```

浏览器会自动打开 Cloudflare 授权页面，点击允许即可。

#### Step 4: 创建 KV 命名空间（可选但推荐）

用于存储测速历史和用量统计：

```bash
wrangler kv:namespace create "SPEED_HISTORY"
```

输出示例：
```
🌀 Creating namespace with title "netsight-pro-SPEED_HISTORY"
✨ Success! Worker KV namespace created:
{ binding: "SPEED_HISTORY", id: "abc123def456" }
```

如需缓存静态资源，可额外创建：

```bash
wrangler kv:namespace create "CACHE_KV"
```

#### Step 5: 配置 `wrangler.toml`

在项目根目录创建或编辑 `wrangler.toml`：

```toml
name = "netsight-pro"
type = "javascript"
account_id = "你的账号ID"   # 在 Cloudflare Dashboard Workers 页面获取
workers_dev = true

# 绑定 SPEED_HISTORY KV
[[kv_namespaces]]
binding = "SPEED_HISTORY"
id = "abc123def456"

# 可选：绑定静态资源缓存 KV
# [[kv_namespaces]]
# binding = "CACHE_KV"
# id = "your-cache-kv-id"

# 环境变量（可选）
[vars]
ALLOWED_ORIGINS = "https://yourdomain.com,https://another.com"
```

> **说明**：`account_id` 可在 Cloudflare Dashboard 的 “Workers & Pages” → “概述” 页面右下角找到。

#### Step 6: 发布 Worker

```bash
wrangler publish
```

首次发布可能需要几秒钟。完成后会显示一个 `.workers.dev` 子域名。

#### Step 7: （可选）添加自定义域名

在 Cloudflare Dashboard 的 “Workers & Pages” → 选择你的 Worker → “触发器” → “自定义域” 中添加，然后配置 DNS 记录。

### 方式二：通过 Cloudflare Dashboard

适用于不想安装 Node.js 的用户：

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 点击 “Workers & Pages” → “创建应用程序” → “创建 Worker”
3. 将 `worker.js` 代码复制粘贴到编辑器中
4. 在 “设置” → “变量” 中添加 KV 命名空间绑定：
   - 变量名称：`SPEED_HISTORY`
   - 值：选择一个已创建的 KV 命名空间
5. 在 “设置” → “环境变量” 中添加 `ALLOWED_ORIGINS`（可选）
6. 点击 “保存并部署”

### 环境变量与 KV 绑定说明

| 变量名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| `ALLOWED_ORIGINS` | 环境变量 | 否 | 允许跨域请求的 Origin 列表（逗号分隔）。未设置则仅允许同源。 |
| `SPEED_HISTORY` | KV 绑定 | 否 | 存储测速历史和用量统计。未绑定则功能降级。 |
| `CACHE_KV` | KV 绑定 | 否 | 缓存静态资源。未绑定则使用 Cache API。 |


## 📌 API 端点文档

### 通用说明

- **响应格式**：JSON（除 `/`、`/speedtest`、`/stream-test`、`/ws-test` 外）
- **安全头部**：所有响应均携带 HSTS、X-Frame-Options、CSP 等安全头
- **CORS**：支持跨域请求（需配置 `ALLOWED_ORIGINS`）
- **限流**：非静态资源路径每分钟每 IP 60 次请求

### 端点列表

| 端点 | 方法 | 参数 | 描述 | 响应 |
|------|------|------|------|------|
| `/` | GET | - | 主诊断页面 | `text/html` |
| `/health` | GET | - | 健康检查 | `{ status, timestamp, version }` |
| `/speedtest` | GET | `size`（1~5MB） | 下载速度测试 | `application/octet-stream` |
| `/upload-test` | POST | 二进制 body | 上传速度测试（最大 10MB） | `{ bytes, duration, speedMbps }` |
| `/cpu-test` | GET | `n`（1~500k） | CPU 基准测试 | `{ duration, iterations, opsMs, result }` |
| `/dns-proxy` | GET | `url` | DNS 代理测试（仅白名单域名） | `{ time, status }` |
| `/ws-test` | GET | - | WebSocket 握手 | WebSocket 连接 |
| `/http2-test` | GET | - | HTTP/2/3、TLS 检测 | `{ http2, http3, protocol, tlsVersion, earlyHints, alpn }` |
| `/concurrent-test` | GET | `count`（1~16）, `size`（1~64KB） | 并发下载测试 | `[{ index, size, duration }]` |
| `/stream-test` | GET | `size`（1~10MB） | 流式传输 | `application/octet-stream` |
| `/api/log-speed` | POST | `{ avgSpeed, results }` | 记录测速结果 | `{ ok }` |
| `/api/speed-history` | GET | `limit`（1~20） | 查询测速历史 | `[{ timestamp, avgSpeed, results, colo, asn }]` |
| `/api/usage-stats` | GET | - | 查询用量统计 | `{ totalRequests, endpoints }` |
| `/api/ip-fraud` | GET | - | IP 欺诈评分 | `{ score, isProxy, isVpn, isTor, isHosting, riskLevel }` |
| `OPTIONS` | OPTIONS | - | CORS 预检 | 空响应体 |

### 端点详解

#### `GET /speedtest`

生成指定大小的随机字节数据，用于下载速度测试。

- **参数**：`size`（整数，1~5,242,880 字节，默认 102,400）
- **限制**：仅允许同源请求
- **响应**：`application/octet-stream`

#### `POST /upload-test`

接收请求体并计算上传速率。

- **限制**：最大 10MB，仅允许同源请求
- **响应**：
```json
{
  "bytes": 262144,
  "duration": 123,
  "speedMbps": 17.05
}
```

#### `GET /cpu-test`

执行密集型数学运算（`Math.sqrt(i) * Math.sin(i)`），评估计算性能。

- **参数**：`n`（迭代次数，1~500,000，默认 500,000）
- **限流**：每分钟每 IP 最多 3 次
- **响应**：
```json
{
  "duration": 45.2,
  "iterations": 500000,
  "opsMs": 11061.95,
  "result": "12345678"
}
```

#### `GET /dns-proxy`

向目标域名发送 HEAD 请求，测量响应时间。

- **参数**：`url`（必须，如 `https://cloudflare.com`）
- **白名单**：仅允许 `cloudflare.com`、`google.com`、`github.com` 及其子域名
- **响应**：`{ time: 45, status: 200 }` 或 `{ time: 45, status: null, error: 'fetch failed' }`

#### `GET /ws-test`

建立 WebSocket 连接进行 ping/pong 延迟测试。

- **行为**：
  - 服务器每 30 秒发送 ping
  - 客户端需回复 pong，否则视为超时
  - 连接最大生命周期 5 分钟
- **限制**：需携带 `Upgrade: websocket` 头，仅允许同源请求

#### `GET /http2-test`

读取 `request.cf` 对象返回协议信息。

- **响应**：
```json
{
  "http2": true,
  "http3": false,
  "protocol": "HTTP/2",
  "tlsVersion": "TLSv1.3",
  "earlyHints": true,
  "supportsEarlyHints": true,
  "alpn": "h2"
}
```

#### `GET /concurrent-test`

启动多个并发请求，每个请求生成随机数据并记录耗时。

- **参数**：`count`（1~16，默认 4）、`size`（1~65,536 字节，默认 1,024）
- **内部并发**：受 `pLimit(4)` 限制
- **响应**：`[{ index: 0, size: 1024, duration: 12 }, ...]`

#### `GET /stream-test`

通过 ReadableStream 逐步生成随机数据，模拟大文件下载。

- **参数**：`size`（1~10,485,760 字节，默认 1,048,576）
- **响应**：`application/octet-stream`，带 `Content-Length`

#### `POST /api/log-speed`

将测速记录存入 KV（key: `speed:${timestamp}`），保留最近 5 条。

- **请求体**：`{ avgSpeed: number, results: [{ sizeKB, speed }] }`
- **限制**：最大 10KB，仅允许同源请求

#### `GET /api/ip-fraud`

调用 Scamalytics API 获取 IP 风险数据。

- **响应**：
```json
{
  "score": 15,
  "isProxy": false,
  "isVpn": false,
  "isTor": false,
  "isHosting": false,
  "riskLevel": "low"
}
```
- **不可用时**：返回 503


## 🖱️ 使用指南

### 主界面布局

1. **头部区域**：Logo、主题切换按钮、语言切换器
2. **主卡片**：IPv4/IPv6 地址、边缘节点、Worker 耗时、实时状态指示灯
3. **RTT 监控卡片**：
   - 四个大数字：当前 RTT、抖动、最低 RTT、最高 RTT
   - 动态折线图（Canvas 绘制）
   - 四个质量指标：连接质量、网络稳定性、样本数量、丢包率
4. **安全与协议卡片**：数据中心标识、风险等级、ASN、协议、TLS 版本、加密套件、ECH、压缩算法、HTTP/2 状态、Bot 评分、JA3/JA4 指纹
5. **位置信息卡片**（双栏）：
   - 左栏：边缘节点位置（城市/坐标/运营商）
   - 右栏：真实 IP 位置（含距离及欺诈评分）
6. **硬件信息条**：屏幕分辨率、CPU 核心数、时区、语言、操作系统平台
7. **诊断工具集**：12 个测试按钮
8. **历史与统计**：测速历史表格、用量统计
9. **底部**：RAY ID、客户端 IP、复制报告按钮

### 诊断工具使用说明

| 按钮 | 操作 | 预期输出 |
|------|------|----------|
| **丢包率** | 连续 10 次 HEAD 请求 | 丢包百分比（0% 为无丢包） |
| **带宽测速** | 依次下载 100KB、500KB、2MB | 各档位 Mbps 和平均速度 |
| **DNS 解析** | 加载 Cloudflare/Google/GitHub 的 favicon | 各域名解析耗时（ms） |
| **CPU 性能** | 发送 500,000 次数学运算 | ops/ms 和总耗时 |
| **WebSocket** | 建立 WebSocket 进行 5 次 ping/pong | 平均/最小/最大延迟 |
| **并发测试** | 4/6/8 路并发请求 | 各并发数的平均耗时 |
| **流式传输** | 依次下载 128KB、512KB、2MB | 各档位吞吐量（Mbps） |
| **流媒体连通性** | 加载 Netflix/Disney+/YouTube/ChatGPT favicon | 各服务 ✅/❌ 状态 |
| **多节点对比** | 输入节点 URL，并行测试 | 延迟对比表格 |
| **WebRTC 泄漏** | 创建 RTCPeerConnection 收集 ICE 候选 | 本地/公网 IP（如有） |
| **TTFB 分析** | 使用 PerformanceObserver 捕获请求阶段 | DNS/TCP/TLS/等待/下载条形图 |
| **上传测速** | 依次上传 256KB、1MB、2MB | 各档位上传速度（Mbps） |

### 复制诊断报告

点击底部 “复制报告” 按钮，生成包含以下内容的纯文本报告：

- 诊断时间、边缘节点、客户端 IP、RAY ID
- 当前 RTT、抖动、最低/最高 RTT、质量/稳定性/丢包率
- 协议、TLS 版本、加密套件、ECH、压缩、HTTP/2、Bot 评分
- 边缘位置、真实 IP 位置、ISP
- IP 风险信息（若已加载）

### 多节点对比功能

1. 点击 “多节点对比” 按钮，弹出对话框
2. 输入其他 Worker 节点的完整 URL（每行一个）
3. 点击 “开始测试”
4. 系统并行向各节点发送请求，生成对比表格


## ⚙️ 配置与自定义

### 修改国际化文本

编辑前端 `i18n` 对象，按语言键值对更新文本：

```javascript
const i18n = {
  'en': {
    subtitle: 'Aurora Diagnostics · Real-time Network Analysis',
    // ...
  },
  'zh-CN': {
    subtitle: '极光诊断 · 实时网络分析',
    // ...
  }
}
```

### 调整主题样式

修改 `:root` 和 `[data-theme="light"]` 中的 CSS 变量：

```css
:root {
  --bg-primary: #050510;
  --text-primary: #f0f0f5;
  --accent: #818cf8;
  /* ... */
}
```

### 添加新的测试工具

1. 在 HTML 的 `.button-group` 中添加新按钮
2. 在 JavaScript 中编写测试函数（`async function runXxxTest()`）
3. 绑定按钮点击事件
4. 使用 `showResult()` 显示结果

### 扩展后端 API

在 `handleRequest` 主流程中添加新分支：

```javascript
if (url.pathname === '/your-endpoint') {
  // 实现自定义逻辑
  // 应用相同的安全措施（CORS、限流、同源检查）
}
```

### 集成其他欺诈评分源

修改 `getIpFraudScore` 函数，替换为其他服务（如 IPQS、MaxMind）：

```javascript
async function getIpFraudScore(ip) {
  // 调用其他 API
  const url = `https://your-api.com/ip/${ip}`;
  // ...
}
```


## 🔒 安全说明

### 已实施的安全措施

#### 1. 请求来源限制
- **同源导航检查**：所有敏感端点通过 `isSameOriginNavigation` 验证，防止 CSRF
- **CORS 白名单**：通过 `ALLOWED_ORIGINS` 环境变量控制

#### 2. 输入验证
- 所有数值参数使用 `clampInt` 和 `safeNumber` 进行范围限制
- URL 参数强制校验协议（仅 http/https）和域名白名单
- 请求体大小限制（上传最大 10MB，日志最大 10KB）
- `escapeForJS` 和 `escapeHTML` 对输出进行转义，防止 XSS

#### 3. 限流
- 通用限流：每 IP 每分钟 60 次请求
- CPU 测试限流：每 IP 每分钟 3 次
- 限流数据定期清理，防止内存泄漏

#### 4. 安全头部
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

#### 5. CSP（内容安全策略）
```
default-src 'self';
script-src 'self' 'nonce-<random>' https://cdnjs.cloudflare.com https://fonts.googleapis.com;
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdnjs.cloudflare.com;
font-src 'self' https://fonts.gstatic.com https://cdnjs.cloudflare.com;
connect-src 'self' https://ipapi.co https://api4.ipify.org ...;
```

#### 6. 外部 API 超时
所有外部 fetch 使用 `AbortController` 和超时（4~5 秒），避免长时间阻塞。

### 安全建议

- **生产环境务必设置 `ALLOWED_ORIGINS`**，限制访问来源
- **定期更新**到最新版本以获取安全修复
- **监控 Worker 日志**，留意异常高频请求
- **保护 KV 数据**，确保 KV 命名空间仅被此 Worker 访问


## 🔧 故障排查

### 部署后页面显示空白或加载失败

1. 检查 Worker 日志：Cloudflare Dashboard → Workers → 选择 Worker → “日志”
2. 查看是否有 JavaScript 语法错误
3. 确认代码完整复制

### 测速历史显示“暂无记录”

1. 确认已正确绑定 `SPEED_HISTORY` KV
2. 检查 binding 名称是否与 `wrangler.toml` 或 Dashboard 设置一致（区分大小写）
3. 部署后首次测速会创建记录，稍等片刻刷新

### WebSocket 测试失败

1. 检查浏览器是否支持 WebSocket
2. 确认 Worker 正常响应升级请求
3. 尝试使用 Chrome 无痕模式测试
4. 检查企业网络或浏览器插件是否拦截 WebSocket 连接

### IP 欺诈评分显示“获取失败”

1. 在浏览器中直接访问 `https://scamalytics.com/api/ip/你的IP` 测试可达性
2. 检查 Worker 是否可正常访问外部 API
3. 考虑替换为其他欺诈评分服务

### 主题切换不生效

1. 确认浏览器未禁用 localStorage
2. 检查 `data-theme` 属性是否正确设置
3. 清除缓存后重新加载

### 限流触发（返回 429）

1. 检查是否有自动化脚本或异常高频请求
2. 考虑调整限流阈值（修改 `maxRequests` 参数）
3. 正常用户请等待 60 秒后重试


## 🤝 贡献指南

我们欢迎所有形式的贡献。请阅读完整的 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详情。

### 贡献方式

- **报告 Bug**：通过 [GitHub Issues](https://github.com/BlueDriftHK/CF-workers-netdiag/issues) 提交
- **提出新功能**：在 Issues 中勾选 Feature Request 标签
- **提交代码**：Fork 仓库 → 创建功能分支 → 提交 PR

### 代码规范

- JavaScript：ES2020 语法，2 空格缩进，单引号，无分号
- HTML/CSS：语义化标签，kebab-case 类名，CSS 变量集中管理
- 国际化：所有用户可见文本必须添加到 `i18n` 对象，同时提供三种语言

### 提交信息规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<类型>(<范围>): <简短描述>

<详细说明（可选）>
```

类型：`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`chore`

### PR 审查标准

- 代码必须通过安全检查
- 新功能必须有对应的前端界面或 API 说明
- 国际化文本必须同时更新三种语言
- 不得破坏现有兼容性


## ❓ 常见问题

**Q：NetSight Pro 和 Master M3U8 Terminal Pro 是什么关系？**

A：NetSight Pro 是从 Master M3U8 Terminal Pro 项目中独立出来的网络诊断模块。后者是一个完整的 HLS 视频播放器，而 NetSight Pro 专注于提供纯粹的网络诊断能力，可作为独立工具部署使用。

**Q：Worker 每日请求限额不足怎么办？**

A：Cloudflare Workers 免费计划每天有 10 万次请求限额，个人使用通常足够。如需更多，可升级至付费计划。

**Q：能否限制仅自己使用？**

A：在 `ALLOWED_ORIGINS` 中填入自己部署的域名，或在 Worker 中添加 IP 白名单（检查 `cf-connecting-ip` 头部）。

**Q：如何更新到最新版本？**

A：拉取仓库最新代码，重新部署即可。使用 Wrangler 执行 `wrangler publish` 自动更新。

**Q：能否将报告保存为文件？**

A：复制报告后，可粘贴到文本编辑器中保存为 `.md` 或 `.txt` 文件。

**Q：KV 存储的数据会过期吗？**

A：是的。测速历史设置 7 天 TTL，用量统计设置 30 天 TTL，自动清理过期数据。

**Q：如何在没有 KV 的情况下使用？**

A：未绑定 `SPEED_HISTORY` 时，历史记录和统计功能会优雅降级，显示“暂无记录”或“等待首次请求”，其他功能不受影响。

---

**NetSight Pro – 让网络诊断如极光般绚丽而高效。** 🌌