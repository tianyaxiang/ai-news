---
title: "Why dim software factories are the way forward"
originalUrl: "https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/"
date: "2026-12-11T18:23:07.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### Why dim software factories are the way forward

在20世纪80年代，大多数汽车的制造质量都不如今天。零件往往无法完美契合，下线时仍需返工。制造商追求的是产量，奉行的是“事后修复”的思维。

In the 1980s, most automobiles were not built as well as they are today. Often, the parts didn’t quite fit together, and they came off the assembly line still needing work. Manufacturers were building for volume, with a fix-at-the-end mindset.

随后，在1992年，雷克萨斯（丰田旗下的豪华品牌）播放了一则广告，展示了一个滚珠在车身接缝处滚动而不会卡住的画面。这则广告预示着一种转变：丰田不仅仅是在生产线末端加强了检查，而是彻底改造了整个工厂系统，从追求产量和事后修复转向了“一次做对”，无需返工。质量不再是速度的代价，而是速度的源泉。

Then, in 1992, Lexus (Toyota’s luxury brand) ran a commercial showing a ball bearing rolling across the seams of a car body without catching. The ad heralded a shift: Toyota wasn’t simply building in a better inspection at the end of the line. It had overhauled its entire factory system, moving from building for volume and fixing what broke to getting it right the first time, with no rework required. Quality wasn’t a tax on speed; it was the source of it.

软件行业正面临着编码智能体带来的类似挑战。美国国家经济研究局发布的一项研究发现，在开发人员采用自主智能体后，代码行数增加了2450%，但发布量仅增加了30%。我们已经非常擅长利用人工智能生成代码，却还没找到如何自信地交付这些代码的方法。

Software is facing similar challenges with coding agents. A study published by the National Bureau of Economic Research found that after developers adopted autonomous agents, lines of code rose 2,450% while releases rose just 30%. We’ve gotten very good at producing code with AI, but haven’t figured out how to ship it with confidence.

确保代码可交付的典型做法是让“人在回路”中进行检查。我交谈过的许多商业领袖仍然要求人工审查每一行代码，一些法规也对此有强制要求。但当人工智能体生成了10倍甚至100倍的代码时，审查人员无法阅读所有内容，他们开始依赖人工智能来代为检查。在沃顿商学院的研究中，参与者在人工智能正确时有93%的情况会采纳其建议，而在人工智能错误时，仍有80%的情况会采纳。仅靠人工审查无法成为安全网。

A typical response to ensuring code is ready to ship is having a “human in the loop” to check it. Many business leaders I talk to still require a human to review every line of code, and some regulations mandate it. But when AI agents create 10 or 100 times the code, reviewers can’t read everything, and they start deferring to AI to check it for them. In Wharton research, participants followed AI’s advice 93% of the time when it was right and still followed it 80% of the time when it was wrong. Human review alone can’t be the safety net.

工程师Addy Osmani描述了两个极端。在所谓的“明亮工厂”（light factory）中，人们保持在回路中并审查工作，这会拖慢一切进度，且无法应对智能体带来的海量工作。在“黑暗工厂”（dark factory）中，智能体发布无人阅读的代码，这在受监管的行业中可能是一个严重的问题。

Engineer Addy Osmani describes two ends of a spectrum. In what’s known as a light factory, people stay in the loop and review the work, which slows everything down and doesn't hold up at agent volume. In a dark factory, agents ship code that nobody reads, which can be a serious concern in regulated industries.

虽然目前只有5%的开发人员和工程经理使用智能体软件工厂，但34%的人预计他们的团队将在一年内采用。这些团队中的大多数最终会建立我所说的“昏暗工厂”（dim factory）：人们参与关键阶段并发挥作用，而其他一切环节则通过工程化手段确保质量。这种设计既能随智能体扩展，又能确保有人对交付成果负责。

While only 5% of developers and engineering managers use agentic software factories today, 34% expect their teams to adopt them within a year. Most of those teams will end up building what I call a “dim” factory: people are involved at the key stages, where they can make a difference, and quality is engineered into everything else. This design scales with agents and still leaves someone accountable for what ships.

丰田工厂车间还有另一项值得借鉴的做法：任何人都可以叫停生产线。发现问题的工人可以拉动绳索停止生产。这看起来成本很高，但实际上它提高了工厂的速度，因为在工位上发现的缺陷不会在下一环节中累积。智能体比人类更需要这种做法。它们不会犹豫，也不会疲倦，因此会不断在之前的基础上进行构建，导致小错误不断堆积。

