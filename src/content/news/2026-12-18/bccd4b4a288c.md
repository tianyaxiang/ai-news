---
title: "google-gemini / gemini-skills"
originalUrl: "https://github.com/google-gemini/gemini-skills"
date: "2026-12-18T00:46:37.683Z"
excerpt: false
---

Gemini API skills A library of skills for the Gemini API, SDK and model interactions. About LLMs have fixed knowledge, being trained at a specific point in time. Software dev is fast paced and changes often, where new libraries are launched every day and best practices evolve quickly. This leaves a knowledge gap that language models can't solve on their own. For example, models don't know about themselves when they're trained, and they aren't necessarily aware of subtle changes in best practices (like thought circulation) or SDK changes. Skills are a lightweight technique for adding relevant context to your agents. This repo contains skills related to building apps powered by the Gemini API.

Gemini API 技能：一个用于 Gemini API、SDK 和模型交互的技能库。关于大语言模型（LLM）：大语言模型拥有固定的知识，是在特定时间点训练的。软件开发节奏快且变化频繁，每天都有新的库发布，最佳实践也在迅速演变。这留下了一个语言模型无法自行解决的知识缺口。例如，模型在训练时并不了解自身，也不一定了解最佳实践（如思维循环）或 SDK 变更中的细微差别。技能是一种为你的智能体添加相关上下文的轻量级技术。此存储库包含与构建由 Gemini API 驱动的应用程序相关的技能。

Performance Our evaluations found that adding this skill improved an agent's ability to generate correct API code following best practices to 87% with Gemini 3 Flash and 96% with Gemini 3.1 Pro. For more details, see our blog post: Closing the knowledge gap with agent skills. Skills in this repo ImportantThe vertex-ai-api-dev skill has moved to skills/cloud/gemini-api.

性能：我们的评估发现，添加此技能后，智能体遵循最佳实践生成正确 API 代码的能力在 Gemini 3 Flash 上提高到了 87%，在 Gemini 3.1 Pro 上提高到了 96%。更多详情，请参阅我们的博客文章：通过智能体技能弥合知识差距。此存储库中的技能：重要提示：vertex-ai-api-dev 技能已移动至 skills/cloud/gemini-api。

Skill Description gemini-api-dev Skill for building apps with the Gemini API (Interactions API and Decisions API). Covers text generation, multi-turn chat, streaming, function calling, structured output, calibrated decisions (gemini-decision-2), image generation and editing (gemini-nano-banana-3 / Nano Banana 3), music generation and editing (lyria-4), audio transcription (gemini-transcribe-1), speech generation (TTS), Voice Design, Voice Replication, managed agents, Deep Research, deprecated model guardrails, and both Python and TypeScript SDKs.

技能描述：gemini-api-dev：用于使用 Gemini API（交互 API 和决策 API）构建应用程序的技能。涵盖文本生成、多轮对话、流式传输、函数调用、结构化输出、校准决策 (gemini-decision-2)、图像生成与编辑 (gemini-nano-banana-3 / Nano Banana 3)、音乐生成与编辑 (lyria-4)、音频转录 (gemini-transcribe-1)、语音生成 (TTS)、语音设计、语音复制、托管智能体、深度研究、已弃用模型护栏，以及 Python 和 TypeScript SDK。

gemini-api-cli Skill for calling the Gemini API from the shell with gemini-api. Covers text and media generation (image, tts, music, video), file and YouTube analysis, transcription, Deep Research, Antigravity sandboxes, and --jq / --body scripting. gemini-embeddings-rag Skill for building RAG with Gemini embeddings and File Search. Covers gemini-embedding-2, gemini-embedding-001, retrieval design, vector stores, File Search stores, metadata filters, and citations.

gemini-api-cli：用于通过 shell 使用 gemini-api 调用 Gemini API 的技能。涵盖文本和媒体生成（图像、TTS、音乐、视频）、文件和 YouTube 分析、转录、深度研究、Antigravity 沙盒以及 --jq / --body 脚本编写。gemini-embeddings-rag：用于利用 Gemini 嵌入和文件搜索构建 RAG 的技能。涵盖 gemini-embedding-2、gemini-embedding-001、检索设计、向量存储、文件搜索存储、元数据过滤器和引用。

gemini-live-api-dev Skill for building real-time, bidirectional audio/video streaming apps with Gemini Live 1 (gemini-live-1), Gemini Live Duplex 1 (gemini-live-duplex-1), and the Live Interactions API (WebRTC and WebSocket on v1beta), alongside BidiGenerateContent (gemini-live-1, gemini-4-live for Free tier/history seeding, gemini-4-live-translate, and gemini-transcribe-live-1). Covers interaction-scoped ephemeral auth tokens, default voice Fola, voice activity detection, background reasoning, async tools, reconnection, live translation, and live transcription.

