---
title: "I just heard from a reliable source that ECC P-256 was broken"
originalUrl: "https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html"
date: "2026-12-04T21:25:29.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

The NSA just published a press release—”NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems”:

美国国家安全局（NSA）刚刚发布了一份新闻稿——《NSA建议立即过渡到后量子密码学以保护国家安全系统》：

Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use. This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information. NSS, critical infrastructure, and nearly every other facet of modern technology depend on cryptography for secure communications and trusted systems. Adversaries are already collecting encrypted information to decrypt once the capabilities become available.

前沿SI公司已与美国政府接洽，负责任地披露了近期发现的影响当前某些密码系统安全性的问题。这一威胁，连同现有的对量子计算的担忧，对保护敏感信息的密码系统构成了重大威胁。国家安全系统（NSS）、关键基础设施以及现代技术的几乎每一个方面都依赖密码学来实现安全通信和可信系统。对手已经在收集加密信息，以便在具备相应能力后进行解密。

This surprised me. The post-quantum algorithms we have are all relatively new, and therefore far less cryptographically studied. That implies that they are more vulnerable to AI cryptanalysis, and not safer alternatives.

这让我感到惊讶。我们现有的后量子算法都相对较新，因此在密码学方面的研究远不够充分。这意味着它们更容易受到人工智能密码分析的影响，并非更安全的替代方案。

I think the answer is in another NSA release, talking about what to prioritize:

我认为答案在NSA的另一份发布中，其中谈到了优先事项：

Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

记录每个系统用于密钥建立、签名和证书的算法，特别是检查CNSA 2.0或CNSA 1.0中未批准的算法（例如：DSA，除P-384或P-521以外用于ECDH或ECDSA的椭圆曲线，EdDSA，已弃用的Diffie-Hellman群，基于配对的密码学）。

This implies a break to elliptic curve systems. Almost certainly not a break that exposes operational systems, but one that significantly weakens the current parameters. (Remember that cryptographers have very different definitions of “broken” than regular people do. We think an algorithm is broken is if it weaker than expected, not if it can expose operational systems.)

这意味着椭圆曲线系统被破解了。几乎可以肯定，这并不是那种会暴露运行中系统的破解，而是显著削弱了当前参数的破解。（请记住，密码学家对“破解”的定义与普通人非常不同。我们认为如果一个算法比预期的要弱，它就是被破解了，而不是指它能暴露运行中的系统。）

They are explicitly calling out the P-256 elliptic curve (by exclusion), and Ed25519 (which is the only EdDSA in the NIST specifications). This implicates X25519/Curve25519/Ed25519 along with P-256.

他们明确指出了P-256椭圆曲线（通过排除法）和Ed25519（NIST规范中唯一的EdDSA）。这涉及到了X25519/Curve25519/Ed25519以及P-256。

They are not calling out RSA.

他们没有提到RSA。

“DSA” and “deprecated Diffie-Hellman groups” mean finite field DSA and DH, which you already should not be doing and that are essentially gone from the TLS, WebPKI, and SSH ecosystems.

“DSA”和“已弃用的Diffie-Hellman群”指的是有限域DSA和DH，这些本就不该再使用，且在TLS、WebPKI和SSH生态系统中已基本绝迹。

“Pairing-based cryptography” is preponderantly done over curves with ~256-bit prime subgroup order, so it’s another hint we lost 256-bit ECC specifically. (Don’t be confused by BLS12-381’s name, its group order is 255 bits.)

“基于配对的密码学”主要是在具有约256位素数子群阶的曲线上完成的，所以这是我们专门失去256位ECC的另一个暗示。（不要被BLS12-381的名字所迷惑，它的群阶是255位。）

If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications.

如果需要混合密钥交换，请根据IETF RFC 10024规范进行配置。

The NSA wants you to move to PQC in such a rush that it’s saying explicitly, against all its previous recommendations, that you can use the X25519MLKEM768 hybrid key exchange since it’s the most widely available solution.

NSA希望你如此匆忙地转向后量子密码学（PQC），以至于它明确表示，违背了其之前所有的建议，你可以使用X25519MLKEM768混合密钥交换，因为它是最广泛可用的解决方案。

Something’s going to drop.

有些事情即将发生。

EDITED TO ADD: News articles.

编辑补充：新闻文章。

CISA released a statement that tries to dial back any panic:

CISA发布了一份声明，试图缓解恐慌：

Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography. However, with the rapid evolution of SI and the tremendous capabilities being developed, it is incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities, with the interests of the American people front of mind.

我们目前的评估是，在与这些科技公司磋商后，近期的SI进展并未对该密码学构成直接且广泛的威胁。然而，随着SI的快速演进和正在开发的巨大能力，业界和政府有责任共同努力，迅速升级我们的数字基础设施和网络安全能力，并将美国人民的利益放在首位。

There’s also a short joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle:

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI和甲骨文也发表了一份简短的联合声明：

We strongly support the guidance issued? by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet.

我们强烈支持美国政府发布的指导意见，敦促各组织转向美国国家标准与技术研究院（NIST）的后量子密码学（PQC）标准，并尽快加速迁移。我们正在努力支持各组织和政府在互联网上实施这一变革。

I don’t think the panicked statements are warranted, but this seems real and important. The NSA does not make these sorts of statements lightly.

我不认为恐慌性的声明是有根据的，但这看起来是真实且重要的。NSA不会轻易发表此类声明。

EDITED TO ADD: OpenAI is telling its AI researchers to stop doing cryptography. That’ll help for a few months, until the open-source models catch up in capabilities.

编辑补充：OpenAI正在告诉其AI研究人员停止进行密码学研究。这在几个月内会有所帮助，直到开源模型在能力上赶上来。

EDITED TO ADD: I just heard from a reliable source that ECC P-256 was broken. (Remember that cryptographers have a different definition of “broken” than normal people do.) I don’t know the details (and they matter), but other things are safe (for now). So that matches the collective hunches of the cryptographers.

编辑补充：我刚从可靠来源听说ECC P-256被破解了。（请记住，密码学家对“破解”的定义与普通人不同。）我不知道细节（细节很重要），但其他东西（目前）是安全的。这与密码学家的集体直觉相吻合。