---
title: "How to Install and Update .NET SDKs With dotnetup, No sudo Needed"
originalUrl: "https://dev.to/mango7777/how-to-install-and-update-net-sdks-with-dotnetup-no-sudo-needed-2ke6"
date: "2026-12-03T21:00:00.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# How to Install and Update .NET SDKs With dotnetup, No sudo Needed

Anyone who has set up .NET on a fresh Linux box knows the routine: a package manager that is a version behind, a tarball you unpack by hand, or the dotnet-install script plus a PATH edit you'll forget by next month. Microsoft has now put a proper tool in that gap. dotnetup entered public preview on October 15, announced on the .NET Blog by Chet Husk, who works on the SDK team, and it follows the model of Rust's rustup and Node's nvm. I think it is worth ten minutes if you juggle more than one .NET version, mostly because of one design choice: you ask for a channel, not a version number.

任何在全新的 Linux 系统上配置过 .NET 的人都知道这套流程：包管理器版本滞后、手动解压 tarball，或者使用 dotnet-install 脚本并进行你下个月就会忘记的 PATH 编辑。微软现在填补了这一空白，推出了一款合适的工具。dotnetup 于 10 月 15 日进入公开预览阶段，由 SDK 团队的 Chet Husk 在 .NET 博客上宣布。它遵循了 Rust 的 rustup 和 Node 的 nvm 的模式。如果你需要同时处理多个 .NET 版本，我认为它值得你花十分钟尝试，主要是因为一个设计选择：你请求的是一个“频道”（channel），而不是具体的版本号。

What follows is the day-to-day routine. Prerequisites. macOS, Linux or Windows. No admin rights are needed; dotnetup keeps everything in your user directory. Because this is a preview, Microsoft's documentation says commands and behaviour may change between releases and that production machines should stay on installers, package managers or Visual Studio. We haven't run it ourselves, so the commands below come from Microsoft's announcement and the reporting of InfoQ, InfoWorld and Start Debugging.

以下是日常操作流程。先决条件：macOS、Linux 或 Windows。无需管理员权限；dotnetup 将所有内容保存在你的用户目录中。由于这是预览版，微软的文档指出命令和行为可能会在不同版本间发生变化，生产环境机器应继续使用安装程序、包管理器或 Visual Studio。我们尚未亲自运行该工具，因此以下命令来自微软的公告以及 InfoQ、InfoWorld 和 Start Debugging 的报道。

Install it and run init Microsoft's bootstrap scripts download the binary, check a SHA-512 checksum and put it in ~/.dotnetup. Pick yours:

安装并运行 init。微软的引导脚本会下载二进制文件，校验 SHA-512 校验和，并将其放入 ~/.dotnetup。选择你的系统：

Then initialise: dotnetup init. According to the announcement, init sets up your shell profile so dotnet works immediately and fetches the latest stable SDK. list prints what dotnetup manages in your home folder. InfoWorld's tester found that the installer printed two lines to run to set the path, so if dotnet isn't found in a fresh terminal, look at the installer's last output.

然后初始化：dotnetup init。根据公告，init 会设置你的 shell 配置文件，以便 dotnet 可以立即工作并获取最新的稳定版 SDK。list 命令会打印出 dotnetup 在你的主文件夹中管理的内容。InfoWorld 的测试人员发现安装程序会打印出两行用于设置路径的命令，因此如果在一个新的终端中找不到 dotnet，请查看安装程序的最后输出。

Choose an access mode before you accept the default. This is the step I'd slow down on. The tool has three modes that decide how .NET is exposed to your terminal and tools. none leaves PATH and DOTNET_ROOT alone. You run everything through the tool, for example dotnetup dotnet build. shell edits your shell profile so dotnet resolves to the managed install in terminal sessions. everywhere changes the system PATH and sets DOTNET_ROOT, needs elevation, and is the default on Windows.

在接受默认设置之前，请选择访问模式。这是我建议放慢脚步的一步。该工具有三种模式，决定了 .NET 如何暴露给你的终端和工具。none 模式不会更改 PATH 和 DOTNET_ROOT，你需要通过该工具运行所有内容，例如 dotnetup dotnet build。shell 模式会编辑你的 shell 配置文件，使终端会话中的 dotnet 指向受管理的安装路径。everywhere 模式会更改系统 PATH 并设置 DOTNET_ROOT，需要提升权限，并且是 Windows 上的默认设置。

The documentation warns that everywhere takes precedence over machine-wide installs, including the one Visual Studio installs. A project that needs an SDK it hasn't installed can then fail to build. Setup offers to migrate existing machine-wide installs, but unless you plan to move everything, start with shell or none.

文档警告说，everywhere 模式的优先级高于全机安装（包括 Visual Studio 安装的版本）。如果项目需要的 SDK 未安装，可能会导致构建失败。安装程序会建议迁移现有的全机安装，但除非你打算迁移所有内容，否则请从 shell 或 none 模式开始。

