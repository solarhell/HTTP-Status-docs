# Chrome Web Store & Firefox AMO 权限使用说明文档（v2.0）

本文档说明 HTTP Status v2.0 扩展所需的最小权限集合及用途，用于 Chrome Web Store 与 Firefox Add-ons (AMO) 审核提交。

---

## 🔐 权限清单（v2.0 实际 Manifest）

```json
{
  "permissions": [
    "webRequest",
    "storage"
  ],
  "host_permissions": [
    "http://*/*",
    "https://*/*"
  ]
}
```

> 注：v2.0 **不申请** `tabs`、`cookies`、`scripting`、`history` 等额外权限，且**零 Content Script**（不向网页注入任何脚本或 DOM）。

---

## 📋 详细权限说明

### 1. `webRequest`（只读网络请求元数据监听）
- **用途**：监听主文档（`types: ["main_frame"]` 且严格过滤 `frameId === 0` 及非 `prerender`）的 `onBeforeRequest`、`onHeadersReceived`、`onResponseStarted`、`onBeforeRedirect`、`onCompleted` 与 `onErrorOccurred` 事件，提取状态码、重定向链、逐跳耗时（TTFB / Total）、响应头和服务器 IP，并更新工具栏状态徽章。
- **范围限制**：
  - ✅ 仅只读获取主文档响应元数据
  - ❌ 不读取请求/响应正文（Body）
  - ❌ 不修改或阻断任何网络请求
  - ❌ 默认 `Set-Cookie` 模式为 `hidden`（Chrome 下不挂载 `extraHeaders`，且入库前彻底过滤 `set-cookie`）；仅当用户在 Options 手动切换为 `redacted` 时按运行时特性检测启用，并在内存中原地仅保留安全属性与值长度，立即丢弃原始 Cookie 值。

### 2. `storage`（本地与会话存储）
- **`browser.storage.local`**：仅保存用户的扩展偏好设置（界面语言、浅色/深色主题、置顶诊断头、Cookie 模式、工具栏图标模式、会话历史上限、GeoIP 开关及自定义服务基地址）。
- **`browser.storage.session`**：仅在浏览器会话内存中保存按标签页隔离的状态数据（`tab:${tabId}`）、内存级会话历史（`session_history`，关闭浏览器自动清空，**无痕窗口严格排除**）与 1 小时 GeoIP 缓存（`geoip_cache`）。标签页关闭或替换时立即回收对应 `tab:${tabId}` 键。

### 3. `host_permissions`（`http://*/*`、`https://*/*`）
- **用途**：
  1. 允许 `webRequest` 在用户访问的任意 HTTP/HTTPS 网站上捕获主文档状态码与重定向链（开发者工具无法预先限定域名）。
  2. 允许在用户主动打开 Popup 或展开历史记录时，按需向用户配置的 GeoIP 服务端点（默认 `https://geoip.solarhell.com`，可在 Options 一键关闭或修改为自托管地址）发起仅包含**公网服务器 IP** 的懒加载查询。
- **范围限制**：
  - ✅ 所有私网/局域网/Loopback/CGNAT/Link-Local/IPv6 ULA 地址在本地拦截，绝不外发公网
  - ❌ 绝不发送访问的 URL、域名、Cookie 或网页内容
  - ❌ 不向任何网页注入脚本或修改 DOM

---

## 🎯 单一用途与数据合规声明

- **单一用途**：在浏览器工具栏和扩展面板中实时展示当前网页的 HTTP 状态码、重定向链、响应头及可选的公网服务器 IP 归属诊断信息。
- **零追踪 / 零广告**：不包含任何第三方分析 SDK、广告代码或远程执行代码。
- **MaxMind GeoLite2 归属声明**：This product includes GeoLite2 Data created by MaxMind, available from https://www.maxmind.com.

---

## 🆘 审核团队联系方式

- **隐私政策**：https://solarhell.github.io/HTTP-Status-docs/privacy-policy.html
- **反馈与审核沟通**：https://github.com/solarhell/HTTP-Status-docs/issues

**最后更新**：2026年12月31日  
**适用版本**：2.0.0
