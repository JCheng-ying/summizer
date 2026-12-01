# Nvidia previews new Nemotron reasoning, decision models
https://siliconangle.com/2026/12/01/nvidia-previews-new-nemotron-reasoning-decision-models/

这条新闻表面上是 Nvidia 又发布了几个开源模型,但它背后的命题是:当 agent 开始执行长时间的知识工作,推理成本的瓶颈会从"模型够不够聪明"转向"一张卡能同时服务多少个用户、上下文变长以后还能不能跑得快"。Nvidia 这次给新一代模型定的两个设计目标恰好就是这两条,说明卖 GPU 的公司开始用模型架构来直接优化每张卡的经济性。

文章指出,Nvidia 在华盛顿的 GTC DC 活动上预告了新的旗舰开源模型家族 Nemotron 4,第一个模型 Nemotron 4 Super 计划明年初发布,面向执行长时间知识工作任务的 agent。Nvidia 在博客中称它在代码、数学和多语言基准上"吞吐量最高提升 5 倍",但没有给出参照对象,文章推测是相对上一代 Nemotron 3 Super。之后还会有两个型号:Ultra 处理更复杂的任务,Lightning 用一部分输出质量换取更高的硬件效率,两者都没有发布日期。文章提到,三个 Nemotron 4 模型都基于新架构,设计目标有两个:第一是提高每张显卡能支持的用户数;第二是让 agent 在上下文变长时依然保持速度。文章据此推测 Nemotron 4 基于 Mamba 架构——上一代 Nemotron 3 已经采用了它——Mamba 通过减少处理长上下文时所需的内存来提升效率。这里需要说明,"基于 Mamba"是 SiliconANGLE 的推断,不是 Nvidia 的官方说法。

第二个新成员是 Nemotron 3.5 Decision,一个"决策模型",也就是用低成本自动化少量特定任务的神经网络,比如按类别整理文件、检查数据是否满足用户指定的条件、从一组选项中做选择(例如为应用挑选存储记录的数据库)。文章特别指出,它支持一个多数竞品不提供的功能:收到不属于自己处理范围的请求时,会把请求转给更通用的模型或者人类。Nemotron 3.5 Decision 计划 12 月中旬发布。此外 Nvidia 还发布了两样东西:一是 CodonFM 5B,一个用于研究 RNA 分子的 50 亿参数模型,比上一代大五倍,Nvidia 称它能捕捉小模型遗漏的遗传信息、发现隐藏的癌症驱动因素,也可用于免疫疗法研发;二是 Kumo Transaction,一个同样开源的开发者工具包,用来训练处理结构化数据的定制模型,比如预测客户需求。CodonFM 5B 和 Kumo Transaction 今天已可用。

个人看法:这几个发布放在一起,其实能看出 Nvidia 对 agent 推理成本的一套分层思路。第一层是 Nemotron 4 Super/Ultra 这类"主力"推理模型,解决长上下文下的吞吐;第二层是 Lightning 这种用质量换效率的轻量版本;第三层是 Decision 这种只做窄任务、不懂就转交的小模型。第三层最有意思——"不懂就转给大模型或人"本质上是一个路由器,它把大量简单判断从昂贵的大模型上卸下来,只把真正复杂的请求往上送。这和 [style_reference 第五篇](../../style_reference.md) 里讲的 Planner、Scheduler、Supervisor 这些"在 Transformer 外面加管理层"的思路是同一个方向:agent 系统越复杂,越需要一个便宜的调度层决定每个请求该由谁来处理。

和之前几篇连起来看,[Nvidia 在黄仁勋离职后重申开源战略不变](2026-11-17-nvidia-says-its-open-source-ai-strategy-remains-intact-after-jensen-huang-s-exit.md) 那篇里,Kress 说 Nemotron 是 OpenRouter 上使用最广的美国开放模型;这次 Nemotron 4 按时预告,说明这条线确实没有因为管理层动荡而中断。另外,和今天 [GTC DC 上 Nvidia 瞄准芯片以外的 AI 瓶颈](2026-12-01-at-gtc-dc-nvidia-takes-aim-at-ai-s-bottlenecks-beyond-the-chip.md) 一样,这次发布的逻辑也是"移除约束":那篇移除的是时间、电力、劳动力和信任,这篇移除的是长上下文推理的内存开销。

投资角度先找瓶颈。agent 做长任务时,真正卡住的是 KV cache 随上下文线性增长带来的显存占用——上下文越长,一张卡能同时服务的会话越少,单位 token 成本就越高。谁在解决这个瓶颈,谁才是受益的那一层:第一层仍然是 Nvidia 自己,开源模型对它来说不是收入来源,而是需求放大器,每张卡能服务的用户数提高,意味着 agent 应用的单位经济性改善、部署规模扩大,最终仍然落回 GPU 采购,这是 AI板块里最确定的一层;第二层是内存和存储,如果 Mamba 一类架构真的降低了长上下文的显存需求,短期看似乎利空 HBM,但更可能的结果是同样的显存跑更长的任务、催生更多 agent 负载,对 SK Hynix、Micron 这类 HBM 供应商的影响需要看实际部署,不能简单下结论;第三层是推理服务和模型路由平台,Decision 模型的"转交"机制会让多模型路由成为 agent 架构的默认配置,OpenRouter 这类聚合层和 Together AI、Fireworks 这类开放模型推理云会受益。至于 CodonFM 5B,它是 Nvidia 在 AI for Science 上的又一步,和 [style_reference 第四篇](../../style_reference.md) 的判断一致——即使企业端 AI 落地还慢,科研对算力的需求依然在扩张,但这对 AI板块的直接影响有限,更多是长期叙事。

需要注意的是,"吞吐量最高提升 5 倍"没有参照基准,属于厂商自述,明年初 Nemotron 4 Super 真正发布后,第三方在长上下文场景下的实测吞吐和质量才是关键。现在还只是预告,值得跟踪的信号是 Decision 模型 12 月中旬发布后,有没有 agent 框架把它作为默认的路由层集成进去。
