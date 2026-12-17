---
title: "FortiWeb Authentication Bypass: Configuration Retrieval and Internal App Login Confirmed in a Honeypot"
originalUrl: "https://dev.to/anoymask/fortiweb-authentication-bypass-configuration-retrieval-and-internal-app-login-confirmed-in-a-4le6"
date: "2026-12-17T01:45:55.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### 1. Basic Information
Article Name: Recently Patched FortiWeb Vulnerability Comes Under Attack
Source: SecurityWeek
Published Date: 2026-12-16
Original: SecurityWeek
Related Sources: FortiWeb CVE-2026-142383 Exploited in the Wild (Lava), CVE-2026-142383 CNA record (Fortinet), CISA Known Exploited Vulnerabilities Catalog
Related Product: Fortinet FortiWeb
Related CVE: CVE-2026-142383
Related Malware / Threat Group: Not specified
Response Priority (Author's Assessment): critical — Assumes that the administration GUI of vulnerable FortiWeb versions is reachable from the network, allowing unauthorized administrative operations without authentication. Connection credentials and TLS private keys contained in the configuration may be leaked, allowing third parties to access other services even after updating the device.

### 1. 基本信息
文章名称：近期修复的 FortiWeb 漏洞遭到攻击
来源：SecurityWeek
发布日期：2026-12-16
原文：SecurityWeek
相关来源：FortiWeb CVE-2026-142383 在野外被利用 (Lava)、CVE-2026-142383 CNA 记录 (Fortinet)、CISA 已知被利用漏洞目录
相关产品：Fortinet FortiWeb
相关 CVE：CVE-2026-142383
相关恶意软件/威胁组织：未指定
响应优先级（作者评估）：关键 — 假设易受攻击的 FortiWeb 版本管理 GUI 可从网络访问，允许在未经身份验证的情况下进行未经授权的管理操作。配置中包含的连接凭据和 TLS 私钥可能会泄露，即使在更新设备后，第三方仍可能访问其他服务。

### 2. Executive Summary
Even after updating FortiWeb, it is necessary to check whether unauthorized administrators remain and whether private keys contained in the configuration may have leaked.

### 2. 执行摘要
即使在更新 FortiWeb 后，仍有必要检查是否存在未经授权的管理员，以及配置中包含的私钥是否可能已经泄露。

### 3. Attack Flow
The attack requires network access to the management GUI of an affected FortiWeb version. Exploitation requires no authentication. Lava observed unauthorized administrator account creation in its FortiWeb honeypot. In one case observed by Lava, the attacker logged in with an unauthorized account and retrieved the FortiWeb configuration. Lava also confirmed a login to an internal application. Lava reported an attempt to take over internal servers. The success or failure of the takeover cannot be confirmed from public materials.

### 3. 攻击流程
攻击需要能够访问受影响 FortiWeb 版本的管理 GUI。利用该漏洞无需身份验证。Lava 在其 FortiWeb 蜜罐中观察到了未经授权的管理员账户创建行为。在 Lava 观察到的一个案例中，攻击者使用未经授权的账户登录并获取了 FortiWeb 配置。Lava 还确认了对内部应用程序的登录行为。Lava 报告了接管内部服务器的企图。从公开资料中无法确认接管是否成功。

### 4. Attacker Location and Execution Point
The attack requires network access to the management GUI of an affected FortiWeb version. Exploitation requires no authentication. Lava observed unauthorized administrator account creation in its FortiWeb honeypot. Processing occurs on the Fortinet FortiWeb side.

### 4. 攻击者位置与执行点
攻击需要能够访问受影响 FortiWeb 版本的管理 GUI。利用该漏洞无需身份验证。Lava 在其 FortiWeb 蜜罐中观察到了未经授权的管理员账户创建行为。处理过程发生在 Fortinet FortiWeb 端。

### 5. Victim and Administrator Perspective
Victim: Even if sites can be browsed as usual, configuration leakage cannot be ruled out.
Administrator: Examine the device's configuration fetch history and differences in forwarding destinations.

### 5. 受害者与管理员视角
受害者：即使网站可以正常浏览，也不能排除配置泄露的可能性。
管理员：检查设备的配置获取历史记录以及转发目标的差异。

### 6. Success and Failure Conditions
Success Conditions: The management GUI of vulnerable versions (8.0.2 to 8.0.5, 7.6.5 to 7.6.9, 7.4.10 to 7.4.13, 7.2.12) is reachable from the network. Authentication is not required.
Failure Conditions and Constraints: Even if vulnerabilities are resolved by updates, already registered accounts require separate investigation.

### 6. 成功与失败条件
成功条件：易受攻击版本（8.0.2 至 8.0.5、7.6.5 至 7.6.9、7.4.10 至 7.4.13、7.2.12）的管理 GUI 可从网络访问。无需身份验证。
失败条件与限制：即使通过更新解决了漏洞，已注册的账户仍需单独调查。

### 7. What Happens Upon Success
Connection credentials and TLS private keys contained in the configuration may be leaked, allowing third parties to access other services even after updating the device.

### 7. 成功后的后果
配置中包含的连接凭据和 TLS 私钥可能会泄露，即使在更新设备后，第三方仍可能访问其他服务。

### 8. Observable Logs
Email: Not used for direct determination of this path.
Proxy/SWG/DNS: Request time, response code, and transfer volume when proxied
Endpoint/EDR: Device configuration fetch history and differences in forwarding destinations
Identity/IdP: Administrator first login and authentication logs for connected services
SaaS/Cloud: Not used for direct determination of this path.
Network: Connection source, destination, communication time, and transmission/reception volume

### 8. 可观测日志
电子邮件：不用于直接确定此路径。
代理/SWG/DNS：代理时的请求时间、响应代码和传输量。
端点/EDR：设备配置获取历史记录和转发目标的差异。
身份/IdP：管理员首次登录和连接服务的身份验证日志。
SaaS/云：不用于直接确定此路径。
网络：连接源、目标、通信时间和发送/接收量。

### 9. Attack Success Determination
What Can Be Confirmed from Public Information: Lava's original report observed 8 sources in a FortiWeb honeypot from December 15 to 16. SecurityWeek reported 7 sources, and the reason for the discrepancy cannot be confirmed from public materials. Lava confirmed configuration retrieval by an unauthorized administrator and a login to an internal application in one case. Lava reported attempts to take over internal servers. The success or failure of the takeover cannot be confirmed from public materials. This is an observation in a honeypot and does not imply the number of victims among general enterprises.
Determination Criteria for Your Organization:
Attack Attempt Observed (Success Unconfirmed): Determination criteria: Requests indicating exploitation are confirmed, but the success or failure of administrative operations is unknown.
Malware Execution or Authentication Success Confirmed: Determination criteria: If unauthorized administrator creation through exploitation of the vulnerability is substantiated, exploitation of the management function is determined to have occurred. Configuration retrieval and logins to internal applications are determined separately based on their respective evidence.
Information Theft or Session Compromise Confirmed: Determination criteria: Confirmation of completion logs for configuration retrieval by an unauthorized account.

### 9. 攻击成功判定
可从公开信息确认的内容：Lava 的原始报告显示，12 月 15 日至 16 日期间在 FortiWeb 蜜罐中观察到 8 个来源。SecurityWeek 报告了 7 个来源，差异原因无法从公开资料中确认。Lava 在一个案例中确认了未经授权的管理员获取了配置并登录了内部应用程序。Lava 报告了接管内部服务器的企图。从公开资料中无法确认接管是否成功。这是在蜜罐中的观察结果，并不意味着普通企业中的受害者数量。
贵组织的判定标准：
观察到攻击企图（成功与否未确认）：判定标准：确认了表明存在利用行为的请求，但管理操作是否成功未知。
确认恶意软件执行或身份验证成功：判定标准：如果证实通过利用该漏洞创建了未经授权的管理员，则判定管理功能已被利用。配置获取和内部应用程序登录根据各自的证据单独判定。
确认信息窃取或会话泄露：判定标准：确认未经授权账户的配置获取完成日志。

### 10. Investigation Playbook
Trigger: Administrator addition without change request
Initial Verification: Cross-reference the exposure period before patching with the list of administrators.
Endpoint: Preserve the device's configuration fetch history and differences in forwarding destinations.
Authentication / Cloud: Check administrator initial logins and authentication logs for connected services.
Subsequent Actions: Investigate the use of relevant credentials in internal applications.
Containment: Update to corresponding fixed versions (8.0.6 or later in the 8.0 series, 7.6.10 or later in the 7.6 series, 7.4.14 or later in the 7.4 series, or 7.2.13 or later in the 7.2 series) depending on the running series, and disable unauthorized accounts. Change potentially leaked credentials and reissue certificates with new private keys.
Determination Category: Even if sites can be browsed as usual, configuration leakage cannot be ruled out. Starting from unauthorized administrator additions without change requests, check whether there are records of configuration retrieval completion by unauthorized accounts. Once unauthorized administrator creation via vulnerability exploitation is substantiated, administrative function exploitation is determined to have occurred. Subsequent logins, configuration retrieval, and internal application logins are determined based on respective evidence.

### 10. 调查手册
触发条件：未经变更请求添加管理员
初步验证：将补丁安装前的暴露期与管理员列表进行交叉比对。
端点：保留设备的配置获取历史记录和转发目标的差异。
身份验证/云：检查管理员的首次登录和连接服务的身份验证日志。
后续行动：调查内部应用程序中相关凭据的使用情况。
遏制：根据运行系列更新至相应的修复版本（8.0 系列为 8.0.6 或更高版本，7.6 系列为 7.6.10 或更高版本，7.4 系列为 7.4.14 或更高版本，或 7.2 系列为 7.2.13 或更高版本），并禁用未经授权的账户。更改可能泄露的凭据，并使用新私钥重新颁发证书。
判定类别：即使网站可以正常浏览，也不能排除配置泄露的可能性。从未经变更请求添加的管理员开始，检查是否有未经授权账户完成配置获取的记录。一旦证实通过利用漏洞创建了未经授权的管理员，即判定管理功能已被利用。后续的登录、配置获取和内部应用程序登录根据各自的证据进行判定。