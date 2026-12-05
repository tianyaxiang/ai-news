---
title: "Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation Modeling"
originalUrl: "https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/"
date: "2026-12-04T18:56:54.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation Modeling

By Xiaoyu Chen, Ruichen Wang, Xiao Yang, Pan Chen, Matt Iannone, Min Yun Meta Long Memory Search Modeling is Meta’s machine learning (ML) technology that leverages longer user engagement history to improve ads recommendations and deliver value to people and our advertisers. This modeling approach adapts retrieval-augmented generation (RAG) techniques from large language models (LLMs) for use in ads recommendations. By treating engagement history as an indexed set of documents, a small subset of relevant context can be selected to ensure ads recommendations take long-term preferences into account.

Meta Long Memory Search Modeling 是 Meta 的机器学习 (ML) 技术，它利用更长的用户参与历史来改进广告推荐，并为用户和广告商提供价值。这种建模方法将大型语言模型 (LLM) 中的检索增强生成 (RAG) 技术应用于广告推荐。通过将参与历史视为一组索引文档，系统可以筛选出一小部分相关上下文，以确保广告推荐能够考虑到长期偏好。

Meta Long Memory Search Modeling has enabled long history and delivered a 1% lift in click-through rate on Facebook Feed and Reels and 1.2% lift in conversion rate, while being 5-10x more efficient on compute than linear history scaling. Meta continues to scale the AI behind its ads recommendation system, from sequence learning to foundation models such as GEM trained at LLM scale. This model scaling helps people discover businesses they care about and advertisers reach the right customers.

Meta Long Memory Search Modeling 实现了长历史记录的应用，使 Facebook Feed 和 Reels 的点击率提升了 1%，转化率提升了 1.2%，同时在计算效率上比线性历史扩展高出 5-10 倍。Meta 继续扩展其广告推荐系统背后的 AI，从序列学习到在 LLM 规模上训练的 GEM 等基础模型。这种模型扩展有助于用户发现他们关心的企业，并帮助广告商触达合适的客户。

Although larger models can learn more complex relationships between people and ads, they’re limited by how much data history they can use. Long-term patterns, such as seasonal shopping habits and evolving interests, carry signals that short history windows miss. The default approach to history, LastN, keeps only the last N events or days for use in ads recommendations. LastN is simple and filters noise, but it discards relevant history and applies the same cutoff to every person.

尽管更大的模型可以学习人与广告之间更复杂的关系，但它们受到可使用的数据历史量的限制。长期模式（例如季节性购物习惯和不断变化的兴趣）包含短历史窗口所遗漏的信号。默认的历史记录处理方法 LastN 仅保留最近的 N 个事件或天数用于广告推荐。LastN 虽然简单且能过滤噪声，但它丢弃了相关的历史记录，并对每个人应用相同的截止点。

Scaling history beyond LastN poses three interrelated challenges: Identifying the most relevant interactions: An entire history of events is generally not relevant for improving model quality and advertiser performance. We need to identify the subset of history that maximizes advertiser performance and ensure it is not diluted by everything else. Resource constraints and system efficiency: The cost of storing, serving, and processing full histories grows linearly to quadratically with their length, which real-time ranking cannot afford. Catastrophic forgetting: Models trained on rolling windows of recent data gradually overwrite older patterns. This can result in models forgetting important context from older events.

将历史记录扩展到 LastN 之外带来了三个相互关联的挑战：识别最相关的交互：完整的事件历史通常对于提高模型质量和广告商表现并不重要。我们需要识别出能最大化广告商表现的历史子集，并确保它不会被其他信息稀释。资源限制和系统效率：存储、服务和处理完整历史记录的成本随其长度呈线性到二次方增长，这是实时排名无法承受的。灾难性遗忘：在近期数据的滚动窗口上训练的模型会逐渐覆盖旧模式。这可能导致模型遗忘来自旧事件的重要上下文。

Meta Long Memory Search Modeling is Meta’s approach to treating history scaling as a retrieval problem. Similar to retrieval-augmented generation (RAG) for LLMs, it treats engagement history as a document corpus and each ad request as a query, then retrieves a subset of relevant and diverse past signals. This allows Meta’s ads recommendation systems to leverage important long-history context while staying within tight constraints, resulting in better ads for people on our platforms and stronger value to our advertisers.

Meta Long Memory Search Modeling 是 Meta 将历史扩展视为检索问题的解决方案。类似于 LLM 的检索增强生成 (RAG)，它将参与历史视为文档语料库，将每个广告请求视为查询，然后检索出一部分相关且多样化的过去信号。这使得 Meta 的广告推荐系统能够在保持严格约束的同时利用重要的长历史上下文，从而为平台用户提供更好的广告，并为广告商创造更强的价值。

The Solution: Meta Long Memory Search Modeling Figure 1: Meta Long Memory Search Modeling ingests long user history to improve ads ranking models. Design Approach Meta Long Memory Search Modeling adapts the four parts of a RAG pipeline (query, index, retrieval, and augmentation) to extended user history. In RAG for LLMs, someone’s question is the query, a text corpus is the document store, a retriever selects relevant passages, and those passages are added to the model’s context. Meta Long Memory Search Modeling mirrors each step:

