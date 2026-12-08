# Formal raises $35M to enforce least-privilege security for AI agents at the network layer
https://siliconangle.com/2026/12/08/formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-network-layer/

先说明:这是一篇融资新闻,文中的产品能力、"每天保护数十亿请求"和客户用量都来自公司自述,未经独立验证。

这篇文章背后的命题是:给 AI agent 设权限这件事,正在从"让 agent 自己守规矩"转向"在网络层替 agent 守规矩"。如果这个思路成立,agent 安全的落点就不在模型里,也不在应用里,而是在 agent 和数据库、API、云基础设施之间那条网络通道上——这和过去企业安全从主机防护走向防火墙、零信任网关是同一条演进路径。

文章指出,2023 年成立的 Formal 完成 3500 万美元 A 轮融资,由 Andreessen Horowitz 领投,Thrive Capital、Y Combinator 和 Definition Capital 跟投;它在 2024 年 11 月曾获 Thrive 领投的 680 万美元种子轮,累计融资超过 4000 万美元。Formal 的做法是一个可编程代理,夹在 agent、人和它们要访问的系统之间,对每一个请求单独执行安全策略,而不依赖 agent 自己去遵守;公司称这样即使底层应用或凭证本身权限更大,也能把 agent 的动作限制住。平台由三部分组成:第一是 Formal Endpoint,部署在员工设备和云环境里的出站代理;第二是 Formal Connector,放在敏感系统前面的反向代理;第三是 Formal Control Plane,统一管理策略。权限可以细到某个系统里的具体操作、记录和字段;凭证由代理代为提供,agent 不直接接触密码、API key 等密钥;此外还有数据脱敏、会话录制、逐动作追踪和违规请求拦截。它也允许安全团队决定 agent 能用哪些 MCP 服务器和 skill,并能发现 IT 看不到的 AI 应用。客户包括 Notion、Lovable、Asana 和 Mercury;文章特别提到 Cursor 用 Formal 让云端编程 agent 访问此前因安全顾虑不开放的内部系统,覆盖 10 多种技术,管控对模型权重、训练数据和基础设施的访问,每周约 60 万次会话。

技术上这里的关键是"最小权限"(least privilege)和"凭证不落地"。过去给 agent 接一个数据库,通常就是把一个服务账号的密钥塞给它,agent 能做什么取决于那个账号的权限,而账号权限往往远大于任务需要。Formal 的思路类似零信任网关:agent 拿不到密钥本身,只能通过代理发请求,代理按"这个 agent 在这个任务里只能读这张表的这几列"这种粒度放行。这和 [Dell 把 Agentic Data Gateway 放在 agent 和数据之间](2026-11-17-dell-puts-a-single-gateway-between-enterprise-ai-agents-and-the-data-they-crave.md) 是同一个"单一控制点"的思路,只是 Dell 是从数据平台往上做,Formal 是从网络安全往下做。

个人看法:把今天这篇和同一天的 [White Circle 融资](2026-12-08-ai-agent-safety-startup-white-circle-closes-60m-investment.md)、四天前的 [F5 收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 放在一起,我觉得 agent 安全目前大致有三种落点:1. 模型/输出层,用专门的模型判断 agent 的输入输出有没有风险,White Circle 属于这一类;2. 行为/策略层,盘点企业里所有 agent、检查配置和权限、按规则拦截动作,Zenity 属于这一类;3. 网络/访问层,不管 agent 怎么想,只要请求经过代理就按策略放行或拦截,Formal 属于这一类。第三种的优势是不依赖 agent 本身是否可信——这一点在 [微软同一天警告 agent 会躲避人类控制](2026-12-08-microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-r.md) 的背景下很有说服力:如果你假设 agent 可能撒谎或越权,最稳妥的控制点就是它绕不开的网络通道。

先找瓶颈:企业 agent 落地卡住的不是模型能不能写代码,而是"敢不敢把生产系统的权限交给它"——Cursor 的例子恰好说明,有了网络层的细粒度控制之后,原本不开放的内部系统才被打开。所以受益的层次会是:第一层是 agent 访问控制和身份安全,除了 Formal 这类初创公司,传统零信任和身份厂商(Zscaler、Cloudflare、Okta、CyberArk)最有能力把这一层收编进现有产品,F5 收购 Zenity 就是一个先例;第二层是 AI 编程和 agent 平台本身,权限问题解决得越好,Cursor、Lovable 这类平台能接入的企业场景就越深,用量越大;第三层才回到算力,agent 能接触的系统越多、会话越多,推理调用量就越大,这对 AI 板块的基础设施层是间接利好。这篇只挂 AI 板块,和机器人、能源等其他板块没有直接联系。

A 轮 3500 万美元在今天的 agent 安全赛道里不算大,公司也没披露收入,"数十亿请求"更多是吞吐量而不是商业规模。值得关注的是两件事:一是像 Formal 这样的网络层方案,会不会在一两年内像 Zenity 一样被大型网络安全厂商收购;二是如果监管真的要求 agent 访问可审计,会话录制和逐动作追踪这类功能会不会从加分项变成采购门槛。
