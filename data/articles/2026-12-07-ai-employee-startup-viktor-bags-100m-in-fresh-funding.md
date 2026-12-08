# AI employee startup Viktor bags $100M in fresh funding
https://siliconangle.com/2026/12/07/ai-employee-startup-viktor-bags-100m-in-fresh-funding/

这篇文章背后的命题是,企业 AI 的产品形态正在从"每个人一个聊天助手"转向"整个组织共享一个数字员工"。如果这个形态成立,企业 AI 的价值就不再取决于单个模型回答得好不好,而是取决于这个 agent 能接入多少系统、能看到多少跨部门的数据、能不能连续几周追着一个目标干活——瓶颈从模型能力转移到了权限、数据整合和长期任务执行上。

文章指出,Viktor(公司正式名称 Zeta AI Inc.)今年 2 月才成立,5 月宣布了 7,500 万美元 A 轮,如今又完成 1 亿美元 B 轮,估值 20 亿美元,距离成立只有 10 个月。本轮由 DST Global 领投,新投资方包括 Accel、Balderton、QuantumLight、European Tech Collective、Efficient VC 和 Miro 联合创始人 Andrey Khusid,Bek Ventures、Kaya、Inovo VC、Leonis Capital、s16vc、Oxford Seed Fund 等老股东继续跟投。

文章介绍,Viktor 的 agent 驻留在企业的 Slack 或 Microsoft Teams 里,接到任务后会从 Google Drive、Meta Ads、Notion、Shopify 等连接的应用里拉数据,生成报告、创建或修改文件,必要时还会调用内部工具、提交代码,可以承担新品发布、调价这类跨部门工作。它最核心的设计选择是"团队共享"而不是"单人聊天机器人":它接触到的业务记录、客户数据和代码都存放在同一处,因此可以跨团队追踪工作,管理员可以限制哪些员工能使用哪些集成。文章引用的数据是:客户用它构建了近 3 万个内部工具;新功能 Viktor Jobs 允许团队只给一次目标(例如为发布会卖票),由它自己制定计划、执行、按需拉人,可以持续工作数周;公司 ARR 达到 5,000 万美元,注册团队超过 80 万个;公司约 50 人,其中 10 名工程师每周提交 3,000 多个代码变更,全部由 Viktor 自己编写。这些都是公司自述的数据,文章没有给出独立验证。

个人看法:Viktor 的"共享数字员工"路线,本质上是在 Transformer 外面加了三样东西:第一是统一的数据层,把原本分散在各部门 SaaS 里的数据集中到一处;第二是权限层,决定谁能让 agent 动哪些系统;第三是长期任务调度,也就是 Viktor Jobs 这种"给一次目标、跑几周"的能力。这和之前分析 Stroop 测试那篇论文时讲的问题直接对应——大模型本身缺乏长期目标保持能力,所以真正有价值的是在模型外面补 Planner、Memory、Supervisor 的那一层。之前写过的 [LangChain 估值 30 亿美元](2026-11-13-ai-agent-startup-langchain-hits-3b-valuation.md)是在卖这一层的开发框架,[Salesforce 给 agent 独立身份和集体记忆](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md)是大厂在自己的平台内部做同一件事,而 Viktor 是直接卖成品员工。三条路线在同一个瓶颈上竞争:谁能让 agent 安全地拿到跨系统的数据和执行权限。

但"所有数据存在一处"恰恰也是最大的风险点。之前 [Cyberhaven 测试发现 AI agent 在 100 次运行里有 87 次泄露机密数据](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md),今天同时出现的 DoorDash 数据泄露事件里,对方也说黑客是"用 AI 工具获得访问权限"。一个能同时碰广告账户、电商后台、客户数据和代码库的共享 agent,一旦被注入或越权,影响面会远大于单人聊天机器人。所以我认为这一类公司跑得越快,越会反过来利好 agent 安全和治理这一层。另外,"10 个工程师每周 3,000 个变更全由 AI 写"这个数字和 [agentic coding 正在考验企业软件交付](2026-12-01-agentic-coding-puts-enterprise-software-delivery-to-the-test.md)那篇讲的问题是同一个——产出量不是瓶颈,审查和质量控制才是。

投资角度,受益的层次会是:第一层仍然是推理算力,一个可以连续跑几周、跨几十个系统调用工具的 agent,单个任务消耗的 token 远高于一次对话,这对 AI 板块里的 GPU、推理云和底层模型 API 提供方都是需求放大器;第二层是被 agent 当作"手脚"的系统,Slack、Microsoft Teams、Notion、Shopify 这类有开放 API 的平台会变成 agent 的操作界面,开放程度决定它们是被绕过还是被加强;第三层是 agent 安全、身份和权限治理,也就是解决"共享数字员工能动什么"这个瓶颈的那一层。这条新闻主要落在 AI 板块,与机器人、能源等其他板块没有直接关系。

需要克制的是,10 个月、20 亿美元估值、5,000 万 ARR 这样的速度更多反映的是资本对"AI 员工"叙事的追捧,而 80 万个注册团队里有多少在付费、留存如何,文章没有说。值得跟踪的信号是 Viktor Jobs 这类长周期任务的实际完成率,以及它会不会在下一轮融资前出现第一起重大的权限或数据事故——这两点比估值更能说明"AI 作为同事"是不是真的成立。
