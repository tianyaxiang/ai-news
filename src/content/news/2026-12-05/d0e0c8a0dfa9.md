---
title: "A diffusion model on the ESP32-S3 that draws butterflies in 3 seconds"
originalUrl: "https://dev.to/justinmclean/a-diffusion-model-on-the-esp32-s3-that-draws-butterflies-in-3-seconds-1g7i"
date: "2026-12-05T02:49:31.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# A diffusion model on the ESP32-S3 that draws butterflies in 3 seconds

This one draws butterflies from pure noise on an M5Stack CoreS3. It uses the same kind of method as Stable Diffusion, but in 0.17 M parameters and 8-bit integers, and takes about 3 seconds a butterfly, with nothing off the chip. Tap the screen for another.

这款设备能在 M5Stack CoreS3 上利用纯噪声绘制蝴蝶。它采用了与 Stable Diffusion 类似的方法，但参数量仅为 0.17 M，并使用 8 位整数运算，每绘制一只蝴蝶大约需要 3 秒，且无需任何外部芯片支持。点击屏幕即可绘制下一只。

The other models in this series (the recipe, sprite and card makers) are transformers that write one token at a time. This is a different kind of model with a different toolchain: a small convolutional network, quantised with Espressif's ESP-PPQ and run with their ESP-DL library.

该系列中的其他模型（如食谱、精灵和卡片生成器）是每次生成一个标记（token）的 Transformer 模型。而这是一种不同类型的模型，使用了不同的工具链：一个小型卷积神经网络，通过乐鑫的 ESP-PPQ 进行量化，并使用其 ESP-DL 库运行。

Getting it to work came down to three problems: getting good shapes from a network this small, keeping the colours right in 8 bits, and getting it fast. The code and model are here: esp32-diffusion on GitHub jmclean/esp32-diffusion on Hugging Face

要使其正常工作，主要面临三个问题：在如此小的网络中获得良好的形状、在 8 位精度下保持色彩准确，以及实现快速运行。代码和模型地址如下：GitHub 上的 esp32-diffusion 以及 Hugging Face 上的 jmclean/esp32-diffusion。

Forming, step by step
The app on the CoreS3
How diffusion works

逐步成形
CoreS3 上的应用程序
扩散模型的工作原理

A diffusion model learns to remove noise. In training you take a real picture, bury it in a random amount of noise, and ask the network to work out what was there. Do that over a million times, at every noise level from barely touched to pure static, and the network gets good at it.

扩散模型通过学习去除噪声来工作。在训练过程中，你取一张真实图片，将其埋入随机数量的噪声中，然后要求网络推断出原始图像。重复这一过程上百万次，涵盖从轻微干扰到纯静态噪声的各个级别，网络便能掌握这一技能。

To draw something new, you start from pure noise, which has no picture in it at all, and ask the network for its best guess. That guess is blurry, but it has a shape. You mix most of the noise back in, ask again, and repeat. Each step there's less noise and the guess gets sharper, until there's no noise left and you have a picture nobody drew.

要绘制新图像，你需要从纯噪声开始（其中完全不包含图像信息），并要求网络给出最佳猜测。这个猜测虽然模糊，但已经具备了形状。接着，你将大部分噪声重新混合进去，再次询问，如此循环。每一步噪声都会减少，猜测也会变得更清晰，直到噪声完全消失，你就得到了一张并非由人绘制的图片。

The animation above is that process. The app shows the network's guess after each step, so you can watch the shape appear and sharpen. How much noise there is at each point is set by a noise schedule. This uses the cosine schedule, where a is how much of the picture is left at time t: nearly 1 at t = 0, a clean picture, and nearly 0 at t = 1, pure noise:

上面的动画展示了这一过程。应用程序会显示每一步之后网络的猜测，因此你可以观察到形状的出现和锐化。每个时间点的噪声量由噪声调度（noise schedule）决定。这里使用了余弦调度，其中 a 表示在时间 t 时图像保留的比例：t = 0 时接近 1（清晰图像），t = 1 时接近 0（纯噪声）。

