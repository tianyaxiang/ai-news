---
title: "Even old CPUs are fast. Stop assuming cryptography is expensive"
originalUrl: "https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/"
date: "2026-12-16T09:04:45.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

I recently came across an article by Sylvain Kerkour entitled Modern CPUs are fast, don't listen to cryptographic advice from 2015. The premise is straightforward: modern processors are sufficiently powerful that some of the traditional performance arguments against stronger cryptography no longer hold water. The author provides a handful of benchmarks to support his argument. Interesting stuff, but it made me wonder: how modern does a modern CPU actually need to be?

我最近读到 Sylvain Kerkour 的一篇文章，题为《现代 CPU 速度很快，别听 2015 年的加密建议》。其前提很简单：现代处理器功能足够强大，以至于一些反对使用更强加密算法的传统性能论点已不再成立。作者提供了一些基准测试来支持他的观点。这很有趣，但我不禁想问：所谓的“现代 CPU”到底需要多现代？

As it happens, I have a reasonably powerful yet almost ancient workstation under my desk. So I decided to run a few benchmarks of my own. The guinea pig The machine is an tiny little black box sitting under my desk, with the following specifications: 2 × Intel Xeon Gold 6134 16 physical cores, 32 logical CPUs 192 GB of RAM Ubuntu Linux OpenSSL 4.0.3 The Xeon Gold 6134 was released in 2017. In other words, the silicon doing the heavy lifting will be a decade old in about a month.

碰巧，我的桌子底下有一台性能尚可但几乎可以称为“古董”的工作站。于是，我决定自己运行一些基准测试。作为实验对象的这台机器是一个放在桌下的小黑盒，配置如下：双路 Intel Xeon Gold 6134，共 16 个物理核心、32 个逻辑 CPU，192 GB 内存，运行 Ubuntu Linux 和 OpenSSL 4.0.3。Xeon Gold 6134 发布于 2017 年。换句话说，这块承担重任的芯片再过一个月就满十年了。

All the tests were performed using the standard openssl speed command. No custom compilation, no exotic compiler flags, no GPU acceleration, no hand-crafted assembly. Just the version of OpenSSL supplied with the operating system.

所有的测试均使用标准的 `openssl speed` 命令执行。没有进行自定义编译，没有使用特殊的编译器标志，没有 GPU 加速，也没有手工编写的汇编代码。仅仅是操作系统自带的 OpenSSL 版本。

AES: the price of an extra 128 bits Let's start with symmetric encryption. Unlike Kerkour's x86 benchmark, where AES-256 actually came out slightly ahead of AES-128, my results show a measurable performance penalty, particularly for larger blocks. This is hardly surprising. AES-128 performs ten encryption rounds, whereas AES-256 performs fourteen. As the block size increases, the fixed overhead of each operation becomes relatively less significant, and the extra rounds become more apparent.

AES：额外 128 位的代价。让我们从对称加密开始。与 Kerkour 的 x86 基准测试（其中 AES-256 的表现实际上略优于 AES-128）不同，我的结果显示出明显的性能损耗，特别是在处理较大块时。这并不令人惊讶。AES-128 执行 10 轮加密，而 AES-256 执行 14 轮。随着块大小的增加，每次操作的固定开销变得相对不那么重要，而额外轮数的影响就变得更加明显。

Still, we are talking about nearly 3.7 gigabytes of authenticated encryption per second, on a single core of a processor released in 2017. Unless you are designing something with rather unusual throughput requirements, this is unlikely to be your bottleneck.

尽管如此，我们讨论的是在 2017 年发布的处理器单核上，每秒近 3.7 GB 的认证加密速度。除非你正在设计具有非常规吞吐量需求的产品，否则这不太可能成为你的性能瓶颈。

Throwing more cores at the problem Since my PC has sixteen physical cores and thirty-two hardware threads, it would be rude not to use them. There is an interesting little subplot here concerning Hyper-Threading. The throughput improvement when going from sixteen to thirty-two workers is heavily dependent on the block size. With larger blocks, the physical cores are presumably already keeping their relevant execution units sufficiently busy, leaving progressively less room for simultaneous multithreading to improve things.