解决方案：Meta Long Memory Search Modeling 图 1：Meta Long Memory Search Modeling 摄取长用户历史以改进广告排名模型。设计方法：Meta Long Memory Search Modeling 将 RAG 流水线的四个部分（查询、索引、检索和增强）适配到扩展的用户历史中。在 LLM 的 RAG 中，用户的问题是查询，文本语料库是文档存储，检索器选择相关段落，并将这些段落添加到模型的上下文中。Meta Long Memory Search Modeling 映射了每一步：

Query: Each ad request generates a query that encodes signals such as recency, user cohort, ad category, and interest topics. A query can emphasize topical relevance (“history related to this ad category”) or recency (“the most recent engagement pattern”). Index: A person’s eligible engagement history is organized into retrievable units across time and topic, similar to document chunks in text-based RAG. Each unit summarizes engagement from one data source over a defined time period.

查询：每个广告请求都会生成一个查询，其中编码了诸如时效性、用户群体、广告类别和兴趣主题等信号。查询可以强调主题相关性（“与此广告类别相关的历史”）或时效性（“最近的参与模式”）。索引：个人的合格参与历史被组织成跨时间和主题的可检索单元，类似于基于文本的 RAG 中的文档块。每个单元总结了特定时间段内来自一个数据源的参与情况。

Retrieval: A retrieval model scores index entries against the query and turns sparse, noisy event data into a compact set of relevant, non-redundant signals. Augmentation: The retrieved entries become additional context for the ranking model, as embeddings, training examples, or events for user sequence models and GEM.

检索：检索模型根据查询对索引条目进行评分，并将稀疏、嘈杂的事件数据转化为一组紧凑、相关且非冗余的信号。增强：检索到的条目成为排名模型的额外上下文，作为嵌入、训练示例或用户序列模型和 GEM 的事件。

Meta Long Memory Search — Model Figure 2: Indexed history is retrieved using a RAG-like design. Retrieval quality depends on more than finding the strongest matches. Recent behavior tends to repeat itself, so the closest matches to a request are often near-copies of the same recent interest. These matches are highly relevant but add little new information, and they can also crowd out older signals that motivated including a longer history in the first place.

Meta Long Memory Search — 模型 图 2：索引历史使用类似 RAG 的设计进行检索。检索质量不仅仅取决于找到最强的匹配项。近期行为往往会重复，因此与请求最接近的匹配项通常是相同近期兴趣的近乎副本。这些匹配项高度相关，但几乎没有增加新信息，而且它们还可能挤占最初促使包含更长历史记录的旧信号。

To balance relevance with diversity, Meta Long Memory Search Modeling uses Maximal Marginal Relevance (MMR). Each candidate is scored on how well it fits the current decision, measured against both the person’s current interests and the ad being ranked, and how different it is from what has already been selected. A candidate that closely duplicates something already in the set is penalized, even if it’s relevant on its own.

为了平衡相关性和多样性，Meta Long Memory Search Modeling 使用了最大边际相关性 (MMR)。每个候选者都会根据其对当前决策的契合度进行评分，衡量标准包括个人的当前兴趣、正在排名的广告，以及它与已选内容的不同程度。如果一个候选者与集合中已有的内容高度重复，即使它本身相关，也会受到惩罚。

Balancing relevance with diversity lets us cover more history. A recent interest, a recurring one, and a longer consideration cycle can all be represented, rather than one interest repeated many times. For advertisers, this results in broader coverage of intent because our systems draw on the different reasons a person might be interested in an ad, not just the most recent one.

平衡相关性和多样性使我们能够覆盖更多的历史记录。最近的兴趣、反复出现的兴趣以及更长的考虑周期都可以得到体现，而不是单一兴趣的多次重复。对于广告商而言，这带来了更广泛的意图覆盖，因为我们的系统利用了用户对广告感兴趣的不同原因，而不仅仅是最近的一次。

Meta Long Memory Search — Infrastructure Meta’s ads systems rank a large number of candidate ads for every request within a tight latency budget. All data preprocessing, including Long Memory search and summarization, has to fit inside this budget while being efficient enough to extend across ranking models rather than serve a single model. A few design choices allow Meta Long Memory Search Modeling to function within these constraints: Time-based chunking: Consecutive days of history are grouped into coarser weekly units, reducing how m

Meta Long Memory Search — 基础设施 Meta 的广告系统在严格的延迟预算内为每个请求对大量候选广告进行排名。所有数据预处理（包括长记忆搜索和摘要）都必须在预算内完成，同时要足够高效，以便跨排名模型扩展，而不是仅服务于单个模型。一些设计选择使 Meta Long Memory Search Modeling 能够在这些约束下运行：基于时间的块划分：连续几天的历史记录被分组为更粗略的周单位，减少了 m