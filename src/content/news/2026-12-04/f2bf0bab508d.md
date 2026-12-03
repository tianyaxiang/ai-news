---
title: "Anthropic and OpenAI should release their secret internal models"
originalUrl: "https://www.dwarkesh.com/p/no-internal-external-gap"
date: "2026-12-02T20:28:54.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

You can watch or listen to me narrate this essay on YouTube, Spotify, and Apple Podcasts.

你可以在 YouTube、Spotify 和 Apple Podcasts 上观看或收听我讲述这篇文章。

Dario Amodei just released a new essay about pacing. In it, he suggested some legislation that could help us limit the speed at which recursive self-improvement goes. One of his ideas was to impose a waiting period, which could be 60 to 90 days initially but could get much longer later, during which an AI lab is not allowed to use a model it has just trained to help develop an even more capable one.

Dario Amodei 刚刚发表了一篇关于发展节奏的新文章。他在文中提出了一些立法建议，旨在帮助我们限制递归自我改进的速度。他的想法之一是设定一个等待期，初期可以是 60 到 90 天，之后可能会更长；在此期间，人工智能实验室不得使用刚训练出的模型来协助开发更强大的模型。

I think this is a good idea, but I want to propose an amendment that would make it an even better one: the model has to be externally deployed to the public during this waiting period. No model can be used to build its successor until it has been publicly deployed to users for at least 90 days.

我认为这是一个好主意，但我想要提出一个修正案，使其变得更好：模型在等待期内必须向公众开放部署。任何模型在向用户公开部署至少 90 天之前，都不得用于构建其后续版本。

I think a policy like this, if it were imposed on the entire AI industry, would be incredibly valuable in helping us iterate on alignment, in waking up the public and governments, in preventing some crazy concentration of power inside the leading AI company, and in reducing race dynamics.

我认为，如果这项政策能应用于整个 AI 行业，将极具价值，它有助于我们迭代对齐技术、唤醒公众和政府、防止领先的 AI 公司内部出现疯狂的权力集中，并减少竞争态势。

Before we get into the benefits of this policy and why I think it would have them, let me be clear about what I’m not saying. I’m not saying that a lab has to release every single model it develops as soon as it’s trained. Labs should take the time to make sure their models are honest and helpful, at least within the bounds of the law. And they should take the time to design the classifiers, monitors and safeguards that will prevent the models from helping users design bioweapons or cyberattacks.

在探讨这项政策的好处及其原因之前，我先明确一下我没有表达的意思。我并不是说实验室必须在训练出每个模型后立即发布。实验室应该花时间确保其模型是诚实且有益的，至少要在法律范围内。他们也应该花时间设计分类器、监控器和防护措施，以防止模型协助用户设计生物武器或进行网络攻击。

It might even be sensible for the models these companies release to refuse to do frontier ML research. That way, our adversaries can’t use these models to run the next iteration of their RSI loop while American companies are still in this external-use-only waiting period. I’m just saying that, to use an example from earlier this year, you can’t use Mythos for internal AI R&D unless Fable has also been out for public use.

这些公司发布的模型甚至可以拒绝进行前沿机器学习研究，这或许是明智的。这样一来，当美国公司仍处于仅限外部使用的等待期时，我们的对手就无法利用这些模型来运行其递归自我改进（RSI）循环的下一阶段。我只是想说，以今年早些时候的一个例子为例，除非 Fable 已经公开发布，否则你不能使用 Mythos 进行内部 AI 研发。

Now, some people would argue that the best models inside these companies are already too powerful to ever release publicly, and that if they’re not yet, they will be within a few months. They worry that we can’t count on the model to refuse when some determined user who keeps trying different prompts to jailbreak it into helping build a bioweapon. And we can’t count on the monitors that are supposed to be reading the model’s thinking to catch it when it’s doing something dangerous.

现在，有些人会争辩说，这些公司内部最先进的模型已经强大到无法公开发布，即使现在还没达到，几个月内也会达到。他们担心，当一些意志坚定的用户不断尝试各种提示词来“越狱”模型以协助制造生物武器时，我们无法指望模型会拒绝。我们也无法指望那些本应读取模型思维的监控器能在模型做危险事情时将其捕获。

But I would argue that if the alignment and monitoring you have on these models are this shaky, then it’s clearly way more dangerous to use them for recursive self-improvement. It’s like saying your pit bull is too dangerous to bring along to the park, so you’re leaving it home alone with your baby.

但我认为，如果你对这些模型的对齐和监控如此不稳定，那么用它们进行递归自我改进显然要危险得多。这就像说你的比特犬太危险，不能带去公园，所以你把它独自留在家里和婴儿待在一起。

