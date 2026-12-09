---
title: "How to Build a Team Chat App Like Slack: Architecture, Real-Time and Permissions"
originalUrl: "https://dev.to/ambujsharma/how-to-build-a-team-chat-app-like-slack-architecture-real-time-and-permissions-2e43"
date: "2026-12-09T05:44:42.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

“Build a Slack clone” is a popular portfolio project, and most versions stop at a chat box that shows messages in real time. A team chat product people can actually use needs much more: rooms and direct messages, threads, unread counts, search, files, roles, and a way to make sure nobody receives messages from a conversation they cannot see. This article explains how to build a team chat app with React, Node.js, Socket.IO and MongoDB, using the architecture of Tohfique, a team chat and collaboration platform I designed and built end to end. You can try it yourself: the demo opens a private sample workspace in one click, with no sign-up.

“构建一个 Slack 克隆版”是一个热门的个人项目，但大多数版本仅止步于一个实时显示消息的聊天框。一个人们真正能使用的团队聊天产品需要更多功能：房间和私信、主题串（threads）、未读计数、搜索、文件、角色，以及确保用户不会收到他们无权查看的对话消息的机制。本文介绍了如何使用 React、Node.js、Socket.IO 和 MongoDB 构建一个团队聊天应用，并采用了我从头设计和构建的团队协作平台 Tohfique 的架构。你可以亲自尝试：演示版只需点击一下即可打开一个私有的示例工作区，无需注册。

What a team chat app needs (beyond sending messages) Before writing code, list the conversation types and the rules around them. Tohfique has three: Rooms: public or private spaces for a team or topic. Direct: one-to-one messages. Circles: small group conversations that do not need a full room. On top of those sit threads, mentions, reactions, typing indicators, presence, file sharing, search, an inbox for mentions, and workspace administration with roles and an audit log. Every one of these features touches permissions, so the data model and access rules come first.

团队聊天应用需要什么（除了发送消息之外）？在编写代码之前，先列出对话类型及其相关规则。Tohfique 有三种：房间（Rooms）：针对团队或主题的公共或私有空间；私信（Direct）：一对一消息；圈子（Circles）：不需要完整房间的小组对话。在此之上还有主题串、提及（mentions）、反应、输入指示器、在线状态、文件共享、搜索、提及收件箱，以及包含角色和审计日志的工作区管理。这些功能中的每一项都涉及权限，因此数据模型和访问规则是首要考虑的。

Recommended tech stack Tohfique is a full-stack TypeScript application split into three parts: a frontend, a backend and a shared package of types and validation schemas. Frontend: React 19, Vite, TypeScript and Tailwind CSS, with TanStack Query for server data and Zustand for client state. Backend: Node.js with Express 5 for the REST API and Socket.IO for real-time events. Validation: Zod schemas in the shared package, used by both the app and the API. Database: MongoDB with Mongoose on MongoDB Atlas. Hosting: the web app on Vercel and the API on Render, because a long-lived WebSocket server needs a host that keeps processes running. That last point catches many developers out. Serverless functions are great for REST endpoints, but they are not designed to hold thousands of open socket connections. Plan for a persistent Node.js server from the start.

推荐的技术栈：Tohfique 是一个全栈 TypeScript 应用，分为三部分：前端、后端以及一个共享的类型和验证模式包。前端：React 19、Vite、TypeScript 和 Tailwind CSS，使用 TanStack Query 处理服务器数据，Zustand 处理客户端状态。后端：Node.js 配合 Express 5 提供 REST API，使用 Socket.IO 处理实时事件。验证：共享包中的 Zod 模式，供应用和 API 同时使用。数据库：MongoDB 配合 Mongoose，部署在 MongoDB Atlas 上。托管：Web 应用托管在 Vercel，API 托管在 Render，因为长连接的 WebSocket 服务器需要一个能保持进程运行的主机。最后一点让许多开发者栽了跟头。无服务器函数（Serverless functions）非常适合 REST 端点，但它们并非为维持数千个开放的 Socket 连接而设计。请从一开始就规划一个持久运行的 Node.js 服务器。

Start with the data model A simple, workable model for a team chat app looks like this: Workspace: the tenant. Every other document stores its workspace ID. Member: a user’s membership in a workspace, with a role such as owner, admin or member. Conversation: a room, direct chat or circle, with its type, privacy and participants. Message: text, author, conversation, an optional parent message for threads, reactions and mentions. ReadState: the last message each member has read in each conversation, which drives unread counts. Store the workspace ID on every document, including messages. It keeps queries simple and makes it hard to leak one company’s data into another’s. I go deeper into this in multi-tenant SaaS with MongoDB.

从数据模型开始：一个简单且可行的团队聊天应用模型如下：工作区（Workspace）：租户。其他所有文档都存储其工作区 ID。成员（Member）：用户在工作区中的身份，具有所有者、管理员或成员等角色。对话（Conversation）：房间、私信或圈子，包含其类型、隐私设置和参与者。消息（Message）：文本、作者、对话、用于主题串的可选父消息、反应和提及。阅读状态（ReadState）：每个成员在每个对话中阅读的最后一条消息，用于驱动未读计数。在每个文档（包括消息）上存储工作区 ID。这能简化查询，并防止一家公司的数据泄露给另一家。我在“使用 MongoDB 的多租户 SaaS”一文中对此有更深入的探讨。

