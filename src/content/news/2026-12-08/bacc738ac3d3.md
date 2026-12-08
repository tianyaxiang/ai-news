---
title: "Unprivileged Linux TCP port hijack (CVE-2026-143532)"
originalUrl: "https://agus.red/writeups/tcp-port-hijack/"
date: "2026-12-07T22:03:33.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### Unprivileged Linux TCP port hijack (CVE-2026-143532)

**非特权 Linux TCP 端口劫持 (CVE-2026-143532)**

← Vulnerabilities Linux · net/ipv4 · TCP TCP: hijacking another user's port through a bind shortcut. A performance shortcut in the kernel's TCP bind code skips the conflict check, letting any unprivileged user take over a port another program is listening on and receive all of its new connections.

← 漏洞 Linux · net/ipv4 · TCP TCP：通过绑定快捷方式劫持其他用户的端口。内核 TCP 绑定代码中的一个性能快捷方式跳过了冲突检查，允许任何非特权用户接管另一个程序正在监听的端口，并接收其所有新连接。

CVE assigned Dec 7, 2026. Project: Linux. CVE: CVE-2026-143532. CVSS: 3.1 7.8. Blast radius: High Impact. An unprivileged user, process or sandboxed app can take over a TCP port that another program is listening on and receive all of its traffic. The program it steals from keeps running and is never sent an error; its clients simply start talking to the attacker. No special configuration is needed. Every kernel from v4.11 to v7.4-rc3 is affected, and any service listening on TCP 0.0.0.0, but not also on IPv6, can be taken over.

CVE 分配日期：2026 年 12 月 7 日。项目：Linux。CVE：CVE-2026-143532。CVSS：3.1 7.8。影响范围：高影响。非特权用户、进程或沙盒应用可以接管另一个程序正在监听的 TCP 端口，并接收其所有流量。被劫持的程序会继续运行且不会收到任何错误；其客户端会直接开始与攻击者通信。无需特殊配置。从 v4.11 到 v7.4-rc3 的所有内核版本均受影响，任何监听 TCP 0.0.0.0 但未同时监听 IPv6 的服务都可能被接管。

Who is affected: Kernels from v4.11 (2017-04-30) to v7.4-rc3 (2026-11-15), whatever their configuration. Fixed in v7.4-rc4 (2026-11-22) and in stable 6.1.194, 6.6.164, 6.12.121, 6.18.67 and 7.3.8 (2026-12-06).

受影响范围：从 v4.11 (2017-04-30) 到 v7.4-rc3 (2026-11-15) 的所有内核版本，无论其配置如何。已在 v7.4-rc4 (2026-11-22) 以及稳定版 6.1.194、6.6.164、6.12.121、6.18.67 和 7.3.8 (2026-12-06) 中修复。

The bug: When a program binds a TCP port, the kernel checks the new socket against every socket already using that port and refuses it if they would conflict. That check walks every socket on the port, which gets slow for services that open thousands of SO_REUSEPORT listeners. To make it faster, the kernel remembers one socket on the port that already passed the check, in the port's tb->fast_* fields. A later SO_REUSEPORT socket from the same user that resembles it skips the check entirely.

漏洞原理：当程序绑定 TCP 端口时，内核会检查新套接字与该端口上已有的每个套接字是否冲突，如果冲突则拒绝绑定。该检查会遍历端口上的每个套接字，对于打开数千个 SO_REUSEPORT 监听器的服务来说，这会变得很慢。为了提高速度，内核会在端口的 tb->fast_* 字段中记录一个已通过检查的套接字。随后，来自同一用户且与该套接字“相似”的 SO_REUSEPORT 套接字将完全跳过检查。

Exploiting it: The victim listens on 0.0.0.0:P. The attacker binds an IPv6-only SO_REUSEPORT socket on [::]:P. It shares no address with the victim, so the kernel checks it, accepts it, and remembers it as the port's cached socket. The attacker binds a dual-stack SO_REUSEPORT socket on [::]:P. That one conflicts with the victim, but it resembles the cached socket, so the kernel accepts it without checking. The attacker is now listening on the victim's address and port.

漏洞利用：受害者监听 0.0.0.0:P。攻击者在 [::]:P 上绑定一个仅限 IPv6 的 SO_REUSEPORT 套接字。由于它与受害者不共享地址，内核会对其进行检查、接受，并将其作为端口的缓存套接字记录下来。随后，攻击者在 [::]:P 上绑定一个双栈 SO_REUSEPORT 套接字。该套接字虽然与受害者冲突，但由于它与缓存的套接字“相似”，内核会直接接受而不进行检查。此时，攻击者已成功监听受害者的地址和端口。