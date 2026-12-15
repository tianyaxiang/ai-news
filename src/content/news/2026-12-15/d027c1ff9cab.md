---
title: "Building Robust and Domain-Adapted Tabular Foundation Models"
originalUrl: "https://huggingface.co/blog/ibm-research/rad-tfm"
date: "2026-12-15T15:13:08.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### Building Robust and Domain-Adapted Tabular Foundation Models

**Back to Articles Building Robust and Domain-Adapted Tabular Foundation Models Enterprise Article Published December 15, 2026 Upvote 3 Matthew Peroni mhperoni Follow ibm-research Vadim Sheinin vadimsheinin Follow ibm-research Daby Sow dms45 Follow ibm-research Nicholas Fuller nfuller Follow ibm-research Identifying and addressing systematic model weaknesses through adaptive synthetic data generation**

返回文章：构建稳健且领域自适应的表格基础模型。企业文章，发布于 2026 年 12 月 15 日。点赞 3。作者：Matthew Peroni、Vadim Sheinin、Daby Sow、Nicholas Fuller（IBM 研究院）。通过自适应合成数据生成来识别并解决系统性模型缺陷。

**Overview Tabular foundation models are transforming predictive machine learning, offering the potential to replace hundreds of individually trained models with a single, general-purpose foundation model. Across domains such as healthcare, finance, and engineering, TFMs offer the promise of both stronger predictive performance and substantially reduced model development and management overhead. This makes powerful predictive capabilities easier to integrate into existing workflows, even for teams without dedicated data scientists or ML engineers.**

概述：表格基础模型（TFM）正在改变预测性机器学习，它有望用单一的通用基础模型取代数百个单独训练的模型。在医疗保健、金融和工程等领域，TFM 不仅承诺提供更强的预测性能，还能大幅降低模型开发和管理的开销。这使得强大的预测能力更容易集成到现有工作流程中，即使对于没有专门数据科学家或机器学习工程师的团队也是如此。

**But even the strongest foundation models have weaknesses and blind spots. This led us to ask: what if we could systematically uncover these blind spots, address them through targeted training, and tailor these models to the unique demands of different industries? In our NeurIPS 2026 work, we introduce RAD-TFM, a novel framework that unlocks the full potential of synthetic data by intelligently adapting the training distribution to both the capabilities of the model and the characteristics of real-world applications.**

然而，即使是最强大的基础模型也存在弱点和盲点。这促使我们思考：如果我们能系统地发现这些盲点，通过针对性训练来解决它们，并根据不同行业的独特需求定制这些模型，会怎样？在我们的 NeurIPS 2026 研究中，我们引入了 RAD-TFM，这是一个全新的框架，它通过将训练分布智能地适配到模型能力和现实世界应用特征上，释放了合成数据的全部潜力。

**We outperform leading predictive models by up to 10.8 percentage points in normalized AUC using less than 0.1% of the original pretraining data volume, and demonstrate how targeted synthetic training can increase a frontier model's win rate from 12% to 92% on previously challenging prediction tasks. Extending our approach to NVIDIA's frontier tabular foundation model, Kumo, we uncover a surprisingly nuanced weakness in its ability to interpret the information encoded in patterns of missing data.**

我们使用不到原始预训练数据量 0.1% 的数据，在归一化 AUC 指标上超越了领先的预测模型高达 10.8 个百分点，并展示了针对性的合成训练如何将前沿模型在以往具有挑战性的预测任务上的胜率从 12% 提高到 92%。将我们的方法扩展到 NVIDIA 的前沿表格基础模型 Kumo 时，我们发现它在解读缺失数据模式中编码的信息方面存在一个令人惊讶的细微弱点。

**Through targeted synthetic training, we turn this weakness into a relative strength without compromising general-purpose performance. We have validated the real-world impact of this approach across applications in healthcare and enterprise use cases in financial services. Our findings point toward a new paradigm for foundation model development: building more capable, reliable, and specialized foundation models not simply by training on more data, but by deliberately designing the data on which they learn.**

通过针对性的合成训练，我们将这一弱点转化为相对优势，且未损害其通用性能。我们已经在医疗保健应用和金融服务企业用例中验证了该方法的实际影响。我们的研究结果指向了基础模型开发的一种新范式：构建更强大、更可靠、更专业的模型，不再仅仅通过训练更多数据，而是通过刻意设计它们所学习的数据来实现。