增加核心数来解决问题。由于我的电脑有 16 个物理核心和 32 个硬件线程，不利用它们就太浪费了。这里关于超线程（Hyper-Threading）有一个有趣的细节。从 16 个工作线程增加到 32 个时，吞吐量的提升在很大程度上取决于块大小。对于较大的块，物理核心可能已经让相关的执行单元处于饱和状态，从而留给同步多线程（SMT）提升性能的空间越来越小。

The headline figure is nevertheless rather amusing: 56.3 GB/s of AES-256-GCM throughput. That's roughly 450 gigabits per second. At that rate, encrypting a terabyte of data would take less than eighteen seconds. But would it, really? My storage subsystem would have a few things to say about it, as would the memory subsystem and whatever application was orchestrating the whole operation. OpenSSL is repeatedly processing relatively small buffers, not streaming terabytes of actual data. Which, incidentally, is precisely the point. In many real-world scenarios, something else becomes the bottleneck long before cryptography does.

尽管如此，最终的数字还是相当惊人的：56.3 GB/s 的 AES-256-GCM 吞吐量。这大约是每秒 450 吉比特。按照这个速度，加密 1 TB 的数据不到 18 秒。但真的能做到吗？我的存储子系统、内存子系统以及负责调度整个操作的应用程序恐怕都会有意见。OpenSSL 处理的是重复的相对较小的缓冲区，而不是流式传输 TB 级的实际数据。顺便提一下，这正是问题的关键所在。在许多现实场景中，其他环节往往在加密过程成为瓶颈之前就已经先成为瓶颈了。

Elliptic curves: bigger is not necessarily slower This is where things start getting slightly counterintuitive. Interesting! On this particular combination of hardware and software, P-521 is actually faster than P-384 when performing an ECDH shared secret derivation. We go from approximately 192 bits of classical security to approximately 256 bits, and the CPU rewards us by finishing the operation sooner.

椭圆曲线：更大不一定更慢。事情在这里开始变得有些反直觉了。有趣的是！在这种特定的软硬件组合下，在执行 ECDH 共享密钥派生时，P-521 实际上比 P-384 更快。我们将经典安全性从约 192 位提升到了约 256 位，而 CPU 反而更快地完成了操作。

One possible contributing factor is the rather elegant mathematical structure of the prime underlying P-521: \(p = 2^{521} - 1\). This is a Mersenne prime. Modular reduction with such a prime can be implemented particularly efficiently. P-384 also uses a prime designed to facilitate efficient arithmetic, although its structure is somewhat more complicated. Without examining and profiling the actual OpenSSL implementation, I cannot establish exactly what causes the performance inversion. But at least I can measure it.

一个可能的因素是 P-521 底层素数极其优雅的数学结构：\(p = 2^{521} - 1\)。这是一个梅森素数。使用这样的素数进行模约简可以实现得特别高效。P-384 也使用了一种旨在促进高效算术的素数，尽管其结构稍微复杂一些。在不检查和分析实际 OpenSSL 实现的情况下，我无法确定究竟是什么导致了这种性能反转。但至少，我可以测量出这一结果。

Out of curiosity, I extended the benchmark to include a few other popular curves. Poor old P-384 finds itself in a rather unfortunate position. Both X448 and P-521 offer higher theoretical classical security while outperforming it on my machine. X25519, meanwhile, is ridiculously fast. The relationship between cryptographic strength and computational cost is clearly not a particularly straightforward one.

出于好奇，我将基准测试扩展到了其他几种流行的曲线。可怜的 P-384 处于一个相当尴尬的位置。X448 和 P-521 在提供更高理论经典安全性的同时，在我的机器上表现也优于它。与此同时，X25519 的速度快得离谱。显然，加密强度与计算成本之间的关系并非简单的线性关系。