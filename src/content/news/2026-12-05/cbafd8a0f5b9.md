---
title: "The future of Lume"
originalUrl: "https://lume.land/blog/posts/lume-4/"
date: "2026-12-04T18:05:06.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

# The future of Lume

As you may know, Deno is sunsetting after being acquired by Cloudflare. This is not a big surprise if we look at the company's activity in the latest months. For some time now, I suspected that Deno wouldn't last long, and I began preparing Lume for whatever might happen. I created the FAQ page explaining what to do if Deno disappears and started making changes in the architecture to make Lume easier to port to other runtimes. What I didn't expect is the abandonment of the runtime (it will be maintained for just one year).

如你所知，Deno 在被 Cloudflare 收购后即将停止运营。如果我们观察该公司近几个月的动态，这并不令人意外。一段时间以来，我一直怀疑 Deno 无法长久，并开始为可能发生的任何情况准备 Lume。我创建了常见问题解答页面，解释了如果 Deno 消失该怎么办，并开始对架构进行更改，以便更容易将 Lume 移植到其他运行时。我没料到的是该运行时的被遗弃（它只会再维护一年）。

I always assumed that once the company shut down, the software would be maintained by the community or an open source organization. There are indeed some movements in the community to fork the project, and now it even looks like Bartek (Deno's co-creator) is working on getting Deno into a foundation, but there is no certainty about anything. I can't wait a year to know the future of Deno; I want a stable, boring, and reliable foundation, that's why I decided to port Lume to Node and release it as Lume 4.

我一直认为，一旦公司倒闭，该软件将由社区或开源组织维护。社区中确实有一些分叉该项目的动作，现在看起来 Bartek（Deno 的联合创始人）甚至正在努力将 Deno 纳入一个基金会，但一切都无法确定。我无法等待一年来了解 Deno 的未来；我想要一个稳定、平淡且可靠的基础，这就是我决定将 Lume 移植到 Node 并将其发布为 Lume 4 的原因。

TL/DR Take a look to the migration guide in the Lume documentation and learn how to use the automatic migration tool. The losses HTTP imports are probably the most missed feature. This allowed you to import Lume using a single URL that just works, no matter if the URL is to a stable release, a development version using the commit hash, or a local version using the file:// protocol. Unfortunately, Node doesn't support that, so I published Lume on NPM.

简而言之：请查看 Lume 文档中的迁移指南，并学习如何使用自动迁移工具。损失方面，HTTP 导入可能是最令人怀念的功能。它允许你使用单个 URL 导入 Lume，无论该 URL 指向的是稳定版本、使用提交哈希的开发版本，还是使用 file:// 协议的本地版本，它都能直接工作。遗憾的是，Node 不支持这一点，所以我将 Lume 发布到了 NPM 上。

Another Deno feature that I will miss is the ability to download only the imported modules. This is not possible with NPM packages, because the entire package and dependencies need to be downloaded before running, even files that you don't need. In order to avoid installing a single package with all plugins and hundreds of megabytes of dependencies, I had to split Lume into several packages. The new Lume repository is a monorepo. Compared with HTTP imports, this introduces way more complexity and makes it difficult to test development versions with real websites. At least I'm using PNPM to manage all the stuff, which is proving very useful.

另一个我会怀念的 Deno 功能是仅下载已导入模块的能力。这在 NPM 包中是不可能的，因为在运行之前需要下载整个包及其依赖项，即使是你不需要的文件。为了避免安装一个包含所有插件和数百兆字节依赖项的单一包，我不得不将 Lume 拆分为多个包。新的 Lume 仓库是一个 monorepo。与 HTTP 导入相比，这引入了更多的复杂性，并使得在真实网站上测试开发版本变得困难。至少我正在使用 PNPM 来管理所有这些内容，事实证明它非常有用。

Since Lume is not a single package anymore, it doesn't make sense to continue creating big releases dedicated to certain notable Galician figures 😢. Until now, every new version of Lume introduced new plugins or features contained in the same release. Now these changes are spread across a whole bunch of packages (+70 so far), each one with its own independent release pace.

由于 Lume 不再是一个单一的包，继续为某些著名的加利西亚人物创建大型版本发布已不再有意义 😢。到目前为止，Lume 的每个新版本都在同一个发布中引入了新的插件或功能。现在，这些更改分散在大量的包中（目前超过 70 个），每个包都有自己独立的发布节奏。

The wins The first benefit is stability and peace of mind. Node is not a VC company or a startup that needs to play the Silicon Valley game. This change ensures the long-term survival of Lume, which is the most important thing, after all. Another good side effect is the simplification of some plugins. The way in which Deno resolves dependencies is more complicated than Node, with three systems that behave differently: HTTP, JSR, and NPM. Some plugins, like esbuild, required a lot more code to make all three dependency resolution systems work identically. Now these plugins are simplified, since we only need to support the node_modules folder.

优势方面，第一个好处是稳定性和安心。Node 不是一家需要玩硅谷游戏的风险投资公司或初创公司。这一变化确保了 Lume 的长期生存，毕竟这才是最重要的。另一个好的副作用是简化了一些插件。Deno 解析依赖项的方式比 Node 更复杂，有三种行为不同的系统：HTTP、JSR 和 NPM。一些插件（如 esbuild）需要更多的代码才能使这三种依赖解析系统以相同的方式工作。现在这些插件被简化了，因为我们只需要支持 node_modules 文件夹。

An unexpected benefit of having a node_modules folder with all dependencies downloaded is that it's easier to scan and copy their assets (for instance, CSS files with the themes for Prism or Highlight.js).

拥有一个下载了所有依赖项的 node_modules 文件夹的一个意外好处是，扫描和复制它们的资源（例如，带有 Prism 或 Highlight.js 主题的 CSS 文件）变得更容易了。

The NPM org Lume is available on NPM under the @lumeland organization. The main package is @lumeland/lume and every plugin has the format name @lumeland/plugin-[name]. Official themes are published on NPM with the format name @lumeland/theme-[name]. For example, the Simple Blog theme is @lumeland/theme-simple-blog. There's also a create-lume package that allows you to set up a new Lume site in seconds with the command npm create lume. Or install a theme with npm create lume -- --theme=@lumeland/theme-simple-blog. All dependencies are hosted on NPM. I removed the JSR dependencies to avoid problems with some package managers not supporting it by default. Even Deno's std library was ported to NPM so it can be installed without any special configuration.

NPM 组织方面，Lume 可在 NPM 的 @lumeland 组织下获取。主包是 @lumeland/lume，每个插件的格式名称为 @lumeland/plugin-[name]。官方主题以 @lumeland/theme-[name] 的格式发布在 NPM 上。例如，Simple Blog 主题是 @lumeland/theme-simple-blog。还有一个 create-lume 包，允许你通过命令 `npm create lume` 在几秒钟内设置一个新的 Lume 站点。或者使用 `npm create lume -- --theme=@lumeland/theme-simple-blog` 安装主题。所有依赖项都托管在 NPM 上。我删除了 JSR 依赖项，以避免某些包管理器默认不支持它而产生的问题。甚至 Deno 的标准库也被移植到了 NPM，因此无需任何特殊配置即可安装。

The minimum Node version is Node 24 LTS. Thanks to its native support for TypeScript, you don't need to change much of your existing Deno project, you only need to replace deno.json with package.json and change the _config.ts file with the new specifiers:

最低 Node 版本要求为 Node 24 LTS。得益于其对 TypeScript 的原生支持，你不需要对现有的 Deno 项目进行太多更改，只需将 deno.json 替换为 package.json，并使用新的说明符更改 _config.ts 文件：

// Lume 3 (Deno): `deno task serve`
import lume from "lume/mod.ts";
import basePath from "lume/plugins/base_path.ts";
const site = lume();
site.use(basePath());
export default site;

// Lume 4 (Node): `npm run serve`
import lume from "@lumeland/lume";
import basePath from "@lumeland/plugin-base-path";
const site = lume();
site.use(basePath());
export default site;

Not ported plugins With this new major version, all existing plugins have been migrated to Node, except the following: attributes: It was one of the first Lume plugins, created before Vento existed to mitigate the cumbersome task of generating HTML attributes in Nunjucks using variables. The plugin is too specific, and if anyone needs something like this, it's easy to create a filter in the _config.ts file or install one of the many options available on NPM.

未移植的插件方面，随着这个新的主要版本，所有现有的插件都已迁移到 Node，以下除外：attributes：这是最早的 Lume 插件之一，创建于 Vento 存在之前，旨在减轻在 Nunjucks 中使用变量生成 HTML 属性的繁琐任务。该插件过于具体，如果有人需要类似的东西，很容易在 _config.ts 文件中创建一个过滤器，或者安装 NPM 上提供的众多选项之一。

fff: A plugin to use fff to transform the frontmatter. Since the package hasn't been updated in two years and the plugin usage is low, I decided not to port it.

fff：一个使用 fff 转换 frontmatter 的插件。由于该包已经两年没有更新，且插件使用率较低，我决定不移植它。

relations: I created this plugin for a specific project, and I thought it could be useful for other people. It's too complex and hard to configure correctly, and I don't think many people are using it. Edit: it looks like it's indeed useful and there are more people using it that I thought, so it was ported to Node.

relations：我为一个特定项目创建了这个插件，并认为它对其他人可能有用。它太复杂且难以正确配置，我不认为有很多人在使用它。编辑：看起来它确实很有用，而且使用它的人比我想象的要多，所以它已被移植到 Node。

decap-cms: Lume already has a CMS integrated, so maybe DecapCMS is not so useful. I got some warnings because some of its dependencies are deprecated, so I decided not to port it for now (but it could be added in the future if it's still useful).

decap-cms：Lume 已经集成了 CMS，所以 DecapCMS 可能没那么有用。我收到了一些警告，因为它的一些依赖项已被弃用，所以我决定暂时不移植它（但如果将来仍然有用，可以添加它）。

Lume CMS The CMS has been ported to NPM too. The GitH

Lume CMS：CMS 也已移植到 NPM。GitH