```python
def alphas_bar(t): # cosine schedule, t in [0, 1]; never exactly 0, so t = 1 can be undone
    return (torch.cos((t + 0.008) / 1.008 * math.pi / 2) ** 2).clamp(min=1e-4)
```

A noisy training picture is sqrt(a) * picture + sqrt(1 - a) * noise. The network is a UNet, the same shape Stable Diffusion uses at its core. It shrinks the picture down through a few levels, so later layers see the whole butterfly at once, then grows it back up. Skip connections carry the detail from each level on the way down straight across to the same level on the way up, so fine detail isn't lost.

一张带噪声的训练图片计算公式为：sqrt(a) * 图片 + sqrt(1 - a) * 噪声。该网络是一个 UNet，与 Stable Diffusion 核心使用的结构相同。它通过几个层级将图片缩小，使后续层能一次性看到整只蝴蝶，然后再将其放大。跳跃连接（skip connections）将下采样过程中每一层的细节直接传递到上采样过程中的对应层，从而确保精细细节不会丢失。

The training data
1,000 public domain (CC0) butterfly photos from the Smithsonian, from the huggan/smithsonian_butterflies_subset dataset. They're museum specimens photographed flat: every butterfly is face on, wings spread, in the middle of the frame. Each one goes on a white background, is padded to a square and scaled to 64 x 64. Colours follow the photos: mostly browns, yellows and whites, with few blues.

训练数据
来自史密森尼学会的 1,000 张公有领域 (CC0) 蝴蝶照片，取自 huggan/smithsonian_butterflies_subset 数据集。这些是博物馆标本的平拍图：每只蝴蝶都正面朝上、翅膀展开，位于画面中央。每张图片都置于白色背景上，填充为正方形并缩放至 64 x 64。颜色遵循原图：主要是棕色、黄色和白色，蓝色较少。

The trick: half a butterfly
The first network drew whole 64 x 64 butterflies (0.21 M parameters) and got muddy shapes: Butterflies are symmetrical. So the network now draws only the left half, 64 high and 32 wide, and the right half is its mirror image. That does two things. Half the pixels means the network can be twice as wide for the same work. And it never has to learn to make the two wings match.

诀窍：半只蝴蝶
第一个网络绘制完整的 64 x 64 蝴蝶（0.21 M 参数），但得到的形状模糊不清：蝴蝶是对称的。因此，现在的网络只绘制左半部分（高 64，宽 32），右半部分则是其镜像。这样做有两个好处：像素减半意味着在相同工作量下，网络可以加倍宽度；而且它无需学习如何让两只翅膀匹配。

Training learns from both halves of every photo, the right one mirrored so the body is on the right edge too:

训练过程会学习每张照片的两个半部分，右半部分经过镜像处理，使身体也位于右边缘：

```python
if half: # left halves, and right halves mirrored so the body is on the right edge too
    data = torch.cat([data[..., :width], data.flip(3)[..., :width]])
```

That's 2,000 halves from 1,000 photos. On the device, the mirroring is one line in the display code:
`rgb[r][c][k] = rgb[r][2 * W - 1 - c][k] = to_byte(img[(r * W + c) * 3 + k]);`
The half-image network gives the butterflies at the top of this post, with a third less work per step than the whole-image one. Every butterfly is exactly symmetrical, by design.

这相当于从 1,000 张照片中得到了 2,000 个半边图像。在设备上，镜像处理只需显示代码中的一行：`rgb[r][c][k] = rgb[r][2 * W - 1 - c][k] = to_byte(img[(r * W + c) * 3 + k]);`。这种半图像网络生成了本文开头的蝴蝶，且每一步的工作量比全图网络减少了三分之一。设计上，每只蝴蝶都绝对对称。

Is it copying?
With only 1,000 training photos, a model could just learn to reproduce them. I checked 128 generated butterflies against their nearest training half. The median distance is 0.31, the same as from a real butterfly to its nearest other real one. The closest matches are pale butterflies, close mostly because both are largely white background, and their wing patterns differ.

