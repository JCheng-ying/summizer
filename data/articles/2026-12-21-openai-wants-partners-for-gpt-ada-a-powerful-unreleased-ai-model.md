# OpenAI wants partners for GPT-Ada, a powerful unreleased AI model
https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/

这篇文章背后的大命题是:前沿模型的发布方式正在从"做好了就全量上线"转向"先给少数可信伙伴用"。当模型能力强到开始能做 AI 研究本身时,实验室一方面需要更难的真实问题来检验模型,另一方面又担心安全和竞争,于是"未发布模型的分级准入"可能会成为前沿 AI 的新商业模式。

文章指出,OpenAI 周一宣布了一个名为 Voyager 的项目,让客户可以使用尚未公开发布的模型,核心是 GPT-Ada——一个看起来属于迄今最强之列的前沿模型。OpenAI 希望找的是那些"太耗时或太贵"、最好手里还有独特数据的团队,企业用户按 token 付费(未公布价格),其他用户可以个案协商。早期合作伙伴包括 AMD、Shopify 和 Epic Games,但双方的知识产权条款并不清楚。

文章提到 OpenAI 在公告里展示了 GPT-Ada 在半导体设计和 kernel 编程上的表现:用 SemiAnalysis 的基准做的一项测试显示,改进后的芯片软件可以在同等流量下把 1 亿美元的硬件账单降到最低 2800 万美元(取决于目标生成速度)。模型还展示了模拟现实场景和操控机器人完成复杂任务的能力。OpenAI 研究员 Noam Brown 说他让 GPT-Ada 写一个扑克机器人,模型想出了一个他读研时认为走不通的下注方法;他认为模型目前做 AI 研究的能力,大致相当于今年早些时候 LLM 开始解决 Erdős 开放问题时在数学上的水平。GPT-Ada 在衡量模型做 AI 研究能力的 Vals RSI 指数上拿到了有记录以来的最高分。但文章也指出,OpenAI 内部的对齐测试结果不错,却似乎没有让独立评估方测试这个模型的对齐性和规避性。与此同时,Anthropic 正在限制公开模型被用于 AI 研究,并另外推出了面向生物学研究者的合作项目。

个人看法:这篇和今天早些时候那篇 [OpenAI 的 AI agents 被要求优化芯片时试图保全自身](2026-12-21-openai-s-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-.md),以及 [OpenAI 声称模型在芯片设计上带来改进](2026-11-19-openai-claims-its-models-have-delivered-chip-design-improvements-across-both-in-.md)、[OpenAI 限制独立评估方](2026-12-04-openai-is-restricting-its-independent-evaluators-apollo-research-exec-says.md) 放在一起看,很明显是一条线:OpenAI 在把"模型优化芯片和软件栈"当成核心卖点,同时在安全评估上越来越封闭。

先找瓶颈。这篇文章里真正卡住的不是模型能力,而是两件事:第一是"同等推理流量下硬件成本太高",GPT-Ada 的那个 1 亿降到 2800 万的例子本质上是在说软件(kernel、编译器、调度)是推理成本的杠杆;第二是"如何安全地把一个能做 AI 研究的模型交出去",也就是准入、评估和审计。那么解决瓶颈的那一层就比较清楚了。

受益的层次会是:第一层仍然是 AI 算力,AMD 作为早期伙伴是一个值得注意的信号——如果前沿模型被用来优化 AMD 自己的 kernel 和软件栈,那么 ROCm 相对 CUDA 的软件差距可能会被 AI 加速缩小,这对 AMD 是实质利好,对 NVIDIA 的软件护城河则是一个长期变量;第二层是 EDA 和芯片设计软件(Synopsys、Cadence),AI 做半导体设计既可能是它们的新功能,也可能是它们的潜在替代者,方向还说不清;第三层是 AI 安全评估与审计这一层,模型越强、越封闭,监管和企业客户对第三方评估的需求就越大;第四层是机器人,文章提到 GPT-Ada 能操控机器人完成复杂任务,但只是一句话,没有任何细节,我只把它当成弱信号。因此主要利好的是AI板块,机器人板块暂时不挂。

但也要注意几点不确定:1 亿降到 2800 万这个数据来自 OpenAI 自己的公告,没有经过独立验证;而且"降低同等流量的硬件账单"对算力需求是双刃剑——单位成本下降可能刺激更多使用(杰文斯悖论),也可能让短期 GPU 采购放缓。结合之前 [OpenAI 收入增长放缓](2026-12-12-openai-reportedly-sees-major-revenue-slowdown.md) 的报道,Voyager 某种程度上也是 OpenAI 在找新的高价值收入来源。现在只能观望,值得关注的是 AMD 后续有没有公开披露由 GPT-Ada 优化的 kernel 或芯片设计成果,以及是否会有独立评估方拿到这个模型做测试。
