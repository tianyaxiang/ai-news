---
title: "How I keep LLMs from taking my app down in production"
originalUrl: "https://dev.to/vinicius_werneck/how-i-keep-llms-from-taking-my-app-down-in-production-233g"
date: "2026-12-06T02:24:00.000Z"
excerpt: false
---

### How I keep LLMs from taking my app down in production

生产环境中的每一个大语言模型（LLM）都会以三种方式之一让你失望：宕机、挂起，或者成本超出预期。我在一个名为“Raio-X de Vizinhança”的副项目中深刻体会到了这一点。你输入任何巴西邮政编码，它就会生成一份关于该社区的报告：来自 IBGE 的人口统计数据、来自 OpenStreetMap 的兴趣点、来自 ViaCEP 的地址、气候数据以及维基百科的历史记录。语言模型将所有这些信息转化为人们真正想读的文本。最后这一步是最脆弱的。以下是曾经出现的问题，以及我为保持应用正常运行而在模型前端所做的防护措施。

**The day the model disappeared**
Raio-X used Gemini 2.5 models through OpenRouter. One day they were retired. No outage page, no drama: the model names just stopped working. In a lot of apps that is a stack trace in front of a user. In Raio-X the site kept answering, because no feature calls a model directly. Every call goes through a chain: fast profile: 1. NVIDIA Nemotron (lightning) timeout 30s 2. Gemini Flash via OpenRouter 3. Gemini Flash Lite via OpenRouter 4. StableHorde (last resort) If the first link fails, times out or returns an empty answer, the next one takes over. The same afternoon I moved NVIDIA Nemotron to the top of the chain. I changed config, not screens, and AI responses started arriving in about 3 seconds.

**模型消失的那一天**
Raio-X 曾通过 OpenRouter 使用 Gemini 2.5 模型。有一天，这些模型被下线了。没有停机页面，也没有任何预兆：模型名称直接停止工作了。在许多应用中，这会导致用户直接看到堆栈跟踪错误。但在 Raio-X 中，网站依然能够正常响应，因为没有任何功能是直接调用模型的。每一次调用都经过一个链条：快速配置（fast profile）：1. NVIDIA Nemotron（闪电速度）超时 30 秒；2. 通过 OpenRouter 的 Gemini Flash；3. 通过 OpenRouter 的 Gemini Flash Lite；4. StableHorde（最后手段）。如果第一个环节失败、超时或返回空答案，下一个环节就会接管。当天下午，我将 NVIDIA Nemotron 移到了链条的最顶端。我只修改了配置，没有改动界面，AI 的响应时间就开始保持在 3 秒左右。

**Five controls I now put in front of every model call**
1. **Fallback between models**: A "profile" is an ordered list of models, each with its own timeout. A fast profile for short answers, a reasoning profile with longer timeouts for the heavy text. The code that needs an answer asks for a profile, never for a model. Models will change names, prices and terms. Your features should not care.
2. **Timeouts that mean something**: A model that hangs is worse than a model that fails: it holds a worker, the user stares at a spinner, and nothing gets logged. Every link in the chain has an explicit timeout, sized to the job. A one-sentence summary that takes 40 seconds is a failure, even if it eventually arrives.

**我现在在每个模型调用前设置的五个控制项**
1. **模型间的故障转移**：一个“配置（profile）”是一个有序的模型列表，每个模型都有自己的超时时间。用于简短回答的快速配置，以及用于处理繁重文本、超时时间更长的推理配置。需要答案的代码请求的是一个配置，而不是具体的模型。模型会更改名称、价格和条款，而你的功能不应受此影响。
2. **有意义的超时设置**：模型挂起比模型失败更糟糕：它会占用一个工作进程，用户盯着加载图标，却没有任何记录。链条中的每一个环节都有明确的超时时间，并根据任务大小进行调整。一个耗时 40 秒的一句话摘要即使最终完成了，也属于失败。

3. **Key rotation with cooldown**: Free and cheap tiers have rate limits. With several keys per provider, the least recently used key goes first. A key that fails sits out for a while, longer after an HTTP 429, instead of being hammered by every request.
4. **Cache**: Many questions repeat. Same ZIP code, same prompt, same answer. A cache hit comes back in about 2 ms and costs nothing. This is the cheapest performance win in the whole stack, and the one most people skip.
5. **Cost per call and a daily budget**: Each call records tokens and cost. When the day's spend reaches the limit, calls stop before they hit the API. A runaway loop calling a paid model at 3 a.m. is a bug you only want to pay for once.

3. **带冷却时间的密钥轮换**：免费和廉价层级有速率限制。通过为每个提供商设置多个密钥，最近最少使用的密钥优先。失败的密钥会暂停一段时间，在遇到 HTTP 429 错误后暂停时间更长，而不是被每个请求持续轰炸。
4. **缓存**：许多问题是重复的。相同的邮政编码、相同的提示词、相同的答案。缓存命中可以在约 2 毫秒内返回且无需成本。这是整个技术栈中最廉价的性能提升手段，也是大多数人忽略的一点。
5. **单次调用成本与每日预算**：每次调用都会记录 Token 和成本。当当天的支出达到限额时，调用会在触达 API 之前停止。凌晨 3 点因失控循环调用付费模型是一个你只想为此买单一次的 Bug。

