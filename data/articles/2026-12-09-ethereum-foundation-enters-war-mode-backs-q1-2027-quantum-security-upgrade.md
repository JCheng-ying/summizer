# Ethereum Foundation Enters ‘War Mode,’ Backs Q1 2027 Quantum Security Upgrade
https://thequantuminsider.com/2026/12/09/ethereum-foundation-enters-war-mode-backs-q1-2027-quantum-security-upgrade/

先说明来源:这篇是 The Quantum Insider 以新闻稿形式转述以太坊基金会自己的博客文章,时间表和进展都来自基金会单方面表述,未经独立验证。但它值得单独写一篇,因为它把时间表大幅提前了。不到两周前我写 [Ethereum Plans Shift to Hash-Based Signatures for Post-Quantum Security](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md) 时,基金会的内部截止日期还是 2029 年 12 月,2027 年 1 月只是一次进度评审;现在基金会公开宣布进入"战时状态",支持在 2027 年第一季度就做一次网络升级。一个管理着大量链上资产的开源项目,在几周内把后量子迁移从"五年计划"改成"下个季度",背后的命题是:密码学威胁的时间表,正在被 AI 而不仅仅是量子硬件重新定价。

文章指出,以太坊基金会周二把密码学安全列为最高优先级,理由是 AI 的进展和针对密码学弱点的研究让这项工作变得更紧迫。它把这次转向称为"war mode",整个组织的人员都会被调去支持这项工作,即使这会拖慢其他项目;而在此之前,这项工作主要集中在开发以太坊底层软件的团队里。这一点和 [OpenAI and Anthropic say newfound cryptography vulnerabilities aren't an immediate threat](2026-12-05-openai-and-anthropic-say-newfound-cryptography-vulnerabilities-aren-t-an-immedia.md) 以及 [NSA 叫停 AI 实验室的 AI 加密研究](2026-12-06-nsa-told-ai-labs-to-halt-ai-enabled-encryption-research-as-it-mulls-tighter-rest.md) 那条线是直接相连的:AI 辅助发现密码学漏洞这件事,已经从研究话题变成了推动真实系统改排期的力量。

升级本身可以拆成三个部分来看。第一是用户账户签名,这是这次 Hegotá 升级的核心。文章提出,Hegotá 会让用户在以太坊主网上使用抗量子数字签名,也就是用来证明"这笔交易确实是我授权的"那一步;钱包提供商和托管机构会因此获得支持新签名的路径,但现有账户不会被自动迁移,持有人仍然需要主动切换到使用新签名的账户。第二是验证者签名,验证者负责决定哪些交易进入永久记录,用的是另一种签名(也就是上一篇里提到的可聚合的 BLS 签名),文章说基金会正在探索在第一季度一并替换,并计划在核心开发者会议上提交方案。第三是网络验证某些数据的方式,这部分单独推进。文章还给出了两个测试进展:实验网络 Daisugi 已经演示了用抗量子签名授权的交易;另一个测试网尝试替换验证者签名,并把它们合并成一个证明来批量验证——这正是上一篇里提到的用 SNARK 弥补抗量子签名无法聚合的思路在落地。基金会预计几天内敲定两种签名方法的技术参数,给钱包和应用开发者一个稳定的设计目标;钱包开发者也在做能在 Hegotá 之前就使用抗量子签名的账户。

文章也给了一个克制的事实:服务机构客户的 Ethereum Institutional 表示,目前没有公开研究证明针对以太坊普通账户签名方法的实际攻击。也就是说,这次提速是预防性的,不是因为已经出现了可用的攻击。

个人看法:这次时间表提前最值得注意的是"现有账户不会自动迁移"这句话。按"先找瓶颈,再找解决瓶颈的那一层"来看,上一篇我拆的三个瓶颈(签名变大、失去聚合、存量迁移协调),这次协议层只解决了"提供新签名"这一步,真正的瓶颈被推给了钱包和托管机构这一层——用户要不要换、怎么换,取决于钱包产品做得够不够顺滑。所以受益的层次会是:第一层是钱包和托管机构,包括 Coinbase 这类托管商以及 Ledger 这类硬件钱包厂商,它们既是迁移的执行者,也要为新签名改造产品;第二层是零知识证明和 zkVM 这一层,验证者签名的批量证明方案在测试网上已经跑起来,这是抗量子签名带来的增量需求;第三层是更广义的 PQC 安全厂商和 HSM,比如 PQShield、Thales,托管机构接入新签名需要硬件安全模块支持新算法。这些都挂在 **量子计算板块** 下面,但机制仍然是"量子安全"这一侧的防御性需求,而不是量子计算机本身的商业化。和 [Indian Central Bank Panel Proposes 2029 Target for Quantum-Safe Finance](2026-12-09-indian-central-bank-panel-proposes-2029-target-for-quantum-safe-finance.md) 放在一起看,同一天里加密资产领域把时间表拉到 2027 年一季度,传统金融监管还停在 2029 年,两者差了将近三年,说明去中心化系统因为没有"先盘点再审批"的流程,反而能迁移得更快。

需要保留的是,一季度窗口只是基金会的"偏好时间表",还要经过以太坊开放的开发流程。值得跟踪的是核心开发者会议上验证者签名替换方案能否和 Hegotá 一起进入一季度,以及主流钱包在升级前后有多少开始默认提供抗量子账户。
