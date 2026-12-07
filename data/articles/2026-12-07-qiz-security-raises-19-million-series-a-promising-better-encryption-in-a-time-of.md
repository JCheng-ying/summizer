# QIZ Security raises $19 million Series A, promising better encryption in a time of cyber anxiety
https://techcrunch.com/2026/12/07/qiz-security-raises-19-million-series-a-promising-better-encryption-in-a-time-of-cyber-anxiety/

这篇融资新闻本身不大,但它是过去一周后量子密码(PQC)政策信号第一次传导到"资本和订单"层面的例子。如果把量子计算的投资逻辑分成两半,一半是"造量子计算机",另一半是"防量子计算机",那么前一半还要很多年才能兑现,后一半却因为监管和合规要求,现在就开始产生真实的支出。

文章指出,以色列初创公司 QIZ Security 完成了 1,900 万美元 A 轮融资,由 Team8 领投,现有投资者 Bessemer Venture Partners 和 Merlin Ventures 跟投,加上今年 7 月 1,700 万美元的种子轮,总融资额达到 3,600 万美元。公司去年夏天才成立,目前约 30 人,融资将用于在不同地区扩张销售和扩充团队。它卖的是所谓的"密码态势管理平台"(Cryptographic Posture Management):先盘点一家企业正在使用的所有加密方式,找出薄弱点,再帮企业制定迁移到联邦推荐标准的方案,其中包括一份"密码物料清单"(Cryptographic Bill of Materials)用来审计组织的防御。这个概念可以类比软件供应链安全里的 SBOM——先搞清楚系统里到底用了哪些组件,才能知道哪些需要替换。

文章把时间点讲得很清楚:上周 NSA 发出警示,要求国家安全相关机构"立即"加速采用后量子密码系统,同一周 OpenAI 和 Google 等大公司也公开支持升级加密。QIZ 联合创始人 Itan Barmes(此前负责德勤的全球量子网络安全准备业务)说,公司在过去几天看到了需求激增,进来的询单多到"跟不上"。他还说了一句很值得注意的话:他们去寻找未来会被量子计算机和 AI 攻破的东西,结果发现的是"已经被攻破了 20 年"的东西,而且说的是全球最大的银行和财富全球 100 强企业。他认为几乎所有人都会需要这类服务,金融机构因为监管会更早。

个人看法:这篇和之前连续几天写的 PQC 文章是一条线——[NSA 敦促加速 PQC 迁移](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md)、[科技巨头支持更快转向 PQC](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md)、[IBM 响应 NSA](2026-12-04-ibm-supports-nsa-call-to-accelerate-post-quantum-cryptography-migration.md)、[阿布扎比政府的 PQC 准备计划](2026-12-04-abu-dhabi-launches-government-post-quantum-security-readiness-programme.md),再加上 [NSA 叫停 AI 实验室的加密研究](2026-12-06-nsa-told-ai-labs-to-halt-ai-enabled-encryption-research-as-it-mulls-tighter-rest.md)。前面几篇是政策信号,这篇是第一次看到"政策 → 企业询单激增 → 风险资本跟进"的完整链条。目前来看 PQC 迁移的需求可以拆成三步:1. 盘点,企业根本不知道自己系统里有多少处用了哪种加密,这是 QIZ 切入的地方;2. 替换,把 RSA、椭圆曲线这类会被量子算法攻破的算法换成 NIST 标准化的后量子算法,这涉及软件、硬件安全模块和网络设备;3. 持续管理,加密算法以后还会再换,需要一套能持续监控和切换的"加密敏捷性"体系。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,PQC 迁移当下卡住的瓶颈不是算法——NIST 标准已经有了——而是企业"不知道自己哪里用了什么"。Barmes 那句"已经被攻破了 20 年"恰好说明了这一点:连已知的老漏洞都没清理掉,问题出在可见性和资产盘点上。受益的层次会是:第一层是做盘点和态势管理的公司,QIZ 这类初创公司以及大型网络安全平台里的同类模块,它们是迁移的入口;第二层是真正执行替换的硬件和基础设施,包括硬件安全模块(Thales、Entrust 这类)、支持 PQC 的网络和通信设备厂商,以及需要大规模改造的支付和银行核心系统供应商;第三层是咨询和集成,大型银行和政府的迁移项目往往会落到德勤、IBM 咨询这种集成商手里——QIZ 创始人本身就来自德勤的量子网络安全业务。板块上这篇利好量子计算板块,但要说清楚机制:它利好的不是量子硬件,而是"量子威胁"催生的防御侧支出,这部分支出由监管驱动,时间表比量子硬件的商业化确定得多。

现在还早,"需求激增"是公司自己的说法,一周的询单量也不等于签约收入。值得关注的是这股需求会不会变成可见的采购行为,比如美国联邦机构或大型银行公开发布 PQC 迁移的招标和预算,以及大型网络安全上市公司会不会开始收购 QIZ 这类专门做密码盘点的初创公司——如果出现收购,说明这一层已经被认定为必备能力。
