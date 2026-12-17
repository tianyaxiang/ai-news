---
title: "SkillRefiner: Offline Skill Refinement from Historical Agent Traces"
originalUrl: "https://arxiv.org/abs/2612.22969"
date: "2026-12-16T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2612.22969 (cs) [Submitted on 30 Sep 2026] Title: SkillRefiner: Offline Skill Refinement from Historical Agent Traces Authors: Anirudh Khatry, Calvin Smith, Greg Durrett, Isil Dillig, Graham Neubig.

计算机科学 > 人工智能 arXiv:2612.22969 (cs) [提交于 2026 年 9 月 30 日] 标题：SkillRefiner：基于历史智能体轨迹的离线技能优化。作者：Anirudh Khatry, Calvin Smith, Greg Durrett, Isil Dillig, Graham Neubig。

Abstract: Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment.

摘要：技能涵盖了帮助智能体解决复杂任务的程序性知识。现有的技能优化方法通过利用候选技能生成新的执行过程来改进这些指令，但在环境无法重现或监督仅在部署后才到位的情况下，这种方法可能成本高昂或不切实际。

We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster.

我们引入了 SkillRefiner，这是一种基于历史执行轨迹和观察结果来优化已部署智能体技能的离线方法。SkillRefiner 对长轨迹进行总结，对重复出现的行为和故障模式进行聚类，并从每个聚类中推导出针对性的修改方案。

Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review.

成功的聚类会强化有效行为，而故障聚类则会生成防护措施和程序性修正，并根据支持性证据进行核查。我们在电子表格操作、数学推理和生产环境拉取请求（pull-request）审查任务上对 SkillRefiner 进行了评估。

SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing refinement methods.

在所有设置中，SkillRefiner 的表现均优于大语言模型（LLM）和人工编写的技能，同时其使用的优化 Token 数量比同类优化方法减少了 1.4 到 42 倍。