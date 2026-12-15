---
title: "Version Scope for CVE-2026-13403: 10.0.5 and All Prior HX Console Releases"
originalUrl: "https://dev.to/bianliang/version-scope-for-cve-2026-13403-1005-and-all-prior-hx-console-releases-2i6o"
date: "2026-12-15T15:02:07.000Z"
excerpt: false
---

### Version Scope for CVE-2026-13403: 10.0.5 and All Prior HX Console Releases

CVE-2026-13403 的版本范围：10.0.5 及所有之前的 HX Console 版本

Version scoping for CVE-2026-13403 should follow the structured advisory data rather than a casual reading of the product name. CVE.org lists Trellix HX Console 10.0.5 and all prior versions as affected. The flaw is an unauthenticated command execution issue through the PDF generation endpoint, classified as CWE-918 and rated CVSS 4.0 10.0 Critical. NCSC-NL advisory NCSC-2026-0568 confirms that Trellix released a hotfix.

CVE-2026-13403 的版本范围界定应遵循结构化的公告数据，而非对产品名称的随意解读。CVE.org 将 Trellix HX Console 10.0.5 及所有先前版本列为受影响对象。该漏洞是一个通过 PDF 生成端点进行的未经身份验证的命令执行问题，被归类为 CWE-918，CVSS 4.0 评分为 10.0（严重）。NCSC-NL 公告 NCSC-2026-0568 确认 Trellix 已发布热修复程序。

What the advisory lists as affected: The CNA description focuses on Trellix HX Console 10.0.5, while the affected-product field explicitly covers 10.0.5 and all prior versions. That structured range is the safer basis for inventory because it includes older deployments that remain in service. Administrators should not limit the search to systems displaying exactly 10.0.5.

公告中列出的受影响范围：CNA 的描述侧重于 Trellix HX Console 10.0.5，而受影响产品字段明确涵盖了 10.0.5 及所有先前版本。该结构化范围是进行资产盘点的更安全基础，因为它包含了仍在服役的旧版本部署。管理员不应将搜索范围仅限于显示为 10.0.5 的系统。

Why older releases remain relevant: Security management appliances can stay deployed for years, especially in isolated networks or regulated environments where upgrades require change approval. An older HX Console may still hold policies, credentials, or integrations that make command execution serious. The CVSS vector is CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H. It requires network access but no credentials or user interaction, so reachability and version both matter.

为何旧版本仍然相关：安全管理设备可能会部署多年，特别是在升级需要变更审批的隔离网络或受监管环境中。旧版 HX Console 可能仍持有策略、凭据或集成配置，这使得命令执行漏洞变得非常严重。其 CVSS 向量为 CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H。该漏洞需要网络访问权限，但无需凭据或用户交互，因此可达性和版本号同样重要。

Why the fixed version is still an open question: NCSC-2026-0568 says Trellix released a hotfix for the HX Console 10.0.5 issues. The CVE.org, NVD, and NCSC materials reviewed here do not name a fixed build number. A hotfix may depend on the installed release, so guessing a later version could produce a false sense of security. Use the Trellix support article linked by the advisory and record the vendor guidance that maps the patch to each affected installation.

为何修复版本仍是一个悬而未决的问题：NCSC-2026-0568 指出 Trellix 已针对 HX Console 10.0.5 的问题发布了热修复程序。此处审阅的 CVE.org、NVD 和 NCSC 材料均未给出具体的修复版本号。热修复程序可能取决于已安装的版本，因此猜测后续版本可能会产生虚假的安全感。请使用公告中链接的 Trellix 支持文章，并记录将补丁映射到每个受影响安装的厂商指南。

Building a reliable version inventory: Collect instances from configuration management, virtualization inventories, procurement records, network discovery, and security operations records. For each, record the console hostname, management address, installed build, owner, network zone, and business purpose. Confirm the build from the console itself when records are incomplete. Attach the firewall path to distinguish an affected version behind a strict management boundary from one reachable from untrusted networks.

建立可靠的版本清单：从配置管理、虚拟化清单、采购记录、网络发现和安全运营记录中收集实例。对于每一个实例，记录控制台主机名、管理地址、已安装版本、所有者、网络区域和业务用途。当记录不完整时，请直接从控制台确认版本。附上防火墙路径，以区分位于严格管理边界后的受影响版本与可从不受信任网络访问的版本。

Patching and verification: Apply the vendor hotfix through the Trellix support reference. After installation, confirm the exact build or patch level specified by the vendor and check the console's core management functions. Test network restrictions from the internet and ordinary user segments. The advisory does not publish the vulnerable endpoint path, so verification should follow vendor instructions rather than a guessed request signature.

补丁与验证：通过 Trellix 支持参考资料应用厂商热修复程序。安装后，确认厂商指定的具体版本或补丁级别，并检查控制台的核心管理功能。从互联网和普通用户网段测试网络限制。由于公告未发布易受攻击的端点路径，验证工作应遵循厂商说明，而非猜测请求签名。

NCSC-NL reports that reliable sources indicated exploitation of the advisory's vulnerabilities as a group. That context supports urgent patching; it does not prove exploitation of every CVE individually. ZoomEye observations from 2026-12-15 add only broad context: app="Trellix" returned 1066 matches, app="Trellix HX Console" and title="Trellix HX Console" returned 0, title="HX Console" returned 2, and vul.cve="CVE-2026-13403" returned 0. They do not replace an internal version inventory.

NCSC-NL 报告称，可靠来源表明该公告中的漏洞正被作为一组漏洞进行利用。这一背景支持紧急修补；但这并不证明每一个 CVE 都被单独利用。2026 年 12 月 15 日的 ZoomEye 观察结果仅提供了广泛的背景信息：app="Trellix" 返回 1066 个匹配项，app="Trellix HX Console" 和 title="Trellix HX Console" 返回 0 个，title="HX Console" 返回 2 个，vul.cve="CVE-2026-13403" 返回 0 个。这些数据不能替代内部版本清单。

References: CVE-2026-13403 on CVE.org, CVE-2026-13403 on NVD, NCSC-2026-0568 advisory, NCSC-2026-0568 CSAF.

参考资料：CVE.org 上的 CVE-2026-13403，NVD 上的 CVE-2026-13403，NCSC-2026-0568 公告，NCSC-2026-0568 CSAF。