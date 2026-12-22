# SAP to acquire autonomous business planning startup Pigment
https://siliconangle.com/2026/12/22/sap-to-acquire-autonomous-business-planning-startup-pigment/

这笔交易背后的命题是,企业 AI 要从"回答问题"走到"替公司做决定",中间缺的是一个能反复验算的计划层。大模型可以提出涨价或者换供应商的建议,但 CFO 需要知道这个建议在每条产品线上的利润影响是怎么算出来的。如果这一层真的不可缺少,掌握企业交易数据的老牌软件商就有理由花大价钱把它买下来。

需要先说明状态:标题写的是收购,正文说的是 SAP 宣布进入独家谈判,交易还没有最终签定,预计 2027 年上半年完成。官方没有披露条款,30 亿美元的价格来自 CNBC 援引的匿名知情人士。文章称这是 SAP 自 2018 年以 80 亿美元收购 Qualtrics 以来最大的一笔交易。

文章指出,Pigment 2019 年成立于巴黎,由 Éléonore Crespo 和 Romain Niccoli 共同担任 CEO,收购后两人继续管理公司。它的平台建立在名为 Graphite 的计算引擎上,支持数千个并发事务,让多个 AI agent 在同一个受治理的业务模型里工作,主要卖点是 agent 的每一步操作都是确定性的、可以追溯的。今年 10 月,Pigment 刚以 23 亿美元估值完成 2.5 亿美元 E 轮融资,由 Scaleup Europe Fund 领投,Nvidia 也计划参与。客户包括 Unilever、Siemens、Danone、Snowflake、ServiceNow,以及 Anthropic 和 ElevenLabs。

合并之后的设想是,用 Pigment 的计划引擎接上 SAP 的运营数据。文章举了两个场景:第一是价格剧烈变化时,由一组 agent 评估对各产品线的影响、模拟利润率并建议调价;第二是供应商延迟交货时,推算对库存和排产的影响,并比较替代货源的成本。两家公司称决策时间可以从几周缩短到几小时,这是交易双方自己的说法,没有独立数据支持。

个人看法:我觉得可以把企业 agent 拆成三层来理解这笔交易。第一层是记录系统,保存订单、库存和账目,这是 SAP 的老本行;第二层是计划和模拟,回答"如果这样做会怎样";第三层是执行,把决定写回系统。SAP 有第一层和第三层,中间那层比较弱,CEO 自己用的词是"跨越"传统企业计划。Pigment 强调的确定性,也正好对应大模型的弱点:语言模型负责理解问题和提出方案,数字由计算引擎来算。Workday 的 CTO 在[三季报那篇](2026-11-24-workday-shares-fall-as-soft-subscription-forecast-overshadows-third-quarter-beat.md)里说过类似的话,企业 agent 需要用系统的确定性规则去配合 AI 的概率性推理,现在两家老牌软件商的判断是一致的。

这笔交易也能和昨天关于[垂直 AI 公司](2026-12-21-the-outcome-era-of-ai-belongs-to-the-specialists-10-vertical-ai-companies-to-kno.md)的那篇放在一起看。那篇的风险是,专业 AI 公司往往依赖一套自己不拥有的记录系统,Pigment 的选择是直接卖给拥有记录系统的一方。两个月前估值 23 亿美元,现在传闻 30 亿美元,溢价约三成,对 10 月进场的投资人是不错的短期回报,但也说明即使有 Nvidia 和一批知名客户,独立做大仍然不容易。另一个角度是 [Salesforce 一个季度内密集收购](2026-12-02-salesforce-s-stock-nosedives-as-soft-guidance-undermines-a-stellar-quarter.md)却没有换来增速,SAP 走的也是用并购补 AI 能力这条路,市场未必会直接买账。

先找瓶颈。企业 agent 现在卡住的不是模型能力,而是结果能不能审计、能不能接到真实的业务数据。受益的层次会是:第一层是拥有交易数据的系统厂商,SAP、Oracle、Workday 都在这一层,agent 越深入核心业务越绕不开它们;第二层是计划、治理和审计这类中间软件,Pigment 的价格会成为 Anaplan 这些同类公司的参考;第三层是模型和算力,大量情景模拟会带来推理调用,不过计划计算本身有很大一部分是传统计算,对 GPU 的拉动不宜高估。需要留意的一点是中立性,Pigment 的客户 ServiceNow 本身也是企业软件公司,归入 SAP 之后,不使用 SAP 的客户会不会留下来还不好说。

所以这篇挂在 AI板块,偏利好应用层里握有数据的平台和可审计的 agent 软件,对算力的影响很间接。

交易还在谈判阶段,价格也没有得到官方确认,现在只能观望。值得关注的是正式协议公布时的最终价格,以及 SAP 会不会承诺让 Pigment 继续支持非 SAP 的数据源。