这是在复制吗？
仅有 1,000 张训练照片，模型可能会简单地学会复现它们。我将 128 只生成的蝴蝶与它们在训练集中最接近的半边进行了比对。中位距离为 0.31，这与真实蝴蝶到其最接近的另一只真实蝴蝶的距离相同。最接近的匹配是浅色蝴蝶，这主要是因为它们都有大面积的白色背景，而它们的翅膀图案各不相同。

A network ESP-DL can run
ESP-DL is Espressif's library for running neural networks on their chips. It runs a limited set of layers, so the UNet (unet.py) uses only convolutions, Swish (the activation function, x * sigmoid(x)), add, concat and nearest-neighbour upsampling. The network also needs to know how much noise is in the picture, the timestep. Larger diffusion models feed that in through extra layers, but here it goes in as a fourth input channel: a plane with every pixel set to t. That keeps the network at a single input:

ESP-DL 可运行的网络
ESP-DL 是乐鑫用于在其芯片上运行神经网络的库。它支持有限的层类型，因此 UNet (unet.py) 仅使用了卷积、Swish（激活函数，x * sigmoid(x)）、加法、拼接和最近邻上采样。网络还需要知道图片中的噪声量，即时间步长。大型扩散模型通过额外的层输入该信息，但在这里，它作为第四个输入通道输入：一个每个像素都设为 t 的平面。这使得网络保持单一输入：

```python
def with_t(x, t): # the timestep as a fourth channel, as the device feeds it
    return torch.cat([x, t.view(-1, 1, 1, 1).expand(-1, 1, *x.shape[2:])], 1)
```

Image 64 x 32 (left half), mirrored to 64 x 64
Channels 24, 48, 96
Parameters 169,731
Work per step 116 M multiply-adds
8-bit model 210 KB
Sampler DDIM, 10 steps, cosine schedule

图像 64 x 32（左半部分），镜像至 64 x 64
通道数 24, 48, 96
参数量 169,731
每步工作量 1.16 亿次乘加运算
8 位模型 210 KB
采样器 DDIM，10 步，余弦调度

Training is 20,000 steps of 64 halves, AdamW at a learning rate of 2e-3 with a one-cycle schedule, and an exponential moving average of the weights (a slowly updated copy, which gives smoother results than the weights at any one step). It takes 33 minutes on an M3 MacBook's GPU.

训练过程为 20,000 步，每步 64 个半边图像，使用 AdamW 优化器，学习率为 2e-3，采用单周期调度，并使用权重的指数移动平均（一种缓慢更新的副本，比单一步骤的权重能提供更平滑的结果）。在 M3 MacBook 的 GPU 上耗时 33 分钟。

Keeping the colours in 8 bits
The network trains with 32-bit floats, but the board runs it with 8-bit integers, which are faster and four times smaller but less exact. ESP-DL stores each tensor as int8 values with one power-of-two scale, so a weight of 0.0371 might become 0.0391. When the first network was converted to 8 bits, its butterflies turned blue. The small errors added up over the drawing steps. Two changes fixed it. Guessing the picture, not just the noise
At each step the network makes a guess, and the sampler works out the finished picture from it. The first network guessed the noise, which is the usu

在 8 位精度下保持色彩
网络使用 32 位浮点数进行训练，但开发板使用 8 位整数运行，后者速度更快、体积缩小为四分之一，但精度较低。ESP-DL 将每个张量存储为带有 2 的幂次缩放因子的 int8 值，因此 0.0371 的权重可能会变成 0.0391。当第一个网络转换为 8 位时，生成的蝴蝶变成了蓝色。微小的误差在绘制步骤中不断累积。通过两项更改解决了这个问题。猜测图片，而不仅仅是噪声：
在每一步中，网络都会做出一个猜测，采样器据此计算出最终图片。第一个网络猜测的是噪声，这通常是……