---
title: "Moving Closer Turned Out Simpler: A Symmetry Test for s > 1 — Only the Class Threshold Collapses"
originalUrl: "https://dev.to/ezrazhao/moving-closer-turned-out-simpler-a-symmetry-test-for-s-1-only-the-class-threshold-collapses-3ij4"
date: "2026-12-06T02:23:16.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### 1. Problem and background
When I measured zooming out (s < 1) in the 2026-10-20 article, I left an untested prediction in the limitations: I had only measured moving farther away, never closer. By symmetry, I guessed that moving closer would make the area thresholds relatively looser and the morphology kernel relatively finer, and that the dominant failure would switch to large targets leaving the frame and overlapping targets merging. This article settles that debt. The verdict: the prediction was one-third right and two-thirds wrong, and the wrong parts are the more useful ones.

在 2026 年 10 月 20 日的文章中，当我测量缩小（s < 1）时，我在局限性部分留下了一个未经测试的预测：我只测量了移远的情况，从未测量过移近。根据对称性，我猜测移近会使面积阈值相对宽松，形态学核相对精细，并且主要的失效模式会转变为大型目标离开画面以及重叠目标合并。本文旨在解决这一遗留问题。结论是：该预测三分之一正确，三分之二错误，而错误的部分反而更有用。

First, "moving closer" has to be split into two experiments, or the results lie. A camera moving closer to the same flower bed does two different things: each target grows on the sensor (geometric scaling), and the frame can no longer hold the whole scene (framing loss). The earlier study grew the canvas together with the image, which measures pure geometric scaling — nothing can leave a frame that grows. To measure framing, the frame must stay pinned at 1280×960 while the image is enlarged and only the centre is kept.

首先，“移近”必须拆分为两个实验，否则结果会失真。摄像机移近同一花坛会产生两种不同的效果：每个目标在传感器上变大（几何缩放），且画面无法再容纳整个场景（取景损失）。之前的研究将画布与图像同步放大，这测量的是纯粹的几何缩放——在不断扩大的画面中，没有任何东西会离开视野。为了测量取景效果，画面必须固定在 1280×960，同时图像放大并仅保留中心部分。

### 2. Measurements
2.1 Part E with fixed parameters: one plateau, failure in a single direction. Set against the zoom-out direction, the shape is entirely different. Zooming out, fixed parameters produced a three-stage collapse (0.931 → 0.402 → 0.082 → 0.012 → 0), each stage failing for a different reason. Zooming in, there is exactly one step: at s=1.5, 21 large buds cross the fixed 900 threshold and are relabelled as blooms; by s=2.0 all 76 buds have migrated, and F1 pins at 0.6381 and never moves again — the detection count stays at 210 throughout, and the plateau's 76 false positives and 76 false negatives all come from the relabelling (each migrated bud contributes one false bloom and one missed bud).

2.1 E 部分（固定参数）：一个平台期，单一方向的失效。与缩小方向相比，其形态完全不同。在缩小过程中，固定参数导致了三个阶段的崩溃（0.931 → 0.402 → 0.082 → 0.012 → 0），每个阶段的失效原因各不相同。而在放大过程中，只有一个步骤：在 s=1.5 时，21 个大型花蕾超过了固定的 900 阈值，被重新标记为花朵；到 s=2.0 时，所有 76 个花蕾都已迁移，F1 值固定在 0.6381 且不再变化——检测总数始终保持在 210，平台期的 76 个误报和 76 个漏报均来自重新标记（每个迁移的花蕾贡献了一个错误的花朵标记和一个漏检的花蕾）。

2.2 Ablation: of three parameters, only one is doing any work. This is the starkest asymmetry with the zoom-out direction. Zooming out, the three parameters hit their limits in sequence as the size ratios closed in, skipping any one of them left a stage of collapse behind, and full scaling was the only fix. Zooming in, correcting the classification threshold alone by s² restores a perfect score at all three scales, and the other two parameters make no difference to a single digit.

2.2 消融实验：三个参数中，只有一个在起作用。这是与缩小方向最明显的非对称性。在缩小过程中，随着尺寸比例的逼近，三个参数依次达到极限，忽略其中任何一个都会导致一个崩溃阶段，只有完全缩放才能解决问题。而在放大过程中，仅通过 s² 校正分类阈值即可在所有三个尺度上恢复完美分数，而其他两个参数对结果没有任何影响。