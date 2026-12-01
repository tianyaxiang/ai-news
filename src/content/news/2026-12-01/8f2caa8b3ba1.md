---
title: "After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner"
originalUrl: "https://arxiv.org/abs/2611.35069"
date: "2026-12-01T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2611.35069 (cs) [Submitted on 25 Nov 2026] Title: After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner Authors: Andrew Dougherty, Stefan Edelkamp.

计算机科学 > 人工智能 arXiv:2611.35069 (cs) [提交于 2026 年 11 月 25 日] 标题：沉睡十五载：GPU 规划器的复兴与扩展 作者：Andrew Dougherty, Stefan Edelkamp。

Abstract: CuDPlan was an early GPU planner for cost-optimal classical planning. It combined a compact postfix representation of grounded actions with batched state expansion on the graphics card and hash-based duplicate detection on the CPU.

摘要：CuDPlan 是一款用于成本最优经典规划的早期 GPU 规划器。它将接地动作的紧凑后缀表示法与显卡上的批量状态扩展以及 CPU 上的基于哈希的重复检测相结合。

After a long period in which the code no longer compiled on current hardware, we revived it and extended it with a new family of finite-domain potential heuristics. The extension is deliberately non-invasive: the original atomic sidecar format and its default behavior are preserved, while a versioned sidecar carries conjunctions of state-bit literals and two integer weights per feature.

在代码无法在当前硬件上编译的漫长时期之后，我们对其进行了复兴，并利用一个新的有限域势启发式函数族对其进行了扩展。该扩展特意保持非侵入性：原始的原子辅助格式及其默认行为得以保留，同时一个版本化的辅助文件携带了状态位文字的合取以及每个特征的两个整数权重。

Offline, a mixed-integer linear program selects unary and pairwise features and their weights; online, the GPU evaluates the resulting potential in the existing A* loop.

离线状态下，混合整数线性规划选择一元和成对特征及其权重；在线状态下，GPU 在现有的 A* 循环中评估所得的势能。

On the 1,827 tasks of a recent GPU-planning benchmark suite, the revived planner with unary potentials solves 668 tasks in five minutes, more than the published results of a GPU-accelerated h2 planner in thirty (obtained on different hardware); a portfolio that runs it for five minutes and then hands over to Fast Downward with LM-cut solves 1,003 tasks within thirty minutes, against 968 for LM-cut alone.

在最近一个 GPU 规划基准测试套件的 1,827 个任务中，带有一元势能的复兴规划器在五分钟内解决了 668 个任务，超过了 GPU 加速的 h2 规划器在三十分钟内公布的结果（在不同硬件上获得）；一个先运行该规划器五分钟，然后移交给带有 LM-cut 的 Fast Downward 的组合策略在三十分钟内解决了 1,003 个任务，而单独使用 LM-cut 则为 968 个。