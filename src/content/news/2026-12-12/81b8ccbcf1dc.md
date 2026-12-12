---
title: "What Is Test-Time Training (TTT), and How Does It Work?"
originalUrl: "https://dev.to/rigalpatel001/what-is-test-time-training-ttt-and-how-does-it-work-18id"
date: "2026-12-12T11:02:56.000Z"
excerpt: false
---

What if a machine learning model could learn from incoming data even when the correct labels are unavailable? This is the central idea behind Test-Time Training.

如果机器学习模型即使在没有正确标签的情况下也能从输入数据中学习，会怎样？这就是测试时训练（Test-Time Training, TTT）背后的核心思想。

1. Beyond conventional inference
Most machine learning models follow a familiar workflow: Train a model using a training dataset. Optimise its parameters. Save the trained model. Use the model to make predictions on new data. During conventional inference, the model uses its learned parameters without updating them. Test-Time Training (TTT) explores a different approach: allowing a model to adapt using unlabelled test inputs before producing its main prediction. TTT was introduced as a method for improving model performance under distribution shift. The interesting part is that this adaptation does not require ground-truth labels for the main prediction task.

1. 超越传统的推理
大多数机器学习模型遵循一种熟悉的流程：使用训练数据集训练模型；优化其参数；保存训练好的模型；使用模型对新数据进行预测。在传统推理过程中，模型使用其已学习的参数而不进行更新。测试时训练（TTT）探索了一种不同的方法：允许模型在产生主要预测之前，利用未标记的测试输入进行自我调整。TTT 作为一种在分布偏移下提高模型性能的方法被引入。有趣的是，这种调整不需要主要预测任务的真实标签。

2. The central idea behind TTT
The key to Test-Time Training is that the model learns two tasks during training:
Main task: The actual task we want the model to perform, such as image classification.
Auxiliary task: An additional self-supervised task that provides a learning signal without requiring manually assigned labels.
The auxiliary task is important because the model will use it again during inference to adapt to incoming test data. This creates a connection between training and test-time adaptation.

2. TTT 背后的核心思想
测试时训练的关键在于模型在训练过程中学习两项任务：
主要任务：我们希望模型执行的实际任务，例如图像分类。
辅助任务：一项额外的自监督任务，它在不需要手动分配标签的情况下提供学习信号。
辅助任务之所以重要，是因为模型在推理过程中会再次使用它来适应输入的测试数据。这在训练和测试时调整之间建立了联系。

3. How does TTT work during training?
Let's consider an image classification model. During training, the model receives labelled images for the main classification task. At the same time, it learns an auxiliary self-supervised task. For example, the auxiliary task might involve predicting the rotation applied to an image. The model therefore learns from two objectives:
Main classification objective: Predict the correct image class using its ground-truth label.
Auxiliary self-supervised objective: Learn to solve an additional task using automatically generated supervision.
Both tasks contribute to training the model. The important idea is that the auxiliary task prepares the model for adaptation later.

3. TTT 在训练期间是如何工作的？
让我们考虑一个图像分类模型。在训练期间，模型接收用于主要分类任务的标记图像。同时，它学习一项辅助自监督任务。例如，辅助任务可能涉及预测应用于图像的旋转角度。因此，模型从两个目标中学习：
主要分类目标：使用真实标签预测正确的图像类别。
辅助自监督目标：学习使用自动生成的监督信息来解决额外任务。
这两项任务都有助于训练模型。重要的思想是，辅助任务为模型后续的调整做好了准备。

4. What happens during test-time adaptation?
This is where TTT differs from conventional inference. When an unlabelled test image arrives:
The image is passed through the auxiliary self-supervised task.
The model calculates the auxiliary task's loss.
The loss is backpropagated through selected model parameters.
An optimisation step updates those parameters.
The adapted model produces its main prediction.
Notice something important: The model does not need the correct classification label to perform this adaptation. It uses the self-supervised objective as its learning signal.

4. 测试时调整期间会发生什么？
这就是 TTT 与传统推理不同的地方。当一张未标记的测试图像到达时：
图像通过辅助自监督任务进行处理。
模型计算辅助任务的损失。
损失通过选定的模型参数进行反向传播。
优化步骤更新这些参数。
调整后的模型产生其主要预测。
注意一个重要点：模型不需要正确的分类标签来执行这种调整。它使用自监督目标作为其学习信号。

