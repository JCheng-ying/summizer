# Snowflake’s shares surge as strong revenue growth and guidance outweigh earnings miss
https://siliconangle.com/2026/12/02/snowflakes-stock-surges-as-strong-revenue-growth-and-guidance-outweigh-earnings-miss/

同一天里,Salesforce 因为指引疲软盘后大跌,Snowflake 却在每股收益不及预期的情况下盘后涨超 10%。这两份财报放在一起看,回答的是企业 AI 软件层目前最关心的一个问题:AI 预算到底流向了哪一类软件公司。如果 Snowflake 这一季的增速是可持续的,那么企业 AI 转型在软件层最先兑现收入的,可能不是给员工加一个 Copilot 的应用,而是"把数据准备好、让模型能用上"的那一层,而且是按用量计费的那一层。

文章指出,Snowflake 第三季度调整后每股收益为 57 美分,低于市场预期的 60 美分,但营收同比增长 43% 至 17.4 亿美元,高于 16.5 亿美元的预期,而且增速比上一季度的 37% 还在加快。其中产品收入(即客户使用其云数据仓库所产生的收入)为 16.8 亿美元,高于 15.9 亿美元的预期。净亏损从去年同期的 2.94 亿美元收窄到 2.288 亿美元。指引方面,公司预计本季度产品收入在 17.19 亿至 17.24 亿美元之间,明显高于 16.52 亿美元的一致预期;全年产品收入指引中值从 60.7 亿美元上调到 62.3 亿美元,全年调整后营业利润率预期从 9 月时的 14.5% 上调到 15%。

文章认为,Snowflake 之所以成为 AI 热潮的主要受益者之一,是因为企业意识到需要一个强大且集中的数据存储来给 AI 模型供数,这也是其股价年初至今上涨 35% 的原因。CEO Sridhar Ramaswamy 在电话会上的说法可以概括成一个循环:客户为了从数据中获取价值,把更多数据搬进 Snowflake,这推动了对其 AI 产品的消耗,而 AI 产品又进一步带来需求。产品层面,文章给出的数据是 AI 编程机器人 CoCo 已有超过 12,100 个账户,面向业务用户的协作空间 CoWork 达到 8,500 个账户,上一季度新增了 2,700 多个。

除了财务数字,这一季还有三件和生态位置有关的事。第一是与 Oracle 的合作,把 Snowflake 的云数据仓库带到 Oracle 的云基础设施上;第二是 Snowflake 承诺在大约五年内向 Microsoft Azure 云基础设施投入数十亿美元的支出;第三是把 Cortex AI 数据套件集成进 Microsoft 的 Foundry 平台,客户可以在那里调用 AI 模型并构建自主 Agent。另外,公司宣布 2017 年加入的财务高级副总裁 Brad Floering 升任 CFO,接替因个人原因离任的 Brian Robins。

不过财报里有一个和标题情绪不太一致的数字:剩余履约义务(RPO,已签约但尚未确认的收入)为 95.7 亿美元,同比增长 21%,低于 101.9 亿美元的一致预期。也就是说,当季收入增速是 43%,但代表未来已签合同的 RPO 增速只有一半左右,而且没达到预期。对于按消耗计费的模式,这并不矛盾——收入来自客户实际跑了多少负载,而不是签了多大的合同——但它说明这一季的加速更多是"现有客户用得更多",而不是"新签了更大的长期承诺"。

个人看法:把今天这篇和 [Salesforce 指引疲软导致股价大跌](2026-12-02-salesforce-s-stock-nosedives-as-soft-guidance-undermines-a-stellar-quarter.md)、昨天的 [MongoDB 超预期但因增速放缓股价大跌](2026-12-01-mongodb-beats-expectations-but-its-stock-tanks-on-slower-growth-rate.md) 以及更早的 [Elastic 超预期却因指引股价下滑](2026-11-19-despite-posting-a-solid-earnings-beat-elastic-sees-its-stock-slide-on-rough-guid.md) 放在一起看,企业软件财报季现在的分化已经很清楚:市场不再奖励"超预期",只奖励"增速在加快"。按"先找瓶颈"的思路,企业 AI 落地当下卡住的不是模型能力,而是数据——数据分散在各个系统里、没有治理、无法安全地喂给模型和 Agent。所以目前来看软件层大概有三种位置:1. 按席位收费、把 AI 作为附加功能卖的应用层(Salesforce 是代表),它面临的问题是 AI 提高效率反而可能减少席位,同时用户入口被 OpenAI、Microsoft、Anthropic 分流;2. 按用量收费的数据平台层(Snowflake、Databricks),Agent 每跑一次查询都直接变成消耗收入,所以它是真正在解决"数据就绪"这个瓶颈并能直接计费的一层;3. 数据库和检索这类更底层的组件(MongoDB、Elastic),理论上同样受益于 AI 负载,但从最近几份财报看,增速并没有像 Snowflake 这样加速,说明"沾上 AI 数据"不等于"AI 负载真的跑在你这里"。

对 AI 板块来说,受益的层次可以这样拆:第一层仍然是云基础设施和算力,Snowflake 自己的消耗增长最终变成对 Azure、AWS、Oracle 云的采购——这次数十亿美元的 Azure 承诺就是最直接的证据,和 [AWS CEO 谈 AI Agent 带来的下一次平台转移](2026-12-01-exclusive-aws-ceo-matt-garman-reveals-the-next-cloud-platform-shift-ai-agents-be.md) 里"Agent 会成为云的主要用户"那条判断是同一个方向;第二层是数据平台本身,也就是 Snowflake 和它最直接的对手 Databricks;第三层是数据治理、数据保护和查询加速这类配套工具,比如前两天写过的 [Eon 融资 2.5 亿美元保护企业数据并为 AI 做准备](2026-12-01-eon-raises-250m-at-7b-valuation-to-protect-enterprise-data-and-make-it-ready-for.md) 和 [Starburst 针对 AI Agent 查询瓶颈推出向量化执行引擎](2026-12-02-starburst-targets-ai-agent-query-bottlenecks-with-vectorized-execution-engine.md)。同时也要注意,Snowflake 同时和 Oracle、Microsoft 绑定,说明数据平台正在变成多云之间争夺的"中立层",这对它的议价能力是好事,但对单一云厂商来说未必是。

现在还不能说企业 AI 软件层已经整体回暖,一家公司的一季加速不足以扭转整个板块的情绪,而 RPO 低于预期也提醒这份增长更依赖消耗而不是长期合同。值得跟踪的是下一季 RPO 是否追上收入增速,以及 CoCo、CoWork 这类 AI 产品的账户数能否转化为可单独披露的收入——如果能,就说明"数据 → AI 消耗 → 更多数据"这个循环是真实在转的,而不只是 CEO 在电话会上的叙事。
