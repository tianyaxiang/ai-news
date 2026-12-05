---
title: "No Browser Needed: I Turned My Masterless Laravel 12 B2B OSS Into an Official MCP Server"
originalUrl: "https://dev.to/meshuoffice/no-browser-needed-i-turned-my-masterless-laravel-12-b2b-oss-into-an-official-mcp-server-50pi"
date: "2026-12-05T02:49:25.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# No Browser Needed: I Turned My Masterless Laravel 12 B2B OSS Into an Official MCP Server

### Introduction: A Casual Chat With My Coding AI Turned Into a Production MCP Server in 3 Hours
In my previous DEV article, I turned my AI employee alisa — running on a vintage 2010 Celeron laptop with OpenClaw and Gemini Flash Lite — into a white-hat Red Teamer to pentest my open-source Laravel 12 B2B ordering platform, MESHu. Before that, whenever I wanted alisa to check quotes or simulate real B2B orders, she had to write custom Python scripts to log in, extract CSRF tokens, and parse HTML forms. It worked, but it was fragile: any UI tweak could break it, and no other company's AI agent could reuse it.

### 简介：与我的编程 AI 的一次随性闲聊，在 3 小时内演变成了生产环境的 MCP 服务器
在我之前的 DEV 文章中，我将我的 AI 员工 alisa（运行在一台 2010 年的老式赛扬笔记本电脑上，使用 OpenClaw 和 Gemini Flash Lite）变成了一名白帽红队测试员，对我的开源 Laravel 12 B2B 订购平台 MESHu 进行渗透测试。在此之前，每当我想让 alisa 检查报价或模拟真实的 B2B 订单时，她都必须编写自定义的 Python 脚本来登录、提取 CSRF 令牌并解析 HTML 表单。这种方法虽然可行，但非常脆弱：任何 UI 的微调都可能导致其失效，而且其他公司的 AI 代理也无法复用它。

Then, during a casual chat with my development AI assistant (Antigravity), I threw out a simple question: Me: "Could we build anything useful in MESHu using MCP (Model Context Protocol)?" AI: "It's an incredible match! Because MESHu is **masterless (free-text)* and built on a mirrored shared ledger, it fits AI agents + MCP far better than traditional B2B ERPs that choke on rigid product-code lookups."* As we talked through it, it genuinely felt as if MESHu's network architecture had been designed for MCP from day one.

随后，在与我的开发 AI 助手（Antigravity）的一次随性闲聊中，我提出了一个简单的问题：我：“我们能利用 MCP（模型上下文协议）在 MESHu 中构建一些有用的东西吗？”AI：“这简直是绝配！因为 MESHu 是**无主（自由文本）**的，并且建立在镜像共享账本之上，它比那些在僵化的产品代码查询中举步维艰的传统 B2B ERP 更适合 AI 代理 + MCP。”当我们深入探讨时，我真切地感觉到 MESHu 的网络架构仿佛从第一天起就是为 MCP 而设计的。

I said "Let's build it!" — and within a few hours, using Laravel's first-party laravel/mcp package and laravel/sanctum, MESHu became an official Read-Only MCP server live in production at https://meshu.org/mcp, tested end-to-end by alisa on her 15-year-old Celeron laptop. Now, users don't even have to open MESHu in a browser. They can simply ask Claude, ChatGPT, Gemini, or their own local AI agent: "Did any customer send a new quote request today?" "How much did we quote for Precision Industrial Part Type-A last time?" And MESHu answers directly over MCP — with zero AI vendor lock-in and zero AI API cost on the platform side.

我说：“动手吧！”——在短短几个小时内，利用 Laravel 官方的 laravel/mcp 包和 laravel/sanctum，MESHu 成为了一台正式的只读 MCP 服务器，并在 https://meshu.org/mcp 上线运行，由 alisa 在她那台 15 年前的赛扬笔记本电脑上进行了端到端测试。现在，用户甚至不需要在浏览器中打开 MESHu。他们只需询问 Claude、ChatGPT、Gemini 或他们自己的本地 AI 代理：“今天有客户发送新的报价请求吗？”“我们上次对精密工业零件 A 型的报价是多少？”MESHu 就会直接通过 MCP 回答——无需绑定任何 AI 供应商，平台侧也无需支付任何 AI API 费用。

### Why Make the B2B App an MCP Server (Instead of Embedding an AI Chat)?
There are two ways to add AI to a SaaS or OSS platform: Embed an AI chat inside the web UI (App calls LLM APIs) — Forces the platform operator (or self-hoster) to manage LLM API keys, pay token bills, and chase fast-moving models. Expose the app as a neutral MCP Server (Bring Your Own AI) — Every company connects whichever AI they already pay for or self-host (Claude, ChatGPT, Cursor, or a local LLM on a 15-year-old laptop). For a free, open-source (AGPLv3) B2B ordering protocol, option 2 fits like a glove.

### 为什么要将 B2B 应用做成 MCP 服务器（而不是嵌入 AI 聊天）？
向 SaaS 或 OSS 平台添加 AI 有两种方式：在 Web UI 中嵌入 AI 聊天（应用调用 LLM API）——这迫使平台运营商（或自托管用户）管理 LLM API 密钥、支付 Token 费用并追赶快速迭代的模型。将应用暴露为中立的 MCP 服务器（自带 AI）——每家公司都可以连接他们已经付费或自托管的任何 AI（Claude、ChatGPT、Cursor 或运行在 15 年前笔记本电脑上的本地 LLM）。对于一个免费的开源（AGPLv3）B2B 订购协议来说，选项 2 再合适不过了。

