# NetSight Pro Wiki

<p align="center">
  <img src="https://img.shields.io/badge/version-3.3.0-blue?style=flat-square&logo=cloudflare" alt="Version">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/License-GPLv3-red?style=flat-square&logo=gnu" alt="GPLv3 License">
  <img src="https://img.shields.io/badge/Type-Monorepo-06b6d4?style=flat-square" alt="Monorepo">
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

**NetSight Pro** 是一款部署在 Cloudflare Workers 边缘节点的专业级网络诊断工具。利用 Cloudflare 全球分布的边缘网络，提供实时网络监控、多维度性能测试和全面的安全协议检测能力。

### 核心特性

| 特性 | 说明 |
|------|------|
| ⚡ **边缘部署** | 基于 Cloudflare Workers，全球低延迟响应 |
| 📡 **实时监控** | 每2秒自动测量 RTT，实时趋势图表 |
| 🛠️ **8+ 诊断工具** | 带宽测速、CPU性能、WebSocket、并发测试等 |
| 🔒 **安全检测** | TLS版本、加密套件、ECH状态、HSTS |
| 🌍 **地理位置** | 边缘节点与客户端位置追踪 |
| 🎨 **极光主题** | 玻璃态毛玻璃效果，现代化 UI |
| 🌐 **多语言** | 简体中文、繁体中文、英文 |
| 🛡️ **企业安全** | 限流保护、CSP、HSTS、安全响应头 |

### 技术栈

| 技术 | 用途 | 版本 |
|------|------|------|
| Cloudflare Workers | 边缘计算运行时 | 2024-12-01 |
| WebSocket API | 实时双向通信 | RFC 6455 |
| Canvas API | 实时图表绘制 | HTML5 |
| Web Crypto API | 随机数据生成 | W3C |
| ReadableStream | 流式数据传输 | WHATWG |
| Fetch API | HTTP 请求处理 | WHATWG |

---

## 快速开始

### 在线体验

#### 方式一：演示站点（纯前端模拟）

```bash
# 下载演示 HTML 文件
wget https://raw.githubusercontent.com/your-repo/netsight-pro/demo/index.html

# 直接在浏览器中打开
open index.html
```

#### 方式二：部署到 Cloudflare Workers

```bash
# 1. 安装 Wrangler CLI
npm install -g wrangler

# 2. 登录 Cloudflare
wrangler login

# 3. 创建项目
mkdir netsight-pro && cd netsight-pro

# 4. 复制 worker.js 代码

# 5. 部署
wrangler deploy
```

### 最小化部署

**wrangler.toml**
```toml
name = "netsight-pro"
main = "worker.js"
compatibility_date = "2024-12-01"
```

### 命令行测试

```bash
# 健康检查
curl https://your-worker.dev/health

# 带宽测试
curl https://your-worker.dev/speedtest?size=102400

# CPU 性能测试
curl https://your-worker.dev/cpu-test?n=500000

# HTTP/2 检测
curl https://your-worker.dev/http2-test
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
                              ▼ HTTP/WebSocket
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare Workers 边缘节点                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   路由处理器                          │   │
│  │  /health │ /speedtest │ /cpu-test │ /ws-test │ ...  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  限流中间件  │  │  安全头中间件 │  │    CORS 中间件      │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 目录结构

```
netsight-pro/
├── worker.js              # Cloudflare Worker 主文件 (~1200行)
├── wrangler.toml          # Wrangler 配置文件
├── README.md              # 项目文档
├── LICENSE                # GPLv3 许可证
├── .gitignore             # Git 忽略文件
└── docs/
    ├── api.md             # API 详细文档
    ├── deployment.md      # 部署指南
    └── troubleshooting.md # 故障排除
