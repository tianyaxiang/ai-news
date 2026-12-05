---
title: "Sierra completes 3 months of work in 2 days with Codex"
originalUrl: "https://openai.com/business/customer-stories/sierra-internal-ai-codex"
date: "2026-12-04T00:00:00.000Z"
excerpt: false
---

# Sierra completes 3 months of work in 2 days with Codex

December 4, 2026 Startup Sierra completes 3 months of work in 2 days with Codex. Sierra uses Codex to build and scale an internal AI platform that helps employees find answers, prepare for meetings, ship code, and more.

2026年12月4日，初创公司 Sierra 利用 Codex 在两天内完成了三个月的工作量。Sierra 使用 Codex 构建并扩展了一个内部 AI 平台，帮助员工查找答案、准备会议、发布代码等。

Start building with OpenAI. Company size: Startup. Industry: Technology. Products: Codex. Results: 1 week to get an end-to-end cloud agent running with Codex. Results: 90% of the team using Pinecone within 3 months of launch. Results: 2 days to build role-based access control vs. an estimated 3 months without Codex.

开始使用 OpenAI 构建。公司规模：初创公司。行业：科技。产品：Codex。成果：使用 Codex 在一周内运行端到端云代理。成果：上线 3 个月内，90% 的团队都在使用 Pinecone。成果：构建基于角色的访问控制仅需 2 天，而没有 Codex 则预计需要 3 个月。

Sierra builds AI agents that help companies like DIRECTV and Rocket Mortgage deliver better customer experiences and grow their businesses. To put the same technology to work internally, Sierra built an AI platform called Pinecone to help transform employees’ everyday work.

Sierra 构建的 AI 代理帮助 DIRECTV 和 Rocket Mortgage 等公司提供更好的客户体验并实现业务增长。为了在内部应用同样的技术，Sierra 构建了一个名为 Pinecone 的 AI 平台，旨在帮助改变员工的日常工作方式。

Allen Chen, an engineer on Sierra’s AI Acceleration team, and his colleagues used Codex both to build Pinecone and to handle employees’ tasks within it. Three months after Pinecone’s internal launch, more than 90% of Sierra was using it. “Codex has been there the whole way for us.”— Allen Chen, Engineer, AI Acceleration, Sierra.

Sierra AI 加速团队的工程师 Allen Chen 和他的同事们使用 Codex 构建了 Pinecone，并利用它处理平台内的员工任务。在 Pinecone 内部上线三个月后，Sierra 超过 90% 的员工都在使用它。“Codex 一直陪伴着我们走过整个过程。”—— Allen Chen，Sierra AI 加速团队工程师。

Getting a cloud agent running in a week with Codex. Sierra knew how much work goes into building an agent harness, the software around a model that manages how it uses tools and carries out tasks, because the company had spent its early years developing one for its customers. Allen says building an agent harness can take entire teams months. His team wanted to move faster by using an existing harness, freeing up engineering capacity for Sierra-specific features. Those included ways to keep internal and customer data separate and custom tools for testing and evaluating agents.

使用 Codex 在一周内运行云代理。Sierra 深知构建代理框架（即围绕模型管理其如何使用工具和执行任务的软件）需要投入大量工作，因为该公司在早期曾为客户开发过此类系统。Allen 表示，构建一个代理框架可能需要整个团队花费数月时间。他的团队希望通过使用现有的框架来加快进度，从而腾出工程资源用于开发 Sierra 的特定功能。这些功能包括保持内部数据与客户数据隔离的方法，以及用于测试和评估代理的自定义工具。

The team connected Pinecone to Codex’s agent harness through the Codex app server. Pinecone relies on the app server to manage tools, MCP connections and skills, start and stop threads, create side threads, and steer work in progress. “We knew that we didn’t want to invest most of our resources in building something that already existed in open source that Codex had already optimized and made available as a great product for us.”— Allen Chen, Engineer, AI Acceleration, Sierra.

该团队通过 Codex 应用服务器将 Pinecone 连接到 Codex 的代理框架。Pinecone 依赖该应用服务器来管理工具、MCP 连接和技能、启动与停止线程、创建侧线程以及引导正在进行的工作。“我们知道，我们不想把大部分资源投入到构建开源领域已经存在的东西上，而 Codex 已经对其进行了优化，并将其作为一款出色的产品提供给我们。”—— Allen Chen，Sierra AI 加速团队工程师。

