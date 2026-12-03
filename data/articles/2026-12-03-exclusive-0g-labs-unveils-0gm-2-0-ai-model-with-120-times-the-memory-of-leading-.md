# Exclusive: 0G Labs unveils 0GM-2.0 AI model with 120 times the memory of leading AI models
https://siliconangle.com/2026/12/03/exclusive-0g-labs-unveils-0gm-2-0-ai-model-with-120-times-the-memory-of-leading-ai-models/

需要先说明:这是一篇基于公司独家发布的报道,文中所有基准测试成绩都来自 0G Labs 的内部测试,没有第三方复现,以下数字应按"未经独立验证"理解。但这篇文章触及的问题本身很重要:大模型的上下文窗口是固定的,当交互越来越长、关键信息散落在很长的历史里时,模型就会"遗忘"——这正是 agent 走向长周期任务时最大的技术瓶颈之一。

文章指出,AI 实验室兼区块链开发商 Zero Gravity Labs(0G Labs)发布了 350 亿参数的 0GM-2.0 模型,声称可以调用最多 1.2 亿 token 的记忆,是当前领先模型 100 万 token 上下文窗口的 120 倍。文章解释,很多应用目前用检索增强生成(RAG)去外部数据库查信息来绕开上下文限制,但当答案依赖散落在长历史里的多个细节时,检索系统容易失效。0GM-2.0 的核心是 Conversational Memory Sparse Attention(CMSA),让模型从内置记忆中提取相关信息,而不是只依赖外部检索,随着对话推进记忆会扩张,由模型决定何时回看。CMSA 基于 EverMind AI 今年 3 月发表的 Memory Sparse Attention 方法,原方法只在 40 亿参数规模测试过,0G Labs 在 350 亿参数上重建后,在其使用的 10 项长记忆基准上全部提升,最难的多跳推理测试 MuSiQue 从 2.69/5 升到 4.48。公司称在对手使用相同检索设置的情况下,0GM-2.0 在 10 项中的 7 项超过 Claude Opus 5.5、Claude Fable 5.2 和 GPT-6 Astra,但在 TriviaQA 这类简单知识检索上略逊,对 Opus、Fable、Astra 在 NarrativeQA 和 PopQA 这类偏训练记忆的测试上也落后。

从技术上看,这里的关键区别是"记忆放在哪里"。RAG 是把记忆放在模型外面,靠一个检索器把相关片段塞进上下文;CMSA 这类方法是把一部分记忆做成模型内部可稀疏访问的结构,让注意力机制自己决定读哪些。它的优势在多跳推理——需要把两到四个分散事实串起来的问题,而劣势恰好在"模型本身就要记住的知识"上,这和测试结果的分布是一致的。这和我们之前写过的 [Subquadratic 的低成本超长上下文模型](2026-12-02-subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reaso.md) 是同一个方向的不同路线,也呼应了之前 Stroop Test 那篇里讨论的"Transformer 缺乏长期目标保持能力"的问题。

个人看法:长记忆目前有三种技术路线:1.扩大上下文窗口本身,代价是注意力计算和 KV cache 的内存开销;2.外挂检索和 memory OS(RAG、Mem0、Letta 这类),工程上成熟但多跳推理弱;3.把稀疏记忆结构做进模型架构,0G 和 EverMind 属于这一类,潜力大但还缺少独立验证。瓶颈在于,不管哪条路线,长周期 agent 都需要更多内存和内存带宽,所以确定性更高的受益层仍然是 HBM 和高带宽内存体系,以及支撑推理的 AI 基础设施。因此这篇利好 AI板块,主要是 agent 长记忆这个软件方向和底层内存需求;0G Labs 本身同时运营区块链,其商业模式与六个板块的关联还不清晰,不宜过度解读。现在还早,值得关注的是 CMSA 能否在更大的基础模型上复现,以及是否有第三方基准确认这些成绩。
