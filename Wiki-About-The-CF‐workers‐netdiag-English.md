# NetSight Pro Wiki

<p align="center">
  <img src="https://img.shields.io/badge/version-3.3.0-blue?style=flat-square&logo=cloudflare" alt="Version">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/License-GPLv3-red?style=flat-square&logo=gnu" alt="GPLv3 License">
  <img src="https://img.shields.io/badge/Type-Monorepo-06b6d4?style=flat-square" alt="Monorepo">
</p>

---

## 📚 Table of Contents

- [Project Overview](#project-overview)
- [Quick Start](#quick-start)
- [Architecture Design](#architecture-design)
- [Feature Modules](#feature-modules)
- [API Documentation](#api-documentation)
- [Deployment Guide](#deployment-guide)
- [Configuration](#configuration)
- [Security Features](#security-features)
- [Changelog](#changelog)
- [FAQ](#faq)
- [Contributing Guide](#contributing-guide)
- [License](#license)

---

## Project Overview

### Introduction

**NetSight Pro** is a professional-grade network diagnostic tool deployed on Cloudflare Workers edge nodes. Leveraging Cloudflare's globally distributed edge network, it provides real-time network monitoring, multi-dimensional performance testing, and comprehensive security protocol detection.

### Core Features

| Feature | Description |
|---------|-------------|
| ⚡ **Edge Deployment** | Cloudflare Workers-based, global low-latency responses |
| 📡 **Real-time Monitoring** | Automatic RTT measurements every 2 seconds with live charts |
| 🛠️ **8+ Diagnostic Tools** | Bandwidth test, CPU performance, WebSocket, concurrency test, etc. |
| 🔒 **Security Detection** | TLS version, cipher suites, ECH status, HSTS |
| 🌍 **Geolocation** | Edge node and client location tracking |
| 🎨 **Aurora Theme** | Glass morphism effect, modern UI |
| 🌐 **Multi-language** | Simplified Chinese, Traditional Chinese, English |
| 🛡️ **Enterprise Security** | Rate limiting, CSP, HSTS, security headers |

### Technology Stack

| Technology | Purpose | Version |
|------------|---------|---------|
| Cloudflare Workers | Edge compute runtime | 2024-12-01 |
| WebSocket API | Real-time bidirectional communication | RFC 6455 |
| Canvas API | Real-time chart rendering | HTML5 |
| Web Crypto API | Random data generation | W3C |
| ReadableStream | Streaming data transfer | WHATWG |
| Fetch API | HTTP request handling | WHATWG |

---

## Quick Start

### Online Demo

#### Option 1: Demo Site (Pure Frontend Simulation)

```bash
# Download demo HTML file
wget https://raw.githubusercontent.com/your-repo/netsight-pro/demo/index.html

# Open in browser
open index.html
```

#### Option 2: Deploy to Cloudflare Workers

```bash
# 1. Install Wrangler CLI
npm install -g wrangler

# 2. Login to Cloudflare
wrangler login

# 3. Create project
mkdir netsight-pro && cd netsight-pro

# 4. Copy worker.js code

# 5. Deploy
wrangler deploy
```

### Minimal Deployment

**wrangler.toml**
```toml
name = "netsight-pro"
main = "worker.js"
compatibility_date = "2024-12-01"
```

### Command Line Testing

```bash
# Health check
curl https://your-worker.dev/health

# Bandwidth test
curl https://your-worker.dev/speedtest?size=102400

# CPU performance test
curl https://your-worker.dev/cpu-test?n=500000

# HTTP/2 detection
curl https://your-worker.dev/http2-test
```

---

## Architecture Design

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                       User Browser                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Aurora UI   │  │ Canvas Chart │  │ 8 Diagnostic Tools  │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ HTTP/WebSocket
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare Workers Edge Node              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Router Handler                      │   │
│  │  /health │ /speedtest │ /cpu-test │ /ws-test │ ...  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Rate Limit  │  │ Security    │  │      CORS           │ │
│  │ Middleware  │  │ Headers     │  │    Middleware       │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Directory Structure

```
netsight-pro/
├── worker.js              # Cloudflare Worker main file (~1200 lines)
├── wrangler.toml          # Wrangler configuration
├── README.md              # Project documentation
├── LICENSE                # GPLv3 license
├── .gitignore             # Git ignore file
└── docs/
    ├── api.md             # Detailed API documentation
    ├── deployment.md      # Deployment guide
    └── troubleshooting.md # Troubleshooting
```

### Data Flow

```
1. User Request → Worker Router → Rate Limit Check → Security Headers Injection
2. API Request → Parameter Validation → Business Logic → Response Return
3. WebSocket → Upgrade Connection → Heartbeat Keep → Message Processing
4. Real-time Monitor → Periodic HEAD Request → RTT Calculation → Chart Update
```

---

## Feature Modules

### 1. Real-time Latency Monitoring

**Description**: Automatically sends HEAD requests to the Worker every 2 seconds, calculates RTT, and updates charts in real-time.

**Technical Implementation**:
- Frontend uses `setInterval` + `performance.now()` for measurement
- Backend responds to HEAD requests without response body
- Canvas renders real-time trend charts

**Code Example**:
```javascript
// Frontend RTT test
async function testRtt() {
    const start = performance.now();
    await fetch(`${workerUrl}/?_=${Date.now()}`, { method: 'HEAD' });
    const diff = Math.round(performance.now() - start);
    updateMetrics(diff);
}
```

### 2. Bandwidth Speed Test

**Description**: Tests download speed for 100KB, 500KB, and 2MB files.

**Parameter Limits**:
- Minimum: 102,400 bytes (100KB)
- Maximum: 5,242,880 bytes (5MB)

**Response Example**:
```json
{
  "sizeKB": 100,
  "speed": 45.32
}
```

### 3. CPU Performance Test

**Description**: Executes intensive mathematical calculations and returns operations per millisecond.

**Parameter Limits**:
- Minimum: 100,000 iterations
- Maximum: 2,000,000 iterations

**Response Example**:
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

### 4. WebSocket Test

**Description**: Establishes a WebSocket connection and performs 5 ping-pong tests.

**Message Format**:

| Type | Direction | Format |
|------|-----------|--------|
| ping | C→S | `{"type":"ping","timestamp":1704067200000}` |
| pong | S→C | `{"type":"pong","timestamp":1704067200000,"echoTime":1704067200000}` |
| close | C→S | `{"type":"close"}` |

### 5. HTTP/2 Detection

**Description**: Detects HTTP/2/3 support and Early Hints status for the current connection.

**Response Fields**:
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

### 6. Concurrency Test

**Description**: Simulates 4/6/8 concurrent requests to test server concurrency handling.

**Parameter Limits**:
- count: Max 16
- size: Max 64KB

### 7. Streaming Transfer Test

**Description**: Uses ReadableStream for streaming large files to test throughput.

**Parameter Limits**:
- Minimum: 131,072 bytes (128KB)
- Maximum: 10,485,760 bytes (10MB)

### 8. DNS Resolution Test

**Description**: Tests DNS resolution times for common domains.

**Test Domains**:
- Cloudflare (cloudflare.com)
- Google (google.com)
- GitHub (github.com)

---

## API Documentation

### Endpoint Summary

| Endpoint | Method | Parameters | Rate Limited | Description |
|----------|--------|------------|--------------|-------------|
| `/health` | GET | - | ❌ | Health check |
| `/speedtest` | GET | `size` | ✅ | Bandwidth test |
| `/cpu-test` | GET | `n` | ✅ | CPU performance |
| `/ws-test` | WS | - | ✅ | WebSocket test |
| `/http2-test` | GET | - | ✅ | HTTP/2 detection |
| `/concurrent-test` | GET | `count`, `size` | ✅ | Concurrency test |
| `/stream-test` | GET | `size` | ✅ | Streaming test |

### Detailed Specifications

#### GET /health

**Response**
```json
{
  "status": "ok",
  "timestamp": 1704067200000,
  "version": "3.3",
  "uptime": "unknown"
}
```

#### GET /speedtest

**Request Parameters**

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| size | number | 102400 | 5242880 | Data size (bytes) |

**Response**
- Content-Type: `application/octet-stream`
- Body: Random binary data

#### GET /cpu-test

**Request Parameters**

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| n | number | 500000 | 2000000 | Number of iterations |

**Response**
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

#### WebSocket /ws-test

**Protocol**

```javascript
// Client sends ping
ws.send(JSON.stringify({ type: 'ping', timestamp: Date.now() }));

// Server responds with pong
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // { type: 'pong', timestamp: 1704067200000, echoTime: 1704067200000 }
};

// Client closes connection
ws.send(JSON.stringify({ type: 'close' }));
```

#### GET /http2-test

**Response**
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

## Deployment Guide

### Prerequisites

- [x] Cloudflare account
- [x] Domain (optional, can use workers.dev subdomain)

### Option 1: Wrangler CLI

```bash
# Install Wrangler
npm install -g wrangler

# Login
wrangler login

# Initialize project
wrangler init netsight-pro

# Copy worker.js code

# Deploy
wrangler deploy
```

### Option 2: Cloudflare Dashboard

1. Login to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Go to **Workers & Pages** → **Create application**
3. Select **Create Worker**
4. Paste `worker.js` code
5. Click **Save and Deploy**

### Option 3: Git Deployment

```bash
# Clone repository
git clone https://github.com/your-repo/netsight-pro.git

# Enter directory
cd netsight-pro

# Install dependencies
npm install

# Deploy
npm run deploy
```

### Custom Domain

```toml
# wrangler.toml
routes = [
  { pattern = "diagnostics.your-domain.com", custom_domain = true }
]
```

---

## Configuration

### Configurable Parameters

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| Default Language | `defaultLang` | `'zh-CN'` | Options: `'en'`, `'zh-TW'` |
| RTT Interval | `setTimeout(testRtt, ...)` | `2000` ms | Monitoring frequency |
| Chart Points | `MAX_RTT_POINTS` | `40` | Historical data points |
| Rate Limit | `maxRequests` | `60` | Requests per minute |
| Rate Window | `windowMs` | `60000` ms | Time window |

### Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `CACHE_KV` | KV Namespace | Static resource cache |
| `ENVIRONMENT` | String | Runtime environment |

### Rate Limit Configuration

```javascript
// Modify rate limit parameters
function isRateLimited(ip, maxRequests = 100, windowMs = 60000) {
  // Change maxRequests to desired value
}
```

### Security Headers Configuration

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

## Security Features

### Rate Limiting

- **Granularity**: IP level (based on `cf-connecting-ip`)
- **Threshold**: 60 requests per minute
- **Exceed Response**: 429 Too Many Requests
- **Retry Header**: `Retry-After: 60`

### Security Headers

| Header | Value | Protection |
|--------|-------|------------|
| Content-Security-Policy | Full policy | XSS, data injection |
| Strict-Transport-Security | max-age=31536000 | HTTPS downgrade |
| X-Frame-Options | DENY | Clickjacking |
| X-Content-Type-Options | nosniff | MIME confusion |
| X-XSS-Protection | 1; mode=block | XSS attacks |
| Referrer-Policy | strict-origin-when-cross-origin | Info leakage |

### Parameter Limits

| Endpoint | Parameter | Limit |
|----------|-----------|-------|
| `/speedtest` | size | ≤ 5MB |
| `/cpu-test` | n | ≤ 2,000,000 |
| `/concurrent-test` | count | ≤ 16 |
| `/concurrent-test` | size | ≤ 64KB |
| `/stream-test` | size | ≤ 10MB |

### CSP Policy

```http
Content-Security-Policy: default-src 'self'; 
  script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api4.ipify.org https://api6.ipify.org;
```

---

## Changelog

### v3.3.0 (2026-05-28)

**Added**
- ✨ Health check endpoint `/health`
- ✨ Request rate limiting (60 req/min)
- ✨ Complete security headers (CSP, HSTS)
- ✨ WebSocket heartbeat mechanism (30s)

**Optimized**
- ⚡ Concurrency test with 4-concurrency limiter
- ⚡ Streaming uses microtasks instead of setTimeout
- ⚡ Static resource layered caching (24h/7d)
- ⚡ Parameter upper limit protection

**Fixed**
- 🐛 Fixed `event` variable scope issue
- 🐛 Fixed `event.waitUntil` undefined error
- 🐛 Fixed WebSocket timeout handling

### v3.2.0 (2026-05-20)

**Added**
- ✨ Aurora theme UI complete upgrade
- ✨ Real-time latency monitoring full-width module
- ✨ Minimum/Maximum RTT statistics
- ✨ Quality metrics expansion (4-column layout)
- ✨ Real IP geolocation query

**Optimized**
- ⚡ Responsive layout optimization
- ⚡ Card hover animation enhancement

### v3.1.0 (2026-05-15)

**Added**
- ✨ Complete multi-language support
- ✨ Canvas real-time charts
- ✨ Local storage language preference
- ✨ Security protocol detection enhancement

### v3.0.0 (2026-05-10)

**Added**
- ✨ Brand new blue theme UI
- ✨ Real-time RTT monitoring
- ✨ Multi-tier bandwidth test
- ✨ CPU performance test
- ✨ WebSocket test

**Architecture**
- 🏗️ Complete rewrite for Cloudflare Worker architecture
- 🏗️ Edge node geolocation integration

---

## FAQ

### Q1: 404 error after deployment?

**A**: Check Worker routing configuration. Ensure `wrangler.toml` has correct routes set, or use the default Worker domain.

### Q2: WebSocket connection fails?

**A**: 
1. Confirm Worker is correctly deployed
2. Check if firewall allows WebSocket connections
3. Check browser console for error messages

### Q3: Bandwidth test results are unstable?

**A**: 
1. Network conditions affect test results
2. Take average of multiple tests
3. Ensure no other high-bandwidth applications are running

### Q4: How to modify rate limit thresholds?

**A**: Edit the `isRateLimited` function in `worker.js`:
```javascript
function isRateLimited(ip, maxRequests = 100, windowMs = 60000) {
  // Change maxRequests to desired value
}
```

### Q5: Is IPv6 supported?

**A**: Fully supported. Cloudflare Workers natively supports IPv6, and the frontend detects both IPv4 and IPv6 addresses.

### Q6: How to customize UI theme colors?

**A**: Modify CSS variables:
```css
:root {
  --primary: #3b82f6;    /* Primary color */
  --cyan: #06b6d4;       /* Cyan accent */
  --purple: #8b5cf6;     /* Purple accent */
}
```

### Q7: What's the difference between demo and real version?

**A**: 
| Feature | Demo Version | Real Version |
|---------|--------------|--------------|
| Deployment | None required | Cloudflare Worker |
| Data Source | Simulated | Real measurements |
| RTT Monitoring | Simulated latency | Real network latency |
| Geolocation | None | Edge node location |

---

## Contributing Guide

### Contribution Process

```bash
# 1. Fork the project
# 2. Clone locally
git clone https://github.com/your-username/netsight-pro.git

# 3. Create feature branch
git checkout -b feature/amazing-feature

# 4. Commit changes
git commit -m '✨ Add amazing feature'

# 5. Push and create PR
git push origin feature/amazing-feature
```

### Commit Message Format

| Type | Description | Example |
|------|-------------|---------|
| ✨ feat | New feature | `feat: add health check endpoint` |
| 🐛 fix | Bug fix | `fix: websocket timeout issue` |
| 📝 docs | Documentation | `docs: update API documentation` |
| 🎨 style | Styling | `style: update card hover effect` |
| ♻️ refactor | Code refactor | `refactor: extract common functions` |
| ⚡ perf | Performance | `perf: optimize concurrent test` |
| 🔒 security | Security | `security: add rate limiting` |

### Code Standards

- Use ES2020+ syntax
- Add necessary comments
- Keep functions single-responsibility
- Use try-catch for error handling

### Testing Requirements

- New features must pass local testing
- Must not break existing functionality
- WebSocket connection tests must pass

---

## License

This project is licensed under the **GNU General Public License v3.0**.

| Item | Allowed |
|------|---------|
| Commercial Use | ✅ Yes |
| Modify Code | ✅ Yes |
| Distribute Code | ✅ Yes |
| Disclose Source | ✅ Required (if modified) |
| Retain Copyright Notice | ✅ Required |
| Patent Grant | ✅ Included |

---

## Contact

| Channel | Link |
|---------|------|
| GitHub Issues | [Submit Issue](https://github.com/your-repo/netsight-pro/issues) |
| GitHub Discussions | [Discussions](https://github.com/your-repo/netsight-pro/discussions) |
| Email | support@netsight-pro.com |

---

<p align="center">
  <b>NetSight Pro</b><br>
  Professional Network Diagnostic Tool Deployed on Cloudflare Workers Edge Nodes<br>
  Real-time Monitoring · Multi-dimensional Testing · Millisecond Response · Aurora Visual Design · Enterprise Security Protection
</p>

<p align="center">
  <b>Made with ❤️ by BlueDriftHK</b>
</p>

<p align="center">
  <b>GNU General Public License v3.0 · Open Source Freedom · Continuous Updates</b>
</p>