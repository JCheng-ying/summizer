# AWS launches seventh generation Nitro card
https://www.datacenterdynamics.com/en/news/aws-launches-seventh-generation-nitro-card/

这篇文章表面上是一次常规的网卡和 CPU 实例更新，背后其实是一个在 GPU 叙事里经常被忽略的命题：agent 时代真正被大量消耗的不只是 GPU，还有 CPU 和网络。一个 agent 在完成任务时，模型推理只是其中一步，剩下的工具调用、代码执行、数据检索、编排调度都跑在普通 CPU 上，如果 agent 的数量和调用频率继续指数增长，通用算力和数据中心内部网络也会跟着变成新的消耗大户。

文章指出，Nitro 是 AWS 一套软硬件结合的系统，把虚拟化、网络、存储和安全这些任务从主机 CPU 上卸载出去，自 2018 年以来已经是每一台 EC2 实例的标配。AWS CEO Matt Garman 强调它的一个差异点是 Zero Operator Access，也就是在系统设计上让其他客户和 AWS 员工都无法访问客户数据。新的 Nitro v7 最高支持 1.6Tbps 带宽，是上一代的四倍，同时针对机器学习网络把每秒包处理能力提高 50%、消息速率提高十倍。首个搭载 Nitro v7 的是 Graviton5 的 C9gn 实例，网络最高 600Gbps。

文章里信息量更大的是 Graviton 的需求数据。Garman 称 Graviton 的需求"极端"到 AWS 往数据中心部署的 Graviton 产能比其他所有 CPU 加起来还多，使用客户超过 18 万家，EC2 前 1000 大客户里超过 98% 在用。其中点名的客户是 Meta，Garman 说 Meta 用"数百亿个 Graviton 核"来支撑其 agent Muse 背后的 agentic 工作流。另外 AWS 预览了 X9gdz 实例，用高主频版本的 Graviton5，最高 96 vCPU、1.5TiB 内存，主要面向 EDA 芯片设计等高单核性能负载。Garman 说这个实例最初是给 AWS 自己的芯片团队做的，同时 Marvell、Arm、Nvidia、NXP 等公司也在 AWS 上做 EDA 设计，于是和 EDA 软件伙伴联合设计了这个实例。

个人看法：这篇要和今天另外两篇 AWS 文章串起来看，[AWS unveils Trainium3SR](2026-12-01-aws-unveils-trainium3sr-to-bring-faster-inference-and-introduces-advances-across.md) 讲的是推理加速器怎么按 prefill/decode 拆分，[AWS launches Nvidia Vera Rubin UltraServers](2026-12-01-aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus.md) 讲的是 GPU 采购，而这篇补上的是第三块拼图：CPU 和网络。先找瓶颈的话，agent 工作流的瓶颈并不全在模型本身，Meta 用数百亿 Graviton 核跑 Muse 这个数字（AWS 自述，未经独立验证）说明 agent 的"手脚"部分，也就是调用工具、处理数据、协调多个步骤，本身就是一个巨大的 CPU 负载；而多 agent 之间频繁的小消息通信，正好对应 Nitro v7 着重提升的包处理速率和消息速率。所以受益的层次会是：第一层是 Arm 架构的服务器 CPU 生态，Graviton 本身是 AWS 内部消化，但它基于 Arm 架构授权，Arm Holdings 在数据中心的版税收入会随之放大；第二层是数据中心内部网络和 DPU/智能网卡，Nitro 是自研的，但同类需求会外溢到 Nvidia 的 BlueField、Marvell、Broadcom 这些为其他云厂商和企业提供网卡与交换芯片的公司；第三层是 EDA，X9gdz 专门为芯片设计而做，说明各家自研芯片的热潮正在把 Synopsys、Cadence 这一层的算力需求推上来，这一层原文没有点名具体 EDA 软件公司，是我按产业链补全的。

对 AI 板块来说，这篇的意义是把"AI 基础设施 = GPU"这个默认判断再拆细一层：agent 越多，CPU 和网络占数据中心的比重可能反而回升，这对 x86 阵营的 Intel、AMD 是一个需要观察的变量，因为增量在这里明显流向了 Arm 自研芯片。之前 [Amazon and Meta reportedly in talks to lift blockade on AI agent Muse](2026-11-25-amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse.md) 里两家还在为 Muse 访问亚马逊购物的问题谈判，而这篇显示 Meta 同时是 AWS 的大客户，两家关系比表面上的对立更复杂。现在这些数字都来自 AWS 主题演讲，还早，值得跟踪的是 Arm 下一季财报里数据中心版税的增速，以及其他云厂商是否也开始强调 agent 带来的 CPU 需求。