**The rise of tabular foundation models Over the past few years, research in tabular classification and regression has undergone a paradigm shift, mirroring developments in other areas of machine learning. A field long dominated by linear models, decision trees, gradient boosting, and task-specific feature engineering is increasingly turning its attention to transformer-based foundation models that can make predictions on previously unseen tabular datasets through in-context learning.**

表格基础模型的兴起：在过去几年中，表格分类和回归领域的研究经历了范式转移，反映了机器学习其他领域的发展。这个长期由线性模型、决策树、梯度提升和特定任务特征工程主导的领域，正日益将注意力转向基于 Transformer 的基础模型，这些模型可以通过上下文学习对以前未见的表格数据集进行预测。

**However, the story of tabular foundation models (TFMs) diverges in an important way from that of foundation models in other domains. Whereas language models can be pretrained on enormous quantities of text collected from the internet, the breakthrough demonstrated by TabPFN in 2022 relied on large-scale generation of synthetic tabular datasets. This approach opens the door to a degree of control over foundation model training that is difficult to achieve in other domains.**

然而，表格基础模型（TFM）的发展历程与其他领域的基础模型有一个重要的不同之处。语言模型可以在从互联网收集的海量文本上进行预训练，而 2022 年 TabPFN 展示的突破则依赖于大规模生成合成表格数据集。这种方法为基础模型训练提供了一种在其他领域难以实现的控制程度。

**In traditional supervised machine learning, every new prediction task requires fitting a model. In-context learning offers a different approach: a single pretrained model receives the labeled training samples (the context) and the unlabeled test samples together, and directly predicts the unknown targets without updating its weights. Modern TFMs can often match or outperform strong conventional methods without task-specific training or extensive hyperparameter optimization.**

在传统的监督式机器学习中，每一个新的预测任务都需要拟合一个模型。上下文学习提供了一种不同的方法：单一的预训练模型同时接收带标签的训练样本（上下文）和未带标签的测试样本，并直接预测未知目标，而无需更新其权重。现代 TFM 通常无需特定任务的训练或大量的超参数优化，即可匹配或超越强大的传统方法。

**How can we train a single model to infer the relationships between features and targets across such a diverse collection of prediction problems? How do tabular foundation models learn? A TFM is pretrained on potentially millions of distinct learning tasks rather than on observations from one dataset. Each task is split into context and query samples, and the model learns to predict the withheld query targets from the labeled context.**

我们如何训练单一模型来推断如此多样化的预测问题中特征与目标之间的关系？表格基础模型是如何学习的？TFM 是在数百万个不同的学习任务上进行预训练的，而不是在单个数据集的观测值上进行训练。每个任务被分为上下文样本和查询样本，模型学习从带标签的上下文中预测被保留的查询目标。

**Architectures such as TabPFN V2 and TabICL implement this process using different mechanisms for representing tables and attending across observations. Despite their architectural differences, they share a central idea: train a model to learn from examples, rather than to solve one particular prediction problem.**

TabPFN V2 和 TabICL 等架构使用不同的机制来表示表格并在观测值之间进行注意力分配，从而实现这一过程。尽管架构不同，但它们共享一个核心理念：训练模型从示例中学习，而不是解决某一个特定的预测问题。

**One of the most successful approaches to generating these learning tasks uses structural causal models (SCMs), which describe the relationships between variables. Consider a randomly initialized multilayer perceptron, in which each neuron represents a variable. We select some of the variables as observed features and another as the prediction target. Repeatedly sampling inputs and propagating them through the network produces the rows of a synthetic dataset.**

生成这些学习任务最成功的方法之一是使用结构因果模型（SCM），它描述了变量之间的关系。考虑一个随机初始化的多层感知机，其中每个神经元代表一个变量。我们选择一些变量作为观测特征，另一个作为预测目标。重复采样输入并通过网络传播，即可生成合成数据集的行。

**By varying the configuration of the generator, we can control characteristics such as the complexity of feature-target relationships, the amount of noise, the types of features, and the presence of missing values. Traditionally, the distribution over these configurations is designed before training and held fixed. But even a carefully constructed and highly diverse training distribution may not adequately represent the learning tasks that a model will encounter.**

通过改变生成器的配置，我们可以控制特征-目标关系的复杂性、噪声量、特征类型以及缺失值的存在等特性。传统上，这些配置的分布是在训练前设计并保持固定的。但是，即使是精心构建且高度多样化的训练分布，也可能无法充分代表模型将要遇到的学习任务。