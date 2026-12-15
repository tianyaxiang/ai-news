---
title: "Haiku Activity & Contract Report, November 2026"
originalUrl: "https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026/"
date: "2026-12-14T23:59:53.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# Haiku Activity & Contract Report, November 2026

Haiku Activity & Contract Report, November 2026
Blog post by waddlesplash on Mon, 2026-12-14 00:00
contractor, activity report
This report covers hrev60317 through hrev60523.

2026年11月Haiku活动与合同报告
由waddlesplash发布于2026年12月14日周一
承包商，活动报告
本报告涵盖了从hrev60317到hrev60523的变更。

There was a Haiku coding sprint in Poland the first week of November; you can read all about it in PulkoMandy’s report. Since there’s no need to be redundant, this report omits most of the changes that were done at the coding sprint: you can just read the coding sprint report to learn about those.

11月的第一周在波兰举行了一次Haiku编码冲刺活动；你可以在PulkoMandy的报告中阅读相关详情。由于无需赘述，本报告省略了编码冲刺期间完成的大部分变更：你可以直接阅读编码冲刺报告以了解这些内容。

Also worth noting is that there are now a lot of changes appearing in Haiku that are due to developers noticing problems being fixed (or “fixed”, i.e. incorrectly, in many cases) in the pro-LLM forks of Haiku. While Haiku does not accept any LLM-generated code and all changes are thus hand-written, a bug is a bug no matter how it’s discovered, so we consider this “fair game”.

同样值得注意的是，Haiku中现在出现了许多变更，这是因为开发者注意到了一些在Haiku的“亲LLM”分支中被修复（或在许多情况下是“错误修复”）的问题。虽然Haiku不接受任何LLM生成的代码，所有变更均为手写，但无论漏洞是如何被发现的，漏洞终究是漏洞，因此我们认为这属于“公平竞争”。

But don’t take this as an invitation to post LLM-generated bug reports to the bug tracker or forums: while “LLM-generated” tests may be tolerated if they’re attached to tickets (they still won’t be allowed in the source tree), LLM-generated text (prose) is not allowed in bug reports or forum posts. If you have a problem that you are experiencing, then describe it in your own words; if you have a problem the LLM is ‘reporting’, but you can’t describe it in your own words (and especially if you don’t have anything showing it’s actually a practical problem), then please don’t file a ticket about it.

但这并不意味着你可以向漏洞追踪系统或论坛发布LLM生成的漏洞报告：虽然如果将“LLM生成”的测试附在工单中可能会被容忍（它们仍然不允许进入源代码树），但漏洞报告或论坛帖子中不允许出现LLM生成的文本（散文）。如果你遇到了问题，请用你自己的话描述它；如果你遇到的问题是LLM“报告”的，但你无法用自己的话描述（尤其是当你没有任何证据表明它确实是一个实际问题时），请不要为此提交工单。

With all that being said, on to the report!
Applications
AutumnMeowMeow continued work on Terminal, updating and improving support for mouse events, fixing “bright” colors (the ones from the color scheme weren’t actually used), adjusting how bold text is handled, and more.

话不多说，进入报告正文！
应用程序
AutumnMeowMeow继续在Terminal上进行开发，更新并改进了对鼠标事件的支持，修复了“明亮”颜色（配色方案中的颜色实际上并未被使用），调整了粗体文本的处理方式，等等。

apl cleaned up the HaikuDepot protocol schema generation rules, paving the way for some upcoming schema changes and implementing more validations. He also fixed a problem with its “system clock out of sync” message.

apl清理了HaikuDepot协议模式生成规则，为即将到来的一些模式变更铺平了道路，并实现了更多的验证。他还修复了其“系统时钟不同步”消息的问题。

waddlesplash fixed some problems with folder background images in Tracker, where they wouldn’t get loaded, drawn, or unloaded properly in many circumstances. He also fixed a potential use-after-free in the thumbnail generation code.

waddlesplash修复了Tracker中文件夹背景图像的一些问题，这些图像在许多情况下无法正确加载、绘制或卸载。他还修复了缩略图生成代码中一个潜在的释放后使用（use-after-free）漏洞。

nipos added support for setting the Deskbar to “mini mode” via its preflet (previously it was only possible to do this by dragging the Deskbar around.)

nipos增加了通过其首选项小程序将Deskbar设置为“迷你模式”的支持（此前只能通过拖动Deskbar来实现）。

jscipione implemented support for registering disk images by asking to open them with DriveSetup. (PulkoMandy came by later and fixed a logic error in the new code.)

jscipione实现了通过请求使用DriveSetup打开磁盘镜像来注册它们的支持。（PulkoMandy随后修复了新代码中的一个逻辑错误。）

korli fixed the NTP implementation in Time’s accounting for network delay, and made it set the system time with microsecond accuracy.

korli修复了Time中NTP实现对网络延迟的计算，并使其能够以微秒级的精度设置系统时间。

phoudoin fixed a number of crashes and other problems in TextSearch.

phoudoin修复了TextSearch中的一些崩溃和其他问题。

Command line tools
sleipbyte fixed listattr’s error messages when it can’t read all of an attribute’s data (and also added an implementation of listattr for the fs_shell used in the build system and for testing.)

命令行工具
sleipbyte修复了listattr在无法读取所有属性数据时的错误消息（并为构建系统和测试中使用的fs_shell添加了listattr的实现）。

korli added support for dumping msghdr contents to strace.

