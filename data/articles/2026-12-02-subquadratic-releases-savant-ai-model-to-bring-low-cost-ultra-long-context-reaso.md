# Subquadratic releases Savant AI model to bring low-cost, ultra-long-context reasoning to agents
https://siliconangle.com/2026/12/02/subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reasoning-to-agents/

(说明:文中的性能和价格对比——RULER 榜单 13 项测试 92.6%、"在大输入规模下比 Anthropic Sonnet 便宜 20 倍"、"token 成本不随上下文长度变化"——都是 Subquadratic 联合创始人兼 CEO Alex Whedon 在采访中的说法,未经独立验证。)

这篇文章背后的命题,是对 Transformer 架构最核心的一个成本假设发起挑战:如果"上下文越长、计算成本按平方增长"这条规律能被打破,那么企业 AI 的使用方式会从"小心翼翼地挑选喂给模型的数据",变成"把所有数据一次性塞进去",RAG 这一整层检索基础设施的必要性也会被重新评估。

文章先讲清楚了问题所在。传统 Transformer 用的是稠密注意力(dense attention),上下文里每个 token 都要和其他所有 token 计算一次关系,所以计算量随 token 数平方增长——token 数翻倍,注意力的计算量变成四倍。文章指出,即使 OpenAI 和 Anthropic 的前沿模型目前上下文上限也只有 100 万 token,而且在接近上限时准确率下降,实际可用的只是其中一部分;Subquadratic 合作过的企业通常只用 10 万到 20 万 token。业内把长上下文下性能退化的现象叫作"context rot",RAG 就是为了绕开它而生的:用另一个模型先挑出最相关的文档片段再喂进去。但文章认为 RAG 的问题在于,你只能按预期的问题去筛选数据,以后问到别的问题时,需要的数据就不在窗口里,必须重新检索。

Subquadratic 的做法是稀疏注意力(sparse attention):让模型把计算资源集中在有意义的 token 关系上,而不是检查所有可能的组合,这样扩大上下文时成本和延迟不会陡增。这里要补充一点精确的背景:稀疏注意力不是新概念,学术界和大厂已经做了很多年(滑动窗口、块稀疏、线性注意力等),难点一直在于"跳过哪些关系"的选择会不会丢掉关键信息,所以真正需要验证的是它在超长上下文下的检索和推理质量,而不仅仅是成本。Savant 的上下文窗口是 400 万 token,公司 5 月拿到 2,900 万美元种子轮时发布的 SubQ 模型其实已经是 1,200 万 token,Whedon 解释从 400 万起步是为了让客户先适应——从"token 精打细算"切换到他所说的"context maxing"需要时间,同时和 20 家设计合作伙伴一起调优。定价是每百万输入 token 0.10 美元、输出 0.50 美元、缓存 0.01 美元,按此计算填满整个 400 万窗口(不算输出)大约 40 美分;模型通过 Subquadratic 自己的平台、AWS SageMaker JumpStart 和 Baseten 提供,还在争取上架 OpenRouter。公司明年还计划推出"无注意力架构",Whedon 的说法是要"拆掉并替换今天 AI 的底层基础设施"。

个人看法:这篇正好可以接上 [style_reference 第五篇](../../style_reference.md) 和今天读到的 [re:Invent 主题演讲点评](2026-12-02-proof-beats-promises-five-takeaways-from-matt-garman-s-aws-re-invent-keynote.md)。第五篇讲的是 Transformer 在长输入下会逐步丢失目标,re:Invent 那篇讲的是 agent 循环中错误会复合累积,而 Subquadratic 的切入点是"agent 跑得越久,上下文越长,越需要能便宜地在海量信息上推理"。目前看解决长上下文问题有三种思路:1. 在标准 Transformer 上做工程优化,比如 [阿里 Qwen4-Max 的注意力训练优化](2026-11-16-alibaba-launches-qwen4-max-with-training-attention-optimizations.md);2. 换架构,用稀疏注意力或者状态空间模型绕开平方复杂度,Subquadratic 属于这一类;3. 在模型外部做记忆和检索,也就是 RAG 和 Mem0、Letta 这类 memory 层。我的判断是,第二种如果真的成立,冲击最大的是第三种——RAG 和向量数据库的一部分价值来自"上下文太贵",上下文一旦变便宜,这部分需求就会被压缩。但我对"稀疏注意力不损失质量"这件事持保留态度:RULER 是一个以检索类任务为主的合成基准,能不能代表真实企业文档上的多跳推理,还需要第三方测评。

投资角度先找瓶颈:agent 落地的瓶颈之一是长任务里的上下文成本和准确率,Subquadratic 想解决的正是这一层。受益的层次会是:第一层是推理算力,这里有一个容易被忽略的反直觉点——单位 token 成本下降,往往不是减少算力需求,而是刺激用户"context maxing",把以前不会喂给模型的数据都喂进去,总 token 消耗反而上升,这对 GPU 和推理基础设施(NVIDIA、以及 Baseten 这类推理平台)仍然是需求放大;第二层是分发渠道,AWS 通过 SageMaker JumpStart 上架第三方模型,和 Bedrock 一样是在做模型市场,模型架构之争谁赢,云平台都抽成;第三层才是 Subquadratic 这类架构创新公司本身,它们的风险在于大厂可以很快把稀疏注意力吸收进自己的模型,技术护城河未必持久。所以这篇利好 AI板块,机制是"长上下文成本下降,扩大 agent 可处理的任务范围和 token 总消耗";对向量数据库和 RAG 中间件来说则是一个潜在的利空信号。

现在还早,Savant 刚刚正式可用,20 家设计伙伴的反馈还没有公开。值得关注的信号是独立第三方在超长上下文多跳推理任务上的测评结果,以及前沿实验室会不会在 2027 年把上下文上限推过 400 万——如果大厂跟进,说明这条路是对的,但也意味着 Subquadratic 的窗口期会很短。