Track channels instead of versions. The idea that separates it from the install scripts is that you request an intent: latest or lts for the newest stable or long-term-support release; preview or daily for pre-release builds; a major such as 10, a minor such as 10.0, or a feature band such as 10.0.1xx. The tool resolves each to a concrete release. Exact versions you request stay pinned, so a requirement for 10.0.3 will not move on update. A feature band keeps following servicing releases within that band.

追踪频道而非版本。它与安装脚本的区别在于，你请求的是一种意图：latest 或 lts 用于获取最新的稳定版或长期支持版本；preview 或 daily 用于预发布版本；major（如 10）、minor（如 10.0）或 feature band（如 10.0.1xx）。该工具会将每个请求解析为具体的版本。你请求的确切版本会被锁定，因此对 10.0.3 的要求在更新时不会改变。功能带（feature band）则会持续追踪该带内的服务更新。

Monthly servicing becomes one command: dotnetup update. It re-resolves every tracked channel and installs the newest matching versions, then removes components no remaining requirement needs. If you only want one piece, target it: dotnetup runtime install aspnetcore@10.0.

每月服务更新只需一条命令：dotnetup update。它会重新解析每个被追踪的频道并安装最新的匹配版本，然后删除不再需要的组件。如果你只需要安装某一部分，可以指定它：dotnetup runtime install aspnetcore@10.0。

Microsoft lists the SDK, the .NET runtime, the ASP.NET Core runtime and the Windows Desktop runtime as supported. One reminder from the announcement: updating your machine does not patch applications you've already shipped, and self-contained apps need to be republished with the new runtime.

微软列出了 SDK、.NET 运行时、ASP.NET Core 运行时和 Windows 桌面运行时作为支持对象。公告中有一个提醒：更新你的机器并不会修补你已经发布的应用，自包含（self-contained）应用需要使用新的运行时重新发布。

Let global.json decide, per repository. Inside a repository, run dotnetup sdk install with no channel. It walks up from the current directory, uses the nearest global.json, and falls back to latest if none exists. A malformed file makes the command fail rather than silently using a parent directory. According to Start Debugging, it turns the file's rollForward setting into a tracked channel.

让 global.json 按仓库决定。在仓库内部，运行不带频道的 dotnetup sdk install。它会从当前目录向上查找，使用最近的 global.json，如果不存在则回退到 latest。格式错误的文件会导致命令失败，而不是静默使用父目录的配置。据 Start Debugging 称，它会将文件中的 rollForward 设置转换为被追踪的频道。

So a team that pins 10.0.103 with latestPatch gets patch updates in the same feature band. dotnetup list shows the global.json path as the source of each requirement, which tells you which repo is keeping an old SDK installed. There's also a flag for teams that pin exact patch versions: dotnetup sdk install --update-global-json, and later dotnetup sdk update --update-global-json, installs the newest SDK in the derived channel and rewrites only sdk.version.

因此，锁定 10.0.103 并使用 latestPatch 的团队可以在同一个功能带内获得补丁更新。dotnetup list 会显示 global.json 的路径作为每个需求来源，这能告诉你哪个仓库保留了旧的 SDK。对于锁定确切补丁版本的团队，还有一个标志：dotnetup sdk install --update-global-json，随后使用 dotnetup sdk update --update-global-json，它会安装派生频道中的最新 SDK 并仅重写 sdk.version。

Test previews and daily builds without a mess. This used to mean hunting for tarballs on GitHub and editing environment variables. Now: dotnetup sdk install preview, dotnetup runtime install daily, dotnetup sdk install daily. They install next to your stable SDKs. The docs say daily builds aren't code-signed, so use them to check a bug fix, not to build anything you ship. To update the tool itself, run dotnetup self update.

在不造成混乱的情况下测试预览版和每日构建版。这过去意味着要在 GitHub 上寻找 tarball 并编辑环境变量。现在：dotnetup sdk install preview、dotnetup runtime install daily、dotnetup sdk install daily。它们会安装在你的稳定版 SDK 旁边。文档称每日构建版没有经过代码签名，因此请仅用它们来检查错误修复，不要用于构建任何你要发布的内容。要更新工具本身，请运行 dotnetup self update。

Check which SDK your terminal and editor actually use. After any change in access mode, confirm what resolves. These are the standard .NET commands, and they work the same as before: dotnet --list-sdks, dotnet --info. Run them in a new terminal and again from your IDE's terminal. In shell mode, an editor started from a desktop launcher may not read your shell.

检查你的终端和编辑器实际使用的 SDK。在更改访问模式后，确认解析结果。这些是标准的 .NET 命令，工作方式与以前相同：dotnet --list-sdks、dotnet --info。在新的终端中运行它们，并再次在 IDE 的终端中运行。在 shell 模式下，从桌面启动器启动的编辑器可能无法读取你的 shell 配置。