korli增加了将msghdr内容转储到strace的支持。

Kits
looncraz fixed a use-after-free leading to a crash in BMenuField.

工具包
looncraz修复了一个导致BMenuField崩溃的释放后使用漏洞。

jackburton79 fixed a number of problems in the FFmpeg media add-on, including memory leaks, potential crashes, incorrect timestamps, and more.

jackburton79修复了FFmpeg媒体插件中的多个问题，包括内存泄漏、潜在崩溃、不正确的时间戳等。

waddlesplash fixed some problems with handling of nested BPictures that were leading to crashes.

waddlesplash修复了一些导致崩溃的嵌套BPictures处理问题。

waddlesplash completed and merged a change that had been started by X512 and jscipione to support multibyte (Unicode) shortcuts in menu items. This finally makes it possible for standard menus to have non-ASCII keyboard shortcut characters.

waddlesplash完成并合并了一项由X512和jscipione发起的变更，以支持菜单项中的多字节（Unicode）快捷键。这终于使得标准菜单可以使用非ASCII键盘快捷字符成为可能。

waddlesplash introduced a new variant of BMessage::Unflatten that takes a size parameter. Previously, there were only two versions of this API: one that took a raw buffer (void*), and one that took a BDataIO, going all the way back to BeOS. The BDataIO version did bounds checking, as if there wasn’t enough message data in the BDataIO, it would error out; but if the raw buffer had less data than the message header claimed to have, we would overrun the buffer and crash (or cause other problems.) After introducing the new API call, he updated most places across the source tree that used the raw-buffer version to use the new one, and then marked the old one deprecated, so that compiler warnings (or errors) will be generated if it’s attempted to be used. He also made a number of other cleanups and error handling fixes to the BMessage implementation, as well as some fixes to BDataIO’s convenience routines.

waddlesplash引入了一个带有大小参数的BMessage::Unflatten新变体。此前，该API只有两个版本：一个接收原始缓冲区（void*），另一个接收BDataIO，这两个版本可以追溯到BeOS时代。BDataIO版本进行了边界检查，如果BDataIO中没有足够的消息数据，它会报错；但如果原始缓冲区的数据少于消息头声明的数据，就会导致缓冲区溢出并崩溃（或引发其他问题）。在引入新的API调用后，他更新了源代码树中大多数使用原始缓冲区版本的地方，改用新版本，并将旧版本标记为弃用，以便在尝试使用时生成编译器警告（或错误）。他还对BMessage实现进行了许多其他清理和错误处理修复，并对BDataIO的便利例程进行了一些修复。

nipos, following the Unflatten changes, came by and adjusted a lot of code to use BStackOrHeapArray instead of the stack or heap directly, improving efficiency and error handling or making code much simpler in many cases.

nipos在Unflatten变更之后，调整了大量代码以使用BStackOrHeapArray而不是直接使用栈或堆，从而提高了效率和错误处理能力，并在许多情况下简化了代码。

waddlesplash fixed some signal handling problems in the Network Kit, fixing some long-standing issues with pkgman’s download operations.

waddlesplash修复了Network Kit中的一些信号处理问题，解决了pkgman下载操作中长期存在的一些问题。

axeld fixed a buffer sizing problem in the “driver settings” format parser.

axeld修复了“驱动程序设置”格式解析器中的一个缓冲区大小问题。

waddlesplash made some changes towards support for live font changes.

waddlesplash为支持实时字体更改做出了一些变更。

phoudoin reworked the Print Preview window to use layouts and a toolbar.

phoudoin重构了打印预览窗口，使用了布局和工具栏。

phoudoin fixed a keymap-handling regression that was breaking window management shortcuts.

phoudoin修复了一个破坏窗口管理快捷键的键盘映射处理回归问题。

Servers
phoudoin changed the “Line Printer” print add-on to use the Layout Kit for its setup window.

服务器
phoudoin将“行式打印机”打印插件更改为在其设置窗口中使用Layout Kit。

jscipione made Shift+Opt+Tab go backwards through a set of stacked windows.

jscipione实现了Shift+Opt+Tab在堆叠窗口集中反向切换的功能。

X512 fixed some drawing artifacts in app_server’s drawing engine.

X512修复了app_server绘图引擎中的一些绘图伪影。

waddlesplash fixed some flag mixups that were causing bitmap tiling to behave incorrectly in app_server.

waddlesplash修复了一些导致app_server中位图平铺行为不正确的标志混淆问题。

waddlesplash reworked how the block_thread syscall (which is used to implement userland rwlocks) operates, fixing a number of error conditions and other problems.

waddlesplash重构了block_thread系统调用（用于实现用户空间读写锁）的操作方式，修复了许多错误条件和其他问题。

waddlesplash dropped the MD5 implementation that was specific to the POP3 and SMTP implementations, and used a generic shared one instead. This seems to have fixed a number of problems, as the mail MD5 implementation was old and used incorrect types for 64-bit machines. He also fixed some problems with error handling in the SMTP implementation.

waddlesplash放弃了特定于POP3和SMTP实现的MD5实现，改用了一个通用的共享实现。这似乎修复了许多问题，因为旧的邮件MD5实现非常陈旧，且在64位机器上使用了不正确的类型。他还修复了SMTP实现中错误处理的一些问题。

waddlesplash added an internal API to fetch boolean safe-mode options, a

waddlesplash添加了一个用于获取布尔安全模式选项的内部API，一个