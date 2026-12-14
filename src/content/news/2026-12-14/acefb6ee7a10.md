---
title: "Analyzing the Buildkite incident on Nov 11, 2026"
originalUrl: "https://surfingcomplexity.blog/2026/12/13/buildkite-incident-nov-11-2026/"
date: "2026-12-14T08:23:27.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

### Analyzing the Buildkite incident on Nov 11, 2026

Lorin Hochstein incidents, resilience, systems December 13, 2026 8 Minutes Today’s incident writeup comes to us from Buildkite, which is a continuous-integration-as-a-service company. If you work in tech, you’ve dealt with these systems before: you push up your code to the git server, and then a build job automatically runs; the sort of thing that Jenkins or GitHub Actions does.

今天的事故报告来自 Buildkite，这是一家提供持续集成即服务（CIaaS）的公司。如果你在科技行业工作，你一定接触过这类系统：当你将代码推送到 git 服务器后，构建任务会自动运行；这类似于 Jenkins 或 GitHub Actions 的工作方式。

Essentially, it’s a system that schedules batch jobs, and the most common way to trigger a job is by pushing new commits to a git server. As LLMs drive the volume of code changes up, and as orgs move away from human code review, we’re going to see CI systems become the bottleneck for getting new code into production, which means that companies can expect to see more and more CI-related saturation incidents in the future, regardless of whether they use in-house CI systems or external ones. Let’s dive in!

本质上，它是一个调度批处理作业的系统，而触发作业最常见的方式就是向 git 服务器推送新的提交。随着大语言模型（LLM）推动代码变更量的增加，以及各组织逐渐减少人工代码审查，我们将看到 CI 系统成为代码进入生产环境的瓶颈。这意味着无论公司使用的是自建 CI 系统还是外部系统，未来都将面临越来越多的 CI 相关饱和事故。让我们深入了解一下！

I’m sure you’ve seen some sort of CI status page at your own organization which shows you a history of builds, organized chronologically and with the sha of the commit, which indicates whether the tests succeeded, failed, is currently running, or is scheduled to run in the future. It also typically has a bunch of other detail like timestamps, output logs, links to built artifacts, etc. For our purposes, I only care about the commit and the current status, so I’ll use a stylized representation of a build history:

我相信你在自己的公司一定见过某种 CI 状态页面，它按时间顺序显示构建历史，并附带提交的 SHA 值，标明测试是成功、失败、正在运行还是计划在未来运行。它通常还包含时间戳、输出日志、构建产物链接等其他详细信息。为了本文的目的，我只关心提交和当前状态，因此我将使用一种简化的构建历史表示法：

7be25b6 📆 (scheduled) <---- newest
30911be 🔄 (running)
6f37e2c ✅ (succeeded)
1edeb7b ❌ (failed)
ae0ed9e ✅ (succeeded)
...

7be25b6 📆 (已计划) <---- 最新
30911be 🔄 (运行中)
6f37e2c ✅ (成功)
1edeb7b ❌ (失败)
ae0ed9e ✅ (成功)
...

Dealing with multiple scheduled builds If you’ve used a CI system before, you know that you’ll sometimes do a push, and then realize that you forgot to commit a file, or that the unit tests are actually failing because of an obvious reason, and so you quickly push a follow-up commit. Or maybe you meant to merge in the main branch before pushing. By default, Buildkite runs the build job against each commit you push.

处理多个已计划的构建：如果你使用过 CI 系统，就会知道有时在推送后，你会意识到忘记提交某个文件，或者单元测试因为显而易见的原因失败了，于是你很快推送了一个后续提交。或者，你可能本想在推送前先合并主分支。默认情况下，Buildkite 会针对你推送的每个提交运行构建任务。

For example, let’s say you pushed up two commits (7be25b6, 57ab86c), and you only care about the result of 57ab86c. Right after pushing up the commits, the build history status would look something like this.

例如，假设你推送了两个提交（7be25b6, 57ab86c），而你只关心 57ab86c 的结果。在推送这些提交后，构建历史状态看起来会像这样：

57ab86c 📆 (the one you pushed immediately afterwards)
7be25b6 📆 (the first one you pushed)
30911be 🔄 
6f37e2c ✅
1edeb7b ❌
ae0ed9e ✅ 

57ab86c 📆 (你随后立即推送的那个)
7be25b6 📆 (你第一个推送的那个)
30911be 🔄 
6f37e2c ✅
1edeb7b ❌
ae0ed9e ✅ 

Buildkite allows you to configure how to handle these multiple pending builds via the skip queued intermediate builds option. With this option enabled, Buildkite would skip all of the pending builds except for the most recent one:

Buildkite 允许你通过“跳过排队中的中间构建”（skip queued intermediate builds）选项来配置如何处理这些多个待处理的构建。启用此选项后，Buildkite 将跳过除最新构建之外的所有待处理构建：

