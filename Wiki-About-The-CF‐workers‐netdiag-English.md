# NetSight Pro · Aurora Network Diagnostics

[![Cloudflare Worker](https://img.shields.io/badge/Cloudflare-Worker-F38020?logo=cloudflare)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-4.1--security-brightgreen)]()

> **NetSight Pro** is a full-featured network diagnostic tool deployed on Cloudflare Workers. It offers **20+ diagnostic capabilities** including real‑time RTT monitoring, bandwidth speed tests, CPU benchmarking, WebSocket latency, TTFB breakdown, WebRTC leak detection, multi‑node comparison, and more. It supports three languages (English, Simplified Chinese, Traditional Chinese) and both light/dark themes.


## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Feature Highlights](#-feature-highlights)
- [Technical Architecture](#-technical-architecture)
- [Quick Start](#-quick-start)
- [Detailed Deployment Guide](#-detailed-deployment-guide)
- [API Endpoint Documentation](#-api-endpoint-documentation)
- [Usage Guide](#-usage-guide)
- [Configuration & Customization](#-configuration--customization)
- [Security](#-security)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [FAQ](#-faq)


## 📖 Project Overview

### Description

NetSight Pro is a modern, single‑page application built specifically for the Cloudflare Workers environment. It provides a beautiful glass‑morphism interface that wraps complex network diagnostic capabilities into simple one‑click test buttons. It is ideal for developers, system administrators, and end‑users who need to quickly assess network quality, identify bottlenecks, and verify security configurations.

### Version Information

- **Current Version**: 4.1-security
- **License**: MIT
- **Last Updated**: August 2026


## ✨ Feature Highlights

| Category | Feature | Description |
|----------|---------|-------------|
| 📡 **Network Quality** | Real‑time RTT Monitoring | HEAD requests every 2s, trend chart, jitter & packet loss calculation |
| | Download/Upload Speed Test | Multi‑size downloads and uploads, average speed calculation |
| | Concurrent Download Test | Simulates 4/6/8 parallel requests |
| | Stream Throughput | Streaming large files (up to 10MB) to test sustained throughput |
| | TTFB Breakdown | DNS, TCP, TLS, Waiting, Download timings |
| 🔒 **Security & Protocols** | HTTP/2 / HTTP/3 Detection | Protocol version, ALPN information |
| | TLS Information | Version, cipher suite, ECH status |
| | Client Fingerprints | JA3 / JA4 fingerprints |
| | Bot Score | Cloudflare Bot Management score |
| 🌍 **IP & Location** | Dual‑stack IP Detection | Both IPv4 and IPv6 addresses |
| | Geolocation | Via ipapi.co (city, country, ISP) |
| | Distance Calculation | Straight‑line distance from client to Cloudflare edge |
| | IP Fraud Score | Scamalytics API – proxy/VPN/Tor/hosting detection |
| 💻 **Client Environment** | Hardware Info | Screen, CPU cores, timezone, language, platform |
| | WebRTC Leak Detection | Detects local/public IP leaks via WebRTC |
| | Streaming Service Connectivity | Netflix/Disney+/YouTube/ChatGPT reachability |
| 📊 **Comparison & History** | Multi‑node Comparison | Parallel latency tests against multiple Worker nodes |
| | Speed History | Stores last 5 records (requires KV) |
| | API Usage Stats | Endpoint call counts (requires KV) |
| 🎨 **User Interaction** | One‑click Report Copy | Generates plain‑text diagnostic report |
| | Theme Switching | Dark / Light / System auto |
| | Language Switching | English / 简体中文 / 繁體中文 |


## 🧱 Technical Architecture

### Backend (Cloudflare Worker)

| Component | Technology |
|-----------|------------|
| Runtime | Cloudflare Workers (V8 engine) |
| Language | JavaScript (ES2020) |
| Storage | Optional KV (`SPEED_HISTORY` / `CACHE_KV`) |
| API Style | RESTful (JSON / binary streams) |
| Concurrency Control | Custom `pLimit` function |
| Rate Limiting | In‑memory Map (per‑isolate), can be extended to KV/DO |
| Security Headers | HSTS, X‑Frame‑Options, CSP, CORS whitelist |

### Frontend (Native SPA)

| Component | Technology |
|-----------|------------|
| Framework | Pure vanilla JavaScript (no third‑party dependencies) |
| Charts | Canvas 2D – real‑time line chart |
| WebSocket | Native WebSocket API (`wss://`) |
| Responsive | CSS Grid + Flexbox |
| Storage | localStorage (language / theme preferences) |

### External Service Dependencies

| Service | Purpose |
|---------|---------|
| ipapi.co | Geolocation, ISP info |
| api4.ipify.org / api6.ipify.org | IPv4 / IPv6 detection |
| ipv4.icanhazip.com / ip4.seeip.org | IPv4 fallback |
| scamalytics.com | IP fraud scoring |
| Google Fonts (Inter) | Typography |
| Font Awesome 6 | Icon library |


## 🚀 Quick Start

### Prerequisites

| Requirement | Description | Mandatory |
|-------------|-------------|-----------|
| Cloudflare Account | To deploy Worker | ✅ Yes |
| Custom Domain (optional) | For branded access | ❌ No |
| Node.js 16+ | For Wrangler CLI | ❌ No (Dashboard works too) |

### One‑Minute Deployment

```bash
# 1. Install Wrangler CLI
npm install -g wrangler

# 2. Clone the repository
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag

# 3. Log in to Cloudflare
wrangler login

# 4. Create KV (optional but recommended)
wrangler kv:namespace create "SPEED_HISTORY"

# 5. Configure wrangler.toml (fill in KV ID and account ID)

# 6. Publish
wrangler publish
```

After deployment, visit `https://your-worker-name.your-subdomain.workers.dev` to start using it.


## 🛠️ Detailed Deployment Guide

### Method 1: Using Wrangler CLI (Recommended)

#### Step 1: Install Wrangler
```bash
npm install -g wrangler
```

#### Step 2: Clone the project
```bash
git clone https://github.com/BlueDriftHK/CF-workers-netdiag.git
cd CF-workers-netdiag
```

#### Step 3: Log in to Cloudflare
```bash
wrangler login
```
A browser window will open for Cloudflare authorization.

#### Step 4: Create KV Namespace (optional but recommended)
Used to store speed test history and usage statistics:
```bash
wrangler kv:namespace create "SPEED_HISTORY"
```
Example output:
```
🌀 Creating namespace with title "netsight-pro-SPEED_HISTORY"
✨ Success! Worker KV namespace created:
{ binding: "SPEED_HISTORY", id: "abc123def456" }
```

For static asset caching, you may also create:
```bash
wrangler kv:namespace create "CACHE_KV"
```

#### Step 5: Configure `wrangler.toml`
Create or edit `wrangler.toml` in the project root:

```toml
name = "netsight-pro"
type = "javascript"
account_id = "YOUR_ACCOUNT_ID"   # Get from Cloudflare Dashboard > Workers & Pages > Overview
workers_dev = true

# Bind SPEED_HISTORY KV
[[kv_namespaces]]
binding = "SPEED_HISTORY"
id = "abc123def456"

# Optional: bind CACHE_KV for static assets
# [[kv_namespaces]]
# binding = "CACHE_KV"
# id = "your-cache-kv-id"

# Environment variables (optional)
[vars]
ALLOWED_ORIGINS = "https://yourdomain.com,https://another.com"
```

#### Step 6: Publish the Worker
```bash
wrangler publish
```
After a few seconds, you will see a `.workers.dev` subdomain.

#### Step 7: (Optional) Add Custom Domain
In Cloudflare Dashboard → Workers & Pages → select your Worker → "Triggers" → "Custom domains" → add and configure DNS.

### Method 2: Using Cloudflare Dashboard
For users who prefer not to install Node.js:

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Click "Workers & Pages" → "Create Application" → "Create Worker"
3. Copy the entire `worker.js` code into the editor
4. In "Settings" → "Variables", add KV namespace bindings:
   - Variable name: `SPEED_HISTORY`
   - Value: select an existing KV namespace
5. Add `ALLOWED_ORIGINS` environment variable if needed
6. Click "Save and Deploy"

### Environment Variables & KV Bindings

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `ALLOWED_ORIGINS` | Env var | No | Comma‑separated list of allowed Origins for CORS. If empty, only same‑origin is allowed. |
| `SPEED_HISTORY` | KV binding | No | Stores speed history and usage stats. If not bound, those features gracefully degrade. |
| `CACHE_KV` | KV binding | No | Caches static assets (`/static/*`). Falls back to Cache API if not bound. |


## 📌 API Endpoint Documentation

### Common Notes
- **Response format**: JSON (except `/`, `/speedtest`, `/stream-test`, `/ws-test`)
- **Security headers**: All responses include HSTS, X‑Frame‑Options, CSP, etc.
- **CORS**: Supported (requires `ALLOWED_ORIGINS`)
- **Rate limiting**: 60 requests per IP per minute for non‑static paths

### Endpoint List

| Endpoint | Method | Parameters | Description | Response |
|----------|--------|------------|-------------|----------|
| `/` | GET | - | Main diagnostic page | `text/html` |
| `/health` | GET | - | Health check | `{ status, timestamp, version }` |
| `/speedtest` | GET | `size` (1~5MB) | Download speed test | `application/octet-stream` |
| `/upload-test` | POST | Binary body | Upload speed test (max 10MB) | `{ bytes, duration, speedMbps }` |
| `/cpu-test` | GET | `n` (1~500k) | CPU benchmark | `{ duration, iterations, opsMs, result }` |
| `/dns-proxy` | GET | `url` | DNS proxy test (whitelisted domains only) | `{ time, status }` |
| `/ws-test` | GET | - | WebSocket handshake | WebSocket connection |
| `/http2-test` | GET | - | HTTP/2/3, TLS detection | `{ http2, http3, protocol, tlsVersion, earlyHints, alpn }` |
| `/concurrent-test` | GET | `count` (1~16), `size` (1~64KB) | Concurrent download test | `[{ index, size, duration }]` |
| `/stream-test` | GET | `size` (1~10MB) | Streaming throughput | `application/octet-stream` |
| `/api/log-speed` | POST | `{ avgSpeed, results }` | Log speed test result to KV | `{ ok }` |
| `/api/speed-history` | GET | `limit` (1~20) | Query speed history | `[{ timestamp, avgSpeed, results, colo, asn }]` |
| `/api/usage-stats` | GET | - | Query usage statistics | `{ totalRequests, endpoints }` |
| `/api/ip-fraud` | GET | - | IP fraud score | `{ score, isProxy, isVpn, isTor, isHosting, riskLevel }` |
| `OPTIONS` | OPTIONS | - | CORS preflight | Empty body |

### Endpoint Details

#### `GET /speedtest`
Generates random bytes of specified size for download speed measurement.
- **Parameters**: `size` (integer, 1–5,242,880 bytes, default 102,400)
- **Restrictions**: Same‑origin only
- **Response**: `application/octet-stream`

#### `POST /upload-test`
Accepts request body and calculates upload speed.
- **Restrictions**: Max 10MB, same‑origin only
- **Response**:
```json
{
  "bytes": 262144,
  "duration": 123,
  "speedMbps": 17.05
}
```

#### `GET /cpu-test`
Performs CPU‑intensive math (`Math.sqrt(i) * Math.sin(i)`) to benchmark compute performance.
- **Parameters**: `n` (iterations, 1–500,000, default 500,000)
- **Rate limit**: 3 per minute per IP
- **Response**:
```json
{
  "duration": 45.2,
  "iterations": 500000,
  "opsMs": 11061.95,
  "result": "12345678"
}
```

#### `GET /dns-proxy`
Sends a HEAD request to the target domain and measures response time.
- **Parameters**: `url` (required, e.g., `https://cloudflare.com`)
- **Whitelist**: Only `cloudflare.com`, `google.com`, `github.com` and their subdomains are allowed
- **Response**: `{ time: 45, status: 200 }` or `{ time: 45, status: null, error: 'fetch failed' }`

#### `GET /ws-test`
Establishes a WebSocket connection for ping/pong latency measurement.
- **Behavior**:
  - Server sends ping every 30 seconds
  - Client must reply with pong, otherwise considered timeout
  - Max connection lifetime: 5 minutes
- **Restrictions**: Requires `Upgrade: websocket` header, same‑origin only

#### `GET /http2-test`
Reads `request.cf` to return protocol details.
- **Response**:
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
Launches multiple concurrent requests, each downloading random data and measuring duration.
- **Parameters**: `count` (1–16, default 4), `size` (1–65,536 bytes, default 1,024)
- **Internal concurrency**: Limited by `pLimit(4)`
- **Response**: `[{ index: 0, size: 1024, duration: 12 }, ...]`

#### `GET /stream-test`
Generates random data progressively via ReadableStream to simulate large file download.
- **Parameters**: `size` (1–10,485,760 bytes, default 1,048,576)
- **Response**: `application/octet-stream` with `Content-Length`

#### `POST /api/log-speed`
Stores a speed test record in KV (key: `speed:${timestamp}`), keeping only the most recent 5.
- **Request body**: `{ avgSpeed: number, results: [{ sizeKB, speed }] }`
- **Restrictions**: Max 10KB, same‑origin only

#### `GET /api/ip-fraud`
Queries Scamalytics API for IP risk data.
- **Response**:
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
- **On failure**: Returns 503


## 🖱️ Usage Guide

### Main Interface Layout

1. **Header**: Logo, theme toggle, language switcher
2. **Hero Card**: IPv4/IPv6 addresses, edge node, worker time, live status indicator
3. **RTT Monitoring Card**:
   - Four large numbers: Current RTT, Jitter, Min RTT, Max RTT
   - Dynamic line chart (Canvas)
   - Four quality metrics: Connection Quality, Network Stability, Sample Count, Packet Loss Rate
4. **Security & Protocol Card**: Data center indicator, risk level, ASN, protocol, TLS version, cipher suite, ECH, compression, HTTP/2 status, Bot score, JA3/JA4 fingerprints
5. **Location Cards** (two columns):
   - Left: Edge location (city/coordinates/ISP)
   - Right: Real IP location (with distance and fraud score table)
6. **Hardware Info Strip**: Screen, CPU cores, timezone, language, platform
7. **Diagnostic Tool Set**: 12 test buttons
8. **History & Statistics**: Speed history table, usage stats
9. **Footer**: RAY ID, client IP, copy report button

### Diagnostic Tools – Quick Reference

| Button | Test | Typical Output |
|--------|------|----------------|
| **Packet Loss** | 10 consecutive HEAD requests | Loss percentage (0% = no loss) |
| **Bandwidth** | Downloads 100KB, 500KB, 2MB sequentially | Speeds per size + average |
| **DNS** | Loads favicons from Cloudflare/Google/GitHub | Resolution times per domain (ms) |
| **CPU** | 500,000 math operations | ops/ms and total duration |
| **WebSocket** | 5 ping/pong exchanges over WebSocket | Average/min/max latency |
| **Concurrent** | 4/6/8 parallel requests | Average duration per concurrency level |
| **Stream** | Streams 128KB, 512KB, 2MB | Throughput per size (Mbps) |
| **Streaming Connectivity** | Loads favicons from Netflix/Disney+/YouTube/ChatGPT | ✅/❌ for each service |
| **Multi‑Node Compare** | Enter node URLs, parallel test | Latency comparison table |
| **WebRTC Leak** | Creates RTCPeerConnection, gathers ICE candidates | Local/Public IPs (if any) |
| **TTFB Analysis** | PerformanceObserver captures `/health` request phases | Bar chart: DNS/TCP/TLS/Wait/Download |
| **Upload Speed** | Uploads 256KB, 1MB, 2MB sequentially | Speeds per size + average |

### Generating a Diagnostic Report

Click the **"Copy Report"** button at the bottom. A plain‑text report is generated containing:
- Timestamp, edge node, client IP, RAY ID
- Current RTT, jitter, min/max RTT, quality/stability/loss rate
- Protocol, TLS version, cipher suite, ECH, compression, HTTP/2, Bot score
- Edge and client locations, ISP
- IP risk information (if loaded)

### Multi‑Node Comparison

1. Click **"Multi‑Node Compare"** – a modal appears.
2. Enter other Worker node URLs (one per line).
3. Click **"Start Test"**.
4. Results are displayed in a table comparing latencies and statuses.


## ⚙️ Configuration & Customization

### Modifying Internationalization (i18n) Text

Edit the `i18n` object in the frontend JavaScript:

```javascript
const i18n = {
  'en': {
    subtitle: 'Aurora Diagnostics · Real‑time Network Analysis',
    // ...
  },
  'zh-CN': {
    subtitle: '极光诊断 · 实时网络分析',
    // ...
  }
}
```

### Adjusting Theme Styles

Modify CSS variables in `:root` and `[data-theme="light"]`:

```css
:root {
  --bg-primary: #050510;
  --text-primary: #f0f0f5;
  --accent: #818cf8;
  /* ... */
}
```

### Adding a New Diagnostic Tool

1. Add a new button in the `.button-group` inside the HTML.
2. Write the test function in JavaScript (`async function runXxxTest()`).
3. Bind the button click event to that function.
4. Use `showResult()` to display the outcome.

### Extending Backend APIs

Add a new branch in the `handleRequest` main flow:

```javascript
if (url.pathname === '/your-endpoint') {
  // implement your logic
  // apply the same security measures (CORS, rate limiting, same‑origin check)
}
```

### Integrating Another Fraud Scoring Service

Modify the `getIpFraudScore` function to call your preferred API (e.g., IPQS, MaxMind):

```javascript
async function getIpFraudScore(ip) {
  const url = `https://your-api.com/ip/${ip}`;
  // ...
}
```


## 🔒 Security

### Implemented Security Measures

#### 1. Request Origin Restrictions
- **Same‑Origin Navigation Check**: All sensitive endpoints use `isSameOriginNavigation` to prevent CSRF.
- **CORS Whitelist**: Controlled by `ALLOWED_ORIGINS` environment variable.

#### 2. Input Validation
- All numeric parameters are clamped with `clampInt` and `safeNumber` to prevent overflow/resource exhaustion.
- URL parameters enforce protocol (http/https) and domain whitelist.
- Request body size limits (10MB for upload, 10KB for log).
- `escapeForJS` and `escapeHTML` sanitize output to prevent XSS.

#### 3. Rate Limiting
- General: 60 requests per IP per minute.
- CPU test: 3 requests per IP per minute.
- Cleanup runs periodically to prevent memory leaks.

#### 4. Security Headers
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

#### 5. Content Security Policy (CSP)
```
default-src 'self';
script-src 'self' 'nonce-<random>' https://cdnjs.cloudflare.com https://fonts.googleapis.com;
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdnjs.cloudflare.com;
font-src 'self' https://fonts.gstatic.com https://cdnjs.cloudflare.com;
connect-src 'self' https://ipapi.co https://api4.ipify.org ...;
```

#### 6. External API Timeouts
All external fetches use `AbortController` with timeouts (4‑5s) to avoid hanging.

### Security Recommendations

- **Always set `ALLOWED_ORIGINS` in production** to restrict access.
- **Keep your Worker updated** to the latest version for security patches.
- **Monitor Worker logs** for unusual high‑frequency requests.
- **Protect KV data**: ensure the KV namespace is only accessible by this Worker.


## 🔧 Troubleshooting

### Page is blank or fails to load
1. Check Worker logs: Cloudflare Dashboard → Workers → select Worker → "Logs".
2. Look for JavaScript errors.
3. Verify that the entire code was copied without syntax errors.

### Speed history shows "No records"
1. Confirm `SPEED_HISTORY` KV is correctly bound.
2. Check that the binding name matches exactly (case‑sensitive) in `wrangler.toml` or Dashboard.
3. After first speed test, wait a moment and refresh.

### WebSocket test fails
1. Verify browser supports WebSocket.
2. Check that the Worker responds to upgrade requests.
3. Try incognito mode to rule out extensions.
4. Corporate networks may block WebSocket connections.

### IP fraud score shows "Unavailable"
1. Test directly: visit `https://scamalytics.com/api/ip/YOUR_IP` in browser.
2. Ensure your Worker can reach external APIs.
3. Consider using an alternative fraud scoring service.

### Theme switching not working
1. Ensure localStorage is not disabled.
2. Check that the `data-theme` attribute is correctly set.
3. Clear cache and reload.

### Rate limiting triggered (429)
1. Check for automated scripts or abnormally high traffic.
2. Consider adjusting the `maxRequests` parameter.
3. Legitimate users should wait 60 seconds before retrying.


## 🤝 Contributing

We welcome all forms of contributions. Please read the full [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Ways to Contribute
- **Report Bugs**: via [GitHub Issues](https://github.com/BlueDriftHK/CF-workers-netdiag/issues)
- **Suggest Features**: use the Feature Request label
- **Submit Code**: Fork → feature branch → Pull Request

### Code Standards
- JavaScript: ES2020, 2‑space indent, single quotes, no semicolons.
- HTML/CSS: semantic tags, kebab‑case class names, CSS variables in `:root`.
- i18n: all user‑visible text must go into the `i18n` object with all three languages.

### Commit Message Convention
Follow [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(<scope>): <short description>

[optional body]
```
Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`

### PR Review Criteria
- Must pass security checks.
- New features must include UI or API documentation.
- i18n texts must be added for all three languages.
- Must not break backward compatibility.


## ❓ FAQ

**Q: What is the relationship between NetSight Pro and Master M3U8 Terminal Pro?**
A: NetSight Pro is a standalone network diagnostics module that was originally part of Master M3U8 Terminal Pro. It has been extracted and enhanced as an independent tool.

**Q: What if I exceed the daily Worker request limit?**
A: The free Cloudflare Workers plan offers 100,000 requests per day, which is sufficient for personal use. Upgrade to a paid plan if you need more.

**Q: Can I restrict access to only myself?**
A: Yes. Set `ALLOWED_ORIGINS` to your own domain, or implement an IP whitelist by checking the `cf-connecting-ip` header.

**Q: How do I update to the latest version?**
A: Pull the latest code from the repository and redeploy. With Wrangler, simply run `wrangler publish` again.

**Q: Can I save the report as a file?**
A: After copying the report, paste it into any text editor and save as `.md` or `.txt`.

**Q: Does KV data expire?**
A: Yes. Speed history has a 7‑day TTL, usage stats have a 30‑day TTL. Old entries are automatically purged.

**Q: What happens if I don't bind SPEED_HISTORY KV?**
A: The history and usage stats features gracefully degrade – they will show "No records" or "Waiting for first request". All other functions remain fully operational.

---

**NetSight Pro – Making network diagnostics as brilliant and efficient as the aurora.** 🌌