Toyota’s factory floor had another practice that carries over: anyone could stop the line. A worker who spotted a problem could pull a cord and halt production. It looked expensive, but it actually made the factory faster, because a defect caught at its station never compounded at the next one. Agents need this practice even more than people do. They don’t hesitate and they don’t get tired, so they keep building on whatever came before, and small errors pile up.

简短的基准测试任务掩盖了这个问题，这就是为什么最近的一项分析发现，基准测试将智能体在真实代码库上的表现夸大了20倍甚至更多。由于错误会相互叠加，生产线必须在引入错误的瞬间停止，而不是在流程结束时。我们不能依赖智能体自己的判断来发现这些缺陷。

Short benchmark tasks hide this problem, which is why a recent analysis found that benchmarks overstate how well agents perform on real-world codebases by 20x or more. Because errors build on one another, the line has to stop the moment an error is introduced, instead of at the end of the process. We can’t rely on the agent’s own judgment to catch these defects.

在“昏暗工厂”中，人们预先决定软件必须做什么以及智能体被授权更改什么。当智能体工作时，检查机制会验证其是否保持在这些限制内，任何失败的检查都可以停止生产线。有三件事能让这种模式奏效。

In a dim factory, people decide up front what the software must do and what an agent is authorized to change. As the agent works, checks verify it stays within those limits, and any failed check can stop the line. Three things make that work.

1. 明确什么情况会停止生产线。预先定义清晰的触发条件：影响其他团队或客户的破坏性变更、试图修改智能体未被授权触及的内容，或智能体无法修复的检查失败。这些是需要人工介入的关键阶段，因为它们涉及的是风险决策，而非代码本身。

1. Be explicit about what stops the line. Define clear triggers up front: a breaking change that affects other teams or customers, an attempt to modify something the agent isn’t authorized to touch, or a failed check the agent can’t fix. Those are the key stages where a human needs to weigh in, because they’re decisions about risk, not code.

2. 确保检查是可信的。使用另一个人工智能来确认检查结果是不可靠的：研究人员发现，人工智能裁判在相同重复测试中改变判决的概率为7%到17%。相反，应使用确定性检查，即遵循固定规则并每次给出相同判决的检查方式，用于处理所有规则能捕捉到的问题。将智能体审查留给规则无法评估的内容（如意图和业务逻辑），并使用与编写代码时不同的模型。最重要的是，不要让智能体接触到检查机制：如果智能体可以编辑测试用例，它就能在不修复根本问题的情况下通过测试。

2. Make sure the checks are credible. Using another AI to confirm the check isn’t reliable: researchers have found that AI judges change their verdicts 7% to 17% of the time on identical reruns. Instead, use deterministic checks, which follow fixed rules and give the same verdict every time, for everything a rule can catch. Reserve agentic review for what rules can’t evaluate, such as intent and business logic, and use a different model from the one that wrote the code. Most importantly, keep the checks out of the agent’s reach: an agent that can edit the tests can pass them without fixing the underlying problem.

3. 为审查者留下审计追踪。当生产线停止时，为人工审查者提供一份清晰的记录，说明检查了什么、什么失败了以及智能体尝试了什么。这让他们能在几分钟内做出明智的决定，而不是重新阅读代码。同时，董事会、审计师和监管机构也能获得工厂按设计运行的证明。

3. Leave an audit trail for the reviewer. When the line stops, give the human reviewer a clear record of what was checked, what failed, and what the agent tried. That lets them make an informed decision in minutes instead of rereading the code. Meanwhile, boards, auditors, and regulators get proof that the factory works as designed.

工厂能运行得有多“昏暗”，取决于风险程度。在失败代价高昂或工作受到严格监管的地方，应增加更多的停止点并保持更多的“灯光”。在当今的智能体编码环境中，代码充裕但信心匮乏。领导者可能会信任说“变更已准备就绪”的工程师，但信心来自于看到工厂检查了什么，以及为什么剩余的风险是可以接受的。对于“谁在回路中？”这个问题，这比点击批准的最后一个人的名字要好得多。

How dim you can run a factory depends on the stakes. Where failure is costly or the work is regulated, add more stops and keep more lights on. In today’s agentic coding landscape, code is abundant and confidence is scarce. A leader may trust the engineer who says a change is ready, but confidence comes from seeing what the factory checked and why the remaining risk is acceptable. That’s a better answer to “Who’s in the loop?” than the name of the last person who clicked approve.

如需了解更多关于Sonar和SonarQube平台的信息，请访问sonar.com。此内容由Sonar制作，并非由《麻省理工科技评论》编辑部撰写。

To learn more about Sonar and the SonarQube platform, please visit sonar.com. This content was produced by Sonar. It was not written by MIT Technology Review’s editorial staff.