57ab86c 📆
7be25b6 ➖ (skipped because there's a newer build)
30911be 🔄
6f37e2c ✅
1edeb7b ❌
ae0ed9e ✅ 

57ab86c 📆
7be25b6 ➖ (已跳过，因为有更新的构建)
30911be 🔄
6f37e2c ✅
1edeb7b ❌
ae0ed9e ✅ 

How skipping intermediate builds is implemented Here’s my understanding of how Buildkite implements the skip intermediate builds feature. Buildkite tracks the state of jobs in a Postgres table. According to the write-up, the table has at least two columns: ID (primary key) and current state. Let’s pretend it looks like this:

跳过中间构建的实现方式：这是我对 Buildkite 如何实现“跳过中间构建”功能的理解。Buildkite 在 Postgres 表中跟踪作业的状态。根据报告，该表至少有两列：ID（主键）和当前状态。我们假设它看起来像这样：

ID | Commit | State
---|---|---
127 | 57ab86c | scheduled
126 | 7be25b6 | scheduled
125 | 30911be | running
124 | 6f37e2c | succeeded
123 | 1edeb7b | failed

ID | 提交 | 状态
---|---|---
127 | 57ab86c | 已计划
126 | 7be25b6 | 已计划
125 | 30911be | 运行中
124 | 6f37e2c | 成功
123 | 1edeb7b | 失败

The writeup talks about actions that occur “when a new build is created”. Builds start out in the creating state, so I am assuming from context that this is the creation is the beginning of the build job lifecycle, which results in a new record being added to the table. When a new build job is created, something queries the database to get the set of other builds that have already been scheduled. These scheduled builds get added to a work queue. A separate worker then updates the database table to mark the intermediate build jobs as skipped.

报告中提到了“当新构建被创建时”所采取的行动。构建最初处于创建状态，因此我根据上下文推测，这是构建任务生命周期的开始，会导致表中增加一条新记录。当创建新的构建任务时，系统会查询数据库以获取已计划的其他构建集合。这些已计划的构建会被添加到工作队列中。随后，一个单独的工作进程会更新数据库表，将中间构建任务标记为已跳过。

My understanding of the flow The writeup says: The SQL we use to skip a build follows a common pattern in our code base of updating a row by specifying both its primary key ID and it’s current state. Based on that text, it sounds to me that the skip build worker executes an update query that looks something like this:

我对流程的理解：报告中写道：“我们用来跳过构建的 SQL 遵循我们代码库中的一种常见模式，即通过指定主键 ID 和当前状态来更新行。”基于这段文字，听起来跳过构建的工作进程执行的更新查询类似于这样：

UPDATE builds SET state = 'skipped' WHERE id = 126 AND state = 'scheduled'

UPDATE builds SET state = 'skipped' WHERE id = 126 AND state = 'scheduled'

I suspect they also match on state because of concurrency issues: some other worker may have already started running the job, and so you don’t want to mark a job that has already started running as skipped. Adding that additional state clause would prevent that. However, as we’ll see, it will create its own problems.

我怀疑他们匹配状态也是出于并发问题的考虑：其他工作进程可能已经开始运行该任务，因此你不希望将一个已经开始运行的任务标记为已跳过。增加额外的状态子句可以防止这种情况。然而，正如我们将看到的，这会引发它自己的问题。

A customer with a lot of scheduled builds decides to skip them In the example I gave above, there was only a single scheduled build that needed to be marked as skipped, and I suspect that’s a common case. However, it turns out that one of Buildkite’s customers had several thousand intermediate builds in scheduled state. Somebody at this company must have said, “hey, we don’t need to wait for all of these other builds to run, we can just skip them!” Because on November 11th, at 18:25 UTC, that customer enabled the skip queued intermediate builds. At this point, the skip build worker starts executing the SQL queries to mark the scheduled builds as skipped. And these queries start getting sloooow.

一位拥有大量已计划构建的客户决定跳过它们：在我上面给出的例子中，只有一个已计划的构建需要被标记为跳过，我怀疑这是常见情况。然而，事实证明 Buildkite 的一位客户有数千个处于已计划状态的中间构建。这家公司的某个人一定说过：“嘿，我们不需要等待所有这些其他构建运行，我们可以直接跳过它们！”因为在 11 月 11 日 UTC 时间 18:25，该客户启用了“跳过排队中的中间构建”功能。此时，跳过构建的工作进程开始执行 SQL 查询，将已计划的构建标记为已跳过。而这些查询开始变得非常缓慢。

Lies, damned lies, and statistics: a query planner horror story Let’s look again at the SQL query that marks builds as skipped:

谎言、该死的谎言和统计数据：查询规划器的恐怖故事。让我们再次看看标记构建为已跳过的 SQL 查询：

UPDATE builds SET state = 'skipped' WHERE id = 126 AND state = 'scheduled'

UPDATE builds SET state = 'skipped' WHERE id = 126 AND state = 'scheduled'

Note that the WHERE clause matches on two columns: the id (primary key) and the state. Since the id is the primary key, it is indexed. However, for this table, the state column is also indexed. Technically, it’s a partial index, because they only index the ‘scheduled‘ rows.

请注意，WHERE 子句匹配两列：id（主键）和 state。由于 id 是主键，它是有索引的。然而，对于这张表，state 列也有索引。从技术上讲，这是一个部分索引，因为他们只对“scheduled”（已计划）行建立了索引。

CREATE INDEX builds_scheduled_idx ON builds (id) WHERE state = 'scheduled'; (Note: I wasn’t even aware of partial indexes before reading this writeup)

CREATE INDEX builds_scheduled_idx ON builds (id) WHERE state = 'scheduled'; （注：在阅读这份报告之前，我甚至不知道部分索引的存在）

The query planner has to decide which column to use to execute the update query. To do so, it estimates the cost of each index, then chooses the one with the lowest cost. To estimate the cost of the partial index, the query planner uses statistics that Postgres periodically collects. Here I’ll quote the writeup directly (emphasis mine): Because there is norm

查询规划器必须决定使用哪一列来执行更新查询。为此，它会评估每个索引的成本，然后选择成本最低的一个。为了评估部分索引的成本，查询规划器会使用 Postgres 定期收集的统计信息。在此我直接引用报告（重点由我标注）：因为存在 norm