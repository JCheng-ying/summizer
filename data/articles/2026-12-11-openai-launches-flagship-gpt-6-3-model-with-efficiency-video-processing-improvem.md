# OpenAI launches flagship GPT-6.3 model with efficiency, video processing improvements
https://siliconangle.com/2026/12/11/openai-launches-flagship-gpt-6-3-model-with-efficiency-video-processing-improvements/

这篇文章背后的命题是:前沿模型的竞争正在从"谁的分数最高"变成"谁能用十分之一的钱跑出差不多的分数,并且能连续干一整天活"。如果这个方向成立,模型公司的定价权会被持续压缩,而真正的增量会落在推理用量本身——便宜加上长时运行,意味着每个用户消耗的 token 总量不降反升。

文章指出,OpenAI 今天开始推送新的旗舰模型 GPT-6.3 Astra,并拿它和 Anthropic 的 Fable 5.2 在九项基准上做了对比,覆盖编程、数据科学和法律工作,OpenAI 称其中七项得分更高、单任务成本显著更低。最醒目的是编程:在 Terminal-Bench 4.1 上 GPT-6.3 Astra 完成 67.3% 的题目,平均每题成本 4.4 美元,Fable 5.2 是 65.8%、每题消耗 50 美元的 token。需要先说明,这些都是 OpenAI 自己发布的对比数据,未经独立验证。上一代的经验很直接:[GPT-6.2 Astra 发布](2026-11-17-openai-rolls-out-gpt-6-2-astra-for-professional-work-and-gpt-6-2-sol-for-everyda.md)时 OpenAI 自测"比 Fable 高、成本 5%",到了 [The Batch 的回顾](2026-12-04-astra-returns-after-safety-concerns-openai-releases-gpt-6-2-astra.md)里,独立评测变成"略低于 Fable、成本 15%",方向还在但幅度缩水。这次的 4.4 对 50 美元大约是 9%,幅度同样要等第三方数据。

文章把性能提升归结为三点。第一是指令理解更准,能更贴合项目特定的规则,这在编程之外的场景同样适用。第二是硬件工程和多步任务,文章举例芯片工程师可以让模型在仿真里测试电路板设计,再根据结果自行改进(原文这一句写成了"GPT-5.3",从上下文看应是 GPT-6.3 的笔误)。这和此前 [OpenAI 称其模型已在芯片设计上带来改进](2026-11-19-openai-claims-its-models-have-delivered-chip-design-improvements-across-both-in-.md) 是同一条线:模型开始反过来参与造模型所需的硬件。第三是视频,文章指出上一代旗舰处理视频时要先调用工具转写成文字,GPT-6.3 Astra 则直接分析音轨,因此能捕捉语调变化、背景噪声这些转写丢掉的信息,还会用声音辅助理解画面里的运动。OpenAI 研究人员举的例子是:给模型一段只有发球方身后单一机位的 AI 生成网球视频,模型靠听每一次击球声、看球员和球的运动,重建出球在三维空间里的轨迹。为了省成本,模型会先压缩上传的视频再分析,遇到需要细看的片段再回放未压缩版本——这本质上是一种按需分配注意力的做法,和推理模型"先粗看、再在难点上多花 token"是同一种思路。

商业层面,文章提到 ChatGPT 的 Plus、Pro 和 Business 用户使用上限提高到三倍,API 响应速度快 25%;API 和 Codex 新增"persistent mode",让模型可以在一个复杂项目上连续工作超过一天,OpenAI 说这适合修隐蔽的软件 bug 和解数学题。API 定价是每百万输入 token 8 美元、输出 40 美元,缓存 token 每百万 0.4 美元。

个人看法:我觉得这篇真正的信息不在跑分,而在"三倍用量上限 + 持续运行一天以上"这两个产品决定。目前来看模型公司降本有三种用法:1.直接降价抢客户,这对利润率最不友好;2.价格不动、把省下来的成本变成更高的用量额度,也就是这次的三倍上限;3.把省下来的成本投进更长的任务,也就是 persistent mode。OpenAI 这次是 2 和 3 一起做,说明它判断的瓶颈不是"客户嫌贵",而是"客户还没把足够长、足够值钱的任务交给模型"。这和 [token 账单吓退企业](2026-11-17-token-sticker-shock-pushes-enterprises-from-frontier-labs-toward-open-weight-ai-.md) 那篇是同一个问题的两面:企业每人每月一两万美元的 token 支出让它们想转向开源权重模型自建,前沿实验室的回应就是把单任务成本打到对手的零头,把客户留在 API 上。

先找瓶颈,再找解决瓶颈的那一层。对 AI板块 来说,模型能力已经不是主要约束,约束是单位任务成本和企业敢不敢把长任务交出去。成本这一侧 OpenAI 在解决,但单价下降叠加三倍额度和一天以上的连续运行,总推理量只会更大,所以受益的层次是:第一层仍然是推理算力,包括 NVIDIA、AMD 的 GPU 和 OpenAI 自己在推进的芯片与算力合同,以及承接这些负载的云和 neocloud;第二层是能源板块,长时运行的 agent 是全天候负载,[ChatGPT 单次查询耗电](2026-12-10-openai-average-chatgpt-query-consumes-2-9-watt-hours-of-electricity-and-0-91-mil.md) 那篇给的是单次问答的能耗,一个连续跑一天的编程任务消耗的电量不是一个量级,数据中心电力和电网侧会继续承压;第三层是 agent 的监控和安全工具,任务越长,中途偏离目标的风险越大,企业越需要一套审计和叫停机制;第四层才是模型公司本身,价格战之下谁能赚到钱还不清楚,Anthropic 上市后股价的波动已经在反映这种担忧。

视频部分我原本想挂到机器人板块——从单机位视频加声音重建三维轨迹,听起来像是世界模型的能力——但文章只给了一个 AI 生成视频的演示,没有任何和机器人或物理世界任务相关的数据,现在下这个判断太早。值得关注的是,Artificial Analysis、Vals AI 这类第三方评测出来后,"约 9% 成本"能不能站得住,以及 persistent mode 上线后,OpenAI 的收入能不能摆脱上一代"新模型发布两个月收入基本没涨"的局面。
