---
title: "One of the most critical Windows vulnerabilities ever keeps getting hammered"
originalUrl: "https://arstechnica.com/security/2026/12/one-of-the-most-critical-windows-vulnerabilities-ever-keeps-getting-hammered/"
date: "2026-12-14T21:38:06.000Z"
excerpt: false
---

# One of the most critical Windows vulnerabilities ever keeps getting hammered

研究人员报告称，针对一个关键 Windows 漏洞的新一轮攻击在周末出现。黑客可能使用了强大的 AI 辅助框架，入侵了美国数十个政府网站和数百个第三方系统。

The vulnerability, tracked under the name NemesIIS and the designation CVE-2026-142748, allows attackers to execute malicious code on IIS, the webserver included in Windows. Its severity is rated at 9.8 out of a possible 10.

该漏洞被命名为 NemesIIS，编号为 CVE-2026-142748，允许攻击者在 Windows 自带的 IIS 网络服务器上执行恶意代码。其严重程度评分为 9.8 分（满分 10 分）。

As reported last week, NemesIIS attacks began within hours of Microsoft patching it on Tuesday as part of its monthly update release. As of Thursday, researchers at Huntress said more than 3,000 servers in 2,724 customer organizations had been “impacted.” Defenders said that any server that hadn’t installed the patch within the first several hours of its release should consider themselves compromised.

据上周报道，微软在周二发布月度更新补丁后的数小时内，NemesIIS 攻击就开始了。截至周四，Huntress 的研究人员表示，已有 2,724 个客户组织中的 3,000 多台服务器受到“影响”。防御者表示，任何未在补丁发布后最初几小时内安装补丁的服务器都应被视为已被入侵。

The threat is dire. Over the weekend, researchers tracked fresh waves of attacks that underscored the prudence of that recommendation. Starting Friday, researchers discovered yet more casualties. According to reports, hackers had exploited NemesIIS to infect as many as 90 .gov sites in the US with webshells that gave persistent administrative control over the servers.

威胁极其严重。周末，研究人员追踪到了新一轮攻击，这凸显了上述建议的审慎性。从周五开始，研究人员发现了更多受害者。据报道，黑客利用 NemesIIS 入侵了多达 90 个美国政府网站，植入了可获得服务器持久管理控制权的网页后门（webshell）。

A fourth report said that nearly 600 NemesIIS-spawned webshells had been found on commercial, educational, government, and healthcare-related infrastructure. Those discoveries came after the hackers responsible left workspaces used in the attacks exposed with no authentication required.

第四份报告称，在商业、教育、政府和医疗相关基础设施中发现了近 600 个由 NemesIIS 生成的网页后门。这些发现源于负责攻击的黑客将攻击中使用的作业空间暴露在外，且无需任何身份验证。

The reports said the exposed tools showed the attackers spoke simplified Chinese and likely used Artex, an agentic AI offensive framework, to automate attack chains in rapid succession. The use of the open source hacking platform, combined with the simplicity and reliability of publicly available exploits, may explain why the compromises and subsequent compromises began so quickly once the vulnerability came to light.

报告称，暴露的工具显示攻击者使用简体中文，并可能使用了 Artex（一种代理 AI 攻击框架）来快速自动化攻击链。这种开源黑客平台的使用，加上公开漏洞利用程序的简单性和可靠性，或许解释了为什么漏洞一旦曝光，入侵和后续攻击会如此迅速地开始。

ESET on Monday reported that it had identified a worm that’s designed to “exhaustively” scan huge chunks of the Internet in search of NemesIIS-vulnerable servers and when they’re found to exploit them. Those attackers also spoke simplified Chinese. ESET didn’t say how it discovered the worm or whether it used Artex or another AI-assisted platform.

ESET 周一报告称，已发现一种蠕虫病毒，旨在“详尽地”扫描互联网的大部分区域以寻找存在 NemesIIS 漏洞的服务器，并在发现后对其进行攻击。这些攻击者也使用简体中文。ESET 未说明其如何发现该蠕虫，也未说明其是否使用了 Artex 或其他 AI 辅助平台。

None of the reports named the government agencies operating the hacked servers. Reuters, citing unnamed people with knowledge of the attacks, said the agencies included NASA, the Department of Energy, the Patent Office, the National Park Service, and government bodies including the Oak Ridge National Laboratory and the Nevada National Security Site, where US atomic weapons were once tested.

所有报告均未点名运营被黑服务器的政府机构。路透社援引知情人士的话称，这些机构包括美国国家航空航天局（NASA）、能源部、专利局、国家公园管理局，以及包括橡树岭国家实验室和曾测试美国原子武器的内华达国家安全区在内的政府机构。

Meanwhile, cyberattacks reportedly targeting 17 US-based unemployment systems prompted seven state governments to take their web-facing portals offline. In response to the attacks, The Associated Press said, the US Social Security Administration cut some of its computer connections with states in hopes of preventing attacks from affecting its systems.

与此同时，据报道，针对 17 个美国失业系统的网络攻击促使七个州政府关闭了其面向公众的门户网站。美联社称，为应对这些攻击，美国社会保障局切断了与各州的部分计算机连接，以防止攻击影响其系统。

There are a variety of traits that make the NemesIIS vulnerability such a dire threat. They include: It works on all supported versions of Windows when IIS is installed; it works with all the default security mitigations enabled; exploits require no preconfiguring; it requires no misusage of system memory, making it easy to reliably exploit every time; it works when websites are using Microsoft Exchange Server, Microsoft RD Web, Citrix Workspace, Symantec Enterprise Vault, and other large enterprise webapps.

NemesIIS 漏洞之所以构成如此严重的威胁，是因为它具有多种特性，包括：在安装了 IIS 的所有受支持 Windows 版本上均有效；在启用所有默认安全缓解措施的情况下均有效；漏洞利用无需预先配置；无需滥用系统内存，每次都能轻松可靠地利用；在网站使用 Microsoft Exchange Server、Microsoft RD Web、Citrix Workspace、Symantec Enterprise Vault 及其他大型企业 Web 应用时均有效。

Anyone who administers a Windows server that has IIS installed should ensure that it is fully patched and check logs for indications it has been compromised.

任何管理安装了 IIS 的 Windows 服务器的人员都应确保其已完全打补丁，并检查日志以确认是否存在被入侵的迹象。