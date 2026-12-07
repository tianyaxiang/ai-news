---
title: "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384"
originalUrl: "https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94"
date: "2026-12-06T05:37:18.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

The provided article excerpt details code changes in OpenSSH to incorporate support for the composite ML-DSA 87 / ECDSA p384 signature scheme. The diffs show updates across several source files, including `Makefile.in`, `authfd.c`, `authfile.c`, `libcrux-mlkem-mldsa.c`, `pathnames.h`, `readconf.c`, and `servconf.c`.

所提供的文章摘录详细介绍了 OpenSSH 中的代码变更，旨在加入对复合 ML-DSA 87 / ECDSA p384 签名方案的支持。差异对比显示了多个源文件的更新，包括 `Makefile.in`、`authfd.c`、`authfile.c`、`libcrux-mlkem-mldsa.c`、`pathnames.h`、`readconf.c` 和 `servconf.c`。

Key modifications include adding `ssh-mldsa-ecdsa.o` to the build process, defining new key types such as `KEY_MLDSA87_P384` and `KEY_MLDSA87_P384_CERT`, and updating path definitions for host keys and client identity files. Additionally, the code enables previously commented-out ML-DSA 87 functions within `libcrux-mlkem-mldsa.c`.

关键修改包括在构建过程中添加 `ssh-mldsa-ecdsa.o`，定义诸如 `KEY_MLDSA87_P384` 和 `KEY_MLDSA87_P384_CERT` 等新密钥类型，以及更新主机密钥和客户端身份文件的路径定义。此外，代码还启用了 `libcrux-mlkem-mldsa.c` 中先前被注释掉的 ML-DSA 87 函数。

The configuration files `readconf.c` and `servconf.c` have been updated to include the new key type in default identity and host key lists, ensuring that the new composite signature scheme is integrated into the standard OpenSSH configuration flow.

配置文件 `readconf.c` 和 `servconf.c` 已完成更新，将新密钥类型纳入了默认身份和主机密钥列表，从而确保新的复合签名方案被整合进标准的 OpenSSH 配置流程中。