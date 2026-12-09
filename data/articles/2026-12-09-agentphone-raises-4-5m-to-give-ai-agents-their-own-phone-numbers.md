# AgentPhone raises $4.5M to give AI agents their own phone numbers
https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/

(说明:同一天 SiliconANGLE 也报道了这轮融资,本文以 TechCrunch 为主,个别补充信息来自 SiliconANGLE 那篇;用户数、通话量、营收增速等都来自公司创始人口述,未经独立验证。)

这篇融资新闻规模不大,但它碰到的是 AI agent 走进现实世界时一个很少被讨论的瓶颈:现实里的商业沟通仍然跑在电话和短信上,而电信网络从注册到合规,每一步都是按"背后有一个人"设计的。如果 agent 要替人打电话、发短信,它首先需要一个合法、可追溯的号码,这本质上是一个身份问题,而不是语音模型的问题。

文章指出,AgentPhone 由 Manav Modi 和 Meet Modi 兄弟创立,今年 4 月才上线,目标是让开发者和企业的 AI agent 不经过人工介入,就能通过一个 API 和一个 webhook 获得号码,并通过短信、RCS、iMessage、WhatsApp 以及语音电话联系用户。创始人说,最初的想法叫 Relay,是给每个人一个由 AI 控制的第二号码,但在传统通信服务商上搭建时发现,合规和 API 都很麻烦,要同时对接五家供应商,而且没有人参与就根本无法注册;传统服务商习惯的也是单向群发营销短信,而 agent 需要的是双向对话。于是两人转向直接对接运营商、从头搭一套为 agent 设计的通信栈,花了半年多时间拿审批,之后进入 Y Combinator。文章提到,目前平台上每天有超过一百万次 agent 通话和短信,过去六个月营收每月至少翻倍,有 7,500 个客户,约 25% 付费,覆盖美国、加拿大和英国;按消息和通话分钟计费,也有部分订阅产品。本轮 450 万美元种子轮投资方包括 Robinhood Ventures、Swift Ventures、YC、Pioneer Fund 和 Rebel Fund,资金用于招聘首批工程师、扩展国家和渠道,明年还希望自己成为运营商。SiliconANGLE 的报道补充说,每个号码都通过 T-Mobile、Verizon、AT&T 等运营商登记到经过验证的企业或个人名下,平台可以通过 Python/Node SDK 或 MCP 服务器接入 agent,公司目前仍是两人团队,年化营收已达七位数。

把"给 agent 一个号码"拆开,其实是三件事。第一是号码资源和路由,也就是从运营商那里拿到号码、把呼叫和消息接到 agent 的服务上,这是传统 CPaaS(通信平台即服务)早就在做的事。第二是合规注册,美国的商业短信需要做品牌和用途登记,电话要防骚扰、防冒充,这一步过去要人工填表、等审核,AgentPhone 声称把它做成了 agent 可以自助完成的流程。第三是问责,也就是 Swift Ventures 合伙人那句话的意思:号码在大多数地方就等于身份,每个号码背后都要有一个可以追责的人或企业。真正的门槛在第二和第三步,第一步是可以买到的。

个人看法:这篇可以和最近几篇"给 agent 身份"的文章串成一条线。[Salesforce 给 agent 独立身份](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md) 是在企业应用内部给身份,[Zscaler 想让 agent 可追责](2026-12-09-ai-agents-have-identities-zscaler-wants-to-hold-them-accountable.md) 是在安全层记录它做了什么,[ChatGPT 钱包让 agent 自己结账](2026-11-13-chatgpt-s-new-wallet-lets-ai-agents-shop-and-check-out-for-you.md) 是在支付层给它花钱的权限,而 AgentPhone 是在电信层给它一个对外可见的身份。目前来看 agent 走出软件、进入真实世界大致要过三道门:1. 能不能被认出来(身份);2. 能不能被授权去做某件事(支付、权限);3. 出了事能不能追到负责人(问责)。电话号码恰好同时沾这三道门,所以它是一个比看起来更关键的接口。

按先找瓶颈的思路,语音 agent 现在卡住的已经不是模型能不能听懂、说得像人,而是"合规地接入电信网络"这一步——这是监管和运营商流程造成的摩擦,不是技术问题。解决这个瓶颈的那一层,受益层次会是:第一层是掌握号码和网络的运营商,T-Mobile、Verizon、AT&T 本身,agent 流量对它们是纯增量,尤其是双向对话型的消息和通话;第二层是通信 API 平台,传统 CPaaS 厂商比如 Twilio 和 Bandwidth(原文没有提到这两家,是我按产业链补的)也面临同样的需求,它们的优势是现成的运营商关系和规模,劣势正如创始人吐槽的,产品是按人和单向营销设计的,AgentPhone 这类公司能不能长成,取决于这些老牌平台多快把"agent 自助注册"做出来;第三层是语音推理算力,每天一百万次通话和消息背后都是持续的语音识别、生成和 LLM 推理负载,这对 AI板块 的推理基础设施是确定性的小增量。

同样需要克制:450 万美元的种子轮、两个人的团队,本身不足以说明这个赛道已经成立,"营收每月翻倍"也是从很小的基数开始算的。另一个风险是监管方向,电话号码一旦大规模给 agent 使用,骚扰电话和冒充诈骗的问题会被放大,运营商和监管机构收紧规则的可能性不小——之前 [加州总检察长起诉 OpenAI 的 agent 失控事件](2026-11-16-california-state-ag-sues-openai-over-rogue-agent-incidents.md) 已经说明监管会追着 agent 的现实行为走。值得跟踪的信号是,AgentPhone 明年能不能真的拿到运营商资质,以及大的 CPaaS 平台会不会推出面向 agent 的自助开号产品——后者一旦出现,这个瓶颈就会从"创业机会"变成"平台的标准功能"。
