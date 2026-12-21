# OpenAI is loosening restrictions on its models for cybersecurity pros
https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/

这篇文章背后的命题是:前沿模型的安全护栏,正在从"所有人一套规则"变成"按身份分级"。护栏太紧,被挡住的往往是守规矩的防御者,攻击者可以转而使用限制更少的开放权重模型;护栏太松,攻击级能力又会扩散。OpenAI 这次选择对经过审核的人放松,等于承认真正要管理的是使用者身份,而不只是模型会不会回答某个问题。

文章指出,OpenAI 周一向 Daybreak Red 项目(面向经审核防御者的层级)的部分团队发布了更新的网络安全模型 GPT-6.2 Cyber。在 OpenAI 自己的评估中,它在 ExploitBench Plus 上的得分高于 GPT-6.3 Astra、Google 的 Gemini Titanium 和 Anthropic 的 Claude Mythos 5.2,这个基准测的是模型能不能把一个已知软件缺陷变成针对 Chrome 浏览器某一部分的有效攻击。OpenAI 还称,模型几乎不需要人类指导就能运行,其早期前身在一个主流移动操作系统里发现了多个漏洞;GPT-6.2 Cyber 和 GPT-6.3 Astra 则各自找到了 Windows 内核漏洞,按 DeepBinary 估算的赏金价值超过 100 万美元。这些都是 OpenAI 的单方面口径,文章没有给出独立验证。

放松限制的部分可以拆成三块。第一是能力,GPT-6.2 Cyber 专门支持红队模拟攻击,而这类请求 Astra 通常会拒绝;第二是范围,OpenAI 计划把更多机构纳入较低一级的 Daybreak Blue,并放宽此前妨碍安全专家做防御工作的限制;第三是密码学,OpenAI 将启动 Daybreak for Cryptography 试点,让挑选出来的研究者使用先进模型,回应外界对密码研究限制的不满。

成本是文章里另一条重要的线。OpenAI 没有回答 GPT-6.2 Cyber 的价格问题,但它的基准数据显示,完成 ExploitBench Plus 时这个模型消耗的 token 是 GPT-6.3 Astra 的两倍。OpenAI 9 月承诺拿出 10 亿美元补贴资源不足的防御者使用 Daybreak,却没有说明已经用掉多少。

个人看法:这篇和同一天的 [Nadella 批评 AI 实验室制造网络安全危机再从中获利](2026-12-21-microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in.md) 几乎是一问一答。Nadella 担心的是"模型越强,防御越贵",而 OpenAI 这边给出的恰好是更强的模型、翻倍的 token 消耗和没有公布的价格。对比 [上一代 GPT-6 Cyber 以每个约 1,280 美元利用 Linux 内核漏洞](2026-11-13-openai-s-security-tuned-version-of-gpt-6-astra-closed-root-level-linux-holes-for.md),当时的故事是单个漏洞的成本在快速下降,这次却没有给出同口径的数据,所以不能简单认为成本还在沿着同一条曲线往下走。

密码学那部分也值得单独看。[Anthropic 两周前对所有用户关闭了破解广泛使用加密的研究](2026-12-08-anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encrypti.md),连经过认证的安全人员也不例外,而 OpenAI 选的是小范围白名单。目前来看有三种处理方式:1.整块关闭,最容易执行但误伤最大;2.白名单准入,保留研究但把裁量权交给实验室;3.由政府发许可。OpenAI 走的是第二种,和 [Google Titanium 的 Fairwind Beacon 分层](2026-12-16-google-launches-titanium-its-first-dedicated-frontier-cyber-model.md) 是同一个思路,说明分级准入已经成为头部实验室在网络安全上的共同做法。

从投资角度先找瓶颈:三家实验室都能找出高价值漏洞,能力已经不是最稀缺的,卡住的是可信分发(谁能用、怎么审计)和发现之后的修补能力。受益的层次会是:第一层是身份认证、特权访问和审计,比如 Okta、CyberArk 这类产品,分级准入要靠它们落地;第二层是能承接漏洞结果的安全平台和补丁管理厂商,比如 CrowdStrike、Palo Alto Networks、Tenable、Qualys;第三层是推理算力,token 消耗翻倍意味着攻防负载更重。OpenAI 自己也多了一条企业收入线,但价格未知,又面对 Google 和 Anthropic 的直接竞争,利润率还看不清。整体利好 AI板块,重点在安全和算力基础设施,而不是单个模型的跑分。

现在还早,值得关注的是 GPT-6.2 Cyber 的正式定价、那 10 亿美元补贴的实际使用情况,以及 Windows 内核和移动操作系统的漏洞会不会由厂商公开确认并修复。后者比任何自测基准都更能说明问题。
