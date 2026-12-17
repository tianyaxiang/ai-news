---
title: "Chain-of-Thought Reliance does not Guarantee Monitorability"
originalUrl: "https://arxiv.org/abs/2612.22997"
date: "2026-12-16T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2612.22997 (cs) [Submitted on 5 Oct 2026] Title: Chain-of-Thought Reliance does not Guarantee Monitorability Authors: Connor Dilgren, Sarah Wiegreffe.

计算机科学 > 人工智能 arXiv:2612.22997 (cs) [提交于 2026 年 10 月 5 日] 标题：思维链依赖并不能保证可监控性 作者：Connor Dilgren, Sarah Wiegreffe。

Abstract: A prevailing hypothesis in chain-of-thought (CoT) monitorability, the ability of a monitor to determine whether a model is taking an undesirable action, is that models are more monitorable when working on difficult tasks. Simply increasing task difficulty increases a model's reliance on its CoT, which in turn makes the CoT more monitorable because it cannot be used for post-hoc rationalization.

摘要：关于思维链（CoT）可监控性（即监控器判断模型是否采取了不良行为的能力）的一个普遍假设是，模型在处理困难任务时更具可监控性。单纯增加任务难度会增加模型对思维链的依赖，进而使思维链更易于监控，因为它无法被用于事后合理化。

We find that this optimistic view often does not play out in practice. This paper presents the first systematic, empirical study of how monitorability varies with task difficulty and CoT reliance. In hint-based monitorability evaluations, which monitor for a model's usage of a biasing input feature, increasing CoT reliance does not improve monitorability, and can even reduce it by up to 30 percentage points.

我们发现这种乐观的观点在实践中往往并不成立。本文首次对可监控性如何随任务难度和思维链依赖程度的变化进行了系统的实证研究。在基于提示的可监控性评估中（即监控模型对偏差输入特征的使用情况），增加思维链依赖并不能提高可监控性，甚至可能使其降低多达 30 个百分点。

In some settings, this decrease is correlated with models generating longer CoTs for more difficult tasks; we propose a simple truncation heuristic that recovers up to 16 percentage points. Increased CoT reliance proves more helpful in secret-side-task evaluations, which adversarially prompt the model to complete a side task without the monitor noticing.

在某些设置中，这种下降与模型为更困难的任务生成更长的思维链有关；我们提出了一种简单的截断启发式方法，可以恢复多达 16 个百分点的性能。增加思维链依赖在秘密侧任务评估中被证明更有帮助，该评估通过对抗性提示诱导模型在不被监控器察觉的情况下完成侧任务。

There, increased CoT reliance eliminates a model's ability to complete the side task without verbalization. We observe other strategies for monitor evasion that are not diminished by increased CoT reliance. Overall, while increased CoT reliance can improve the narrow class of monitor errors caused by non-verbalization, it alone does not guarantee CoT monitorability.

在那种情况下，增加思维链依赖消除了模型在不进行口头表达的情况下完成侧任务的能力。我们观察到其他规避监控的策略并不会因思维链依赖的增加而减少。总的来说，虽然增加思维链依赖可以改善由非口头表达引起的一小类监控错误，但它本身并不能保证思维链的可监控性。