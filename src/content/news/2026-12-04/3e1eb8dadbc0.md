---
title: "Prelude 9B open European model"
originalUrl: "https://openeurollm.eu/blog/prelude-announcement"
date: "2026-12-03T17:32:51.000Z"
excerpt: false
---

# Prelude 9B open European model

We're proud to announce Prelude 9B, the first official model from the OpenEuroLLM consortium: a dense, text-only base model and the opening note of a new model family.

我们很荣幸地宣布推出 Prelude 9B，这是 OpenEuroLLM 联盟发布的首个官方模型：一个密集型、纯文本的基础模型，也是该新模型系列的开篇之作。

Fully open, end to end

此版本完全开放，端到端透明。

This release includes the base model, pre-anneal and post-anneal checkpoints (instruct pending), intermediate checkpoints, the training data, the training configuration and code, W&B training logs, and evaluation results — all under Apache 2.0.

本次发布包含基础模型、退火前和退火后检查点（指令微调版待定）、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评估结果——所有内容均采用 Apache 2.0 协议授权。

Prelude closely follows the Qwen 3 architecture (36 layers, dense decoder-only, untied embeddings, RoPE, WSD). It was trained on the European supercomputer Leonardo (CINECA) with 1,024 GPUs on approximately 10 trillion tokens, with a 256k SentencePiece BPE tokenizer we trained ourselves for European languages (a 128k variant is also available). It was trained with a context length of 4K which was extended to support 256k tokens.

Prelude 紧随 Qwen 3 架构（36 层、密集型仅解码器架构、非绑定嵌入、RoPE、WSD）。它是在欧洲超级计算机 Leonardo (CINECA) 上使用 1,024 个 GPU 对约 10 万亿个 token 进行训练的，并使用了我们专为欧洲语言自行训练的 256k SentencePiece BPE 分词器（另提供 128k 版本）。该模型最初以 4K 上下文长度进行训练，后扩展至支持 256k token。

The training data spans 35 languages with a strong European flavour, drawn from DCLM, Nemotron-CC, FinePDFs, HPLT 3.0, MultiSynt/MT, Starcoder, Olmo-mix, MegaMath and FineMath. The top-level mix is 80% English, math and code, with the remaining 20% spread across the other languages.

训练数据涵盖 35 种语言，具有浓厚的欧洲特色，来源包括 DCLM、Nemotron-CC、FinePDFs、HPLT 3.0、MultiSynt/MT、Starcoder、Olmo-mix、MegaMath 和 FineMath。顶层数据配比为 80% 的英语、数学和代码，其余 20% 分布在其他语言中。

On multilingual benchmarks, including Belebele, Global MMLU, INCLUDE, MultiBLiMP, xHellaSwag and more, Prelude ranks consistently among the strongest of the open models evaluated. On decontaminated English benchmarks, Prelude is broadly competitive with other fully open models at similar scale. We also report in-depth evaluations for German, Norwegian and Finnish.

在包括 Belebele、Global MMLU、INCLUDE、MultiBLiMP、xHellaSwag 等在内的多语言基准测试中，Prelude 的排名始终处于所评估开源模型的前列。在经过去污染处理的英语基准测试中，Prelude 与同等规模的其他完全开源模型相比具有广泛的竞争力。我们还针对德语、挪威语和芬兰语进行了深入评估。

A base model, not an assistant

这是一个基础模型，而非助手。

Prelude has not been instruction-tuned, aligned, or safety-filtered. It performs next-token prediction, has no refusal behaviour or conversational ability, and should not be deployed as a chatbot without further fine-tuning and safety mitigations. Performance is strongest in high-resource languages; fluency should not be mistaken for accuracy. It has a knowledge cutoff of end-2025 and no real-time access or tool use. It is intended as a research foundation for downstream fine-tuning, not for high-stakes decisions. We will be releasing a post-trained version in the next few weeks.

Prelude 未经过指令微调、对齐或安全过滤。它执行的是下一个 token 预测任务，不具备拒绝行为或对话能力，在未经进一步微调和安全缓解措施的情况下，不应将其部署为聊天机器人。其在资源丰富的语言中表现最强；不应将流畅度误认为是准确性。其知识截止日期为 2025 年底，且不具备实时访问或工具使用能力。它旨在作为下游微调的研究基础，而非用于高风险决策。我们将在未来几周内发布经过后训练的版本。

Prelude works out of the box with transformers, vLLM and SGLang. The model card, checkpoints, data, code, logs and scores are linked below.

Prelude 可直接与 transformers、vLLM 和 SGLang 配合使用。模型卡、检查点、数据、代码、日志和评分链接如下。

🔗 Models: prelude-base · prelude-pre-anneal  · prelude-post-anneal  · prelude-instruct (WIP, coming soon) 🔗 Code & logs: oellm-autoexp · W&B project (9B run)🔗 Data: training-data-catalogue · training-data-collection* · training-data-packer · data visualizations🔗 Evaluation: dashboards · scores  · oellm-eval framework  · JudgeArena · evals visualization

🔗 模型：prelude-base · prelude-pre-anneal · prelude-post-anneal · prelude-instruct（开发中，即将推出）🔗 代码与日志：oellm-autoexp · W&B 项目（9B 运行）🔗 数据：training-data-catalogue · training-data-collection* · training-data-packer · 数据可视化🔗 评估：仪表板 · 评分 · oellm-eval 框架 · JudgeArena · 评估可视化

*Data available for pre-annealing phase, still being packed for the annealing phase (coming soon).

*数据适用于预退火阶段，退火阶段的数据仍在打包中（即将推出）。

The OpenEuroLLM consortium is proudly co-funded by the European Union (Digital Europe Programme, grant agreement No 101195233).

OpenEuroLLM 联盟由欧盟（数字欧洲计划，拨款协议号 101195233）共同资助。