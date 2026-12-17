---
title: "MPMMine Leaderboard: a platform for systematic evaluation of Mathematical Programming model mining algorithms"
originalUrl: "https://arxiv.org/abs/2612.23039"
date: "2026-12-16T05:00:00.000Z"
excerpt: false
---

Computer Science > Machine Learning arXiv:2612.23039 (cs) [Submitted on 9 Oct 2026] Title: MPMMine Leaderboard: a platform for systematic evaluation of Mathematical Programming model mining algorithms Authors: Tomasz P. Pawlak, Rafał Stachowiak.

计算机科学 > 机器学习 arXiv:2612.23039 (cs) [提交于 2026 年 10 月 9 日] 标题：MPMMine 排行榜：一个用于系统评估数学规划模型挖掘算法的平台 作者：Tomasz P. Pawlak, Rafał Stachowiak。

Abstract: Constraint Acquisition and Mathematical Programming (MP) model mining from domain knowledge artifacts have been reported in ways that are hard to compare and reproduce. This is due to the absence of broadly accepted experimental protocols, the use of bespoke benchmarks, ad-hoc quality measures, incompatible data formats, and differing MP model representations.

摘要：从领域知识工件中进行约束获取和数学规划（MP）模型挖掘的研究，其报告方式往往难以进行比较和复现。这是由于缺乏广泛认可的实验协议、使用了定制的基准测试、临时性的质量度量、不兼容的数据格式以及不同的 MP 模型表示方法所致。

This paper presents the MPMMine Leaderboard, a benchmarking and reporting platform that supports fair, reproducible, and statistically grounded comparisons of MP model-discovery approaches based on a common experimental basis. It runs each algorithm inside an isolated container, using a lightweight adapter to map standardized training data into implementation-specific input formats and to translate the mined MP models back into MiniZinc.

本文介绍了 MPMMine 排行榜，这是一个基准测试和报告平台，旨在基于共同的实验基础，支持对 MP 模型发现方法进行公平、可复现且具有统计学依据的比较。它在隔离的容器中运行每种算法，并使用轻量级适配器将标准化训练数据映射为特定于实现的输入格式，并将挖掘出的 MP 模型转换回 MiniZinc。

Benchmarks come from the MPMMine dataset and can be executed either locally or on distributed clusters via Slurm. Evaluation uses k-fold cross validation over multiple ground-truth formulations, parameter instances, and training-set sizes, yielding informative measures along with aggregated means and confidence intervals.

基准测试来自 MPMMine 数据集，可以在本地执行，也可以通过 Slurm 在分布式集群上执行。评估过程使用 k 折交叉验证，涵盖多种基准真值公式、参数实例和训练集规模，从而得出信息丰富的度量指标以及汇总的平均值和置信区间。

The platform enables researchers to study how much MP model structure can be recovered from different types of domain knowledge, such as solutions, non-solutions, natural-language descriptions, and combinations of these artifacts. It also provides an evaluation infrastructure for testing new methods against established results, supporting regression testing, ablation studies, and reproducibility.

该平台使研究人员能够研究从不同类型的领域知识（如解、非解、自然语言描述以及这些工件的组合）中可以恢复多少 MP 模型结构。它还提供了一个评估基础设施，用于根据既定结果测试新方法，支持回归测试、消融研究和可复现性。

It allows controlled comparisons of otherwise incompatible implementations of entirely different approaches, including symbolic methods, evolutionary search, formal techniques, and generative AI.

它允许对原本不兼容的、完全不同的方法实现进行受控比较，包括符号方法、进化搜索、形式化技术和生成式人工智能。