```

### 数据流

```
1. 用户请求 → Worker 路由 → 限流检查 → 安全头注入
2. API 请求 → 参数校验 → 业务处理 → 响应返回
3. WebSocket → 升级连接 → 心跳保持 → 消息处理
4. 实时监控 → 定时 HEAD 请求 → RTT 计算 → 图表更新
```

---

## 功能模块

### 1. 实时延迟监控

**功能描述**：每2秒自动向 Worker 发送 HEAD 请求，计算 RTT 并实时更新图表。

**技术实现**：
- 前端使用 `setInterval` + `performance.now()` 测量
- 后端响应 HEAD 请求，不返回内容体
- Canvas 绘制实时趋势图

**相关代码**：
```javascript
// 前端 RTT 测试
async function testRtt() {
    const start = performance.now();
    await fetch(`${workerUrl}/?_=${Date.now()}`, { method: 'HEAD' });
    const diff = Math.round(performance.now() - start);
    updateMetrics(diff);
}
```

### 2. 带宽测速

**功能描述**：测试 100KB、500KB、2MB 文件的下载速度。

**参数限制**：
- 最小：102400 字节 (100KB)
- 最大：5242880 字节 (5MB)

**响应示例**：
```json
{
  "sizeKB": 100,
  "speed": 45.32
}
```

### 3. CPU 性能测试

**功能描述**：执行密集型数学计算，返回操作数/毫秒。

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

**功能描述**：建立 WebSocket 连接，执行 5 次 ping-pong 测试。

**消息格式**：

| 类型 | 方向 | 格式 |
|------|------|------|
| ping | C→S | `{"type":"ping","timestamp":1704067200000}` |
| pong | S→C | `{"type":"pong","timestamp":1704067200000,"echoTime":1704067200000}` |
| close | C→S | `{"type":"close"}` |

### 5. HTTP/2 检测

**功能描述**：检测当前连接的 HTTP/2/3 支持情况和 Early Hints 状态。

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

**功能描述**：模拟 4/6/8 并发请求，测试服务器并发处理能力。

**参数限制**：
- count: 最大 16
- size: 最大 64KB

### 7. 流式传输测试

**功能描述**：使用 ReadableStream 流式传输大文件，测试吞吐量。

**参数限制**：
- 最小：131072 字节 (128KB)
- 最大：10485760 字节 (10MB)

### 8. DNS 解析测试

**功能描述**：测试常见域名的 DNS 解析时间。

**测试域名**：
- Cloudflare (cloudflare.com)
- Google (google.com)
- GitHub (github.com)

---

## API 文档

### 端点汇总

| 端点 | 方法 | 参数 | 限流 | 描述 |
|------|------|------|------|------|
| `/health` | GET | - | ❌ | 健康检查 |
| `/speedtest` | GET | `size` | ✅ | 带宽测速 |
| `/cpu-test` | GET | `n` | ✅ | CPU 性能测试 |
| `/ws-test` | WS | - | ✅ | WebSocket 测试 |
| `/http2-test` | GET | - | ✅ | HTTP/2 检测 |
| `/concurrent-test` | GET | `count`, `size` | ✅ | 并发测试 |
| `/stream-test` | GET | `size` | ✅ | 流式传输 |

### 详细规范

#### GET /health

**响应**
```json
{
  "status": "ok",
  "timestamp": 1704067200000,
  "version": "3.3",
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
- Body: 随机二进制数据

#### GET /cpu-test

**请求参数**

| 参数 | 类型 | 默认值 | 最大值 | 描述 |
|------|------|--------|--------|------|
| n | number | 500000 | 2000000 | 迭代次数 |

**响应**
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

#### WebSocket /ws-test

**协议**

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

**响应**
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
- [x] 域名（可选，可使用 workers.dev 子域名）

### 方式一：Wrangler CLI

```bash
# 安装 Wrangler
npm install -g wrangler

# 登录
wrangler login

# 初始化项目
wrangler init netsight-pro

# 复制 worker.js 代码

# 部署
wrangler deploy
```

### 方式二：Cloudflare Dashboard

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 **Workers & Pages** → **创建应用程序**
3. 选择 **创建 Worker**
4. 粘贴 `worker.js` 代码
5. 点击 **保存并部署**

### 方式三：Git 部署

```bash
# 克隆仓库
git clone https://github.com/your-repo/netsight-pro.git

# 进入目录
cd netsight-pro

# 安装依赖
npm install

# 部署
npm run deploy
```

### 自定义域名

```toml
# wrangler.toml
routes = [
  { pattern = "diagnostics.your-domain.com", custom_domain = true }
]
```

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

### 环境变量

| 变量 | 类型 | 描述 |
|------|------|------|
| `CACHE_KV` | KV Namespace | 静态资源缓存 |
| `ENVIRONMENT` | String | 运行环境 |

### 限流配置

```javascript
// 修改限流参数
function isRateLimited(ip, maxRequests = 60, windowMs = 60000) {
  // ...
}
```

### 安全头配置

```javascript
const SECURITY_HEADERS = {
  'content-security-policy': "default-src 'self' ...",
  'strict-transport-security': 'max-age=31536000; includeSubDomains',
  'x-frame-options': 'DENY',
  'x-content-type-options': 'nosniff',
  'x-xss-protection': '1; mode=block'
};
```

---

## 安全特性

### 限流保护

- **粒度**: IP 级别（基于 `cf-connecting-ip`）
- **阈值**: 60 次/分钟
- **超限响应**: 429 Too Many Requests
- **重试头**: `Retry-After: 60`

### 安全响应头

| 头名称 | 值 | 防护目标 |
|--------|-----|----------|
| Content-Security-Policy | 完整策略 | XSS、数据注入 |
| Strict-Transport-Security | max-age=31536000 | HTTPS 降级 |
| X-Frame-Options | DENY | 点击劫持 |
| X-Content-Type-Options | nosniff | MIME 混淆 |
| X-XSS-Protection | 1; mode=block | XSS 攻击 |
| Referrer-Policy | strict-origin-when-cross-origin | 信息泄露 |

### 参数限制

| 端点 | 参数 | 限制 |
|------|------|------|
| `/speedtest` | size | ≤ 5MB |
| `/cpu-test` | n | ≤ 2,000,000 |
| `/concurrent-test` | count | ≤ 16 |
| `/concurrent-test` | size | ≤ 64KB |
| `/stream-test` | size | ≤ 10MB |

### CSP 策略

```http
Content-Security-Policy: default-src 'self'; 
  script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api4.ipify.org https://api6.ipify.org;
```

---

## 更新日志

### v3.3.0 (2026-05-28)

**新增**
- ✨ 健康检查端点 `/health`
- ✨ 请求限流保护（60次/分钟）
- ✨ 完整安全响应头（CSP、HSTS）
- ✨ WebSocket 心跳机制（30秒）

**优化**
- ⚡ 并发测试增加 4 并发限制器
- ⚡ 流式传输使用微任务替代 setTimeout
- ⚡ 静态资源缓存分层（24h/7d）
- ⚡ 参数上限保护

**修复**
- 🐛 修复 `event` 变量作用域问题
- 🐛 修复 `event.waitUntil` 未定义错误
- 🐛 修复 WebSocket 超时处理

### v3.2.0 (2026-05-20)

**新增**
- ✨ 极光主题 UI 全面升级
- ✨ 实时延迟监控模块独占整行
- ✨ 最低/最高 RTT 统计
- ✨ 质量指标扩展（4列布局）
- ✨ 真实 IP 地理位置查询

**优化**
- ⚡ 响应式布局优化
- ⚡ 卡片悬浮动画增强

### v3.1.0 (2026-05-15)

**新增**
- ✨ 完整多语言支持
- ✨ Canvas 实时图表
- ✨ 本地存储语言偏好
- ✨ 安全协议检测增强

### v3.0.0 (2026-05-10)

**新增**
- ✨ 全新蓝色主题 UI
- ✨ 实时 RTT 监控
- ✨ 多档位带宽测速
- ✨ CPU 性能测试
- ✨ WebSocket 测试

**架构**
- 🏗️ 完全重写为 Cloudflare Worker 架构
- 🏗️ 集成边缘节点地理位置

---

## 常见问题

### Q1: 部署后访问显示 404？

**A**: 检查 Worker 路由配置。确保 `wrangler.toml` 中正确设置了路由，或直接使用 Worker 默认域名。

### Q2: WebSocket 连接失败？

**A**: 
1. 确认 Worker 已正确部署
2. 检查防火墙是否允许 WebSocket 连接
3. 查看浏览器控制台错误信息

### Q3: 带宽测速结果不稳定？

**A**: 
1. 网络状况会影响测速结果
2. 建议多次测试取平均值
3. 确保没有其他大流量应用占用带宽

### Q4: 如何修改限流阈值？

**A**: 编辑 `worker.js` 中的 `isRateLimited` 函数：
```javascript
function isRateLimited(ip, maxRequests = 100, windowMs = 60000) {
  // maxRequests 改为所需值
}
```

### Q5: 支持 IPv6 吗？

**A**: 完全支持。Cloudflare Workers 原生支持 IPv6，前端会同时检测 IPv4 和 IPv6 地址。

### Q6: 如何自定义 UI 主题颜色？

**A**: 修改 CSS 变量：
```css
:root {
  --primary: #3b82f6;    /* 主色调 */
  --cyan: #06b6d4;       /* 青色强调 */
  --purple: #8b5cf6;     /* 紫色点缀 */
}
```

### Q7: 纯前端演示版和真实版有什么区别？

**A**: 
| 特性 | 演示版 | 真实版 |
|------|--------|--------|
| 部署要求 | 无 | Cloudflare Worker |
| 数据来源 | 模拟生成 | 真实测量 |
| RTT 监控 | 模拟延迟 | 真实网络延迟 |
| 地理位置 | 无 | 边缘节点位置 |

---

## 贡献指南

### 贡献流程

```bash
# 1. Fork 项目
# 2. 克隆到本地
git clone https://github.com/your-username/netsight-pro.git

# 3. 创建特性分支
git checkout -b feature/amazing-feature

# 4. 提交更改
git commit -m '✨ Add amazing feature'

# 5. 推送并创建 PR
git push origin feature/amazing-feature
```

### 提交信息规范

| 类型 | 说明 | 示例 |
|------|------|------|
| ✨ feat | 新功能 | `feat: add health check endpoint` |
| 🐛 fix | 修复 | `fix: websocket timeout issue` |
| 📝 docs | 文档 | `docs: update API documentation` |
| 🎨 style | 样式 | `style: update card hover effect` |
| ♻️ refactor | 重构 | `refactor: extract common functions` |
| ⚡ perf | 性能 | `perf: optimize concurrent test` |
| 🔒 security | 安全 | `security: add rate limiting` |

### 代码规范

- 使用 ES2020+ 语法
- 添加必要的注释
- 保持函数单一职责
- 错误处理使用 try-catch

### 测试要求

- 新功能需通过本地测试
- 不影响现有功能
- WebSocket 连接测试通过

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

---

## 联系方式

| 渠道 | 链接 |
|------|------|
| GitHub Issues | [提交问题](https://github.com/your-repo/netsight-pro/issues) |
| GitHub Discussions | [讨论区](https://github.com/your-repo/netsight-pro/discussions) |
| 电子邮件 | support@netsight-pro.com |

---

<p align="center">
  <b>NetSight Pro</b><br>
  部署在 Cloudflare Workers 边缘节点的专业级网络诊断工具<br>
  实时监控 · 多维度测试 · 毫秒级响应 · 极光视觉设计 · 企业级安全防护
</p>

<p align="center">
  <b>Made with ❤️ by BlueDriftHK</b>
</p>

<p align="center">
  <b>GNU General Public License v3.0 · 开源自由 · 持续更新</b>
</p>