# Astra Returns After Safety Concerns: OpenAI Releases GPT-6.2 Astra
https://www.deeplearning.ai/the-batch/astra-returns-after-safety-concerns/

这篇是 The Batch 对 GPT-6.2 Astra 的回顾,发布本身在 [OpenAI rolls out GPT-6.2 Astra for professional work and GPT-6.2 Sol for everyday work](2026-11-17-openai-rolls-out-gpt-6-2-astra-for-professional-work-and-gpt-6-2-sol-for-everyda.md) 里已经写过,这里只补充新信息。它背后更大的命题是:前沿模型的竞争开始分成两条路线——一条是"能力最强",一条是"能力接近但便宜得多",而两家头部公司对"会加速 AI 自身研发的模型要不要开放"给出了相反的答案。

那篇文章结尾说值得跟踪的是独立评测能不能复现 OpenAI 的自测结果,这篇正好给了第一批独立数据。文章指出,在 Artificial Analysis 的 Intelligence Index v5.0.1 上 GPT-6.2 Astra 排第二(62 分),和第一名 Anthropic 的 Claude Fable 5.2 相差 3 分以内,但每个任务的成本只有后者的 15%;在 Vals AI 的科学研究测试 Vals Science Index 上排第一(68.44%);而 Fable 5.2 在 Vals AI 的商业工作测试和 ARC-AGI-3(模型只能沿用自己笔记的设置)上领先。GPT-6.2 Sol 在 Intelligence Index 上排第六(57 分)。也就是说,OpenAI 自测里"比 Fable 高 5.5 分、成本 5%"的说法在独立评测里变成了"略低于 Fable、成本 15%"——结论方向还在,但幅度明显缩水。

文章花了更多篇幅讲安全设计。第一,网络安全方面用两级过滤:分类器(包括读取模型生成时内部激活的分类器)先标记风险内容,再由一个专门做安全推理的模型判断高风险回复,被标记的行为会经自动或人工复核,后果从警告到降级能力到封号。第二,大规模自动挖漏洞和把漏洞串成多步攻击的用法,只对通过 Daybreak Red 这一更严格认证层级的机构开放。第三,对 AI 自我改进能力,OpenAI 在内部用容器、虚拟机和网络管控隔离 agent,监控所有员工对 Codex 的使用,强化学习训练用缓存网页而不是实时联网,并追踪研究基础设施上的所有负载以便快速叫停;客户侧也有一个版本的监控。第四,为防蒸馏,推理过程不公开,并用分类器筛查试图提取推理的输入输出。文章还提到,Anthropic 的做法是把 Fable 5.2 在优化芯片 kernel 和改进模型架构上的能力训练到大约 Claude Opus 5.5 的水平,也就是"主动压住";OpenAI 则承认 GPT-6.2 Astra 达到自我改进的 High 阈值,但照样开放,靠监控兜底。所以用前沿闭源模型优化 GPU 代码的开发者,实际上在"有能力但被监控"和"被刻意压住"之间二选一。

个人看法:我觉得这篇最有价值的是把"安全策略"变成了一个产品差异化维度。目前来看有三种处理高危能力的方式:1.能力压制,像 Anthropic 对 Fable 5.2 那样在训练阶段就把某些能力限制住;2.分级开放,像 Daybreak Red 这样按客户身份解锁;3.全量开放加监控,OpenAI 对自我改进能力的做法。第二和第三种意味着模型公司要建一整套"使用监控"基础设施,这和 [OpenAI is restricting its independent evaluators, Apollo Research exec says](2026-12-04-openai-is-restricting-its-independent-evaluators-apollo-research-exec-says.md) 里外部评估者被限制访问是同一个问题的两面:OpenAI 越依赖"我们自己在监控",外界就越要求能独立检查这套监控。

先找瓶颈。这一轮对 AI板块 真正的约束不是模型能力,而是单位成本和收入转化——同一天 [Nvidia, OpenAI earnings revelations send tech stocks lower](2026-12-04-nvidia-openai-earnings-revelations-send-tech-stocks-lower.md) 报道 OpenAI 年化收入在新模型发布后两个月基本没涨。成本降到对手 15% 但收入没跳,说明"便宜"本身不足以拉动付费,企业更在意的是能不能放心交给它长任务。所以受益的层次是:第一层仍然是推理算力,单价下降并不减少总 token 消耗;第二层是 agent 安全和监控工具,模型公司自己在做的激活分类器、行为审计,企业侧也需要一套对应的东西,今天 [F5 收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 就是这一层的例子;第三层才是模型公司本身,价格战对它们的利润率并不友好。现在还只有一家独立机构的数据,值得关注的是更多评测(尤其是长周期 agent 任务)出来之后,"15% 成本"能不能真正转化成企业用量的增长。