5. Why is the auxiliary task important?
The auxiliary task provides the self-supervised learning signal used during adaptation. However, not every self-supervised objective is necessarily suitable. A useful auxiliary task should provide meaningful learning information about the input data. If the adaptation objective encourages changes that do not support the main task, the model may not improve its predictions. This is an important research consideration: adapting a model and improving its main-task performance are not necessarily the same thing. The choice of auxiliary objective therefore matters.

5. 为什么辅助任务很重要？
辅助任务提供了在调整过程中使用的自监督学习信号。然而，并非每个自监督目标都一定适用。一个有用的辅助任务应该提供关于输入数据的有意义的学习信息。如果调整目标鼓励的变化不支持主要任务，模型可能无法改善其预测。这是一个重要的研究考量：调整模型与提高其主要任务性能并不完全是一回事。因此，辅助目标的选择至关重要。

6. What are the main benefits and challenges?
Potential benefits: Uses unlabelled test data for adaptation; Does not require ground-truth labels during the adaptation process; Provides a way to update selected model parameters during inference; Allows researchers to investigate different self-supervised objectives.
Challenges: The auxiliary objective may not align perfectly with the main task; Updating model parameters introduces additional computation during inference; Adaptation can sometimes negatively affect the learned representation; The effectiveness of adaptation can vary across different distribution shifts.
These challenges make the design and evaluation of TTT methods an important research area.

6. 主要的益处和挑战是什么？
潜在益处：利用未标记的测试数据进行调整；在调整过程中不需要真实标签；提供了一种在推理过程中更新选定模型参数的方法；允许研究人员研究不同的自监督目标。
挑战：辅助目标可能无法与主要任务完美对齐；更新模型参数会在推理过程中引入额外的计算；调整有时会对已学习的表示产生负面影响；调整的有效性在不同的分布偏移下可能会有所不同。
这些挑战使得 TTT 方法的设计和评估成为一个重要的研究领域。

7. How does this connect to my research?
In my research project, I investigated different ways of providing the auxiliary learning signal for Test-Time Training. I implemented and evaluated:
Rotation-Based TTT: Uses rotation prediction.
TTT++: Uses contrastive learning and feature alignment.
MAE-Based TTT: Uses masked image reconstruction.
MAE+SimCLR: Combines reconstruction and contrastive learning.
Each approach provides a different self-supervised objective for adapting the model. In the upcoming articles, I'll examine these methods individually, starting with rotation-based self-supervision.

7. 这与我的研究有何联系？
在我的研究项目中，我调查了为测试时训练提供辅助学习信号的不同方法。我实现并评估了：
基于旋转的 TTT：使用旋转预测。
TTT++：使用对比学习和特征对齐。
基于 MAE 的 TTT：使用掩码图像重建。
MAE+SimCLR：结合了重建和对比学习。
每种方法都为调整模型提供了不同的自监督目标。在接下来的文章中，我将逐一审视这些方法，首先从基于旋转的自监督开始。

8. Key takeaways
Test-Time Training allows a model to adapt during inference. The model learns both a main task and an auxiliary self-supervised task during training. At test time, the auxiliary task provides a learning signal from unlabelled inputs. Selected model parameters are updated before the main prediction. The auxiliary objective is important because adaptation does not automatically guarantee improved performance. The central idea behind TTT is simple but powerful: use the information available in unlabelled test data to adapt a model before asking it to make its prediction.

8. 关键要点
测试时训练允许模型在推理过程中进行调整。模型在训练期间同时学习主要任务和辅助自监督任务。在测试时，辅助任务从未标记的输入中提供学习信号。选定的模型参数在进行主要预测之前会被更新。辅助目标很重要，因为调整并不自动保证性能的提升。TTT 背后的核心思想简单而强大：在要求模型做出预测之前，利用未标记测试数据中可用的信息来调整模型。

What's next?
In the next article, I'll explore Rotation-Based Test-Time Training and explain how predicting the rotation of an image can provide a self-supervised learning signal. A question for the machine learning community: What do you think is the most important challenge in Test-Time Training: choosing the right auxiliary objective or controlling how much the model adapts?

接下来是什么？
在下一篇文章中，我将探讨基于旋转的测试时训练，并解释预测图像旋转如何提供自监督学习信号。向机器学习社区提一个问题：您认为测试时训练中最重要的挑战是什么：是选择正确的辅助目标，还是控制模型的调整幅度？