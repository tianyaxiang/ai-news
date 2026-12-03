---
title: "The end of freelance web development"
originalUrl: "https://marcarea.com/weblog/2026/11/04/ai-and-me"
date: "2026-12-02T18:00:41.000Z"
excerpt: false
---

# The end of freelance web development

Trust me, this title sounds better with a French accent.

相信我，这个标题用法语口音读起来会更好听。

I've been freelancing for 17 years, but I think I'm about to shut down my web development business.

我从事自由职业已经 17 年了，但我认为我即将关闭我的网页开发业务。

Freelance web development has become a thing of the past in just a couple of months. There's no point in selling web development services anymore when a customer can get better results with just a couple of tokens at a fraction of the price.

在短短几个月内，自由职业网页开发已成为过去式。当客户只需花费极低的价格，用几个 Token 就能获得更好的结果时，再兜售网页开发服务已经毫无意义。

As long as tokens remain this cheap, my business is no longer sustainable.

只要 Token 的价格保持如此低廉，我的业务就无法再维持下去。

The job now is managing coding agents. But anyone who has ever been in a management position knows that this is actually micromanagement rather than management. You need to read absolutely everything LLMs produce to avoid mistakes.

现在的工作是管理编程代理。但任何担任过管理职位的人都知道，这实际上是微观管理，而非真正的管理。为了避免错误，你必须阅读大语言模型（LLM）生成的每一行内容。

The day managing coding agents stops being micromanagement and actually becomes management will be the day coding is solved.

当管理编程代理不再是微观管理，而真正成为管理的那一天，就是编程问题被彻底解决的一天。

Until then, knowing how to program is still an advantage when it comes to validating that what gets produced isn't bullshit.

在此之前，懂得编程在验证生成内容是否为废话方面仍然具有优势。

This means that the development process nowadays sometimes feels like one endless code review.

这意味着现在的开发过程有时感觉就像一场无休止的代码审查。

So now, I need to pivot my career. That's a bit frightening.

所以现在，我需要转换职业方向。这有点令人害怕。

But there are also crazy and exciting things I've been able to do with LLMs! A developer who was once limited to a specific set of tasks is now a one-man army.

但我也能利用大语言模型做一些疯狂而令人兴奋的事情！曾经局限于特定任务的开发者，现在已成为一支“一人军队”。

I'm using LLMs to summarize, correct, polish, and enhance my writing.

我正在使用大语言模型来总结、纠正、润色和提升我的写作。

But they're also incredibly useful for breaking down Japanese sentences and explaining grammatical nuances.

它们在拆解日语句子和解释语法细微差别方面也非常有用。

I use them almost daily for this purpose, and I feel like this speeds up my learning process.

我几乎每天都为此使用它们，我觉得这加快了我的学习进程。

And did I mention that they're excellent at translating?

我提到过它们非常擅长翻译吗？

I've used an LLM to build a Japanese-French dictionary for the macOS Dictionary app.

我曾使用大语言模型为 macOS 词典应用构建了一部日法词典。

It takes the free Jibiki dictionary data and converts it into a native macOS .dictionary bundle.

它获取免费的 Jibiki 词典数据，并将其转换为原生的 macOS .dictionary 包。

I didn't have to look at the structure of the Jibiki XML source files or Apple's rather specific dictionary infrastructure even once.

我甚至不需要看一眼 Jibiki XML 源文件的结构，也不需要了解苹果公司那套相当特殊的词典架构。

I gave Claude Code an example of a built-in macOS dictionary along with the source files, and let it figure out the rest.

我给 Claude Code 提供了一个内置 macOS 词典的示例以及源文件，然后让它处理剩下的工作。

I then iterated on bug fixes and edge cases, asking it to add unit tests along the way.

随后，我针对错误修复和边缘情况进行了迭代，并要求它在此过程中添加单元测试。

It took me a couple of days. But this would have taken me weeks of work without an LLM.

这花了我几天时间。但如果没有大语言模型，这本需要我几周的工作量。

I've used an LLM to bring the 2011 edition of the French dictionary Le Petit Robert back to my Mac.

我曾使用大语言模型将 2011 版的法语词典《Le Petit Robert》重新带回我的 Mac。

Its original application no longer works on modern versions of macOS, and there's no standalone version available anymore.

其原始应用程序已无法在现代 macOS 版本上运行，且不再提供独立版本。

The original data was stored in binary formats. I used Claude Code to reverse-engineer the .DAT files from the original PowerPC/i386 application:

原始数据以二进制格式存储。我使用 Claude Code 对原始 PowerPC/i386 应用程序中的 .DAT 文件进行了逆向工程：

I also managed to get it to recover the audio pronunciations.

我还成功让它恢复了音频发音。

It took a couple of days to turn an obsolete application into a fully functional native macOS dictionary. Once again, without ever having to look at the structure of the source files.

将一个过时的应用程序变成一个功能齐全的原生 macOS 词典只用了几天时间。同样，我根本不需要查看源文件的结构。

I've used WhisperX and Demucs to generate Japanese subtitles from a video.

我曾使用 WhisperX 和 Demucs 从视频中生成日语字幕。

Demucs reads the audio straight from the video and separates the voices from background music and sound effects.

Demucs 直接从视频中读取音频，并将人声与背景音乐及音效分离开来。

WhisperX then uses the whisper-large-v3 model and silero to transcribe the voices track and generate a properly timed .srt file.

随后，WhisperX 使用 whisper-large-v3 模型和 silero 对人声音轨进行转录，并生成时间轴准确的 .srt 文件。

I then used Opus 5.5 to translate the subtitles into French. WhisperX misheard some words, but Opus was able to correct some of those transcription errors.

接着，我使用 Opus 5.5 将字幕翻译成法语。WhisperX 听错了一些词，但 Opus 能够纠正其中一些转录错误。

It also identified and removed lines that Whisper had hallucinated, and marked unintelligible dialogue rather than making up translations.

它还识别并删除了 Whisper 产生的幻觉内容，并标记了无法理解的对话，而不是胡乱翻译。

Some manual corrections were still necessary, but the result was more than good enough.

虽然仍需要一些人工校对，但结果已经足够好了。

It took me a couple of hours to put together a fairly complex audio-processing and translation workflow.

我只用了几个小时就搭建起了一套相当复杂的音频处理和翻译工作流。

So, I don't really know what my professional future looks like anymore.

所以，我真的不知道我的职业未来会是什么样子了。

But I've rarely had so much fun experimenting with technology and building things.

但我很少像现在这样，在尝试技术和构建事物时感到如此快乐。