Even better, MESHu's core architecture turned out to be unexpectedly AI-native: Masterless (free-text) line items: Traditional B2B ERPs choke AI agents with strict SKU/product-code lookups. Masterless data is naturally searchable by LLMs. Mirrored shared ledger: Buyer and seller share the exact same source of truth. 3-layer zero-trust scoping: Company + assigned-partner permissions map cleanly onto Sanctum Bearer tokens.

更棒的是，MESHu 的核心架构出人意料地具有 AI 原生特性：无主（自由文本）行项目：传统的 B2B ERP 会因严格的 SKU/产品代码查询而阻碍 AI 代理。无主数据天然适合 LLM 进行搜索。镜像共享账本：买卖双方共享完全相同的单一事实来源。三层零信任范围界定：公司 + 指定合作伙伴权限可以清晰地映射到 Sanctum Bearer 令牌上。

### Architecture: Phase 1 (Read-Only MCP + 3-Layer Zero-Trust)
Giving an AI write access to place real B2B purchase orders on day one is reckless. So Phase 1 is strictly Read-Only, with every tool marked with #[IsReadOnly].

### 架构：第一阶段（只读 MCP + 三层零信任）
在第一天就赋予 AI 下达真实 B2B 采购订单的写入权限是鲁莽的。因此，第一阶段严格限制为只读，每个工具都标记为 #[IsReadOnly]。

1. Installing laravel/mcp & laravel/sanctum
`docker compose exec app composer require laravel/mcp laravel/sanctum`
`docker compose exec app php artisan vendor:publish --tag=ai-routes`
`docker compose exec app php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"`
`docker compose exec app php artisan migrate`

1. 安装 laravel/mcp 和 laravel/sanctum
`docker compose exec app composer require laravel/mcp laravel/sanctum`
`docker compose exec app php artisan vendor:publish --tag=ai-routes`
`docker compose exec app php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"`
`docker compose exec app php artisan migrate`

2. Exposing /mcp Behind auth:sanctum (routes/ai.php)
```php
<?php
use App\Mcp\Servers\MeshuServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp', MeshuServer::class)->middleware(['auth:sanctum']);
```
Any unauthenticated POST to /mcp is immediately rejected with 401 Unauthorized.

2. 在 auth:sanctum 保护下暴露 /mcp (routes/ai.php)
```php
<?php
use App\Mcp\Servers\MeshuServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp', MeshuServer::class)->middleware(['auth:sanctum']);
```
任何未经身份验证的 POST 请求到 /mcp 都会立即被拒绝，并返回 401 Unauthorized。

3. Enforcing 3-Layer Zero-Trust Across All Tools (McpAccessScope)
Every MCP tool calls a single shared scope resolver (App\Mcp\Support\McpAccessScope) so an AI token can never see more than the human user who issued it.

3. 在所有工具中强制执行三层零信任 (McpAccessScope)
每个 MCP 工具都调用一个单一的共享范围解析器 (App\Mcp\Support\McpAccessScope)，因此 AI 令牌永远无法看到超出其颁发者（人类用户）权限范围的内容。

4. The 3 Read-Only MCP Tools
*   list_linked_companies: Lists approved buyer/seller partner companies within the user's permission scope.
*   list_pending_transactions: Retrieves open quote requests, replied quotes, and pending orders.
*   search_past_quotes: Searches historical item names, specs, quantities, and unit prices across past transactions.

4. 三个只读 MCP 工具
*   list_linked_companies：列出用户权限范围内的已批准买方/卖方合作伙伴公司。
*   list_pending_transactions：检索未结报价请求、已回复报价和待处理订单。
*   search_past_quotes：在过往交易中搜索历史项目名称、规格、数量和单价。

### Real-World Multi-Tenant Details That Mattered
While building and testing on both staging and production, a few real-world details stood out: Self-Service Token UI in /profile (with IDOR Protection). Users can generate (shown once) and revoke up to 10 mcp:read tokens right from their profile page, complete with last_used_at tracking. Revocation is strictly scoped to $user->tokens()->where('id', $tokenId)->delete() — verified by an automated IDOR attack test.

### 重要的现实多租户细节
在暂存环境和生产环境进行构建和测试时，一些现实细节显得尤为重要：/profile 中的自助令牌 UI（带有 IDOR 保护）。用户可以直接从他们的个人资料页面生成（仅显示一次）并撤销最多 10 个 mcp:read 令牌，并附带 last_used_at 跟踪。撤销操作严格限制在 $user->tokens()->where('id', $tokenId)->delete() 范围内——并通过自动化的 IDOR 攻击测试进行了验证。

Multi-Tenant CLI Safety (url_code + email): Because the same email can exist across different tenant companies in MESHu, the CLI issuer requires both url_code and email: `php artisan meshu:mcp-token <url_code> <email> --name=alisa-mcp`.

多租户 CLI 安全性 (url_code + email)：由于同一个电子邮件地址可能存在于 MESHu 的不同租户公司中，CLI 颁发者同时需要 url_code 和 email：`php artisan meshu:mcp-token <url_code> <email> --name=alisa-mcp`。

LAN HTTP Clipboard Fallback for Self-Hosters: Many SMBs self-host OSS tools on internal HTTP LANs where navigator.clipboard is disabled by browsers. Adding an automatic document.execCommand('copy') fallback fixed one-click token copying on non-HTTPS LAN setups.

针对自托管用户的局域网 HTTP 剪贴板回退：许多中小企业在内部 HTTP 局域网中自托管 OSS 工具，而浏览器在这些环境下禁用了 navigator.clipboard。添加自动的 document.execCommand('copy') 回退功能，解决了在非 HTTPS 局域网设置中一键复制令牌的问题。