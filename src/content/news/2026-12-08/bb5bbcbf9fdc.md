---
title: "Harness Adapters for All, Now!"
originalUrl: "https://huggingface.co/blog/harness-adapters-for-all"
date: "2026-12-07T00:00:00.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

The community is training harness adapters to make open-weight models work better in the tools people already use. We’ll show what we learned from training Inkling 2 Mini adapters for six harnesses, how we chose tasks and evaluated the results, and how to use the same recipe to train an adapter for your own model and harness.

社区正在训练适配器（harness adapters），以使开源权重模型在人们现有的工具中表现更好。我们将展示从为六种适配器训练 Inkling 2 Mini 模型中学到的经验，包括我们如何选择任务、评估结果，以及如何使用相同的配方为您自己的模型和适配器进行训练。

Harness adapters are small sets of weights that you add to a language model to help it use a particular harness. They can improve performance in specific domains and help the model use the harness’s tools more efficiently. When an open-weight model has had little practice with your harness, it can spend more time figuring out how to use its tools by trial and error.

适配器是一组添加到语言模型中的小型权重，旨在帮助模型使用特定的适配环境。它们可以提高特定领域的性能，并帮助模型更高效地使用适配器的工具。当一个开源权重模型对您的适配环境缺乏练习时，它可能会花费更多时间通过反复试验来摸索如何使用这些工具。

For example, on Terminal-Bench 2.1, the Inkling 2 Mini Pi adapter solved 70.8% of the 89 tasks in at least one of three attempts, compared with 56.2% for the base model. Both used Pi at high reasoning effort with a one-hour limit per attempt. The training recipes are available to try.

例如，在 Terminal-Bench 2.1 测试中，Inkling 2 Mini Pi 适配器在三次尝试中至少有一次解决了 89 个任务中的 70.8%，而基础模型为 56.2%。两者均在“高推理努力”模式下使用 Pi，且每次尝试限时一小时。训练配方现已开放供尝试。

Community members are already building their own, including Hermes Agent adapters and 3D coding models, and you can browse ~200 published runs under the harness-adapter tag on the Hub. To see where to start, it helps to look at what the adapter learns during training.

社区成员已经在构建自己的适配器，包括 Hermes Agent 适配器和 3D 编码模型。您可以在 Hub 上通过 harness-adapter 标签浏览约 200 个已发布的运行记录。要了解从何处入手，观察适配器在训练过程中学到了什么会很有帮助。

It’s common to try the same model in Pi and Codex CLI and get different results. Each harness gives the model different prompts, tools, and ways to work through the task. In our harness adapter experiments, we kept the harness loop in place and trained a small set of extra weights, called a LoRA, while keeping the base weights frozen.

在 Pi 和 Codex CLI 中尝试同一个模型并获得不同结果是很常见的。每个适配环境都会为模型提供不同的提示词、工具和完成任务的方式。在我们的适配器实验中，我们保留了适配环境循环，并训练了一组额外的权重（称为 LoRA），同时保持基础权重冻结。

At inference, you can load the adapter alongside the base model and use the harness it trained in. You can also merge the weights and serve a single model to simplify deployment. During training, the harness runs a task in a sandbox and makes its normal model calls. A proxy records the tokens the model generates, and a verifier checks whether the result meets the task requirements, for example by running tests on a code change.

在推理时，您可以将适配器与基础模型一起加载，并使用它所训练的适配环境。您也可以合并权重并部署单个模型以简化流程。在训练期间，适配环境会在沙箱中运行任务并进行正常的模型调用。代理程序会记录模型生成的 Token，验证器则检查结果是否符合任务要求，例如通过对代码更改运行测试。

TRL’s asynchronous GRPO trainer learns from several attempts at the same task while the next attempts are already running. The reward gives successful attempts a higher score when they use fewer tool calls. In our Inkling-2-Mini recipe ablations (temperature 1.0, learning rate 1e-5), capping the length penalty on correct rollouts at 65,536 tokens and replacing the fixed 0.1 reward bonus with a term that decreases as tool calls increase, 0.1·clip(1 − n_calls/30, 0, 1), gave the best token efficiency without hurting downstream scores.

TRL 的异步 GRPO 训练器会在下一次尝试运行的同时，从同一任务的多次尝试中进行学习。当成功尝试使用的工具调用次数较少时，奖励机制会给予更高的分数。在我们的 Inkling-2-Mini 配方消融实验（温度 1.0，学习率 1e-5）中，将正确输出的长度惩罚上限设为 65,536 个 Token，并将固定的 0.1 奖励加分替换为随工具调用增加而减少的项（0.1·clip(1 − n_calls/30, 0, 1)），在不损害下游分数的情况下实现了最佳的 Token 效率。