Threads without a second collection A thread reply is a message with a parent field. The main room view loads messages where parent is empty; the thread panel loads replies for one parent. A reply counter on the parent message lets the room show “3 replies” without loading them.

无需第二个集合的主题串：主题串回复是一条带有父级字段的消息。主房间视图加载父级为空的消息；主题串面板加载特定父级的回复。父消息上的回复计数器让房间无需加载即可显示“3 条回复”。

Real-time messaging with Socket.IO The REST API handles anything that needs a reliable response: sending a message, editing, deleting, loading history. Socket.IO pushes the result to everyone who should see it. // After the API has saved the message and checked permissions: io.to(`conversation:${message.conversation}`).emit("message:new", toPublic(message)); Each client joins socket rooms only for conversations it is allowed to see. In Tohfique, real-time events are scoped to workspaces and rooms, so people only receive updates for conversations they can access.

使用 Socket.IO 进行实时消息传递：REST API 处理任何需要可靠响应的操作：发送消息、编辑、删除、加载历史记录。Socket.IO 将结果推送给所有应该看到它的人。// 在 API 保存消息并检查权限后：io.to(`conversation:${message.conversation}`).emit("message:new", toPublic(message)); 每个客户端仅加入其有权查看的对话的 Socket 房间。在 Tohfique 中，实时事件被限定在工作区和房间范围内，因此用户只会收到他们有权访问的对话的更新。

Check permissions on every socket event Checking access when the socket connects is not enough. A member can be removed from a private room, or demoted, while their browser stays open. Tohfique enforces role-based access on the server for every request and every socket event. Treat a socket event exactly like an API call: authenticate, check membership, check role, then act. The same principles are covered for HTTP in role-based access control in Next.js.

在每个 Socket 事件上检查权限：仅在 Socket 连接时检查访问权限是不够的。成员可能在浏览器保持打开状态时被从私有房间移除或降级。Tohfique 在服务器端对每个请求和每个 Socket 事件强制执行基于角色的访问控制。将 Socket 事件完全视为 API 调用：进行身份验证、检查成员资格、检查角色，然后执行操作。同样的原则也适用于 Next.js 中基于角色的 HTTP 访问控制。

Typing indicators and presence Typing and presence events are frequent and short-lived, so do not store them in MongoDB. Send them over the socket, throttle typing events on the client to one every few seconds, and expire them on the receiver after a short timeout. Presence can be derived from active connections per user.

输入指示器和在线状态：输入和在线状态事件频繁且短暂，因此不要将它们存储在 MongoDB 中。通过 Socket 发送它们，在客户端将输入事件限制为每几秒一次，并在接收端经过短暂超时后使其过期。在线状态可以根据每个用户的活动连接推导出来。

Unread counts and the inbox Unread counts are what make chat feel organised. Store the last read message per member per conversation, and count newer messages when the sidebar loads. Update the read state when a conversation is opened, not on every message, to keep writes low. Mentions go into a separate inbox so people can catch up on what was addressed to them without reading every room.

未读计数和收件箱：未读计数让聊天显得井井有条。存储每个成员在每个对话中阅读的最后一条消息，并在侧边栏加载时计算较新的消息。在打开对话时更新阅读状态，而不是在每条消息上更新，以保持较低的写入量。提及内容进入单独的收件箱，这样人们无需阅读每个房间即可了解与自己相关的内容。

Search and files Tohfique has one search that covers messages, rooms, people and files, with filters for each. Whatever search engine you use, always apply the workspace and permission filters inside the query, never afterwards. Otherwise private room messages appear in search results for people who cannot open the room. One search across messages, rooms, people and files, with filters. Files shared in conversations stay private to the workspace and are listed in a Files view. Serve them through your API, with an access check, rather than from public URLs.

搜索和文件：Tohfique 有一个涵盖消息、房间、人员和文件的统一搜索功能，并为每项提供过滤器。无论使用什么搜索引擎，始终在查询内部应用工作区和权限过滤器，绝不要在查询之后应用。否则，私有房间的消息会出现在无权打开该房间的人的搜索结果中。跨消息、房间、人员和文件的统一搜索，带有过滤器。在对话中共享的文件对工作区保持私有，并列在“文件”视图中。通过 API 提供这些文件并进行访问检查，而不是通过公共 URL。

Workspace administration Teams need control over who joins and what each role can do. Tohfique’s admin console covers members, roles, invites, insights and an audit log of key changes. Ownership transfer and workspace deletion are protected steps, because they cannot be undone. Tohfique’s admin console: members, roles, invites and an audit log.

工作区管理：团队需要控制谁可以加入以及每个角色可以做什么。Tohfique 的管理控制台涵盖了成员、角色、邀请、洞察和关键变更的审计日志。所有权转移和工作区删除是受保护的操作，因为它们无法撤销。Tohfique 的管理控制台：成员、角色、邀请和审计日志。

A public demo without risk A product demo that requires sign-up loses most visitors. Tohfique’s “Try the Demo” button gives every visitor a private sandbox workspace with sample rooms, conversations and teammates. To keep that safe, sandboxes are

无风险的公共演示：需要注册的产品演示会流失大多数访客。Tohfique 的“尝试演示”按钮为每位访客提供一个私有的沙盒工作区，其中包含示例房间、对话和队友。为了保持安全，沙盒是……