# Okta shares fall as soft fourth-quarter profit forecast overshadows third-quarter beat
https://siliconangle.com/2026/12/01/okta-shares-fall-as-soft-fourth-quarter-profit-forecast-overshadows-third-quarter-beat/

这份财报背后的命题是:当企业开始大规模部署 AI agent,"身份"会不会成为 agent 时代最不可替代的一层基础设施。之前几篇文章反复指出 agent 落地卡在信任和权限上,Okta 作为最纯粹的独立身份厂商,它的数字是检验这个判断有没有开始兑现成收入的一个直接窗口。

文章指出,截至 10 月 31 日的第三财季,Okta 调整后每股收益 1.04 美元,同比增长 27%,营收 8.34 亿美元,同比增长 12%,均高于分析师预期的 0.93 美元和 8.155 亿美元。订阅收入增长 13% 至 8.19 亿美元;GAAP 净利润 1.21 亿美元,一年前是 4300 万美元;自由现金流 2.25 亿美元,季度内花 6000 万美元回购了约 31.8 万股。更值得看的是积压指标:剩余履约义务(RPO)首次突破 50 亿美元,增长 17% 至 50.19 亿美元;未来 12 个月的部分(cRPO)增长 15% 至 26.71 亿美元,比第二季度的 14% 有所加速;年合同额超过 100 万美元的客户增长 21% 至 630 家;过去 12 个月的美元净留存率 109%,比一年前高 3 个百分点。全年指引也上调了:营收 32.41 亿至 32.45 亿美元(8 月给的是 32.16 亿至 32.26 亿),调整后每股收益 3.98 至 4 美元,自由现金流 9.6 亿至 9.7 亿美元;公司还提到,因为把更多专业服务交给合作伙伴,营收增速里仍有约 1 个百分点被拿掉。

问题出在第四季度的利润指引:调整后每股收益 0.97 至 0.99 美元,低于 FactSet 统计的分析师预期 1.03 美元,也低于刚公布的 1.04 美元,公司只说继续对前瞻指引保持"审慎",没有解释原因。股价盘后跌超 8%——而 8 月第二季度财报后它曾一天大涨近 29%。

AI 方面文章提到了几件事。第一,Okta 在 8 月 26 日完成了对身份威胁检测公司 Permiso Security 的收购,7 月宣布时报道的价格接近 2 亿美元。第二,9 月的 Oktane 大会上,公司为 Okta for AI Agents 平台发布了用于运行时管控的 Agent Gateway,并牵头成立 Blueprint Alliance,12 家厂商(包括 AWS、CrowdStrike 和 Google Cloud)一起做 agent 安全的开放参考架构。第三,一家财富 100 强医疗公司在本季度采购了 Okta for AI Agents。CEO Todd McKinnon 的说法是 IT 栈的每一层都在 agent 化,没有哪家厂商能独自保护它,Okta 要做"独立、中立"的统一身份底座。AI 安全负责人 Harish Peri 此前在采访里说,agent 的风险更多来自目标错位、做了用户本意之外的事,而不是被黑,所以第一步是给每个 agent 独立身份。

个人看法:我觉得这份财报要拆成两部分看。第一是"AI agent 身份"这条叙事有没有进入数字:cRPO 从 14% 加速到 15%、百万美元客户增长 21%、净留存率回升 3 个点,这些都指向大客户在加购,但文章没有单独披露 Okta for AI Agents 的收入,只有一个医疗客户的案例,所以目前能说的只是"方向对、体量未知"。第二是利润指引偏软而不解释,市场在 8 月已经提前把 agent 身份的故事定价了一轮,这次指引低于本季实际值,很容易被解读成为 agent 产品加大投入、或者竞争压力在吃利润。这和我之前写的 [Workday shares fall as soft subscription forecast overshadows third-quarter beat](2026-11-24-workday-shares-fall-as-soft-subscription-forecast-overshadows-third-quarter-beat.md) 几乎是同一个剧本:当季超预期、AI 产品在增长,但前瞻指引不给力,股价就跌。区别在于 Workday 是应用层,有被 agent 入口"降级为后端"的风险,而 Okta 站在我当时划分的第二层——agent 身份和权限,这一层的需求逻辑其实更硬。

先找瓶颈:从 [Palo Alto Networks 的报告](2026-11-16-palo-alto-networks-report-finds-organizations-struggle-to-track-and-secure-ai-ag.md)(53% 的 agent 活动挂在开发者个人身份下)到今天 [AWS CEO Matt Garman 说 agent 落地的核心是信任](2026-12-01-exclusive-aws-ceo-matt-garman-reveals-the-next-cloud-platform-shift-ai-agents-be.md),企业 agent 卡住的都不是模型能力,而是"这个 agent 是谁、能碰什么、出事能不能追溯和撤权"。真正解决这个瓶颈的那一层是身份与权限。但这里也有一个对 Okta 不太有利的信号:同一天 AWS 在 re:Invent 上发布了基于自动推理的 IAM for Agents,云厂商正在把 agent 身份做成平台自带功能;再加上 [CrowdStrike 收购 Zscaler](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md) 和 Palo Alto 收购 CyberArk 这种平台化整合,独立身份厂商面对的是两面夹击。Okta 拉 AWS、Google Cloud、CrowdStrike 一起搞 Blueprint Alliance,我理解就是在用"中立、跨云"来对冲这个风险——企业很少只用一朵云,跨云统一身份是独立厂商最有说服力的卖点。

落到 AI 板块,受益的层次会是:第一层仍然是模型和推理算力,agent 越多,调用越多;第二层是 agent 身份与权限治理,Okta、Microsoft Entra、CyberArk(Palo Alto)以及云厂商自带的 IAM,这一层是 agent 能否从"小任务"走向"复杂任务"的前提;第三层是运行时监控和安全平台,CrowdStrike、Palo Alto、Wiz 这类。对 AI 板块来说,这份财报整体偏中性:需求侧数据在改善,说明 agent 安全的预算确实在形成,但利润指引和云厂商的竞争提醒我们,这一层的价值最终会被谁拿走还没有定论。

现在还早,值得跟踪的信号是:Okta 接下来会不会单独披露 Okta for AI Agents 的客户数或收入,以及 Blueprint Alliance 的参考架构会不会被 AWS、Google 真正采用,而不是各自在平台里另起一套。
