# NetSight Pro Wiki

<p align="center">
  <img src="https://img.shields.io/badge/version-3.5.0-blue?style=flat-square&logo=cloudflare" alt="Version">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/License-GPLv3-red?style=flat-square&logo=gnu" alt="GPLv3 License">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome">
</p>

---

## 📚 Table of Contents

- [Project Overview](#project-overview)
- [Quick Start](#quick-start)
- [Architecture Design](#architecture-design)
- [Features](#features)
- [API Documentation](#api-documentation)
- [Deployment Guide](#deployment-guide)
- [Configuration Guide](#configuration-guide)
- [Security Features](#security-features)
- [Changelog](#changelog)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Contributing Guide](#contributing-guide)
- [License](#license)

---

## Project Overview

### Introduction

**NetSight Pro** is a professional-grade network diagnostic tool deployed on Cloudflare Workers edge nodes. Leveraging Cloudflare's global network of 300+ data centers, it provides real-time network monitoring, multi-dimensional performance testing, and comprehensive security protocol detection.

**Current Version**: v3.5.0 | **Last Updated**: 2026-06-11

### Core Features

| Feature | Description |
|---------|-------------|
| ⚡ **Edge Deployment** | Based on Cloudflare Workers, global low-latency response (<10ms) |
| 📡 **Real-time Monitoring** | Automatic RTT measurement every 2 seconds with Canvas trend chart |
| 🛠️ **8+ Diagnostic Tools** | Bandwidth test, CPU benchmark, WebSocket, concurrent test, stream test |
| 🔒 **Security Detection** | TLS version, cipher suites, ECH status, HSTS, ALPN negotiation |
| 🌍 **Geolocation** | Edge node and client location tracking with distance calculation |
| 🎨 **Aurora Theme** | Glassmorphism effect, dynamic gradient background, modern UI |
| 🌐 **Multi-language** | Simplified Chinese, Traditional Chinese, English auto-detection |
| 🛡️ **Enterprise Security** | IP rate limiting, dynamic CSP nonce, HSTS, security headers |

### Technology Stack

| Technology | Purpose | Version |
|------------|---------|---------|
| Cloudflare Workers | Edge computing runtime | 2024-12-01 |
| WebSocket API | Real-time bidirectional communication | RFC 6455 |
| Canvas API | Real-time chart rendering | HTML5 |
| Web Crypto API | Random data generation | W3C |
| ReadableStream | Streaming data transfer | WHATWG |
| Fetch API | HTTP request handling | WHATWG |

### Browser Compatibility

| Browser | Minimum Version | Status |
|---------|-----------------|--------|
| Chrome | 80+ | ✅ Full Support |
| Firefox | 75+ | ✅ Full Support |
| Safari | 13.1+ | ✅ Full Support |
| Edge | 80+ | ✅ Full Support |

---

## Quick Start

### Online Demo

#### Option 1: Static Demo (Frontend Only)

```bash
# Download demo HTML file
wget https://raw.githubusercontent.com/BlueDriftHK/CF-workers-netdiag/main/index.html

# Open in browser
open index.html
```

#### Option 2: Deploy to Cloudflare Workers

```bash
# 1. Install Wrangler CLI
npm install -g wrangler

# 2. Login to Cloudflare
wrangler login

# 3. Clone the project
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# 4. Deploy (note: the core file is _workers.js)
wrangler deploy --main _workers.js
```

### Minimal Deployment Configuration

**wrangler.toml**
```toml
name = "netsight-pro"
main = "_workers.js"
compatibility_date = "2024-12-01"

# Optional: custom domain
# routes = [
#   { pattern = "diagnostics.your-domain.com", custom_domain = true }
# ]
```

### Command Line Testing

```bash
# Health check
curl https://your-worker.dev/health

# Bandwidth test (100KB)
curl https://your-worker.dev/speedtest?size=102400

# CPU performance test (500k iterations)
curl https://your-worker.dev/cpu-test?n=500000

# HTTP/2 detection
curl https://your-worker.dev/http2-test

# Concurrent test (4 concurrent, 2KB data)
curl https://your-worker.dev/concurrent-test?count=4&size=2048

# Stream test (1MB)
curl https://your-worker.dev/stream-test?size=1048576
```

---

## Architecture Design

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        User Browser                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Aurora UI   │  │Canvas Chart │  │ 8 Diagnostic Tools  │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ HTTPS / WSS
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare Workers Edge                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Router Handler                      │   │
│  │  /health │ /speedtest │ /cpu-test │ /ws-test │ ...  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │Rate Limiter │  │Security Headers│ │      CORS          │ │
│  │ (60/min)    │  │ (CSP/HSTS)     │ │  (Cross-Origin)    │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  External APIs                       │   │
│  │  ip-api.com │ ipify.org │ 4.ipify.org │ 6.ipify.org │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
1. User Request → Worker Router → Rate Limit Check → Security Headers → Response
2. API Request → Parameter Validation → Business Logic → Response
3. WebSocket → Upgrade Connection → 30s Heartbeat → Message Processing
4. Real-time Monitoring → Periodic HEAD Request → RTT Calculation → Canvas Update
5. Geolocation → Parse cf Object → Call ip-api.com → Display Location
```

---

## Features

### 1. Real-time Latency Monitoring

**Description**: Automatically sends HEAD requests to the Worker every 2 seconds, calculates RTT, and updates the chart in real-time.

**Technical Implementation**:
- Frontend uses `setInterval` + `performance.now()` for precise measurement
- Backend responds to HEAD requests without body for minimal overhead
- Canvas draws real-time trend chart with 40 historical data points
- Automatically calculates min RTT, max RTT, and jitter

**Quality Score Standard**:

| RTT Range | Quality Level | Color |
|-----------|---------------|-------|
| < 30ms | Excellent | Green |
| 30-60ms | Good | Cyan |
| 60-100ms | Average | Yellow |
| 100-200ms | Poor | Orange |
| > 200ms | Very Poor | Red |

### 2. Bandwidth Speed Test

**Description**: Tests download speed for files of various sizes (100KB, 500KB, 2MB).

**Parameter Limits**:
- Minimum: 102,400 bytes (100KB)
- Maximum: 5,242,880 bytes (5MB)

**Response**: Returns `application/octet-stream` type random binary data

### 3. CPU Performance Test

**Description**: Performs intensive mathematical calculations (square root, sine functions) and returns operations per millisecond.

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

**Description**: Establishes WebSocket connection, performs ping-pong latency test with 30-second heartbeat keep-alive.

**Message Format**:

| Type | Direction | Format |
|------|-----------|--------|
| ping | C→S | `{"type":"ping","timestamp":1704067200000}` |
| pong | S→C | `{"type":"pong","timestamp":1704067200000,"echoTime":1704067200000}` |
| close | C→S | `{"type":"close"}` |

### 5. HTTP/2 + Early Hints Detection

**Description**: Detects HTTP/2/3 support, TLS version, and Early Hints status of the current connection.

**Response Example**:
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

### 6. Concurrent Test

**Description**: Simulates multiple concurrent requests to test server concurrency handling. Uses internal `pLimit(4)` to limit concurrency.

**Parameter Limits**:
- count: Maximum 16
- size: Maximum 64KB

**Response Example**:
```json
[
  { "index": 0, "size": 2048, "duration": 12 },
  { "index": 1, "size": 2048, "duration": 14 },
  { "index": 2, "size": 2048, "duration": 11 },
  { "index": 3, "size": 2048, "duration": 13 }
]
```

### 7. Stream Test

**Description**: Uses ReadableStream API to stream large files for throughput testing. Each chunk is 64KB.

**Parameter Limits**:
- Minimum: 131,072 bytes (128KB)
- Maximum: 10,485,760 bytes (10MB)

### 8. DNS Resolution Test

**Description**: Tests DNS resolution time for common domains.

**Test Domains**:
- Cloudflare (cloudflare.com)
- Google (google.com)
- GitHub (github.com)

---

## API Documentation

### Endpoint Summary

| Endpoint | Method | Parameters | Limits | Rate Limited | Description |
|----------|--------|------------|--------|--------------|-------------|
| `/health` | GET | - | - | ❌ | Health check |
| `/speedtest` | GET | `size` | ≤ 5MB | ✅ | Bandwidth test |
| `/cpu-test` | GET | `n` | ≤ 2M | ✅ | CPU benchmark |
| `/ws-test` | WS | - | - | ✅ | WebSocket test |
| `/http2-test` | GET | - | - | ✅ | HTTP/2 detection |
| `/concurrent-test` | GET | `count`, `size` | count≤16, size≤64KB | ✅ | Concurrent test |
| `/stream-test` | GET | `size` | ≤ 10MB | ✅ | Stream test |
| `/` | GET | - | - | ❌ | Main dashboard |

### Detailed Specifications

#### GET /health

**Response**:
```json
{
  "status": "ok",
  "timestamp": 1704067200000,
  "version": "3.5",
  "uptime": "unknown"
}
```

#### GET /speedtest

**Request Parameters**

| Parameter | Type | Default | Maximum | Description |
|-----------|------|---------|---------|-------------|
| size | number | 102400 | 5242880 | Data size in bytes |

**Response**
- Content-Type: `application/octet-stream`
- Body: Cryptographically secure random binary data (using Web Crypto API)

#### GET /cpu-test

**Request Parameters**

| Parameter | Type | Default | Maximum | Description |
|-----------|------|---------|---------|-------------|
| n | number | 500000 | 2000000 | Number of iterations |

**Response**:
```json
{
  "duration": 45,
  "iterations": 500000,
  "opsMs": 11111.11,
  "result": "12345678"
}
```

#### WebSocket /ws-test

**Upgrade Requirement**: Requires `Upgrade: websocket` header

**Protocol**:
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

**Response**:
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
- [x] Domain (optional, can use `workers.dev` subdomain)
- [x] Node.js 18+ and npm (for Wrangler CLI)

### Option 1: Wrangler CLI (Recommended)

```bash
# Install Wrangler
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Clone the project
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# Deploy (note: core file is _workers.js)
wrangler deploy --main _workers.js

# Access your Worker
# https://your-worker-name.your-subdomain.workers.dev
```

### Option 2: Cloudflare Dashboard

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Navigate to **Workers & Pages** → **Create application**
3. Select **Create Worker**
4. Copy and paste the entire content of `_workers.js` into the editor
5. Click **Save and Deploy**
6. (Optional) Bind a custom domain in the **Triggers** tab

### Option 3: One-Click Deploy

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/BlueDriftHK/CF-workers-netdiag)

### Option 4: Git Deployment (Pages)

```bash
# Clone the repository
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git

# Enter directory
cd CF-workers-netdiag

# Deploy to Cloudflare Pages (requires GitHub connection)
# Or use Wrangler deployment
wrangler deploy --main _workers.js
```

### Custom Domain

Add to `wrangler.toml`:

```toml
routes = [
  { pattern = "diagnostics.your-domain.com", custom_domain = true }
]
```

Or bind a custom domain in the Cloudflare Dashboard Worker triggers page.

---

## Configuration Guide

### Configurable Parameters

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| Default language | `defaultLang` | `'zh-CN'` | Options: `'en'`, `'zh-TW'` |
| RTT interval | `setTimeout(testRtt, ...)` | `2000` ms | Monitoring frequency |
| Chart points | `MAX_RTT_POINTS` | `40` | Historical data points |
| Rate limit threshold | `maxRequests` | `60` | Requests per minute |
| Rate limit window | `windowMs` | `60000` ms | Time window in ms |
| Concurrency limit | `pLimit(concurrency)` | `4` | Maximum concurrent tasks |

### Rate Limiting Configuration

Edit the `isRateLimited()` call in `_workers.js`:

```javascript
// Stricter limit (30 requests/minute)
if (isRateLimited(clientIp, 30)) { ... }

// Looser limit (100 requests/minute)
if (isRateLimited(clientIp, 100)) { ... }

// Different time window (30 requests/10 seconds)
if (isRateLimited(clientIp, 30, 10000)) { ... }
```

### Parameter Limit Configuration

| Endpoint | Code Line | Parameter | Default Limit | Modifiable Range |
|----------|-----------|-----------|---------------|------------------|
| `/speedtest` | ~181 | `size` | 5 MB | ≤ 10 MB |
| `/cpu-test` | ~199 | `n` | 2,000,000 | ≤ 5,000,000 |
| `/concurrent-test` | ~289 | `count` | 16 | ≤ 32 |
| `/concurrent-test` | ~289 | `size` | 64 KB | ≤ 256 KB |
| `/stream-test` | ~342 | `size` | 10 MB | ≤ 25 MB |

### Security Headers Configuration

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

### KV Cache Configuration (Optional)

```toml
# wrangler.toml
kv_namespaces = [
  { binding = "CACHE_KV", id = "your-kv-namespace-id" }
]
```

---

## Security Features

### Rate Limiting Protection

- **Granularity**: IP level (based on `cf-connecting-ip` header)
- **Threshold**: 60 requests per minute
- **Over-limit Response**: `429 Too Many Requests`
- **Retry Header**: `Retry-After: 60`
- **Cleanup Mechanism**: On-demand random sampling cleanup (~1% probability)

### Security Response Headers

| Header | Value | Protection |
|--------|-------|-------------|
| Content-Security-Policy | Dynamic nonce + whitelist | XSS, data injection |
| Strict-Transport-Security | max-age=31536000; includeSubDomains; preload | HTTPS downgrade |
| X-Frame-Options | DENY | Clickjacking |
| X-Content-Type-Options | nosniff | MIME type sniffing |
| X-XSS-Protection | 1; mode=block | XSS attacks |
| Referrer-Policy | strict-origin-when-cross-origin | Information leakage |

### CSP Policy Details

```http
Content-Security-Policy: default-src 'self'; 
  script-src 'self' 'nonce-{random}' https://cdnjs.cloudflare.com https://fonts.googleapis.com; 
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; 
  font-src 'self' https://fonts.gstatic.com; 
  connect-src 'self' https://ipapi.co https://api4.ipify.org https://api6.ipify.org; 
  img-src 'self' data:;
```

### Parameter Limits

| Endpoint | Parameter | Limit | Protection Purpose |
|----------|-----------|-------|---------------------|
| `/speedtest` | size | ≤ 5MB | Prevent bandwidth exhaustion |
| `/cpu-test` | n | ≤ 2,000,000 | Prevent CPU resource exhaustion |
| `/concurrent-test` | count | ≤ 16 | Prevent connection exhaustion |
| `/concurrent-test` | size | ≤ 64KB | Prevent memory exhaustion |
| `/stream-test` | size | ≤ 10MB | Prevent bandwidth exhaustion |

### Concurrency Control

Built-in `pLimit(4)` concurrency limiter ensures no more than 4 tasks are processed simultaneously:

```javascript
const limit = pLimit(4);
const promises = [];
for (let i = 0; i < count; i++) {
  promises.push(limit(async () => {
    // Test logic
  }));
}
await Promise.all(promises);
```

### Data Privacy

| Data Type | Collected | Storage | Retention |
|-----------|-----------|---------|-----------|
| Client IP | ✅ Temporary | Memory Map | 60 seconds |
| Request timestamp | ✅ Temporary | Memory Map | 60 seconds |
| Geolocation | ✅ Temporary | Variable | Cleared after request |
| User data | ❌ Not collected | - | - |
| Cookies | ❌ Not collected | - | - |

---

## Changelog

### v3.5.0 (2026-06-11)

**Security Improvements**:
- ✨ **Rate Limiting Cleanup Optimization**: Changed from `setInterval` to on-demand random sampling (~1% probability)
- 🔒 **CSP Enhancement**: Dynamic nonce with new random value per page refresh
- 🐛 **Security Fix**: Fixed potential race condition with global scope async operations
- 💓 **WebSocket Security**: Enhanced heartbeat mechanism to prevent idle connection timeouts

**Performance Optimizations**:
- ⚡ Rate limiting cleanup no longer uses timers, reducing Worker resource usage
- ⚡ Memory cleanup is more efficient, preventing memory leaks

### v3.3.0 (2026-05-28)

**New Features**:
- ✨ Health check endpoint `/health`
- ✨ IP-level rate limiting protection (60 requests/minute)
- ✨ Complete security response headers (CSP, HSTS, X-Frame-Options)
- ✨ WebSocket 30-second heartbeat mechanism

**Optimizations**:
- ⚡ Concurrent test added 4-concurrency limiter `pLimit(4)`
- ⚡ Stream test uses microtasks instead of setTimeout
- ⚡ Static resource cache layering (24h/7d)
- ⚡ Parameter upper limit protection for all test endpoints

**Fixes**:
- 🐛 Fixed `event` variable scope issue
- 🐛 Fixed `event.waitUntil` undefined error
- 🐛 Fixed WebSocket timeout handling

### v3.2.0 (2026-05-20)

**New Features**:
- ✨ Aurora theme UI complete upgrade
- ✨ Real-time latency monitoring module occupies full row
- ✨ Min/max RTT statistics
- ✨ Quality metrics expanded (4-column layout)
- ✨ Real client IP geolocation query

**Optimizations**:
- ⚡ Responsive layout optimization
- ⚡ Card hover animation enhancement

### v3.1.0 (2026-05-15)

**New Features**:
- ✨ Complete multi-language support (Simplified/Traditional Chinese, English)
- ✨ Canvas real-time chart rendering
- ✨ Local storage language preference
- ✨ Security protocol detection enhancement (ECH, ALPN)

### v3.0.0 (2026-05-10)

**New Features**:
- ✨ Brand new blue theme UI
- ✨ Real-time RTT monitoring (automatic measurement every 2 seconds)
- ✨ Multi-tier bandwidth test (100KB/500KB/2MB)
- ✨ CPU performance test (intensive math operations)
- ✨ WebSocket bidirectional latency test
- ✨ Edge node geolocation display

**Architecture**:
- 🏗️ Complete rewrite as Cloudflare Worker architecture
- 🏗️ Integrated edge node geolocation
- 🏗️ Implemented streaming API

### v1.0.0 (2026-05-01)

- 🎉 Project initialization
- 📡 Basic IP address detection and region validation
- 🏗️ Cloudflare Worker basic runtime framework

---

## FAQ

### Q1: 404 error after deployment?

**A**: 
1. Ensure you're using `_workers.js` (with underscore prefix), not `index.html`
2. Check if Worker route configuration is correct
3. Verify deployment command: `wrangler deploy --main _workers.js`

### Q2: WebSocket connection fails?

**A**: 
1. Confirm Worker is deployed correctly
2. Check if firewall allows WebSocket connections
3. Check browser console for error messages
4. Ensure client sends correct `Upgrade: websocket` header

### Q3: How to lift rate limiting?

**A**: The rate limit period is 60 seconds. Wait 60 seconds and it will automatically reset. The response includes a `Retry-After: 60` header.

### Q4: Bandwidth test results are unstable?

**A**: 
1. Network conditions affect test results
2. Take multiple tests and average the results
3. Ensure no other high-bandwidth applications are running
4. Use 1MB+ test file size for better accuracy

### Q5: CPU test results vary significantly?

**A**: Cloudflare Workers share CPU resources, so results may fluctuate. Take multiple tests and average the results.

### Q6: How to modify rate limiting thresholds?

**A**: Edit the `isRateLimited()` call in `_workers.js`:

```javascript
// Change to 100 requests/minute
if (isRateLimited(clientIp, 100)) { ... }
```

### Q7: Is IPv6 supported?

**A**: Fully supported. The Worker automatically detects and displays both IPv4 and IPv6 addresses.

### Q8: How to customize UI theme colors?

**A**: Modify the CSS variables in the HTML template's `<style>` section:

```css
:root {
  --primary: #3b82f6;    /* Primary color */
  --cyan: #06b6d4;       /* Cyan accent */
  --purple: #8b5cf6;     /* Purple accent */
}
```

### Q9: What's the difference between static demo and production version?

**A**: 
| Feature | Demo (index.html) | Production (_workers.js) |
|---------|-------------------|--------------------------|
| Deployment | None (static file) | Cloudflare Worker |
| Data source | Simulated | Real measurements |
| RTT monitoring | Simulated latency | Real network latency |
| Geolocation | None | Edge node + ip-api |
| Rate limiting | None | 60 requests/minute |
| API endpoints | None | Complete API |

### Q10: How to view Worker logs?

**A**: 
```bash
# Real-time log viewing
wrangler tail

# Filter error requests
wrangler tail --filter "status:>=400"
```

---

## Troubleshooting

### View Worker Logs

```bash
# Real-time log viewing
wrangler tail

# Filter specific requests
wrangler tail --filter "status:>=400"

# JSON format output
wrangler tail --format json
```

### Common Error Codes

| Status Code | Meaning | Solution |
|-------------|---------|----------|
| 429 | Too Many Requests | Wait 60 seconds and retry |
| 404 | Not Found | Check URL path |
| 426 | Upgrade Required | WebSocket needs correct Upgrade header |
| 500 | Internal Server Error | Check Worker code |
| 503 | Service Unavailable | Cloudflare temporary issue, retry later |

### Debugging Commands

```bash
# Test rate limiting
for i in {1..70}; do curl -s -o /dev/null -w "%{http_code}\n" https://your-worker.dev/health; done

# Test parameter limits
curl "https://your-worker.dev/speedtest?size=99999999"

# Test CSP headers
curl -I https://your-worker.dev/ | grep -i "content-security-policy"
```

---

## Contributing Guide

### Contribution Process

```bash
# 1. Fork the project
# 2. Clone locally
git clone https://github.com/your-username/CF-workers-netdiag.git

# 3. Create feature branch
git checkout -b feature/amazing-feature

# 4. Commit changes
git add .
git commit -m '✨ Add amazing feature'

# 5. Push and create PR
git push origin feature/amazing-feature
```

### Commit Message Format

| Type | Icon | Description | Example |
|------|------|-------------|---------|
| feat | ✨ | New feature | `feat: add health check endpoint` |
| fix | 🐛 | Bug fix | `fix: websocket timeout issue` |
| docs | 📝 | Documentation | `docs: update API documentation` |
| style | 🎨 | Code style | `style: update card hover effect` |
| refactor | ♻️ | Code refactor | `refactor: extract common functions` |
| perf | ⚡ | Performance | `perf: optimize concurrent test` |
| test | ✅ | Testing | `test: add unit tests` |
| chore | 🔧 | Chores | `chore: update wrangler config` |
| security | 🔒 | Security | `security: add rate limiting` |

### Code Standards

- Use ES2020+ syntax
- 2-space indentation
- camelCase for variable names
- UPPER_SNAKE_CASE for constants
- Semicolons required
- Single quotes for strings
- Add necessary comments

### Development Environment Setup

```bash
# 1. Install Wrangler
npm install -g wrangler

# 2. Login to Cloudflare
wrangler login

# 3. Clone the project
git clone https://github.com/YOUR_USERNAME/CF-workers-netdiag.git
cd CF-workers-netdiag

# 4. Run locally
wrangler dev --main _workers.js

# 5. Visit http://localhost:8787
```

### Testing Requirements

- New features must pass local testing
- No impact on existing functionality
- WebSocket connection test passes
- Rate limiting mechanism works correctly

---

## License

This project is licensed under the **GNU General Public License v3.0**.

| Item | Permission |
|------|------------|
| Commercial Use | ✅ Allowed |
| Modification | ✅ Allowed |
| Distribution | ✅ Allowed |
| Source Code Disclosure | ✅ Required (after modification) |
| Copyright Notice Retention | ✅ Required |
| Patent Grant | ✅ Included |

For the full license text, see the [LICENSE](https://github.com/BlueDriftHK/CF-workers-netdiag/blob/main/LICENSE) file.

---

## Contact

| Channel | Link |
|---------|------|
| GitHub Issues | [Submit Issue](https://github.com/BlueDriftHK/CF-workers-netdiag/issues) |
| GitHub Discussions | [Discussion Forum](https://github.com/BlueDriftHK/CF-workers-netdiag/discussions) |
| Chinese Wiki | [Full Documentation](https://github.com/BlueDriftHK/CF-workers-netdiag/wiki) |
| English Wiki | [Full Documentation](https://github.com/BlueDriftHK/CF-workers-netdiag/wiki) |

---

<p align="center">
  <b>NetSight Pro</b><br>
  Professional Network Diagnostic Tool Deployed on Cloudflare Workers Edge Nodes<br>
  Real-time Monitoring · Multi-dimensional Testing · Sub-millisecond Response · Aurora Visual Design · Enterprise Security
</p>

<p align="center">
  <b>Made with ❤️ by <a href="https://github.com/BlueDriftHK">BlueDriftHK</a></b>
</p>

<p align="center">
  <b>GNU General Public License v3.0 · Open Source Freedom · Continuous Updates</b>
</p>