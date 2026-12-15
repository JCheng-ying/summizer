# Doppel raises $150M at $1.25B valuation to protect people and AI agents from phishing
https://siliconangle.com/2026/12/15/doppel-raises-150m-at-1-25b-valuation-to-protect-people-and-ai-agents-from-phishing/

这条融资新闻背后的命题是:生成式 AI 同时改变了攻击的一方和被攻击的一方。一方面,AI 让社会工程攻击(冒充高管、伪造网站、深度伪造电话)变得更便宜、更快、更自动化;另一方面,企业部署的 AI agent 本身也开始拥有权限和资金调动能力,变成了新的"可以被骗的员工"。如果这两件事同时成立,反钓鱼和反冒充就不再是邮件网关上的一个过滤功能,而是要覆盖人和 agent 两类对象的独立安全品类。需要说明的是,原文的产品能力、客户数量和增长描述基本来自公司自述,属于未经独立验证的信息。

文章指出,成立于 2022 年的 Doppel 完成 1.5 亿美元 D 轮融资,估值 12.5 亿美元。它的平台专门检测社会工程攻击,并且去拆除攻击背后的基础设施。文章举的例子很典型:一次攻击活动可以同时冒充 CEO、用公司品牌搭建一个窃取凭证的页面、再给 CFO 打电话要求电汇,横跨邮件、假网站、短信、付费广告、即时通讯和深度伪造电话多个渠道。平台由三个产品构成:第一是 Digital Risk Protection,检测并打断冒充活动,包括自动化下架;第二是今年 5 月推出的 Email Security,调查收件箱里的威胁并追溯发信基础设施;第三是 Human Risk Management,按真实威胁模拟攻击,提前找出弱点——而且被测试的对象既包括员工,也包括企业已部署的 AI agent。三个产品之间共享威胁数据,底层是公司称为 self-healing agents 的系统,会调查每一次攻击并在没有人参与的情况下实时改写自己的检测逻辑。联合创始人兼 CTO Rahul Madduluri 的说法是,agent 获得的访问权限和授权越多,就越会成为有价值的攻击目标。

资本层面的信息同样值得看。文章指出,Doppel 目前有 300 多家客户,公司称其中接近一成是财富 500 强,点名的客户包括 T-Mobile、BlackRock、Duke Energy、Plaid 和 NinjaOne,第三季度新增企业客户数创纪录,Email Security 是公司历史上增长最快的产品。本轮由老股东 9Yards Capital 领投,新投资方包括 Sony Innovation Fund、1789 Capital、Demeter Group、Sequel 等,Bessemer、Andreessen Horowitz、NTT Docomo Ventures、MUFG Innovation Partners、Amex Ventures 等老股东跟投。更关键的是估值节奏:2025 年 11 月的 C 轮融资 7,000 万美元、估值 6 亿美元以上,再往前六个月是 3,500 万美元的 B 轮;一年多一点,估值翻了一倍,累计融资 2.74 亿美元。

个人看法:这篇和最近一串 agent 安全的新闻放在一起看会更清楚。[F5 以 7 亿美元收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 解决的是"agent 在企业内部做了什么、有没有越权";[Formal 融资 3,500 万美元](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md) 是在网络层给 agent 落实最小权限;[Xage Security 融资 6,500 万美元](2026-12-09-xage-security-raises-65m-to-protect-critical-infrastructure-and-ai-agents.md) 是从关键基础设施的访问控制切入。Doppel 的位置不太一样,它管的是"agent 会不会被外部的人骗"——一个能代表公司付款、回复邮件、调用 API 的 agent,本质上就是一个永远在线、不会疲劳但也可能被诱导的员工。所以目前 agent 安全大致可以分成三个方向:1. 内部治理,看清有哪些 agent、各自权限多大(Zenity、Onyx 这一类);2. 访问控制,在网络和身份层限制 agent 能碰到什么(Formal、Xage);3. 外部欺诈对抗,防止 agent 和人一起被社会工程攻击(Doppel)。第三类过去主要面向人,现在把 agent 也纳入测试对象,这是一个很自然但还没被证明有多大需求的延伸。

投资角度,先找瓶颈:社会工程攻击的瓶颈从来不在于"识别一封钓鱼邮件",而在于攻击是跨渠道、快速变形的,防守方的规则更新速度跟不上。Doppel 的卖点是用 agent 自动改写检测逻辑、自动下架攻击基础设施,也就是用自动化对抗自动化——这确实对准了瓶颈,但效果是公司自述,原文没有给出检出率或误报率这类可以核对的数字。对 **AI板块** 来说,这条新闻的意义在于:AI agent 进入企业生产流程正在创造新的安全预算科目,受益的层次会是:第一层是像 Doppel、Zenity 这样直接把 agent 当作防护对象的安全软件公司,以及有能力通过收购补齐这块的平台型安全大厂,比如 CrowdStrike、Palo Alto Networks、F5;第二层是身份与访问管理,比如 Okta、CyberArk 这类,agent 一旦有了身份就需要被管理;第三层仍然是推理基础设施,self-healing agents 这类持续运行的检测 agent 本身就是长期的推理负载,但对 GPU 需求的拉动量级很小。客户名单里出现 Duke Energy 这种电力公司,说明关键基础设施运营方也在买这类服务,但这和能源板块的供需逻辑无关,不硬挂。

估值一年翻倍、70 多位职业运动员跟投,说明资本对 agent 安全叙事的热度很高,这类热度本身也意味着估值可能跑在收入前面。现在还早,值得跟踪的信号是:agent 被社会工程攻击造成真实资金损失的公开案例会不会出现——一旦出现,这类产品就会从"可选"变成"必须",反之则可能只是融资叙事。
