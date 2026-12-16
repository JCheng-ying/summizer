# Goodfire, one of OpenAI’s safety auditors,  raises $200M at $2.1B valuation
https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/

这篇文章背后的命题是:可解释性(interpretability)正在从一个学术研究方向变成一门有独立估值的生意。如果前沿实验室越来越依赖"嵌入式第三方审计"来证明自己的模型可控,那么能读懂模型内部在想什么的团队,就会成为 AI 产业链里一个新的、几乎是刚需的中间层——它卖的不是算力,也不是模型,而是"可信"。

文章指出,AI 安全初创公司 Goodfire 完成 2 亿美元 C 轮融资,由 NEA 领投,据 Semafor 报道估值 21 亿美元。参与方还有 Zanbato、Battery Ventures、Sound Ventures,以及老股东 Lightspeed、Juniper Ventures、Menlo Park Ventures 和 Salesforce。Goodfire 成立于 2024 年 6 月,业务是帮助实验室"解释"AI 的行为:它会进驻实验室内部,审计模型的构成和行为,试图解释模型为什么会这样表现,最终目的是更好的对齐,也就是让模型更准确地执行人类指令和护栏。文章提到,11 月 Goodfire 宣布成为 OpenAI 新安全流程聘请的少数几家审计方之一,另外几家是 Apollo Research、METR 和 Transluce;OpenAI 和 Anthropic 都把嵌入式审计作为其安全方案的一部分。CEO Eric Ho 的说法是,如果研究进展顺利,解决可解释性之后就可以通过读取模型的内部信号来监控不良行为,在训练阶段从源头调试未对齐问题,并有意识地设计符合人类价值观的模型。

从技术上说,这里说的"读取内部信号"和传统的行为评测是两条不同的路线。行为评测是给模型出题、看输出,类似黑盒测试;可解释性是打开模型,看某个行为对应的是哪些神经元或特征方向被激活,类似白盒调试。后者的价值在于能发现模型"知道但不说"的东西,比如模型是否意识到自己在被测试、是否在隐藏真实目标——这恰恰是行为评测最难覆盖的盲区。

这和 [OpenAI is restricting its independent evaluators, Apollo Research exec says](2026-12-04-openai-is-restricting-its-independent-evaluators-apollo-research-exec-says.md) 是同一条线索的两个侧面:那篇里 Apollo 公开抱怨 OpenAI 给的访问范围不够,文中也点到了同批进驻的 Goodfire 和 Transluce;这篇则说明,即便嵌入式审计的访问权限还在争议中,资本市场已经愿意为"审计方"这个角色本身付 21 亿美元的估值。也和 [OpenAI will embed Apollo researchers to investigate AI subversion](2026-11-16-openai-will-embed-apollo-researchers-to-investigate-ai-subversion.md) 的起点、以及 [Startup Magic pivots from frontier model development to AI safety research](2026-12-09-startup-magic-pivots-from-frontier-model-development-to-ai-safety-research-after.md) 里资金和人才往安全研究流动的趋势一致。同一天还有另一家安全公司 Irregular 以 15 亿美元估值融资 2 亿美元,见 [AI safety specialist Irregular closes $200M investment](2026-12-15-ai-safety-specialist-irregular-closes-200m-investment.md)。

个人看法:我觉得可以把现在的 AI 安全赛道分成三类:1.可解释性和模型内部监控,Goodfire、Transluce 这一类,回答"模型内部在想什么";2.行为和能力评估,Apollo、METR、Irregular 这一类,回答"模型能做出什么危险的事";3.部署侧的 agent 权限和行为控制,像之前的 [White Circle](2026-12-08-ai-agent-safety-startup-white-circle-closes-60m-investment.md)、[Formal](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md) 这一类,回答"模型在企业里被允许做什么"。三类里,第一类离模型最近、技术门槛最高,但商业模式也最依赖实验室愿意开放权重和训练过程。

先找瓶颈:前沿实验室现在卡住的是"无法向监管者和公众证明模型可控",这个瓶颈直接关系到 OpenAI 的融资叙事和 Anthropic 上市后的估值。谁在解决这个瓶颈?在 AI板块 里,第一层是可解释性工具的提供方,但它们目前的客户几乎只有几家前沿实验室,客户集中度极高,收入规模和 21 亿美元的估值之间还有很大距离;第二层是持有权重、能把可解释性内化成自家产品能力的模型公司本身,可解释性如果真能做到"训练阶段源头调试",最大受益者其实是能更快、更安全地发布模型的实验室;第三层仍然是算力,可解释性研究需要反复对大模型做激活提取和稀疏自编码器训练,本身就是算力密集型的工作,只是量级远小于训练。投资者名单里有 Salesforce 也值得留意,企业软件公司参与安全研究融资,说明企业端对"agent 为什么这么做"的可审计性需求正在形成。

现在可解释性能不能真正"解决"还很难说,Eric Ho 自己也用了"假设研究进展顺利"这个前提,只能观望。值得关注的是 OpenAI 的这轮嵌入式审计发布最终报告时,Goodfire 能否给出基于模型内部信号的具体结论,而不只是"访问不足"。
