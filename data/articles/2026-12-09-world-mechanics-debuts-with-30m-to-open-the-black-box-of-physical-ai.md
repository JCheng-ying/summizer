# World Mechanics debuts with $30M to open the black box of physical AI
https://siliconangle.com/2026/12/09/world-mechanics-debuts-with-30m-to-open-the-black-box-of-physical-ai/

这篇文章背后的命题是:当 AI 从聊天框走进手术机器人、自动驾驶和工厂产线,"模型表现好"已经不够,监管方、医生和客户还需要知道模型到底学到了什么物理概念、为什么会犯错。可解释性过去几乎只围绕语言模型展开,如果它成为物理 AI 部署的前置条件,那么它就会从一个研究方向变成一层基础设施。

文章指出,World Mechanics PBC 今天正式亮相,完成 3000 万美元融资(原文称为 pre-seed 轮),由 Andreessen Horowitz 领投,Radical Ventures、Laude Ventures、Astera Institute、Westly Group、Toyota Ventures、Samsung Venture Investment Corp.、Pear VC 等参投。公司今年成立,定位是公益公司形态的前沿研究实验室,专门做世界模型和物理 AI 的可解释性。它的方法结合机器学习和神经科学,去识别模型内部学到了哪些物理概念(比如速度、力),判断模型是否正确使用这些概念,并把失败追溯回训练数据。文章举了两个例子:第一,一个用行车记录仪视频训练的模型,似乎把自车雨刮器的运动误认为有另一辆车横穿;第二,在一项外部合作中,团队把手术视频模型的内部表征追溯回原始素材,让医学专家可以检验和质疑 AI 到底"看到"了什么。公司强调自己不是只做研究不管商业化的 neolab,从第一天起就和行业伙伴共建,同时承诺开源工具。资金将用于从前沿实验室招人、推进研究,并扩大在外科医疗和安全领域的早期设计伙伴合作,长期目标是成为物理 AI 和多模态网络安全的可解释性平台。

团队背景也值得一提:CEO Sonia Joseph 是 Mila 和麦吉尔大学的博士研究者,此前在 Meta FAIR 的 JEPA 世界模型团队研究物理推理的可解释性,并牵头过 Meta 内部 150 多人的可解释性社区;联合创始人 Constantin Venhoff 曾在 Anthropic 和 Meta 工作,牛津博士;顾问里包括 BAIR 联合创始人 Trevor Darrell。

个人看法:雨刮器这个例子其实正好对应之前讨论 Negative Transfer 和 Stroop Test 时遇到的问题——模型的失败往往不是"不会",而是用错了一个看起来很像的特征,而且性能测试可能测不出来。对物理 AI 来说,现在提高可靠性的方式大致有三种:1. 堆更多数据和仿真,用覆盖率换可靠性,这是 Nvidia Isaac/Cosmos 一路的思路;2. 在模型外面加运行时监控和护栏,比如之前写过的 [Pretxt 的运行时监督层](2026-11-17-with-5m-in-funding-pretxt-launches-runtime-oversight-layer-to-supervise-ai-agent.md),不过那是针对 agent 的;3. 打开模型内部,直接检查它学到的概念,也就是 World Mechanics 押注的方向。第三种最难,但也是唯一能回答"为什么错"的方法,在医疗器械审批、自动驾驶事故归责这类场景里可能会变成监管要求。

投资角度先找瓶颈:物理 AI 规模化部署的瓶颈正在从"能不能做"转向"敢不敢上、出事谁负责",尤其是手术机器人、自动驾驶和人机共处的工厂。解决这个瓶颈的层次会是:第一层是数据与仿真基础设施,可解释性最终要把错误追溯回训练数据,修正也要靠补数据和再训练,算力和仿真平台(Nvidia)仍是确定性受益方;第二层是验证、测试、可解释性和安全工具层,World Mechanics 属于这里,和之前写过的 [AMD 收购机器人测试公司 Robotec.ai](2026-12-07-amd-buys-robot-testing-startup-robotec-ai-to-push-further-into-physical-ai.md) 是同一个逻辑——测试和验证正在变成物理 AI 产业链里被单独定价的一层;第三层是真正受监管约束最强的应用方,比如 Intuitive Surgical 这类手术机器人公司和 Toyota 这类车企(Toyota Ventures 本身就在投资方里),可解释性工具成熟会缩短它们的验证周期。所以这篇主要利好机器人板块(降低安全关键场景的部署门槛),其次是 AI板块(可解释性工具和算力需求)。但目前它还是一家 pre-seed 阶段的研究实验室,没有产品和收入,只能观望,值得关注的是它会不会和手术机器人或车企公布具体的设计伙伴合作,以及 FDA 等监管方是否开始在审批里提出可解释性要求。
