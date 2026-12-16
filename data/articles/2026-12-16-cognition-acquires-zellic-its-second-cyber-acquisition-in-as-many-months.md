# Cognition acquires Zellic, its second cyber acquisition in as many months
https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/

这笔收购背后的命题是:AI 让攻击的成本下降得比防御更快,于是 AI 编程公司开始把"安全"当成下一个主战场。如果这个判断成立,AI 编程和应用安全这两个原本分开的市场会合并成一个,而能同时写代码、找漏洞、修漏洞的 agent 平台会成为企业软件交付链里新的中心。

文章指出,AI 编程 agent Devin 的开发商 Cognition 收购了 Zellic,一家以加密货币领域安全审计著称的公司,曾为 ZCash、Solana Foundation、Polymarket 等项目做过安全承包工作;收购还包括 V12,一个此前从 Zellic 拆分出去的自主应用安全 agent。交易条款未披露。这是 Cognition 不到两个月内第二笔安全领域收购,上一笔是专门保护 AI agent 所写代码安全的 Corridor Security;今年早些时候它还请来 Alex Stamos 担任首席安全官。Cognition 在公告里说,未来 6 到 12 个月每家公司面临的最紧迫威胁都是网络安全,它在为"成群的恶意 agent 持续攻击每一个端点和系统"的世界做准备。

文章给出的背景是,AI 模型催生了一波容易利用、经常由 agent 自主协调、速度极快的攻击,文章提到攻击者使用 Artex 这类工具;仅 12 月就有 DoorDash、保险公司 Athene 被 AI 驱动的攻击攻破,以及一系列针对美国政府基础设施的攻击。Cognition 的回应是本月早些时候推出的 Devin Red Team:像人工红队一样,发动一群 agent 从不同权限级别去探测企业基础设施的漏洞,再由另一个 Security Bot 对漏洞分级并着手修复。联合创始人 Steve Hao 的判断是,AI 在降低防御成本,但更大幅度地降低了进攻成本,攻击方用前沿模型发起攻击,而防守方很多还在用过去三十年的技术,这种不对称是现在安全领域混乱的原因。

个人看法:这和 [Cognition 融资超 30 亿美元](2026-12-03-cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform.md)那篇里提到的资金用途完全对上了——当时公司说约五分之一的用户会话涉及网络安全工作,会招人加强安全能力,也可能做收购,现在两笔收购和 Devin Red Team 都落地了。更大的背景是这几天密集出现的 AI 攻击事件:[Allstate 承认大规模技术故障由 AI 驱动的网络攻击造成](2026-12-15-allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks.md)、[一种针对编程 agent 的新型攻击](2026-12-15-a-new-kind-of-cyberattack-is-targeting-coding-agents.md)、[英国警告 AI 驱动的攻击正在暴露多年的薄弱安全](2026-11-24-uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security.md),再加上 [F5 以 7 亿美元收购 AI agent 安全公司 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 和 [Aikido 的大额融资](2026-12-03-cyber-bonanza-application-security-firm-aikido-raises-370m-at-4b-as-method-raise.md),安全这条线在资本层面已经很热。

先找瓶颈。Hao 说的"攻防不对称"可以拆成三点:第一是速度,攻击 agent 可以 7×24 小时自动扫描、自动尝试,人工安全团队按工单节奏响应根本跟不上;第二是覆盖面,企业系统里的端点和权限组合太多,传统渗透测试只能抽样;第三是修复,找到漏洞只是一半,真正耗时的是排期、改代码、回归测试和上线。Cognition 的组合——Red Team 找漏洞、Security Bot 分级修复、Corridor 保护 agent 写出的代码、Zellic 带来审计经验和 V12——正好对着这三点,尤其是第三点,修复本质上就是写代码,这是编程 agent 公司相对传统安全厂商的天然优势。目前来看安全市场会有三类玩家:1. 传统安全大厂通过收购补 agent 能力,比如 F5 收 Zenity;2. AI 原生的应用安全初创公司,比如 Aikido;3. 从编程 agent 反向切入安全的公司,Cognition 属于这一类。

落到板块上,这篇主要利好 AI 板块,机制是 AI 驱动的攻击让企业安全预算从"可选"变成"必须",而且这部分预算会大量消耗推理算力。受益的层次会是:第一层仍然是算力,"成群的 agent"做红队测试意味着持续、高并发的推理负载,攻击方也在烧同样的算力,这对 GPU 和推理云是双向的需求;第二层是能把"发现 + 修复"做成闭环的平台,包括 Cognition 这类编程 agent 公司,以及 CrowdStrike、Palo Alto Networks 这些在把 agent 能力并入安全平台的上市安全公司;第三层是前沿模型厂商本身,攻防双方都在用前沿模型,模型厂商对网络安全用途的管控政策(此前 [Anthropic 禁止用 Claude 研究广泛使用的加密库漏洞](2026-12-08-anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encrypti.md))会直接影响这个市场的边界。

需要保留一点怀疑:"未来 6 到 12 个月最紧迫的威胁是网络安全"是一家正在卖安全产品的公司的判断,带有明显的利益相关;Devin Red Team 的实际效果文章也没有给出独立数据。值得跟踪的是 Cognition 后续会不会单独披露安全业务的收入或客户,以及 Zellic 原有的加密货币客户是否会留存——如果安全业务能在 Cognition 的 ARR 里占到可观比例,"编程 agent 切安全"这条路线就算是被验证了。
