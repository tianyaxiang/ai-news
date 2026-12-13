---
title: "Cosmopolitan v5.0"
originalUrl: "https://github.com/jart/cosmopolitan/releases/tag/5.0.0"
date: "2026-12-11T23:10:41.000Z"
excerpt: false
---

# Cosmopolitan v5.0

There was an error while loading. Please reload this page.

加载时发生错误。请重新加载此页面。

Cosmopolitan Libc makes C/C++ a build-once run-anywhere language, like Java, except it doesn't need an interpreter or virtual machine. Instead, it reconfigures stock GCC and Clang to output a POSIX-approved polyglot format that runs natively on Linux + Mac + Windows + FreeBSD + OpenBSD 7.3 + NetBSD + BIOS with the best performance and reliability.

Cosmopolitan Libc 让 C/C++ 成为像 Java 一样“一次编译，到处运行”的语言，但它不需要解释器或虚拟机。相反，它通过重新配置标准的 GCC 和 Clang，输出一种符合 POSIX 标准的多语言格式，能够在 Linux、Mac、Windows、FreeBSD、OpenBSD 7.3、NetBSD 和 BIOS 上以最佳的性能和可靠性原生运行。

This release elevates the quality of cosmo significantly. For starters, it fixes one of our most embarrassing historical quirks, of using errno values that are symbolic rather than constants. Therefore our changes to the C/C++ language for switching on case symbol: will no longer be necessary and will be removed in the next release. We now have thread scalable malloc() and realloc() functions, thanks to our new restartable sequence dlmalloc wrapper and clever cosmo_mremap() tricks across OSes. APIs like open_memstream() are now available. Our fscanf() impl is now outstandingly perfect and POSIX conformant. On Windows we have much better path handling and a true vfork() implementation. The C11 threads API is now available. The clock_gettime() function now polyfills quirks with BSD OSes calling the monotonic clock boottime. The APE executable format now has better defined notes for BSD OSes. It's no longer needed to morph the binary at startup to support TLS on some OSes, since we now rewrite the GCC/Clang outputted assembly code, to replace TLS operations with function calls to libc that get the TLS value at runtime very fast. Another huge and significant improvement, is that we now have a proper reliable fcntl file lock implementation for windows, needed by SQLite.

此版本显著提升了 Cosmo 的质量。首先，它修复了我们历史上最令人尴尬的怪癖之一，即使用符号化而非常量化的 errno 值。因此，我们为支持 case symbol: 而对 C/C++ 语言所做的修改将不再必要，并将在下一个版本中移除。得益于我们新的可重启序列 dlmalloc 封装和跨操作系统的巧妙 cosmo_mremap() 技巧，我们现在拥有了可扩展的线程 malloc() 和 realloc() 函数。open_memstream() 等 API 现已可用。我们的 fscanf() 实现现在非常完美且符合 POSIX 标准。在 Windows 上，我们拥有了更好的路径处理和真正的 vfork() 实现。C11 线程 API 现已可用。clock_gettime() 函数现在可以填补 BSD 操作系统将单调时钟称为启动时间（boottime）的怪癖。APE 可执行格式现在为 BSD 操作系统提供了定义更明确的注释。由于我们现在重写了 GCC/Clang 输出的汇编代码，将 TLS 操作替换为调用 libc 以在运行时快速获取 TLS 值的函数，因此不再需要在启动时转换二进制文件来支持 TLS。另一个巨大且重要的改进是，我们现在为 Windows 提供了 SQLite 所需的、正确且可靠的 fcntl 文件锁实现。

There was an error while loading. Please reload this page.

加载时发生错误。请重新加载此页面。