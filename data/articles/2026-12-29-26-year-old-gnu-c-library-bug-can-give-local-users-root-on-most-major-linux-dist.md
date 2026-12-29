# 26-year-old GNU C Library bug can give local users root on most major Linux distributions
https://siliconangle.com/2026/12/29/26-year-old-gnu-c-library-bug-can-give-local-users-root-on-most-major-linux-distributions/

(说明:漏洞细节由做漏洞修补的创业公司 Wakefield 公布,它在这个话题上有商业利益;漏洞本身已由 glibc 项目发布公告确认,但利用成功率、耗时和"AI agent 几美分写出利用程序"的说法都来自 Wakefield 自述。)

这篇文章表面上是一条 Linux 漏洞新闻,背后的命题是:开源基础软件里埋了二十多年的旧账,正在被 AI 以极低的成本翻出来,而真正跟不上的是下游更新的速度。

文章指出,这个编号为 CVE-2026-136270 的漏洞出在 GNU C Library(glibc)里,影响 2.2 到 2.44 版本,CVSS 评分 7.8,可以让已经有本地账户的普通用户在大多数主流 Linux 发行版上拿到 root 权限。根源是 1999 年加入的环境变量 OUTPUT_CHARSET,它允许用户指定翻译后消息的字符编码。glibc 在运行 su 这类以高权限执行的程序之前,会清掉一批有风险的环境变量,但 2000 年制定这份清单时漏掉了它。

利用过程可以拆成三步。第一,攻击者把编码设成 UTF-7 并加上特制的后缀,让翻译后的报错信息丢掉结尾的空字节,自己提供的内容就混进了输出。第二,getopt 函数会把这段翻译后的文字直接当作格式化字符串交给 fprintf。第三,格式化字符串提供了写内存的能力,于是可以改写 su 内部的数据。它需要两个前提:系统里有会打印翻译报错的高权限程序,并且至少装了一种语言的翻译包。成功率差别很大,Debian 12 的 su 和 Ubuntu 22.04 桌面版的 sudo 大约两次成功一次,RHEL 9 虚拟机上的 umount 则要约 1,500 次,平均半小时左右。

影响范围也有边界。Debian 11 到 13、Ubuntu 桌面版、Amazon Linux 2023、RHEL 8 和 9 系列等都被验证可以利用;使用 musl 的 Alpine 不受影响,大多数容器也不受影响,但官方的 postgres 和 postgis 镜像装了翻译包,数据库用户有可能在容器内变成 root。漏洞 11 月 11 日上报,12 月 8 日上游修复并公告,Ubuntu 和 Debian 已为部分版本发布更新,但研究者称多数系统还没有装上。Wakefield 没有公开利用代码。

个人看法:最值得注意的是文章里关于 AI 的那一小段。Wakefield 说它的 agent 从开始调查到在 Debian 12 上拿到 root 只用了大约两个小时,写利用程序的花费是几美分。这和之前写过的 [GPT-6 Cyber 平均每个 Linux 内核漏洞约 1,279 美元](2026-11-13-openai-s-security-tuned-version-of-gpt-6-astra-closed-root-level-linux-holes-for.md) 不能直接比较,那个数字是整条流水线从大规模扫描到确认利用的平均成本,这里只是单个漏洞写利用程序的花费。但方向是一致的:人工审查二十多年没有发现的逻辑疏漏,现在查找和验证都在变便宜。

先找瓶颈的话,卡住的地方在补丁公开之后。上游 12 月 8 日就修好了,三周后多数系统仍然暴露,而 [Google 观察到的自动化框架](2026-11-16-google-says-an-ai-framework-turned-security-patches-into-exploits-with-no-human-.md) 做的正是比对补丁前后的代码来生成利用程序。glibc 又是比较难更新的一类组件,几乎所有程序都依赖它,更新后还建议重启,因为正在运行的进程会继续使用旧版本;发行版多采用向旧版本回移补丁的方式,只看版本号也判断不出是否已经修复。所以受益的层次会是:第一层是能准确判断"这台机器到底修没修、能不能被利用"的漏洞管理平台,比如 Qualys、Tenable、Rapid7;第二层是能让底层库更新不中断业务的能力,包括热补丁和自动化运维,Red Hat、Canonical、SUSE 这类发行版厂商和云厂商的托管系统都在这个位置;第三层才是推理算力,单个漏洞消耗的调用量很小,要靠扫描的总量来拉动。

对应到 AI板块,这是对 AI 安全这一细分层的偏利好信号,同时也提醒了一个风险:很多 AI 训练和推理环境、agent 沙箱同样跑在这些 Linux 发行版上,如果允许 agent 在带有高权限程序的系统里执行任意代码,本地提权就不再是"攻击者得先有账户"的低优先级问题。之前 [Daytona 的 AI 沙箱被拿到 root 权限](2026-12-21-sysbox-vulnerabilities-gave-codeant-ai-researchers-root-access-to-daytona-s-ai-a.md) 漏洞不同,但指向的是同一道隔离边界。

不过单个漏洞不会改变安全公司的收入,这条新闻更适合当作趋势里的一个样本,和 [2027 年漏洞数量继续上升的那篇](2026-12-28-ai-s-gift-to-workers-in-2027-could-be-more-security-holes-to-patch.md) 放在一起看。值得关注的是接下来有没有出现实际攻击案例,以及 RHEL、Amazon Linux 这些企业常用系统的修复覆盖需要多久,这个时间比漏洞本身更能说明防守方的真实速度。
