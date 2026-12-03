# AI-accelerated attacks shrink a company takeover to four hours
https://siliconangle.com/2026/12/03/ai-accelerated-attacks-shrink-company-takeover-four-hours-awsreinvent/

(说明:这是 theCUBE 在 AWS re:Invent 的现场访谈,theCUBE 是 re:Invent 的付费媒体合作方,受访者是 Miggo Security 的联合创始人兼 CEO Daniel Shechter 和 AWS 边缘服务的市场专员 Justin Kurpius,两家本身是合作关系,"四小时接管一家公司"等说法和 Miggo 的产品能力都是受访者自述,未经独立验证。)

这篇访谈背后的命题是:当 AI 把攻击者的"发现漏洞→利用漏洞"压缩到小时级,安全防守的基本单位就不能再是"补丁"了。过去十几年企业漏洞管理的逻辑是扫描、排优先级、排期打补丁、回归测试,周期按周甚至按月算;如果攻击者从侦察到接管只需要几个小时,这套流程在结构上就来不及,防守方必须先让漏洞"不可被利用",再慢慢让它"消失"。

文章指出,工具本身并不神秘。像 ARTEX 这样的开源框架,原本是为了让更多公司能自己做安全测试、找到自己的漏洞,但 Shechter 的原话是,东西一旦落到坏人手里,攻击者就用它把过去要几周的过程压缩成"从侦察到拿下一家公司只要四个小时"。他的判断是,补丁依然必要,但在很多公司里打补丁需要很多人、很多改动、还要确认什么都没被弄坏,"如果你不能在一小时内打完补丁,也许应该先做点别的"。Miggo 的做法分三步:第一是针对已知漏洞模拟攻击,确认它在客户环境里是否真的能被利用;第二是把缓解措施推送到最合适的控制点,可能是 Web 应用防火墙、入侵防御系统,也可能是应用运行时本身;第三才是让补丁在下周跟上。文章提到 Miggo 和 AWS WAF 配合得很紧密。Shechter 把目标总结为:不是把漏洞数量降到零,而是把"被利用的能力"降到零。

AWS 这边的视角是噪音。Kurpius 说现在机器人流量已经占全部互联网流量的 50% 以上,给客户制造了大量噪音,所以需要 Miggo 这样的伙伴把与客户工作负载无关的漏洞过滤掉。文章还提到 AWS 的 MadPot 威胁情报项目,它的传感器包括 GuardDuty、Network Firewall 这类安全服务,Amazon 的研究人员最近在 PHP2Shell 漏洞公开披露之前就捕捉到了大规模利用;这些汇总的情报让 AWS 和 Miggo 能一起做出更好的决策。Kurpius 对 2027 年的表述很克制:希望什么坏事都不会发生,但从问题的走向看,它们一定会来,共享情报非常重要。

个人看法:这篇和之前读到的几篇其实是同一条线索的不同环节。[Google 的 AI 框架把安全补丁反向变成利用代码](2026-11-16-google-says-an-ai-framework-turned-security-patches-into-exploits-with-no-human-.md) 说明补丁一发布,本身就成了攻击者的路线图;[英国警告 AI 驱动的网络攻击正在暴露多年积累的安全欠账](2026-11-24-uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security.md) 说明攻击面早就在那里,只是现在被更快地找到;而 [Garman 主题演讲的点评](2026-12-02-proof-beats-promises-five-takeaways-from-matt-garman-s-aws-re-invent-keynote.md) 里提到,AWS 的诱饵系统在漏洞披露后约 90 秒就记录到了利用尝试。把这几条放在一起,瓶颈就很清楚了:卡住的不是"发现漏洞"(AI 两边都在用),而是"修复的速度和安全性"。目前看缓解这个瓶颈有三种思路:1. 让补丁本身变快,也就是自动化修复和回归测试,这是下一篇 IBM Concert 的路线;2. 在补丁之前插一层运行时缓解,也就是 Miggo 和 WAF 的路线,本质上是用"虚拟补丁"换时间;3. 用情报提前量抵消时间差,也就是 MadPot 这种在披露之前就看到攻击的能力。

按"先找瓶颈再找解决瓶颈的那一层"来拆,AI板块里受益的层次会是:第一层是掌握流量和遥测的云平台本身,AWS、Cloudflare、Akamai 这类公司天然站在 WAF 和边缘的位置,又握有全网规模的威胁情报,把情报自动变成规则的能力是规模效应,小厂很难复制;第二层是运行时防护和应用安全厂商,比如 Miggo 这样的初创公司,以及 CrowdStrike、Palo Alto Networks、Wiz 这些在运行时和云安全上布局的公司,但要注意它们要和云厂商自家的安全服务正面竞争,[CrowdStrike 收购 Zscaler](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md) 这种整合某种程度上就是对平台化压力的回应;第三层仍然是算力,防守方要在分钟级做攻击模拟和规则生成,安全工作负载本身会变成持续的推理需求。

不过这篇本质上是赞助报道里的厂商访谈,"四小时"是一个说法而不是统计。值得跟踪的信号是:云厂商的 WAF 和托管规则是否开始按"可利用性"而不是 CVE 严重性来自动下发,以及运行时缓解类初创公司接下来是被平台收购还是能独立融到大额资金——这会决定这一层的价值最终归属云厂商还是独立安全公司。
