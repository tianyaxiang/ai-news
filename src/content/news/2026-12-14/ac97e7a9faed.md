---
title: "First steps on a new server"
originalUrl: "https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/"
date: "2026-12-13T14:28:14.000Z"
excerpt: false
---

# First steps on a new server

Over the last decade I’ve been playing with dozens of servers from multiple providers. These are the steps I’ve been perfecting to get up to speed fast and feel right at home on a new machine. Wrote it down here mostly as a personal reference, but hopefully useful to someone else too.

在过去的十年里，我一直在使用来自多家服务商的数十台服务器。为了能快速上手并在新机器上感到得心应手，我不断完善了以下步骤。我将这些内容记录在此主要是为了个人参考，但也希望对其他人有所帮助。

Clean Linux install with one large root partition plus big swap. Predicting future partitioning needs is easy for a desktop, but can be difficult for a server. One large root filesystem is easier to manage. While I run Arch on my laptop, Debian tends to be a better fit for servers because of its stability and long support window.

进行干净的 Linux 安装，设置一个大的根分区和较大的交换空间。预测未来的分区需求对于桌面系统来说很容易，但对于服务器来说可能很困难。一个大的根文件系统更易于管理。虽然我在笔记本电脑上运行 Arch，但 Debian 因其稳定性和较长的支持周期，往往更适合服务器。

Point your domain to your server’s IP at your DNS provider: an A record for IPv4 and an AAAA record for IPv6. Wait a few minutes, then verify both.

在你的 DNS 服务商处将域名指向服务器的 IP 地址：设置 IPv4 的 A 记录和 IPv6 的 AAAA 记录。等待几分钟，然后验证两者是否生效。

Hardware doesn’t matter: a VPS, a Raspberry Pi, or a dedicated box will do.

硬件并不重要：VPS、树莓派或专用服务器都可以。

Log in as root, change the password, and update.

以 root 用户身份登录，更改密码并进行更新。

Create a non-root user with sudo privileges.

创建一个具有 sudo 权限的非 root 用户。

Log out, then reconnect as the new user.

注销，然后以新用户身份重新连接。

From here on, stay on this account and use sudo when you need it.

从现在起，保持使用此账户，并在需要时使用 sudo。

I like to set up dotfiles early. Debugging on an unfamiliar shell is its own kind of miserable. These commands treat the home directory as a Git repository, which lets you track dotfiles without symlink gymnastics. GitHub access can be configured shortly after this.

我喜欢尽早设置点文件（dotfiles）。在不熟悉的 shell 中进行调试是一种痛苦。这些命令将主目录视为 Git 仓库，让你无需通过复杂的符号链接操作即可跟踪点文件。在此之后可以很快配置 GitHub 访问权限。

Switch to zsh and install starship. Oh My Zsh is a common shell add-on, but it isn’t required for the server itself. starship is a fast cross-shell prompt.

切换到 zsh 并安装 starship。Oh My Zsh 是常见的 shell 插件，但服务器本身并不需要它。starship 是一个快速的跨 shell 提示符。

Log out and back in to confirm the shell loads correctly.

注销并重新登录，以确认 shell 加载正确。

Copy your public key to the server from your local machine. If you don’t have a key on your local machine yet, generate one first with ssh-keygen.

将你的公钥从本地机器复制到服务器。如果你本地机器上还没有密钥，请先使用 ssh-keygen 生成一个。

Confirm you can get in without a password.

确认你可以无需密码登录。

If you need root access over SSH, install the key there too.

如果你需要通过 SSH 进行 root 访问，也请在那里安装密钥。

Once that’s working, disable password auth at least for root. Debian’s default is already PermitRootLogin prohibit-password, which only allows key-based root logins.

一旦上述操作正常，请至少禁用 root 的密码验证。Debian 的默认设置已经是 PermitRootLogin prohibit-password，这只允许基于密钥的 root 登录。

Set the timezone and verify with date.

设置时区并使用 date 命令进行验证。

Then enable en_US.UTF-8 locale and make it the default.

然后启用 en_US.UTF-8 区域设置并将其设为默认值。

Set a sensible hostname and make sure /etc/hosts matches.

设置一个合理的机器名，并确保 /etc/hosts 文件与之匹配。

Deny all inbound traffic and allow only the ports you need. Make sure SSH is allowed before enabling the firewall, or you will lock yourself out of the machine.

拒绝所有入站流量，仅允许你需要的端口。在启用防火墙之前，请确保 SSH 已被允许，否则你将无法登录机器。

Add more rules only as services are exposed.

仅在服务暴露时添加更多规则。

Security patches shouldn’t depend on remembering to log in every few days. Logs for unattended updates live in /var/log/unattended-upgrades/.

安全补丁不应依赖于你是否记得每隔几天登录一次。无人值守更新的日志位于 /var/log/unattended-upgrades/ 中。

After that, security updates mostly take care of themselves.

此后，安全更新基本可以自动完成。

fail2ban watches authentication logs and temporarily blocks IPs that look like they’re brute-forcing your services.

fail2ban 会监视身份验证日志，并暂时阻止看起来正在对你的服务进行暴力破解的 IP。

Install a web server to verify everything works end to end. I’ve been using Apache for quite a few years, but nginx is more lightweight and handles concurrent connections more efficiently.

安装一个 Web 服务器以验证一切是否端到端正常工作。我使用 Apache 已经很多年了，但 nginx 更轻量，处理并发连接的效率更高。

Open your domain in a browser. You should see the default nginx page. Then enable HTTPS with Let’s Encrypt. Certbot obtains free TLS certificates, updates the nginx configuration for you, and sets up automatic renewal.

在浏览器中打开你的域名。你应该能看到默认的 nginx 页面。然后使用 Let’s Encrypt 启用 HTTPS。Certbot 可以获取免费的 TLS 证书，为你更新 nginx 配置，并设置自动续期。

Follow the prompts; Certbot rewrites the nginx config and sets up renewal automatically. Confirm your domain loads over HTTPS.

按照提示操作；Certbot 会重写 nginx 配置并自动设置续期。确认你的域名可以通过 HTTPS 加载。

That’s the baseline. From here, the machine is yours—go build on it.

这就是基础配置。从这里开始，这台机器就是你的了——去上面构建你的应用吧。

September 21, 2026
self-hosting
Self-Hosting Behind CGNATLibre software, libre hardware, and my mother's basement.

2026年9月21日
自托管
在 CGNAT 后进行自托管：自由软件、自由硬件和我母亲的地下室。

June 1, 2026
self-hosting
Self-Hosting on the Dark WebBringing this site to Tor as a hidden service.

2026年6月1日
自托管
在暗网上进行自托管：将此网站作为隐藏服务引入 Tor。

November 23, 2026
mathematics
Deriving Black-ScholesOption price from the no-arbitrage hypothesis.

2026年11月23日
数学
推导布莱克-舒尔斯模型：基于无套利假设的期权定价。

My mailing list is free, occasional, and covers a variety of topics. I will never sell or share your email address.

我的邮件列表是免费的，偶尔发送，涵盖各种主题。我绝不会出售或分享你的电子邮件地址。

Have feedback? Email me at david@alvarezrosa.com.

有反馈吗？请发送电子邮件至 david@alvarezrosa.com。