The team mapped out much of the sandbox infrastructure and product in a couple of days. Using the Codex app server, it had an end-to-end cloud agent running in just one week. The team then used Pinecone to accelerate further development.

该团队在几天内规划了大部分沙盒基础设施和产品。利用 Codex 应用服务器，他们仅用一周时间就运行了一个端到端的云代理。随后，团队利用 Pinecone 加速了后续的开发工作。

Bringing agents into everyday work at Sierra. Teams across Sierra now rely on Pinecone, including go-to-market, HR, finance, and agent development. Beyond supporting open enrollment and answering internal product and data questions, Pinecone generates meeting notes and agendas, helping teams prepare and stay on track. It also helps employees stay on top of code reviews and Slack messages.

将代理引入 Sierra 的日常工作。Sierra 各个团队现在都依赖 Pinecone，包括市场推广、人力资源、财务和代理开发部门。除了支持开放注册和回答内部产品及数据问题外，Pinecone 还能生成会议纪要和议程，帮助团队做好准备并保持进度。它还帮助员工及时处理代码审查和 Slack 消息。

As adoption grew, requests for features and reliability improvements followed. Pinecone was becoming essential to daily operations, and its permissions needed to keep pace. “Our whole company now depends on it,” Allen says.

随着采用率的提高，对功能和可靠性改进的需求也随之而来。Pinecone 正变得对日常运营至关重要，其权限管理也需要跟上步伐。“我们整个公司现在都依赖它，”Allen 说道。

Shipping a major platform upgrade in two days. Building role-based access control for Pinecone was essential but would require major changes throughout the platform. Allen needed to define roles and permissions, apply them at each relevant point, give employees a way to request access, and let administrators manage users.

在两天内发布重大平台升级。为 Pinecone 构建基于角色的访问控制至关重要，但这需要对整个平台进行重大更改。Allen 需要定义角色和权限，将其应用到每个相关点，为员工提供请求访问权限的途径，并让管理员能够管理用户。

He estimates that this work would have taken at least a quarter without Codex. Refactoring the entire product and manually checking that nothing had been missed could itself have taken weeks, before accounting for the code changes.

他估计，如果没有 Codex，这项工作至少需要一个季度才能完成。在考虑代码更改之前，重构整个产品并手动检查是否有遗漏，本身就可能需要数周时间。

But with Codex, Allen says he completed the role-based access-control overhaul in two days. Pinecone and Codex helped him draw architecture diagrams and lay out the hundreds of steps. Once he approved the plan, Codex delegated work to sub-agents that produced the pull requests in parallel.

但有了 Codex，Allen 表示他在两天内完成了基于角色的访问控制改造。Pinecone 和 Codex 帮助他绘制了架构图并规划了数百个步骤。一旦他批准了计划，Codex 就会将工作委派给子代理，由它们并行生成拉取请求（pull requests）。

Allen then asked the Codex orchestrator to verify each pull request using browser tools in Sierra’s development environment. It returned a report with a testing matrix showing the scenarios it had checked. Allen directed the workflow through planning, implementation, and verification.

随后，Allen 要求 Codex 编排器使用 Sierra 开发环境中的浏览器工具来验证每个拉取请求。它返回了一份包含测试矩阵的报告，显示了已检查的场景。Allen 指导了整个规划、实施和验证的工作流程。

The two-day overhaul covered 80 permissions, major code changes, access-request and administration tools, testing, and rollout across Sierra. “With Codex, I was able to output over a hundred pull requests and 50,000 lines of code and have it agentically verified with browser use all within just two days.”— Allen Chen, Engineer, AI Acceleration, Sierra.

为期两天的改造涵盖了 80 项权限、重大代码更改、访问请求和管理工具、测试以及在 Sierra 全公司的推广。“有了 Codex，我能够在短短两天内输出一百多个拉取请求和 5 万行代码，并通过浏览器使用进行代理验证。”—— Allen Chen，Sierra AI 加速团队工程师。

Codex helped Sierra get Pinecone running quickly, and then helped Allen deliver the changes it needed as adoption grew. “Pinecone and Codex have completely transformed the way that everybody at Sierra works,” Allen says. “So it’s hard to imagine what work used to be like before agents.”

Codex 帮助 Sierra 快速运行了 Pinecone，并在采用率增长时帮助 Allen 交付了所需的更改。“Pinecone 和 Codex 彻底改变了 Sierra 每个人的工作方式，”Allen 说，“所以很难想象在代理出现之前工作是什么样子的。”