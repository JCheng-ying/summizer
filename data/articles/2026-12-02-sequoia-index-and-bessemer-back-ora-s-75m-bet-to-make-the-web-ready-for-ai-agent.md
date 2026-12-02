# Sequoia, Index, and Bessemer back Ora’s $75M bet to make the web ready for AI agents
https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/

这篇文章讨论的是 AI agent 时代一个容易被忽视的问题:模型越来越会用工具,但互联网本身仍然是为人类设计的。如果未来相当一部分网站流量来自 agent 而不是人,那么网站就需要像当年适配移动端一样,再适配一次 agent。

文章指出,旧金山初创公司 Ora 结束隐身,获得 7,500 万美元融资,包括 Sequoia 和 Index 领投的种子轮,以及 Bessemer 领投的 A 轮(两家老股东跟投),Andrew Ng、Marc Benioff、Aravind Srinivas、Guillermo Rauch 等个人投资者参与,投后估值 4.35 亿美元。CEO Assaf Elovic 把问题称为"agent tax":agent 即使知道用户要什么,也要像人一样打开浏览器、点按钮、翻网页,既慢又贵又不可靠。他援引公司内部研究称,在为人类设计的网站上导航,agent 消耗的 token 是在为 agent 优化过的网站上的 45 倍(这是 Ora 自己的数据,未经独立验证)。Ora 的做法是派 AI agent 去客户网站上测试哪里卡住,然后让企业在不重建网站的情况下为 agent 适配现有服务,并持续监控进入的 agent 流量、随模型和协议演进自动优化。它还提供一个免费评分工具,文章称已有超过 16 万家企业多次使用。

团队背景是这件事的关键:Elovic 之前联合创办了面向 agent 的搜索引擎 Tavily,Tavily 今年 2 月被 Nebius 收购;另一位联合创始人 Liad Yosef 曾在 Shopify 负责 agentic commerce,参与创建 MCP Apps 开放标准,是 Model Context Protocol 指导委员会成员,同时主持 W3C 的 Agentic Web 工作组。文章称 Ora 成立六个月已有数十家付费客户,包括 MongoDB 和 Vercel,并与 Google、Anthropic、OpenAI 合作研究 agent 与在线服务交互的标准,与 Stripe、Auth0 合作制定通用标准,也和 Cloudflare 合作——Cloudflare 负责决定哪些 agent 能进来,Ora 负责进来之后的体验。MongoDB 的案例数据是 agent 推荐量增加 25%、agent 转化为注册和产品使用增加 270%(同样来自公司口径)。Elovic 还认为,随着模型多步推理和工具调用能力提升,答案引擎优化(AEO)在未来几年会"死掉"。

把 agent 访问一个网站的过程拆开,其实有四层:第一层是被发现,也就是 AEO 和 Profound 这类公司在做的;第二层是准入,Cloudflare 这类基础设施决定放不放行;第三层是可用,也就是 Ora 说的 agent 进来之后能不能读懂信息、完成操作;第四层是交易,包括身份认证(Auth0)和支付(Stripe)。Ora 卡位的是第三层,而它和 MCP、W3C 标准制定的深度绑定,说明它想做的不只是一个优化工具,而是参与定义 agent 与网站交互的协议。这和 [AWS CEO Matt Garman 谈 AI agent 成为下一次云平台迁移](2026-12-01-exclusive-aws-ceo-matt-garman-reveals-the-next-cloud-platform-shift-ai-agents-be.md) 讲的是同一件事的两端:云厂商在建 agent 的运行环境,Ora 在改造 agent 要访问的目的地;也和 [Walmart 与 Meta 合作把黑五优惠接入 AI agent Muse](2026-11-24-walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse.md) 呼应,商家已经开始主动面向 agent 设计渠道。

个人看法:这里的瓶颈很具体——agent 在为人设计的网页上执行任务时,token 成本和失败率都太高,这直接决定了 agent 能不能从演示走向日常使用。解决这个瓶颈有三种方式:1. 模型侧,让 computer-use 能力更强、更省 token;2. 网站侧,像 Ora 这样让网站主动暴露结构化接口;3. 协议侧,用 MCP 这类标准把交互标准化。我倾向于认为长期是 2 和 3 的结合,因为在模型侧硬扛 45 倍的 token 开销在经济上不可持续,但这也意味着 Ora 的价值很大程度上取决于标准最终由谁主导——如果 Google、OpenAI、Anthropic 或 Cloudflare 自己把这层做成免费功能,独立创业公司的空间会被压缩。

投资角度,受益的层次会是:第一层是 agent 流量的基础设施层,Cloudflare 这类掌握网站入口和 bot 管理的公司,agent 流量越多,它的准入、鉴权和计费能力越有价值;第二层是 agent 交易的身份和支付层,Stripe、Okta(Auth0 的母公司)这样的公司会随着 agentic commerce 获得新的交易量;第三层是面向开发者的数据库和部署平台,比如 MongoDB、Vercel,它们本身就是早期把自己"agent 化"以争取 agent 推荐的公司;算力层面,反过来说,如果网站真的为 agent 优化,单任务 token 消耗会下降,但 agent 任务总量的增长大概率会抵消甚至超过这部分节省。所以这篇利好 AI 板块,机制是降低 agent 的单位执行成本、扩大可执行任务范围,主要落在软件和网络基础设施这一层。

现在 Ora 的营收没有披露,所有效果数据都来自公司自己,估值 4.35 亿美元相对于六个月的公司来说定价已经很充分。值得关注的是,它参与的 W3C Agentic Web 工作组和 MCP 相关标准最终会不会被大模型公司和浏览器厂商采纳,以及 agent 流量在主要网站总流量里的占比有没有公开数据出现——这才是判断这一层能不能长出大公司的信号。
