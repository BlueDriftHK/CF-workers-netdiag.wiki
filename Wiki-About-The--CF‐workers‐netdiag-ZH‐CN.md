# NetSight Pro Wiki

<p align="center">
  <img src="https://img.shields.io/badge/version-3.5.0-blue?style=flat-square&logo=cloudflare" alt="Version">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/License-GPLv3-red?style=flat-square&logo=gnu" alt="GPLv3 License">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome">
</p>

---

## 📚 目录

- [项目概述](#项目概述)
- [快速开始](#快速开始)
- [架构设计](#架构设计)
- [功能模块](#功能模块)
- [API 文档](#api-文档)
- [部署指南](#部署指南)
- [配置说明](#配置说明)
- [安全特性](#安全特性)
- [更新日志](#更新日志)
- [常见问题](#常见问题)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 项目概述

### 简介

**NetSight Pro** 是一款部署在 Cloudflare Workers 边缘节点的专业级网络诊断工具。利用 Cloudflare 全球 300+ 数据中心的边缘网络，提供实时网络监控、多维度性能测试和全面的安全协议检测能力。

**当前版本**: v3.5.0 | **最后更新**: 2026-06-11

### 核心特性

| 特性 | 说明 |
|------|------|
| ⚡ **边缘部署** | 基于 Cloudflare Workers，全球低延迟响应（<10ms） |
| 📡 **实时监控** | 每2秒自动测量 RTT，Canvas 实时趋势图表 |
| 🛠️ **8+ 诊断工具** | 带宽测速、CPU性能、WebSocket、并发测试、流式传输等 |
| 🔒 **安全检测** | TLS版本、加密套件、ECH状态、HSTS、ALPN 协商 |
| 🌍 **地理位置** | 边缘节点与客户端位置追踪，距离计算 |
| 🎨 **极光主题** | 玻璃态毛玻璃效果，动态渐变背景，现代化 UI |
| 🌐 **多语言** | 简体中文、繁体中文、英文自动识别 |
| 🛡️ **企业安全** | IP 限流、CSP 动态 nonce、HSTS、安全响应头 |

### 技术栈

| 技术 | 用途 | 版本 |
|------|------|------|
| Cloudflare Workers | 边缘计算运行时 | 2024-12-01 |
| WebSocket API | 实时双向通信 | RFC 6455 |
| Canvas API | 实时图表绘制 | HTML5 |
| Web Crypto API | 随机数据生成 | W3C |
| ReadableStream | 流式数据传输 | WHATWG |
| Fetch API | HTTP 请求处理 | WHATWG |

### 浏览器兼容性

| 浏览器 | 最低版本 | 状态 |
|--------|----------|------|
| Chrome | 80+ | ✅ 完全支持 |
| Firefox | 75+ | ✅ 完全支持 |
| Safari | 13.1+ | ✅ 完全支持 |
| Edge | 80+ | ✅ 完全支持 |

---

## 快速开始

### 在线体验

#### 方式一：演示站点（纯前端模拟）

```bash
# 下载演示 HTML 文件
wget https://raw.githubusercontent.com/BlueDriftHK/CF-workers-netdiag/main/index.html

# 直接在浏览器中打开
open index.html
```

#### 方式二：部署到 Cloudflare Workers

```bash
# 1. 安装 Wrangler CLI
npm install -g wrangler

# 2. 登录 Cloudflare
wrangler login

# 3. 克隆项目
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# 4. 部署（注意：核心文件为 _workers.js）
wrangler deploy --main _workers.js
```

### 最小化部署配置

**wrangler.toml**
```toml
name = "netsight-pro"
main = "_workers.js"
compatibility_date = "2024-12-01"

# 可选：自定义域名
# routes = [
#   { pattern = "diagnostics.your-domain.com", custom_domain = true }
# ]
```

### 命令行测试

```bash
# 健康检查
curl https://your-worker.dev/health

# 带宽测试（100KB）
curl https://your-worker.dev/speedtest?size=102400

# CPU 性能测试（50万次迭代）
curl https://your-worker.dev/cpu-test?n=500000

# HTTP/2 检测
curl https://your-worker.dev/http2-test

# 并发测试（4个并发，2KB数据）
curl https://your-worker.dev/concurrent-test?count=4&size=2048

# 流式传输测试（1MB）
curl https://your-worker.dev/stream-test?size=1048576
```

---

## 架构设计

### 系统架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        用户浏览器                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  极光 UI    │  │  Canvas图表  │  │  8个诊断工具按钮    │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ HTTPS / WSS
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare Workers 边缘节点                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   路由处理器                          │   │
│  │  /health │ /speedtest │ /cpu-test │ /ws-test │ ...  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  限流中间件  │  │  安全头中间件 │  │    CORS 中间件      │ │
│  │  (60/分钟)  │  │ (CSP/HSTS)  │  │  (跨域配置)         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              外部 API 调用                           │   │
│  │  ip-api.com │ ipify.org │ 4.ipify.org │ 6.ipify.org │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 数据流

```
1. 用户请求 → Worker 路由 → 限流检查 → 安全头注入 → 响应返回
2. API 请求 → 参数校验 → 业务处理 → 响应返回
3. WebSocket → 升级连接 → 30秒心跳保持 → 消息处理
4. 实时监控 → 定时 HEAD 请求 → RTT 计算 → Canvas 图表更新
5. 地理位置 → 解析 cf 对象 → 调用 ip-api.com → 展示位置
```

### 限流清理机制

```
请求到达 → 检查 IP 记录 → 清理过期记录（随机1%概率）→ 判断是否超限
         ↓
    超限返回 429 → 否则记录时间戳 → 继续处理
```

---

## 功能模块

### 1. 实时延迟监控

**功能描述**：每2秒自动向 Worker 发送 HEAD 请求，计算 RTT 并实时更新图表。

**技术实现**：
- 前端使用 `setInterval` + `performance.now()` 精确测量
- 后端响应 HEAD 请求，不返回内容体，最小化开销
- Canvas 绘制实时趋势图，支持 40 个历史数据点
- 自动计算最低 RTT、最高 RTT、抖动值

**相关代码**：
```javascript
// 前端 RTT 测试
async function testRtt() {
    const start = performance.now();
    await fetch(`${workerUrl}/?_=${Date.now()}`, { method: 'HEAD' });
    const rtt = Math.round(performance.now() - start);
    updateMetrics(rtt);  // 更新图表和统计数据
}
```

**质量评分标准**：
| RTT 范围 | 质量等级 | 颜色 |
|----------|----------|------|
| < 30ms | 优秀 | 绿色 |
| 30-60ms | 良好 | 蓝绿色 |
| 60-100ms | 一般 | 黄色 |
| 100-200ms | 较差 | 橙色 |
| > 200ms | 极差 | 红色 |

### 2. 带宽测速

**功能描述**：测试 100KB、500KB、2MB 文件的下载速度。

**参数限制**：
- 最小：102400 字节 (100KB)
- 最大：5242880 字节 (5MB)

**响应**：返回 `application/octet-stream` 类型的随机二进制数据

**测速结果**：前端自动计算下载速度并显示 (Mbps)

### 3. CPU 性能测试

**功能描述**：执行密集型数学计算（平方根、正弦函数），返回操作数/毫秒。

**参数限制**：
- 最小：100,000 次迭代
- 最大：2,000,000 次迭代

**响应示例**：
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

### 4. WebSocket 测试

**功能描述**：建立 WebSocket 连接，执行 ping-pong 延迟测试，30秒心跳保持。

**消息格式**：

| 类型 | 方向 | 格式 |
|------|------|------|
| ping | C→S | `{"type":"ping","timestamp":1704067200000}` |
| pong | S→C | `{"type":"pong","timestamp":1704067200000,"echoTime":1704067200000}` |
| close | C→S | `{"type":"close"}` |

**心跳机制**：服务器每 30 秒发送 ping，客户端需响应 pong，超时则关闭连接。

### 5. HTTP/2 + Early Hints 检测

**功能描述**：检测当前连接的 HTTP/2/3 支持情况、TLS 版本和 Early Hints 状态。

**响应字段**：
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

### 6. 并发测试

**功能描述**：模拟多并发请求，测试服务器并发处理能力。内部使用 `pLimit(4)` 限制并发数。

**参数限制**：
- count: 最大 16
- size: 最大 64KB

**响应示例**：
```json
[
  { "index": 0, "size": 2048, "duration": 12 },
  { "index": 1, "size": 2048, "duration": 14 },
  { "index": 2, "size": 2048, "duration": 11 },
  { "index": 3, "size": 2048, "duration": 13 }
]
```

### 7. 流式传输测试

**功能描述**：使用 ReadableStream API 流式传输大文件，测试吞吐量。每 64KB 为一个 chunk。

**参数限制**：
- 最小：131072 字节 (128KB)
- 最大：10485760 字节 (10MB)

**特性**：支持背压控制，自动处理传输速率适配。

### 8. DNS 解析测试

**功能描述**：测试常见域名的 DNS 解析时间。

**测试域名**：
- Cloudflare (cloudflare.com)
- Google (google.com)
- GitHub (github.com)

---

## API 文档

### 端点汇总

| 端点 | 方法 | 参数 | 参数限制 | 限流 | 描述 |
|------|------|------|----------|------|------|
| `/health` | GET | - | - | ❌ | 健康检查 |
| `/speedtest` | GET | `size` | ≤ 5MB | ✅ | 带宽测速 |
| `/cpu-test` | GET | `n` | ≤ 200万 | ✅ | CPU 性能测试 |
| `/ws-test` | WS | - | - | ✅ | WebSocket 测试 |
| `/http2-test` | GET | - | - | ✅ | HTTP/2 检测 |
| `/concurrent-test` | GET | `count`, `size` | count≤16, size≤64KB | ✅ | 并发测试 |
| `/stream-test` | GET | `size` | ≤ 10MB | ✅ | 流式传输 |
| `/` | GET | - | - | ❌ | 主诊断页面 |

### 详细规范

#### GET /health

**响应**：
```json
{
  "status": "ok",
  "timestamp": 1704067200000,
  "version": "3.5",
  "uptime": "unknown"
}
```

#### GET /speedtest

**请求参数**

| 参数 | 类型 | 默认值 | 最大值 | 描述 |
|------|------|--------|--------|------|
| size | number | 102400 | 5242880 | 数据大小(字节) |

**响应**
- Content-Type: `application/octet-stream`
- Body: 加密安全的随机二进制数据（使用 Web Crypto API）

#### GET /cpu-test

**请求参数**

| 参数 | 类型 | 默认值 | 最大值 | 描述 |
|------|------|--------|--------|------|
| n | number | 500000 | 2000000 | 迭代次数 |

**响应**：
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

#### WebSocket /ws-test

**连接升级**：需要 `Upgrade: websocket` 头

**协议交互**：
```javascript
// 客户端发送 ping
ws.send(JSON.stringify({ type: 'ping', timestamp: Date.now() }));

// 服务端响应 pong
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // { type: 'pong', timestamp: 1704067200000, echoTime: 1704067200000 }
};

// 客户端关闭连接
ws.send(JSON.stringify({ type: 'close' }));
```

#### GET /http2-test

**响应**：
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

---

## 部署指南

### 前置条件

- [x] Cloudflare 账号
- [x] 域名（可选，可使用 `workers.dev` 子域名）
- [x] Node.js 18+ 和 npm（用于 Wrangler CLI）

### 方式一：Wrangler CLI（推荐）

```bash
# 安装 Wrangler
npm install -g wrangler

# 登录 Cloudflare
wrangler login

# 克隆项目
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# 部署（注意：核心文件是 _workers.js）
wrangler deploy --main _workers.js

# 访问你的 Worker
# https://your-worker-name.your-subdomain.workers.dev
```

### 方式二：Cloudflare Dashboard

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 **Workers & Pages** → **创建应用程序**
3. 选择 **创建 Worker**
4. 将 `_workers.js` 文件中的**全部代码**复制并粘贴到编辑器
5. 点击 **保存并部署**
6. （可选）在 **触发器** 选项卡中绑定自定义域名

### 方式三：一键部署

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/BlueDriftHK/CF-workers-netdiag)

### 方式四：Git 部署（Pages）

```bash
# 克隆仓库
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git

# 进入目录
cd CF-workers-netdiag

# 部署到 Cloudflare Pages（需要先连接 GitHub）
# 或使用 Wrangler 部署
wrangler deploy --main _workers.js
```

### 自定义域名

在 `wrangler.toml` 中添加：

```toml
routes = [
  { pattern = "diagnostics.your-domain.com", custom_domain = true }
]
```

或在 Cloudflare Dashboard 的 Worker 触发器页面绑定域名。

---

## 配置说明

### 可配置参数

| 参数 | 位置 | 默认值 | 说明 |
|------|------|--------|------|
| 默认语言 | `defaultLang` | `'zh-CN'` | 可选 `'en'`, `'zh-TW'` |
| RTT 间隔 | `setTimeout(testRtt, ...)` | `2000` ms | 监控频率 |
| 图表点数 | `MAX_RTT_POINTS` | `40` | 历史数据点数 |
| 限流阈值 | `maxRequests` | `60` | 每分钟请求数 |
| 限流窗口 | `windowMs` | `60000` ms | 时间窗口 |
| 并发限制 | `pLimit(concurrency)` | `4` | 最大并发数 |

### 限流配置

编辑 `_workers.js` 中的调用：

```javascript
// 更严格的限制（30次/分钟）
if (isRateLimited(clientIp, 30)) { ... }

// 更宽松的限制（100次/分钟）
if (isRateLimited(clientIp, 100)) { ... }

// 不同的时间窗口（30次/10秒）
if (isRateLimited(clientIp, 30, 10000)) { ... }
```

### 参数上限配置

| 端点 | 代码位置 | 参数 | 默认上限 | 可修改范围 |
|------|----------|------|----------|------------|
| `/speedtest` | ~181行 | `size` | 5 MB | ≤ 10 MB |
| `/cpu-test` | ~199行 | `n` | 200万 | ≤ 500万 |
| `/concurrent-test` | ~289行 | `count` | 16 | ≤ 32 |
| `/concurrent-test` | ~289行 | `size` | 64 KB | ≤ 256 KB |
| `/stream-test` | ~342行 | `size` | 10 MB | ≤ 25 MB |

### 安全头配置

```javascript
const SECURITY_HEADERS = {
  'content-security-policy': "default-src 'self'; script-src 'self' 'nonce-{random}' ...",
  'strict-transport-security': 'max-age=31536000; includeSubDomains; preload',
  'x-frame-options': 'DENY',
  'x-content-type-options': 'nosniff',
  'x-xss-protection': '1; mode=block',
  'referrer-policy': 'strict-origin-when-cross-origin'
};
```

### KV 缓存配置（可选）

```toml
# wrangler.toml
kv_namespaces = [
  { binding = "CACHE_KV", id = "your-kv-namespace-id" }
]
```

---

## 安全特性

### 限流保护

- **粒度**: IP 级别（基于 `cf-connecting-ip` 头）
- **阈值**: 60 次/分钟
- **超限响应**: `429 Too Many Requests`
- **重试头**: `Retry-After: 60`
- **清理机制**: 按需随机抽样清理（约 1% 概率），避免定时器开销

### 安全响应头

| 头名称 | 值 | 防护目标 |
|--------|-----|----------|
| Content-Security-Policy | 动态 nonce + 白名单 | XSS、数据注入 |
| Strict-Transport-Security | max-age=31536000; includeSubDomains; preload | HTTPS 降级攻击 |
| X-Frame-Options | DENY | 点击劫持 |
| X-Content-Type-Options | nosniff | MIME 类型混淆 |
| X-XSS-Protection | 1; mode=block | XSS 攻击 |
| Referrer-Policy | strict-origin-when-cross-origin | 信息泄露 |

### CSP 策略详情

```http
Content-Security-Policy: default-src 'self'; 
  script-src 'self' 'nonce-{random}' https://cdnjs.cloudflare.com https://fonts.googleapis.com; 
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; 
  font-src 'self' https://fonts.gstatic.com; 
  connect-src 'self' https://ipapi.co https://api4.ipify.org https://api6.ipify.org; 
  img-src 'self' data:;
```

### 参数限制

| 端点 | 参数 | 限制 | 防护目的 |
|------|------|------|----------|
| `/speedtest` | size | ≤ 5MB | 防止带宽耗尽 |
| `/cpu-test` | n | ≤ 2,000,000 | 防止 CPU 资源耗尽 |
| `/concurrent-test` | count | ≤ 16 | 防止连接耗尽 |
| `/concurrent-test` | size | ≤ 64KB | 防止内存耗尽 |
| `/stream-test` | size | ≤ 10MB | 防止带宽耗尽 |

### 并发控制

内置 `pLimit(4)` 并发限制器，确保同时处理的任务数不超过 4 个：

```javascript
const limit = pLimit(4);
const promises = [];
for (let i = 0; i < count; i++) {
  promises.push(limit(async () => {
    // 测试逻辑
  }));
}
await Promise.all(promises);
```

### 数据隐私

| 数据类型 | 收集 | 存储 | 保留时间 |
|----------|------|------|----------|
| 客户端 IP | ✅ 临时 | 内存 Map | 60 秒 |
| 请求时间戳 | ✅ 临时 | 内存 Map | 60 秒 |
| 地理位置 | ✅ 临时 | 变量 | 请求结束清除 |
| 用户数据 | ❌ 不收集 | - | - |
| Cookie | ❌ 不收集 | - | - |

---

## 更新日志

### v3.5.0 (2026-06-11)

**安全改进**：
- ✨ **限流清理优化**：从 `setInterval` 改为按需随机抽样清理（约1%概率），提升运行时效率
- 🔒 **CSP 增强**：使用动态 nonce，每次页面刷新生成新的随机值
- 🐛 **安全修复**：修复全局作用域异步操作的潜在竞态条件
- 💓 **WebSocket 安全**：增强心跳机制，防止空闲连接超时

**性能优化**：
- ⚡ 限流清理不再使用定时器，减少 Worker 资源占用
- ⚡ 内存清理更高效，避免内存泄漏

### v3.3.0 (2026-05-28)

**新增功能**：
- ✨ 健康检查端点 `/health`
- ✨ IP 级别限流保护（60次/分钟）
- ✨ 完整安全响应头（CSP、HSTS、X-Frame-Options）
- ✨ WebSocket 30秒心跳机制

**优化**：
- ⚡ 并发测试增加 4 并发限制器 `pLimit(4)`
- ⚡ 流式传输使用微任务替代 setTimeout
- ⚡ 静态资源缓存分层（24h/7d）
- ⚡ 所有测试端点增加参数上限保护

**修复**：
- 🐛 修复 `event` 变量作用域问题
- 🐛 修复 `event.waitUntil` 未定义错误
- 🐛 修复 WebSocket 超时处理

### v3.2.0 (2026-05-20)

**新增**：
- ✨ 极光主题 UI 全面升级
- ✨ 实时延迟监控模块独占整行
- ✨ 最低/最高 RTT 统计
- ✨ 质量指标扩展（4列布局）
- ✨ 真实 IP 地理位置查询

**优化**：
- ⚡ 响应式布局优化
- ⚡ 卡片悬浮动画增强

### v3.1.0 (2026-05-15)

**新增**：
- ✨ 完整多语言支持（简体/繁体/英文）
- ✨ Canvas 实时图表绘制
- ✨ 本地存储语言偏好
- ✨ 安全协议检测增强（ECH、ALPN）

### v3.0.0 (2026-05-10)

**新增**：
- ✨ 全新蓝色主题 UI
- ✨ 实时 RTT 监控（每2秒自动测量）
- ✨ 多档位带宽测速（100KB/500KB/2MB）
- ✨ CPU 性能测试（密集数学运算）
- ✨ WebSocket 双向延迟测试
- ✨ 边缘节点地理位置展示

**架构**：
- 🏗️ 完全重写为 Cloudflare Worker 架构
- 🏗️ 集成边缘节点地理位置
- 🏗️ 实现流式传输 API

### v1.0.0 (2026-05-01)

- 🎉 项目初始化
- 📡 基础 IP 地址检测与地区验证功能
- 🏗️ Cloudflare Worker 基础运行框架

---

## 常见问题

### Q1: 部署后访问显示 404？

**A**: 
1. 确认使用的是 `_workers.js`（以下划线开头），不是 `index.html`
2. 检查 Worker 路由配置是否正确
3. 确认部署命令：`wrangler deploy --main _workers.js`

### Q2: WebSocket 连接失败？

**A**: 
1. 确认 Worker 已正确部署
2. 检查防火墙是否允许 WebSocket 连接
3. 查看浏览器控制台错误信息
4. 确保客户端发送了正确的 `Upgrade: websocket` 头

### Q3: 限流触发后如何解除？

**A**: 限流周期为 60 秒，等待 60 秒后自动解除。响应头会包含 `Retry-After: 60`。

### Q4: 带宽测速结果不稳定？

**A**: 
1. 网络状况会影响测速结果
2. 建议多次测试取平均值
3. 确保没有其他大流量应用占用带宽
4. 测速文件建议选择 1MB 以上

### Q5: CPU 测试结果差异大？

**A**: Cloudflare Workers 的 CPU 资源是共享的，结果会有波动，建议多次测试取平均值。

### Q6: 如何修改限流阈值？

**A**: 编辑 `_workers.js` 中的 `isRateLimited` 调用：

```javascript
// 改为 100 次/分钟
if (isRateLimited(clientIp, 100)) { ... }
```

### Q7: 支持 IPv6 吗？

**A**: 完全支持。Worker 会自动检测并显示 IPv4 和 IPv6 地址，前端会同时获取两个地址。

### Q8: 如何自定义 UI 主题颜色？

**A**: 修改 CSS 变量（位于 HTML 模板的 `<style>` 中）：

```css
:root {
  --primary: #3b82f6;    /* 主色调 */
  --cyan: #06b6d4;       /* 青色强调 */
  --purple: #8b5cf6;     /* 紫色点缀 */
}
```

### Q9: 纯前端演示版和真实版有什么区别？

**A**: 
| 特性 | 演示版 (index.html) | 真实版 (_workers.js) |
|------|---------------------|----------------------|
| 部署要求 | 无（静态文件） | Cloudflare Worker |
| 数据来源 | 模拟生成 | 真实测量 |
| RTT 监控 | 模拟延迟 | 真实网络延迟 |
| 地理位置 | 无 | 边缘节点位置 + ip-api |
| 限流保护 | 无 | 60次/分钟 |
| API 端点 | 无 | 完整 API |

### Q10: 如何查看 Worker 日志？

**A**: 
```bash
# 实时查看日志
wrangler tail

# 过滤错误请求
wrangler tail --filter "status:>=400"
```

---

## 贡献指南

### 贡献流程

```bash
# 1. Fork 项目
# 2. 克隆到本地
git clone https://github.com/your-username/CF-workers-netdiag.git

# 3. 创建特性分支
git checkout -b feature/amazing-feature

# 4. 提交更改
git add .
git commit -m '✨ Add amazing feature'

# 5. 推送并创建 PR
git push origin feature/amazing-feature
```

### 提交信息规范

| 类型 | 图标 | 说明 | 示例 |
|------|------|------|------|
| feat | ✨ | 新功能 | `feat: add health check endpoint` |
| fix | 🐛 | 修复 | `fix: websocket timeout issue` |
| docs | 📝 | 文档 | `docs: update API documentation` |
| style | 🎨 | 样式 | `style: update card hover effect` |
| refactor | ♻️ | 重构 | `refactor: extract common functions` |
| perf | ⚡ | 性能 | `perf: optimize concurrent test` |
| test | ✅ | 测试 | `test: add unit tests` |
| chore | 🔧 | 工具 | `chore: update wrangler config` |
| security | 🔒 | 安全 | `security: add rate limiting` |

### 代码规范

- 使用 ES2020+ 语法
- 2 空格缩进
- 变量命名使用 camelCase
- 常量命名使用 UPPER_SNAKE_CASE
- 必须使用分号
- 字符串使用单引号
- 添加必要的注释

### 开发环境搭建

```bash
# 1. 安装 Wrangler
npm install -g wrangler

# 2. 登录 Cloudflare
wrangler login

# 3. 克隆项目
git clone https://github.com/YOUR_USERNAME/CF-workers-netdiag.git
cd CF-workers-netdiag

# 4. 本地运行
wrangler dev --main _workers.js

# 5. 访问 http://localhost:8787
```

### 测试要求

- 新功能需通过本地测试
- 不影响现有功能
- WebSocket 连接测试通过
- 限流机制正常工作

---

## 许可证

本项目使用 **GNU General Public License v3.0** 许可证。

| 项目 | 说明 |
|------|------|
| 商业使用 | ✅ 允许 |
| 修改代码 | ✅ 允许 |
| 分发代码 | ✅ 允许 |
| 公开源代码 | ✅ 必须（修改后） |
| 保留版权声明 | ✅ 必须 |
| 专利授权 | ✅ 包含 |

完整许可证文本请查看 [LICENSE](https://github.com/BlueDriftHK/CF-workers-netdiag/blob/main/LICENSE) 文件。

---

## 联系方式

| 渠道 | 链接 |
|------|------|
| GitHub Issues | [提交问题](https://github.com/BlueDriftHK/CF-workers-netdiag/issues) |
| GitHub Discussions | [讨论区](https://github.com/BlueDriftHK/CF-workers-netdiag/discussions) |
| 中文 Wiki | [完整文档](https://github.com/BlueDriftHK/CF-workers-netdiag/wiki) |
| English Wiki | [Full Documentation](https://github.com/BlueDriftHK/CF-workers-netdiag/wiki) |

---

<p align="center">
  <b>NetSight Pro</b><br>
  部署在 Cloudflare Workers 边缘节点的专业级网络诊断工具<br>
  实时监控 · 多维度测试 · 毫秒级响应 · 极光视觉设计 · 企业级安全防护
</p>

<p align="center">
  <b>Made with ❤️ by <a href="https://github.com/BlueDriftHK">BlueDriftHK</a></b>
</p>

<p align="center">
  <b>GNU General Public License v3.0 · 开源自由 · 持续更新</b>
</p>