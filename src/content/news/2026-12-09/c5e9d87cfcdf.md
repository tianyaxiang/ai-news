---
title: "Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture"
originalUrl: "https://arxiv.org/abs/2612.11820"
date: "2026-12-09T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2612.11820 (cs) [Submitted on 3 Dec 2026] Title: Learning When to Release, Revise, or Escalate Language Model Decisions with CRDO-AC Architecture Authors: Lucas Zarzeczny.

计算机科学 > 人工智能 arXiv:2612.11820 (cs) [提交于 2026 年 12 月 3 日] 标题：利用 CRDO-AC 架构学习何时发布、修订或升级语言模型决策 作者：Lucas Zarzeczny。

Abstract: When a large language model proposes any action, a supervisor can decide either to release its current intention, request a revision, or escalate the action to a secondary model. Is it possible for a risk-sensitive reinforcement learning based model to reduce severe failures while preserving successful completions at the same review cost?

摘要：当大型语言模型提出任何行动时，监督者可以决定发布其当前意图、请求修订或将行动升级到二级模型。基于风险敏感强化学习的模型是否有可能在保持相同审查成本的同时，减少严重故障并保留成功的完成情况？

This study compares a constrained risk-sensitive distributional offline actor-critic (CRDO-AC) with soft actor-critic (SAC). The study collects all three candidate responses from each of the 2,048 synthetic cases. It then trains the controllers on two workflows.

本研究比较了约束风险敏感分布离线演员-评论家（CRDO-AC）算法与软演员-评论家（SAC）算法。研究从 2,048 个合成案例中的每一个案例收集了所有三个候选响应，随后在两个工作流上训练了控制器。

Based on the 1,024 cases that were held-out from the two workflows, the CRDO-AC averaged 44.0 severe failures across three seeds, compared with 52.3 for SAC. This is a 15.9% relative reduction. From a statistical point of view, the upper one-sided 95% bound on the paired failure-rate difference is -0.13 percentage points.

基于从两个工作流中预留出的 1,024 个案例，CRDO-AC 在三个种子实验中的平均严重故障数为 44.0 次，而 SAC 为 52.3 次。这相当于 15.9% 的相对减少。从统计学角度来看，配对故障率差异的单侧 95% 上限为 -0.13 个百分点。

Eligible completion rises from 40.55% to 42.09%, but the lower bound on the difference is -0.40 points. This is below the pre-specified zero-loss margin. In addition, overall disposition accuracy falls. The study also removed the CRDO-AC's explicit downside-tail component which yielded 42.7 severe failures.

合格完成率从 40.55% 上升至 42.09%，但差异的下限为 -0.40 个百分点。这低于预先设定的零损失阈值。此外，整体处置准确率有所下降。研究还移除了 CRDO-AC 的显式下行尾部组件，该组件产生了 42.7 次严重故障。

The full controller of supervisor clears the severe-failure criterion in this benchmark. However, preservation of completion and a benefit that can be attributable to the tail preference remains unestablished.

完整的监督控制器在此基准测试中通过了严重故障标准。然而，完成率的保持以及可归因于尾部偏好的收益仍未得到证实。