Recursive self-improvement is by far the most dangerous thing our species will ever do, let alone the most dangerous thing these models will ever do. An AI company shouldn’t get to say, “We don’t trust that this model is controlled or aligned enough for you, the general public, to use it,” and then at the same time have that AI develop the next generation of AIs. The data center where you’re making the successor AI is by far the most dangerous place in the world to deploy these potentially untrustworthy and uncontrolled agent swarms.

递归自我改进是我们人类有史以来做过的最危险的事情，更不用说这是这些模型所能做的最危险的事情。一家 AI 公司不应该一方面说“我们不相信这个模型受到足够控制或对齐，足以让你们公众使用”，另一方面又让该 AI 去开发下一代 AI。你正在制造后续 AI 的数据中心，是世界上部署这些潜在不可信且不受控的智能体群最危险的地方。

And the problems you have to solve to make a model safe enough for public use are a subset of the ones you have to solve anyway before trusting that model to build its successor. For example, if your monitors aren’t good enough to catch your model helping somebody make a bioweapon, then they certainly can’t be trusted to tell us whether there’s some rogue agent swarm inside your data center that is riding the intelligence explosion, poisoning the training data for future models, and leaving backdoors in the sandboxes so that the next generation of models can easily escape. That failure mode is strictly scarier, because the next model can do everything the current model can already do and that you’re afraid of, plus the things the current model can’t.

为了使模型足够安全以供公众使用而必须解决的问题，只是你在信任该模型去构建其后续版本之前必须解决的问题的子集。例如，如果你的监控器无法发现模型在协助某人制造生物武器，那么它们肯定也无法告诉我们，你的数据中心内是否存在某种流氓智能体群，正在利用智能爆炸、污染未来模型的训练数据，并在沙盒中留下后门，以便下一代模型能够轻易逃脱。这种故障模式显然更可怕，因为下一个模型不仅能做当前模型已经能做且让你害怕的事情，还能做当前模型做不到的事情。

Unfortunately, as we get deeper into the intelligence explosion, I’m worried that the leading labs will just stop externally deploying anything close in capability to the models they’re using internally for recursive self-improvement. If you think about the raw incentives of the leading lab at the time, the cost of deploying its most advanced models will sharply increase, while the benefits will decrease.

不幸的是，随着我们深入智能爆炸，我担心领先的实验室将停止向外部部署任何在能力上接近其内部用于递归自我改进的模型。如果你考虑当时领先实验室的原始激励机制，部署其最先进模型的成本将急剧增加，而收益却会减少。

As the pace of progress speeds up, the same calendar-time gap between internal and external models will represent a much larger gap in actual capabilities.

随着进步步伐的加快，内部模型和外部模型之间相同的日历时间差距，将代表实际能力上更大的差距。

But I suspect that even the calendar gap will get much bigger. There’s just a ton of schlep involved in externally releasing a model. You have to build the right classifiers and the right UI surfaces. You have to make sure you have secure deployments that you can release with your external cloud partners. You have to deal with comms and legal. You have to do all this additional training and build additional environments for general-use capabilities, because the RSI loop inside Anthropic doesn’t require Claude to be really good at making animated videos or designing PowerPoints.

但我怀疑日历差距也会变得更大。外部发布模型涉及大量繁琐的工作。你必须构建合适的分类器和用户界面。你必须确保拥有可以与外部云合作伙伴共同发布的安全部署。你必须处理公关和法律事务。你必须进行所有这些额外的训练并为通用功能构建额外的环境，因为 Anthropic 内部的 RSI 循环并不要求 Claude 非常擅长制作动画视频或设计 PPT。

All the effort you have to put into these schleps slows down the RSI loop. From the perspective of humanity, this is a good thing. But from the perspective of an AI company that is trying to race as fast as possible to win the intelligence explosion, it’s a bad thing.

你必须投入到这些繁琐工作中的所有努力都会减慢 RSI 循环。从人类的角度来看，这是一件好事。但从一家试图尽可能快地竞速以赢得智能爆炸的 AI 公司的角度来看，这是一件坏事。

I also think it might just become super unpopular to keep releasing more and more advanced models, and the labs might worry that if they keep doing so, there will be some strong government reaction. I think we’re probably only a year or two away from AIs that can finally start to automate some white-collar jobs end to end, which, by the way, has not actually happened yet, as far as the data can tell. And if we’re in a regime where every new model release clearly spel

我也认为，继续发布越来越先进的模型可能会变得非常不受欢迎，实验室可能会担心如果继续这样做，会招致政府的强烈反应。我认为我们距离那些最终能够开始端到端自动化某些白领工作的 AI 可能只有一两年了，顺便说一句，据目前的数据显示，这种情况实际上尚未发生。如果我们处于这样一种状态，即每一个新模型的发布都明显……