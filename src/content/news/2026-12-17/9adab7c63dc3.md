---
title: "Beyond Getting It Done: Decoupling What Agents Achieve from How They See and Act"
originalUrl: "https://arxiv.org/abs/2612.22981"
date: "2026-12-16T05:00:00.000Z"
excerpt: false
---

Computer Science > Artificial Intelligence arXiv:2612.22981 (cs) [Submitted on 2 Oct 2026] Title:Beyond Getting It Done: Decoupling What Agents Achieve from How They See and Act Authors:Luyang Si, Dongsheng Ma, Zhixiong Han, Leyi Pan, Lijie Wen

计算机科学 > 人工智能 arXiv:2612.22981 (cs) [提交于 2026 年 10 月 2 日] 标题：超越完成任务：将智能体取得的成就与其感知和行动方式解耦 作者：Luyang Si, Dongsheng Ma, Zhixiong Han, Leyi Pan, Lijie Wen

Abstract: Task completion and visually grounded interface control are related but distinct objectives for computer-use agents. When an agent fails a computer task, the outcome alone does not reveal whether the difficulty lies in solving the task or interacting with its interface.

摘要：对于计算机使用智能体而言，任务完成和基于视觉的界面控制是相关但不同的目标。当智能体在计算机任务中失败时，仅凭结果无法揭示困难在于解决任务本身，还是在于与界面的交互。

We introduce ScreenPlay, a benchmark of 90 tasks from six native open-source game projects, with screenshot observations, keyboard-and-mouse control, and native outcome verification. For 45 tasks, we additionally provide natural-language states and bounded symbolic actions while preserving the initial scenarios, game rules, and goals.

我们引入了 ScreenPlay，这是一个包含来自六个原生开源游戏项目的 90 项任务的基准测试，具有屏幕截图观察、键盘鼠标控制和原生结果验证功能。对于其中的 45 项任务，我们在保留初始场景、游戏规则和目标的同时，额外提供了自然语言状态和有界符号动作。

Across five evaluated models, changing the interface changes the winner---even though every model improves. On the 45 paired tasks, GPT-6 Sol leads GUI execution at 84.4\%, yet its improved text score of 86.7\% ranks last among the five models; DeepSeek V4.1 Flash rises from 75.6\% to lead in text at 95.6\%.

在五个被评估的模型中，改变界面会改变获胜者——尽管每个模型都有所进步。在 45 项配对任务中，GPT-6 Sol 以 84.4% 的成绩在 GUI 执行方面领先，但其改进后的文本得分为 86.7%，在五个模型中排名垫底；DeepSeek V4.1 Flash 则从 75.6% 上升至 95.6%，在文本任务中处于领先地位。

These aggregate gains also conceal opposing task-level effects: every model improves on Net, whereas four of five decline on Fifteen. The interface therefore shapes both the challenge agents face and the strengths the benchmark rewards.

这些总体收益也掩盖了相反的任务级影响：每个模型在 Net 任务上都有所改进，而五个模型中有四个在 Fifteen 任务上表现下降。因此，界面既塑造了智能体面临的挑战，也决定了基准测试所奖励的优势。