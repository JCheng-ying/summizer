# Researchers Introduced Wikitrace, A New Framework for Agentic Memory
https://www.deeplearning.ai/the-batch/an-agents-memories-are-its-choices/

这篇研究触及的是 Agent 走向长期任务时绕不开的一个问题:给 Agent 加记忆不一定让它更强,记错了、取错了、用错了,反而会让它在原本能做对的任务上失败。如果这个判断成立,未来 Agent 记忆这一层的竞争重点就不是"存得多",而是"能不能核查自己记住的东西"。

文章指出,WikiTrace 是由韩国科学技术院(KAIST)和 AI 公司 DeepAuto.ai 的研究者开发的一个 Agent 记忆后端,代码以 Apache 2.0 协议开放,可商用。常见的做法是 Agent 完成一个任务后写下经验,下次遇到类似任务时检索出来指导行动,但这样会出几类错:不同记忆互相矛盾,或者记忆本身就是错的。WikiTrace 的思路是,当一条记忆看起来可疑时,让 Agent 回溯产生这条记忆的决策和执行轨迹(trace),重新判断它是否适用于眼前的任务。

具体做法可以拆成三步。第一是写入:作者把 WikiTrace 接进开源编程 harness Pi,底层模型用 DeepSeek-V4-Flash,在家务任务、科学问题、Minecraft 合成和工具调用等基准的训练集上运行,每个样例最多产出四条记忆,分两类,一类是关键决策摘要及成败原因,另一类是最多三条"做法 + 适用条件"式的 insight。第二是检索时自检:推理时 Agent 先挑出相关 insight,再逐条检查它是否与其他 insight 矛盾、是否来自一次失败的运行、是否具体到可执行。第三是回溯:通过检查就直接用;不通过就去读这条 insight 背后的关键决策摘要和原始轨迹,能重新解读就用,解读不了就丢弃。

结果上,文章指出,带 WikiTrace 的 Agent 优于所有对照系统,包括 Agent Workflow Memory、ReasoningBank 和 ExpeL 三种已有记忆后端;只用 insight 的版本排第二。在 PlanCraft 上,WikiTrace 成功率 81.3%,只用 insight 是 73%。作者还把指标拆成两个:gain(没有记忆时失败、有记忆后成功的比例)和 regression(没有记忆时成功、有记忆后反而失败的比例)。WikiTrace 平均 gain 65%、regression 5%,只用 insight 的版本分别是 58% 和 7%。文章强调,在作者的测试里,有些 Agent 带上记忆后表现反而不如不带,原因既可能出在写入阶段(分不清到底哪个动作导致了成败,于是高估了错误的动作),也可能出在检索阶段(没取到最相关的记忆,或者把记忆错误地套到新情境)。

个人看法:这篇和我之前写的 Stroop Test 那篇里的判断是一条线——Transformer 本身缺乏长期保持目标的能力,行业在模型外面加 memory、planner、supervisor 这些管理层来补。WikiTrace 往前推了一步:光加记忆层不够,记忆层自己也会出错,所以需要"可追溯的记忆"。这和 [Salesforce 给 Agent 身份和集体记忆](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md)、[MIT 的 VISTA harness 把图像留在记忆里](2026-11-08-mit-researchers-build-vista-an-agent-harness-that-keeps-images-in-memory-for-fas.md) 可以放在一起看。目前来看 Agent 记忆大致有三种做法:1. 只存结论(insight / workflow),便宜但容易把错误经验固化;2. 存原始轨迹,信息全但检索和阅读成本高;3. 像 WikiTrace 这样分层存,平时用结论、存疑时回溯轨迹,用额外推理换可靠性。我更关心的其实是作者顺带提出的评估方法:把 gain 和 regression 分开算。平均分掩盖了"记忆让原本会做的事变坏"这类失败,而企业部署 Agent 时最怕的恰恰是这种退化。

投资角度,先找瓶颈:Agent 落地的瓶颈之一是长任务可靠性,而记忆层是解决它的一个具体环节。受益的层次会是:第一层仍然是推理算力,回溯轨迹意味着每次存疑都要多读一段上下文、多做一次判断,推理 token 消耗上升,对 GPU 和推理云是持续需求;第二层是 Agent 记忆和编排软件,比如 Mem0、Letta、Zep 这类 memory 层公司以及 LangGraph 一类框架,但 WikiTrace 自己是开源的,说明这一层的方法很难形成独占壁垒,价值更可能沉淀在托管服务和企业数据集成上;第三层是存储,轨迹级记忆需要长期保存大量执行日志。这对 AI板块是方向性的弱利好,属于研究层面的进展,用的是开源模型和学术基准,离商业产品还有距离。值得跟踪的是有没有商用 Agent 平台开始公开报告 regression 这类指标,那会是记忆层真正被当成工程问题对待的信号。
