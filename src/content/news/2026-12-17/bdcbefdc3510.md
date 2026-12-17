---
title: "OPTAgent: From Standalone Solvers to Deployment-Aware Solver Ecosystems"
originalUrl: "https://arxiv.org/abs/2612.23020"
date: "2026-12-16T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2612.23020 (cs) [Submitted on 7 Oct 2026] Title: OPTAgent: From Standalone Solvers to Deployment-Aware Solver Ecosystems Authors: Hanyang Jiang, Changkun Guan, Miao Li, Danlin Li, Sikai Cheng, Pascal Van Hentenryck, Russell Bent.

计算机科学 > 人工智能 arXiv:2612.23020 (cs) [提交于 2026 年 10 月 7 日] 标题：OPTAgent：从独立求解器到部署感知型求解器生态系统 作者：Hanyang Jiang, Changkun Guan, Miao Li, Danlin Li, Sikai Cheng, Pascal Van Hentenryck, Russell Bent。

Abstract: Much of numerical optimization research develops and evaluates individual algorithms or solver components within fixed problem settings. As a result, continued advances in numerical optimization have steadily expanded the toolbox of potential solver methods, configurations, and complementary procedures. This has made it increasingly difficult to identify which method to use on a particular problem instance.

摘要：数值优化研究的大部分工作是在固定的问题设置内开发和评估单个算法或求解器组件。因此，数值优化的持续进步不断扩大了潜在求解方法、配置和补充程序的工具箱。这使得确定在特定问题实例上使用哪种方法变得越来越困难。

Moreover, available computational resources add an important dimension to method selection and configuration, in particular when many problems must be solved in a limited amount of time using shared resources. To address this challenge, we introduce OPTAgent, an agentic policy-synthesis framework that leverages LLMs to construct method selection and configuration policies from a toolbox of optimization solvers.

此外，可用的计算资源为方法选择和配置增加了一个重要的维度，特别是在必须使用共享资源在有限时间内解决许多问题时。为了应对这一挑战，我们引入了 OPTAgent，这是一个代理策略合成框架，它利用大语言模型（LLM）从优化求解器工具箱中构建方法选择和配置策略。

During offline discovery, an LLM proposes and searches a space of compact decision-tree policies that allocates a computational budget to method(s) and their configurations to solve collections of problems. At deployment, the compiled deterministic policy replaces the LLM, avoiding the reliability risks of black-box method selection during execution.

在离线发现阶段，大语言模型会提出并搜索一个紧凑的决策树策略空间，该空间为方法及其配置分配计算预算，以解决一系列问题。在部署时，编译后的确定性策略将取代大语言模型，从而避免了执行过程中黑盒方法选择带来的可靠性风险。