---
title: "Hardening an Outbound URL Fetcher on Cloudflare Workers Against SSRF Redirects and Memory DoS"
originalUrl: "https://dev.to/sergiug19/hardening-an-outbound-url-fetcher-on-cloudflare-workers-against-ssrf-redirects-and-memory-dos-187g"
date: "2026-12-09T05:47:41.000Z"
excerpt: false
---

### Hardening an Outbound URL Fetcher on Cloudflare Workers Against SSRF Redirects and Memory DoS

当运行在 Cloudflare Workers 上的 Next.js 应用程序暴露一个用于获取用户提供 URL 的 API 路由（例如用于 SEO 审计、Webhook 测试、链接预览或 XML 站点地图验证）时，仅针对 localhost 或 127.0.0.1 进行基本的域名检查通常是不够的。

Most tools on ToolsMetrics run 100% client-side in the browser with zero server round-trips. Our XML Sitemap Generator, Validator & URL Extractor is one of the few places where an edge route (/api/sitemap-probe) is required so the browser can fetch remote sitemaps and probe HTTP status codes without hitting CORS restrictions.

在最近对该路由的安全审计中，我们发现了四种在边缘获取器中经常出现的细微故障模式：

**1. Closing the 302 Redirect SSRF Bypass**
If you leave redirect behavior at its default (`redirect: 'follow'`), calling `validateSafeExternalUrl(targetUrl)` once before `fetch()` is completely bypassed. An attacker can submit a public URL that passes your initial blocklist and immediately returns 302 Found pointing to `http://169.254.169.254/latest/meta-data/` or an internal RFC 1918 address.

**修复方案：** 始终使用 `redirect: 'manual'`，限制重定向跳转次数，根据当前 URL 解析相对 Location 头部，并在每次跳转前重新运行 SSRF 防护。

```typescript
export async function safeFetchWithRedirects(
  initialUrl: URL,
  init: RequestInit,
  maxRedirects = 3
): Promise<{ response: Response; finalUrl: URL }> {
  let currentUrl = initialUrl;
  for (let hop = 0; hop <= maxRedirects; hop++) {
    const response = await fetch(currentUrl.toString(), {
      ...init,
      redirect: 'manual',
    });
    if (response.status >= 300 && response.status < 400) {
      const location = response.headers.get('location');
      if (!location) return { response, finalUrl: currentUrl };
      if (hop === maxRedirects) {
        throw new Error(`Too many redirects (max ${maxRedirects})`);
      }
      const nextResolved = new URL(location, currentUrl).toString();
      const check = validateSafeExternalUrl(nextResolved);
      if (!check.ok) {
        await response.body?.cancel().catch(() => {});
        throw new Error(`Blocked redirect target: ${check.reason}`);
      }
      await response.body?.cancel().catch(() => {});
      currentUrl = check.url;
      continue;
    }
    return { response, finalUrl: currentUrl };
  }
  throw new Error('Redirect limit exceeded');
}
```

请注意每次中间跳转时的 `response.body?.cancel()` —— 在 Cloudflare Workers 上，如果不消耗重定向响应流，会占用并发子请求槽位。

**2. Blocking IPv6 and Non-Canonical IPv4 Encodings**
Many blocklists check 127.0.0.1, 10.*, 192.168.*, and 172.16-31.* — and forget:
*   **IPv6 private and mapped ranges:** `[::1]`, `[::]`, Unique Local (`fc00::/7`), Link-Local (`fe80::/10`), and IPv4-mapped IPv6 (`[::ffff:127.0.0.1]`, `[::ffff:7f00:1]`).
*   **Non-canonical IPv4 literals:** decimal integers (`2130706433`), hex (`0x7f000001`), octal (`0177.0.0.1`), and shorthand (`127.1`).
*   **CGNAT & metadata ranges:** `100.64.0.0/10`, `169.254.0.0/16`, internal suffixes (`.local`, `.internal`, `.home.arpa`), and embedded credentials (`https://user:pass@host`).

通过拒绝非 HTTP 协议、URL 凭据、非规范 IP 字面量以及私有 IPv4/IPv6 范围，可以在纯 TypeScript 中零依赖地关闭这一整类绕过漏洞。

**3. Preventing Isolate Memory DoS via Streaming Byte Caps**
Cloudflare Workers isolates have a hard 128 MB memory limit. Checking response size after `await res.text()` lets a malicious chunked response crash your isolate before the check ever runs.

**修复方案：** 预先拒绝过大的 Content-Length，并使用 `response.body.getReader()` 进行流式读取，当累计字节数超过上限时立即取消流。

```typescript
export async function readTextWithByteLimit(
  response: Response,
  maxBytes: number
): Promise<{ text: string; byteSize: number }> {
  const declaredLength = Number(response.headers.get('content-length'));
  if (Number.isFinite(declaredLength) && declaredLength > maxBytes) {
    await response.body?.cancel().catch(() => {});
    throw new ResponseTooLargeError(maxBytes);
  }
  if (!response.body) return { text: '', byteSize: 0 };
  const reader = response.body.getReader();
  const decoder = new TextDecoder('utf-8');
  let byteSize = 0;
  const chunks: string[] = [];
  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      if (value) {
        byteSize += value.byteLength;
        if (byteSize > maxBytes) {
          await reader.cancel().catch(() => {});
          throw new ResponseTooLargeError(maxBytes);
        }
        chunks.push(decoder.decode(value, { stream: true }));
      }
    }
    chunks.push(decoder.decode());
    return { text: chunks.join(''), byteSize };
  } finally {
    reader.releaseLock();
  }
}
```

**4. Same-Origin Verification + Layered Rate Limiting**
最后，根据您自己的主机检查 Origin / Referer 以阻止跨源代理滥用，并将轻量级的基于 IP 的滑动窗口 Map (`cf-connecting-ip`) 与边缘的 Cloudflare WAF 速率限制规则相结合。

We extracted the pure TypeScript sitemap audit and auto-repair engine as open source (xml-sitemap-audit on npm), and you can test the hardened edge route live in the ToolsMetrics XML Sitemap Suite. Originally published on the ToolsMetrics Engineering Blog.