---
title: "OpenAI’s new water and power numbers are missing the big picture"
originalUrl: "https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures"
date: "2026-12-12T17:24:57.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

OpenAI’s new water and power numbers are missing the big picture. The company says a single ChatGPT query uses a drop of water, but this per-prompt math is hiding the real strain on communities.

OpenAI 新发布的水电消耗数据忽略了全局。该公司声称单次 ChatGPT 查询仅消耗一滴水，但这种基于单次提示的计算方式掩盖了对社区造成的真实压力。

OpenAI is measuring its environmental impact in sesame seeds and seconds of TV watched, not the toll data centers actually take in communities. In a new technical report and blog post published this week, OpenAI revealed that a single ChatGPT query uses a median 0.33 watt-hours of energy — or roughly 15 seconds of television — and 0.002 milliliters of water, a drop the size of a sesame seed.

OpenAI 正在用芝麻粒和观看电视的时长来衡量其环境影响，而非数据中心对社区造成的实际负担。在本周发布的一份技术报告和博客文章中，OpenAI 披露单次 ChatGPT 查询的中位数能耗为 0.33 瓦时（约等于观看 15 秒电视），耗水量为 0.002 毫升（约等于一粒芝麻大小的水滴）。

But buried in the disclosures is a crucial caveat: OpenAI is measuring individual queries, not the massive data centers running them — and certainly not the impact on the communities living in their shadows. “It measures queries, not communities,” the post says. “This study doesn’t show our total footprint, or how any particular data center affects a community’s water supply or grid.”

然而，这些披露信息中隐藏着一个关键的警告：OpenAI 衡量的是单次查询，而非运行这些查询的大型数据中心，更没有衡量对生活在数据中心阴影下的社区所产生的影响。文章称：“它衡量的是查询，而非社区。这项研究并未展示我们的总足迹，也未说明任何特定数据中心如何影响社区的供水或电网。”

The impact on a particular place or community, for me as an environmental reporter, is the reason why we dig for this information in the first place. It’s easier to dismiss the environmental impact of ChatGPT when focusing on medians, averages, and percentiles, as does this new report from OpenAI. You have to zoom in more to know why these numbers matter, and for whom.

作为一名环境记者，对特定地点或社区的影响正是我们挖掘这些信息的初衷。当像 OpenAI 的这份新报告一样，将重点放在中位数、平均值和百分位数上时，人们更容易忽视 ChatGPT 的环境影响。你必须更深入地观察，才能了解这些数字为何重要，以及它们对谁重要。

Doesn’t seem like much, does it? But, as OpenAI cautions toward the bottom of its blog, it’s an incomplete picture. There are at least a few big blind spots: these self-reported numbers exclude electricity used to train AI models, as well as manufacturing chips and building data centers.

看起来消耗并不大，对吧？但正如 OpenAI 在其博客末尾所警告的那样，这幅图景并不完整。至少存在几个巨大的盲点：这些自报数据排除了训练 AI 模型所用的电力，以及制造芯片和建设数据中心所产生的能耗。

Zoom in, and a single hyperscale facility might demand as much electricity as several cities. It could be filled with as many as hundreds of thousands of GPUs. Never mind that the energy consumption and resulting carbon emissions from manufacturing GPUs have ballooned in recent years, too. Let’s just pay attention, for now, to what those chips are doing at the data center.

放大来看，单个超大规模设施的用电量可能相当于几座城市。它可能容纳多达数十万个 GPU。更不用说近年来制造 GPU 所产生的能源消耗和碳排放也已大幅增加。目前，我们先关注这些芯片在数据中心里做了什么。

Training AI in particular poses challenges to power systems that go beyond how much energy it uses. It involves rapid fluctuations in electricity consumption as GPUs simultaneously oscillate between periods of high and lower-power phases. It’s difficult for typical utility-scale power plants and renewables to cope with those fluctuations.

特别是 AI 训练对电力系统构成的挑战，远不止能源消耗量本身。由于 GPU 在高功耗和低功耗阶段之间同时波动，这会导致电力消耗的剧烈波动。典型的公用事业规模发电厂和可再生能源很难应对这些波动。

At the community level, this inefficient technology looks like jet engine-like generators creating noise and air pollution around the clock. A recent MIT study found that these gas turbines, mounted on trailers to power xAI’s Colossus 2 data center in Memphis, created enough smog-forming NOx pollution to be detected by satellite. The NAACP is suing xAI over the pollution.

在社区层面，这种低效技术表现为如同喷气发动机般的发电机，全天候制造噪音和空气污染。麻省理工学院最近的一项研究发现，安装在拖车上为 xAI 位于孟菲斯的 Colossus 2 数据中心供电的燃气轮机，产生了足以被卫星探测到的、形成烟雾的氮氧化物污染。美国全国有色人种协进会（NAACP）正就此污染问题起诉 xAI。

It’s notable that OpenAI includes water used to generate electricity for data centers. Other companies omit those figures in their own reports even though a majority of the water a data center uses often stems from its electricity consumption.

值得注意的是，OpenAI 将为数据中心发电所消耗的水量也纳入了统计。其他公司在各自的报告中往往忽略了这些数据，尽管数据中心使用的大部分水资源通常源于其电力消耗。