**The part nobody talks about: the queue**
Fallback solved the model side. Then reports started getting stuck on "processing". The text step takes around 70 seconds for a full report. I was running it from a web request that nudged the queue, and the web server killed that request long before the job finished. The job vanished, the report waited forever. At the same time, the queue had piled up about 500 duplicate jobs. Every new report waited behind all of them, one job per poll. What fixed it, none of it AI-specific: A priority queue. Jobs for a report someone is looking at go to high; batch reprocessing goes to default. Idempotent jobs. A job checks the report status first and skips if that step is already done, so duplicates cost nothing. A real worker. A cron job runs the worker every minute with a time limit, instead of relying on web requests. The lesson: LLM work is slow work. Treat it like a video encode, not like a database query.

**没人谈论的部分：队列**
故障转移解决了模型端的问题。随后，报告开始卡在“处理中”。文本生成步骤完成一份完整报告大约需要 70 秒。我之前是通过触发队列的 Web 请求来运行它的，而 Web 服务器在任务完成前很久就杀死了该请求。任务消失了，报告永远处于等待状态。与此同时，队列中堆积了约 500 个重复任务。每一个新报告都在它们后面排队，每次轮询处理一个任务。解决这个问题的方法与 AI 无关：使用优先级队列。用户正在查看的报告任务优先级设为高；批量重新处理设为默认。使用幂等任务：任务首先检查报告状态，如果该步骤已完成则跳过，因此重复任务不会产生额外成本。使用真正的后台工作进程：通过 Cron 任务每分钟运行一次带有时间限制的工作进程，而不是依赖 Web 请求。教训是：LLM 的工作是缓慢的。要把它当作视频编码来处理，而不是数据库查询。

**What I got wrong**
A fallback you never exercise is a fallback you don't have. After moving NVIDIA to the top, the Gemini links behind it stopped being used, and the OpenRouter account ran out of credit. They now answer with HTTP 402. NVIDIA is fast and stable, so nobody noticed. If NVIDIA had gone down, the chain would have skipped two dead links and landed on the slowest option. I only caught it because every attempt is logged, not just the successful one. The fix is boring: a backup that doesn't share a billing account with the others, and an alert when a link in the chain has only failures. If you build something like this, log every attempt, and look at the failures of the links that never get used.

**我做错的地方**
从未被执行过的故障转移等于没有故障转移。在将 NVIDIA 移到首位后，其后的 Gemini 链接不再被使用，OpenRouter 账户也耗尽了额度。它们现在返回 HTTP 402 错误。由于 NVIDIA 快速且稳定，没人注意到这一点。如果 NVIDIA 宕机，链条会跳过两个失效的链接，最终落到最慢的选项上。我之所以发现这一点，是因为我记录了每一次尝试，而不仅仅是成功的尝试。修复方法很枯燥：使用一个不与其他账户共享账单的备份，并在链条中的某个环节只出现失败时发出警报。如果你构建类似的东西，请记录每一次尝试，并关注那些从未被使用的链接所产生的失败记录。

**I turned it into a library**
This layer started as a class inside Raio-X. I extracted it into an open source Laravel package, llm-relay: fallback between models, with per-model timeouts; API key rotation with cooldowns; response cache; cost per call and a daily budget cap; `php artisan llm-relay:report` with calls, failure rate, latency and cost per model. It works with any OpenAI-compatible API (OpenAI, OpenRouter, NVIDIA, Groq, DeepSeek, Ollama) and with Gemini's native API. `composer require viniciuswerneck/llm-relay`

**我把它做成了一个库**
这一层最初是 Raio-X 内部的一个类。我将其提取为一个开源的 Laravel 包：llm-relay。它具备以下功能：模型间的故障转移（带单模型超时设置）、带冷却时间的 API 密钥轮换、响应缓存、单次调用成本与每日预算上限，以及通过 `php artisan llm-relay:report` 查看调用次数、失败率、延迟和每个模型的成本。它适用于任何兼容 OpenAI 的 API（OpenAI、OpenRouter、NVIDIA、Groq、DeepSeek、Ollama）以及 Gemini 的原生 API。安装命令：`composer require viniciuswerneck/llm-relay`。

**The short version**
Never call a model directly from a feature. Call a profile. Give every model a timeout that matches the job. Cache everything that can repeat. Put a ceiling on daily spend. Run LLM work in a queue with priorities and idempotent jobs. Log every attempt, and test your fallbacks on purpose. To me, that is what AI in production means: the app stays up when the model goes away.

**简而言之**
永远不要在功能中直接调用模型，而是调用配置。为每个模型设置与任务相匹配的超时时间。缓存所有可以重复的内容。为每日支出设置上限。在带有优先级和幂等任务的队列中运行 LLM 工作。记录每一次尝试，并刻意测试你的故障转移机制。对我而言，这就是生产环境中的 AI：当模型消失时，应用依然能够正常运行。