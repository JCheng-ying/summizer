# AWS launches Nvidia Vera Rubin UltraServers and instances powered by Rubin GPUs
https://www.datacenterdynamics.com/en/news/aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus/

这篇文章表面上是一次常规的新硬件上线公告，但它真正回答的是一个过去一个月市场反复追问的问题：在 Nvidia 治理风波、AI 基础设施股票连续下跌、各家都在推自研芯片的背景下，最大的云厂商到底还在不在加码买 Nvidia GPU？AWS 在 re:Invent 2026 上给出的答案是"在，而且是两条腿同时加码"——一边把 Vera Rubin 全面上架，一边宣布未来两年再部署两百万块 Nvidia GPU，同时又给自研 Trainium4 提前透露了比去年预期更好的性能数字。

文章指出，这次上线的是两种产品。第一是 P7-VeraRubin UltraServer，基于 Vera Rubin NVL72，把 72 块 Rubin GPU 放进同一个 NVLink 域，GPU 算力是上一代 P6e-GB300 UltraServer 的 2.3 倍，显存带宽是 2.4 倍；第二是 P7-Rubin 实例，每台 8 块 Rubin GPU，算力是 P6-B300 实例的 2.6 倍、显存带宽 2 倍。UltraServer 这个概念本身是 AWS 在 2024 年 12 月随 Trainium2 推出的，本质是把多台实例用高速互联绑成一个"逻辑上的大机器"。文章提到，AWS 把单台 UltraServer 定位为服务数万亿参数的 MoE 模型和长上下文推理模型、以及做大模型微调；如果组成 EC2 UltraCluster，每台 UltraServer 可以拿到最高 115.2 Tbps 的 EFAv5 横向扩展网络带宽，用于前沿模型的预训练。两者目前都通过 EC2 Capacity Blocks for ML 提供，UltraServer 只在美东弗吉尼亚，P7-Rubin 只在美西俄勒冈。

这里值得把技术细节拆得更精确一点。一个 NVL72 机柜之所以要强调"单一 NVLink 域"，是因为 MoE 模型推理时不同专家分布在不同 GPU 上，每个 token 都要在 GPU 之间做 all-to-all 通信，而 NVLink 域内的带宽比跨机柜的以太网/EFA 高一个数量级以上。所以 72 卡一个域，决定的是"多大的 MoE 模型可以不出机柜就跑完一次前向传播"；而 115.2 Tbps 的 EFAv5，决定的是多个机柜拼起来训练时的扩展效率。这两层分别对应 scale-up 和 scale-out，和之前 [Nscale brings Nvidia Vera Rubin NVL72 rack online](2026-11-19-nscale-brings-nvidia-vera-rubin-nvl72-rack-online.md) 里讨论的是同一代机柜，只是这次换成了超大规模云厂商来交付。

文章还提到 CEO Matt Garman 在主题演讲中宣布 AWS 承诺未来两年再部署两百万块 Nvidia GPU，但没说是哪一代；同时透露 Trainium4 将在 2027 年下半年开始量产，芯片级性能"高于去年的预测"，相比 Trainium3 有 10 倍 FP4 算力、5 倍显存带宽、2 倍显存容量，能效也提高一倍。更多细节要等到 12 月 3 日的主题演讲。（同一事件 DCD 另发了一篇单独报道两百万 GPU 的快讯，其中 Garman 还提到 AWS 目前"每 14 秒在数据中心装一颗 AI 芯片"，并称客户最常问的是"能不能再多给一点"，这里一并参考，不再单独成文。）

个人看法：把这篇和同一天的 [AWS unveils Trainium3SR](2026-12-01-aws-unveils-trainium3sr-to-bring-faster-inference-and-introduces-advances-across.md)、[Amazon snaps up Decart’s AI optimization tech for $7.5B](2026-11-23-amazon-snaps-up-decart-s-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-tr.md) 放在一起看，AWS 的策略其实很清楚：它不是在"Nvidia 或 Trainium"之间二选一，而是在做三件事。第一是用 Nvidia 守住最前沿、对 CUDA 生态依赖最深的那批客户，因为 Garman 自己也承认客户愿意在 AWS 上用 GPU 的原因是 Nitro 安全隔离、EFA 网络一致性以及"GPU 和其他数据负载在同一个环境"，这本质上是在卖云平台的粘性，而不是卖芯片；第二是用 Trainium 压低自己内部和大客户（比如 Anthropic）的单位算力成本；第三是用 Decart、Trainium3SR 这类软件和推理专用硬件去降低客户从 Nvidia 迁移的摩擦。所以这次两百万 GPU 的承诺，并不说明自研芯片路线失败了，而是说明需求增长快到两条路线都要同时扩。

按"先找瓶颈"的方法看，这篇文章里真正的瓶颈不是 GPU 买不买得到，而是三样东西：第一是 NVLink 域内的 scale-up 互联和机柜级集成（铜缆背板、交换芯片），这决定了 MoE 模型能做多大；第二是机柜功率密度和液冷，NVL72 这一代单柜功率已经是传统机柜的数倍，弗吉尼亚和俄勒冈恰好也是美国电网最紧张的两个数据中心集群；第三是部署速度本身，"每 14 秒装一颗芯片"说明交付节奏已经变成核心竞争力。因此受益的层次会是：第一层仍然是 Nvidia 本身，两百万块的新增承诺对它是在治理风波之后非常实在的需求背书；第二层是 scale-up/scale-out 网络，包括 NVLink 交换相关的供应链、以及给 EFA 提供底层 SerDes 和光模块的 Broadcom、Marvell、Coherent、Lumentum 等；第三层是电源和液冷，Vertiv、Schneider、Eaton 这一类，这是利好能源板块的部分，因为几十万块 Rubin 落地就意味着吉瓦级的新增负荷；第四层是 HBM，Trainium4 的 5 倍显存带宽和 Rubin 的带宽提升最终都要靠 SK Hynix、Samsung、Micron 交付。这篇文章对 AI 板块是明确的利好，对能源板块是间接利好。

不过也要克制一点：文章没有说两百万块是哪一代，也没有给资本开支数字，结合 [Moody’s $1tn in capex for AI buildout in 2027 amid growing debt concerns](2026-12-01-moody-s-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns.md) 里对债务的担忧，市场接下来会更看重这些承诺能否转化成云收入增速。值得跟踪的是 12 月 3 日 Trainium4 的完整参数，以及下个季度 AWS 财报里 AI 相关收入是否跟得上这个部署节奏。
