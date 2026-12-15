---
title: "How I timed 13 Google SERP APIs with one Python harness"
originalUrl: "https://dev.to/hasdata_com/how-i-timed-13-google-serp-apis-with-one-python-harness-357e"
date: "2026-12-15T15:00:00.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

I sent the same Google keywords to 13 SERP APIs and timed every response with one Python harness. The speed and success rate of each API are in the full comparison. A speed number means little until you know where the clock started and what counted as a success. So here's the harness, trimmed to the parts that decide the numbers.

我将相同的 Google 关键词发送给 13 个 SERP API，并使用一个 Python 工具对每次响应进行计时。每个 API 的速度和成功率都在完整对比中。除非你知道计时从何开始以及什么被视为成功，否则速度数字意义不大。因此，这里展示了该工具，并删减了决定数值的部分。

One keyword, a different request for each API The keywords ran from "google maps scraper" to "how long to cook roast beef per pound". Some were local searches from Austin, Texas. Every search was in English, from the United States, with a desktop user agent. Each API asks for those settings in its own way. HasData calls the device deviceType, and SerpApi wants engine=google on every call. Serper takes a POST with a JSON body and has no device field at all. So each keyword is one plain dict, and a small builder per API turns it into a request.

一个关键词，每个 API 对应不同的请求。关键词范围从“google maps scraper”到“how long to cook roast beef per pound”。其中一些是来自德克萨斯州奥斯汀的本地搜索。所有搜索均使用英语，来自美国，并使用桌面用户代理。每个 API 对这些设置的要求各不相同。HasData 将设备称为 deviceType，而 SerpApi 要求每次调用都包含 engine=google。Serper 接受带有 JSON 主体的 POST 请求，且根本没有设备字段。因此，每个关键词都是一个简单的字典，每个 API 的小型构建器将其转换为请求。

[Code block omitted]

[代码块省略]

The builders return a requests.Request and send nothing. Building stays apart from timing, so a slow builder never shows up as a slow API. Oxylabs targets a country only. Its builder returns None for a city search, so the harness never sends a US-wide search in place of the Austin one. Every other API in the test can target a city.

构建器返回一个 requests.Request 对象但不发送任何内容。构建过程与计时分离，因此缓慢的构建器不会被误认为是缓慢的 API。Oxylabs 仅支持国家/地区定位。其构建器对于城市搜索返回 None，因此该工具永远不会用全美搜索来代替奥斯汀的搜索。测试中的其他所有 API 都可以定位到城市。

Where the clock starts and stops requests already has a timer in r.elapsed. It stops when the response headers arrive, though. A SERP API sends a lot of JSON after the headers, and that part takes time too. My timer wraps the whole call.

关于计时开始和结束的位置，requests 库中已经有一个 r.elapsed 计时器。然而，它在响应头到达时就会停止。SERP API 在响应头之后会发送大量 JSON 数据，这部分也需要时间。我的计时器涵盖了整个调用过程。

[Code block omitted]

[代码块省略]

Without stream=True, session.send() reads the whole body before it returns. The clock covers the download too. The function never raises. A timeout or a dropped connection turns into a record with an error. That record counts against the API like any other failure.

在没有设置 stream=True 的情况下，session.send() 会在返回前读取整个响应主体。计时器也涵盖了下载过程。该函数不会引发异常。超时或连接中断会变成一条带有错误的记录。该记录会像其他任何失败一样计入 API 的统计中。

I tested the timer without spending a single search. A local server replays a stored response. It sends the headers, waits, then sends the body.

我在不消耗任何搜索额度的情况下测试了计时器。一个本地服务器会重放存储的响应。它发送响应头，等待，然后发送响应主体。

[Code block omitted]

[代码块省略]

to_headers misses the pause, and seconds includes it. If you time with r.elapsed alone, a slow body looks fast. What counted as a result The success rate is the share of keywords that came back with organic results. An error, a timeout and an empty HTTP 200 all count as failures. So the number also reflects uptime. A status check alone gets this wrong in two ways. Some calls answer HTTP 200 with no organic results. And Apify's synchronous run endpoint answers HTTP 201, so status == 200 would fail every Apify search. Two more cases hide in the body. Bright Data sometimes answered HTTP 200 with an empty body or a plain-text error message. And each API keeps the organic results under its own key.

to_headers 漏掉了暂停时间，而 seconds 则包含了它。如果你仅使用 r.elapsed 进行计时，缓慢的响应主体看起来会很快。什么被视为结果？成功率是指返回自然搜索结果的关键词比例。错误、超时和空的 HTTP 200 响应都计为失败。因此，这个数字也反映了正常运行时间。仅进行状态检查会在两个方面出错。有些调用返回 HTTP 200 但没有自然搜索结果。此外，Apify 的同步运行端点返回 HTTP 201，因此 status == 200 会导致所有 Apify 搜索失败。主体中还隐藏了另外两种情况。Bright Data 有时会返回 HTTP 200，但主体为空或包含纯文本错误消息。而且每个 API 都将自然搜索结果保存在各自的键下。

[Code block omitted]

[代码块省略]