gemini-live-api-dev：用于构建实时、双向音视频流应用程序的技能，支持 Gemini Live 1 (gemini-live-1)、Gemini Live Duplex 1 (gemini-live-duplex-1) 和实时交互 API（v1beta 上的 WebRTC 和 WebSocket），以及 BidiGenerateContent（gemini-live-1、用于免费层级/历史记录种子的 gemini-4-live、gemini-4-live-translate 和 gemini-transcribe-live-1）。涵盖交互范围内的临时身份验证令牌、默认语音 Fola、语音活动检测、后台推理、异步工具、重新连接、实时翻译和实时转录。

gemini-omni-flash-api Specialized generative AI video skill focused on Gemini Omni 1.2 Flash (gemini-omni-1.2-flash), video editing, image and video referenced generation, first and last frame transitions, and video extensions (3s–10s per turn, up to 30s total) using the Interactions API. genie-4-live-world Skill for building real-time interactive 3D/video world generation and simulation apps with Genie 4 (models/genie-4) over the Live Interactions API (interactions.connect via WebRTC and WebSocket), including ephemeral auth tokens, world_setup, keyboard user_action controls, and mid-session prompt steering.

gemini-omni-flash-api：专注于 Gemini Omni 1.2 Flash (gemini-omni-1.2-flash) 的专业生成式 AI 视频技能，涵盖视频编辑、图像和视频参考生成、首尾帧过渡，以及使用交互 API 进行视频扩展（每轮 3-10 秒，总计最多 30 秒）。genie-4-live-world：用于通过实时交互 API（通过 WebRTC 和 WebSocket 的 interactions.connect）使用 Genie 4 (models/genie-4) 构建实时交互式 3D/视频世界生成和模拟应用程序的技能，包括临时身份验证令牌、world_setup、键盘用户操作控制和会话中提示引导。

Installation You can install these skills across your preferred AI coding assistants and package managers: Using Vercel skills CLI # Interactively browse and install skills. npx skills add google-gemini/gemini-skills --list # Install a specific skill (e.g., gemini-api-dev). npx skills add google-gemini/gemini-skills --skill gemini-api-dev Using Context7 skills CLI # Interactively browse and install skills. npx ctx7 skills install /google-gemini/gemini-skills # Install a specific skill (e.g., gemini-api-dev). npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev

安装：你可以在你偏好的 AI 编码助手和包管理器中安装这些技能：使用 Vercel skills CLI：# 交互式浏览并安装技能。npx skills add google-gemini/gemini-skills --list # 安装特定技能（例如 gemini-api-dev）。npx skills add google-gemini/gemini-skills --skill gemini-api-dev 使用 Context7 skills CLI：# 交互式浏览并安装技能。npx ctx7 skills install /google-gemini/gemini-skills # 安装特定技能（例如 gemini-api-dev）。npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev

Antigravity The Gemini skills come bundled with Antigravity, find them under ⚙️ → Customizations → Build with Google Plugins. Or install through the AGY CLI: # Install it directly agy plugin install https://github.com/google-gemini/gemini-skills Claude Code # Register the marketplace /plugin marketplace add google-gemini/gemini-skills # Install the plugin /plugin install gemini-skills@gemini-skills Cursor Install directly from the Cursor plugin directory or via the editor command: /add-plugin google-gemini/gemini-skills OpenAI Codex # Add the marketplace source codex plugin marketplace add https://github.com/google-gemini/gemini-skills # Install the plugin codex plugin add gemini-skills@gemini-skills

Antigravity：Gemini 技能与 Antigravity 捆绑在一起，可在 ⚙️ → Customizations → Build with Google Plugins 下找到。或者通过 AGY CLI 安装：# 直接安装 agy plugin install https://github.com/google-gemini/gemini-skills Claude Code：# 注册市场 /plugin marketplace add google-gemini/gemini-skills # 安装插件 /plugin install gemini-skills@gemini-skills Cursor：直接从 Cursor 插件目录或通过编辑器命令安装：/add-plugin google-gemini/gemini-skills OpenAI Codex：# 添加市场源 codex plugin marketplace add https://github.com/google-gemini/gemini-skills # 安装插件 codex plugin add gemini-skills@gemini-skills

More info You can find additional information about setting up your coding assistant with Gemini API MCP and Skills in the docs. Disclaimer This is not an officially supported Google product. This project is not eligible for the Google Open Source Software Vulnerability Rewards Program.

更多信息：你可以在文档中找到关于使用 Gemini API MCP 和技能设置编码助手的更多信息。免责声明：这不是 Google 官方支持的产品。本项目不符合 Google 开源软件漏洞奖励计划的资格。