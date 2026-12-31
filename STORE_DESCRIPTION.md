# Chrome Web Store & Firefox AMO 商店描述（v2.0）

## 📝 中文版本（简体中文）

### 简短描述（最多 132 字符）
```
在工具栏实时查看 HTTP 状态码、完整重定向链、逐跳耗时、响应头与懒加载 GeoIP，隐私优先且支持一键复制给 AI Agent。
```

### 详细描述

```
HTTP Status v2.0 — 面向开发者与 AI 时代的轻量化 HTTP 状态诊断扩展

🎯 核心能力

• 工具栏高清状态码徽章（16px / 32px HiDPI）
实时展示当前页面最终 HTTP 状态码（2xx 绿 / 3xx 琥珀 / 4xx-5xx 红 / ERR 异常），发生重定向时右上角叠加简洁角标提示（可在设置中切换为首跳状态码）。

• 完整重定向链与精准逐跳耗时
追踪每一跳重定向（301 / 302 / 303 / 307 / 308），记录 TTFB 与总耗时、fromCache 缓存命中与网络错误终态（如 ERR_TOO_MANY_REDIRECTS），并基于 Non-Authoritative-Reason 精准区分服务端 307/308 与浏览器内部 HSTS 307。

• 响应头筛选、置顶与一键「复制给 Agent」
支持大小写不敏感的响应头实时搜索，置顶常用 CDN/缓存/链路排障头（cache-control、cf-cache-status、cf-ray、x-request-id、server、strict-transport-security 等）；支持一键复制已脱敏的 Markdown / JSON 诊断包（自动检测重定向循环、协议降级、缺 HSTS、缓存未命中等异常）与单跳脱敏 curl 复现命令。

• 懒加载服务器 GeoIP 归属联动（可选）
仅在您主动打开弹窗或展开历史记录时，对公网服务器 IP 按需查询归属地与 ASN（默认对接 https://geoip.solarhell.com，支持 1 小时会话级缓存与自托管地址，也可在设置中一键完全关闭）。所有私网/局域网、Loopback、CGNAT、Link-Local 与 IPv6 ULA 地址均在客户端本地拦截标注，绝不发往公网。

• 会话级历史记录（仅存内存）与导出
独立会话历史页支持按 URL、状态码、错误与仅看重定向筛选，支持 JSON / JSONL 导出与 URL 参数直达。所有历史仅保存在 browser.storage.session 内存中，关闭浏览器自动清空，且无痕/隐私窗口始终排除。

• 隐私优先的 Set-Cookie 双模式
默认「隐藏模式」不挂载 extraHeaders 且彻底过滤 Set-Cookie；可选「脱敏属性模式」仅在内存中提取 HttpOnly / Secure / SameSite / Domain / Path / Max-Age 与值长度，立即丢弃明文，RFC 6265 无名 Cookie 自动掩码为 (unnamed)。

• 中英双语与深色模式
完整支持简体中文与 English 界面切换，以及浅色 / 深色 / 跟随系统主题（全页面符合 WCAG AA 对比度）。

🔒 隐私承诺
• 零 Content Script：绝不向任何网页注入脚本或修改 DOM
• 零持久历史：不落盘浏览历史，无痕标签页严格排除
• 零 Cookie 明文存储：任何存储、导出与诊断拷贝均不含原始 Cookie 值
• 完整隐私政策：https://solarhell.github.io/HTTP-Status-docs/privacy-policy.html

📌 数据归属声明
本产品包含由 MaxMind 创建的 GeoLite2 数据，可从 https://www.maxmind.com 获取。

🆘 反馈与支持
https://github.com/solarhell/HTTP-Status-docs/issues
```

---

## 📝 English Version

### Short Description (Max 132 characters)
```
Inspect HTTP status codes, redirect chains, timings, headers & lazy GeoIP in your toolbar. Privacy-first & AI Agent-friendly.
```

### Detailed Description

```
HTTP Status v2.0 — Privacy-First HTTP Status, Redirect Chain & Header Inspector

🎯 Core Features

• Crisp 16px / 32px HiDPI Toolbar Status Badge
Displays the final HTTP status code (2xx green, 3xx amber, 4xx/5xx red, ERR on network failure) with a subtle redirect indicator dot—configurable to show final or first hop status.

• Full Redirect Chain & Accurate Per-Hop Timings
Tracks every redirect hop (301/302/303/307/308), TTFB and total duration, fromCache hits, and network errors (such as ERR_TOO_MANY_REDIRECTS), accurately distinguishing real server 307/308 responses from browser-internal HSTS redirects via Non-Authoritative-Reason.

• Fast Header Search, Pinned Diagnostics & Copy for Agent
Case-insensitive header filtering with configurable pinned diagnostic headers (cache-control, cf-cache-status, cf-ray, x-request-id, via, alt-svc, server, strict-transport-security, etc.). One-click Copy for Agent exports a sanitized Markdown or JSON diagnostic bundle (with automatic anomaly detection and optional all-headers toggle) plus sanitized per-hop curl reproduction commands.

• Optional Lazy-Loaded Server GeoIP (geoip.solarhell.com)
Triggered strictly on demand when opening the Popup or expanding a Session History entry—never in the background. Only public server IP literals are sent (never URLs, domains, headers, or cookies). All private/LAN (RFC 1918), Loopback, CGNAT, Link-Local, and IPv6 ULA addresses are intercepted locally and never leave your browser. Includes 1-hour session caching, one-click opt-out, and custom self-hosted endpoint support.

• Memory-Only Session History & Export
Standalone Session History page with URL, status class, error, and redirect filtering, URL query deep-links, and JSON/JSONL export. Stored strictly in browser.storage.session (cleared on browser close), with Incognito/Private windows always excluded.

• Two-Mode Set-Cookie Privacy Policy
Hidden by default (never attaches Chrome extraHeaders and strips all Set-Cookie headers). Optional Redacted (Attributes Only) mode parses security attributes and value length in place while immediately discarding raw cookie values, masking RFC 6265 unnamed cookies as (unnamed).

• Bilingual (English & 简体中文) & Light / Dark Theme
Full WCAG AA-compliant Light, Dark, and System themes with automatic or manual language selection.

🔒 Privacy Guarantees
• Zero Content Scripts — never injects scripts or modifies any webpage
• No Persistent History — session memory only, Incognito excluded
• Zero Raw Cookie Persistence — raw Set-Cookie values are never stored or exported
• Privacy Policy: https://solarhell.github.io/HTTP-Status-docs/privacy-policy.html

📌 Attribution
This product includes GeoLite2 Data created by MaxMind, available from https://www.maxmind.com.

🆘 Support & Feedback
https://github.com/solarhell/HTTP-Status-docs/issues
```

---

## 📊 商店信息速查

- **分类**：Developer Tools
- **语言**：English、中文（简体）
- **隐私政策 URL**：`https://solarhell.github.io/HTTP-Status-docs/privacy-policy.html`
- **推荐截图（1280×800 PNG）**：见 `screenshots/` 目录
  1. `screenshots/01-popup-redirect-chain-en.png`
  2. `screenshots/02-popup-dark-zh.png`
  3. `screenshots/03-session-history.png`
  4. `screenshots/04-options-center.png`
