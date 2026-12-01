# Nvidia partners with big chip co. Cerebras to boost agentic AI inference
https://www.datacenterdynamics.com/en/news/nvidia-partners-with-cerebras-to-boost-agentic-ai-inference/

这条合作新闻背后的命题是:推理不再是"一块芯片干完所有事",而是被拆成两个物理特性完全不同的阶段,分别交给最适合的硬件。如果这种"分离式推理"成为主流部署方式,AI 芯片的竞争就不再是 GPU 和替代芯片之间的零和替换,而是谁能占住推理流水线里的哪一段,以及谁来掌握把两段拼起来的那一层。

文章指出,Nvidia 宣布与 Cerebras 达成多年合作:用 Nvidia 的 GB300 NVL72 系统负责 prompt 处理(prefill),用 Cerebras 的 CS-3 系统负责 token 生成(decode),中间由 Nvidia 的 Dynamo 推理软件协调。Nvidia 的说法是,这种分离部署能以"每兆瓦更高的吞吐"提供极快的推理 token,让 AI agent 响应更快、更快完成多步任务。技术上要理解为什么这样拆:第一,prefill 阶段一次性并行处理整段输入,是典型的计算密集型任务,GPU 的大规模矩阵算力正好发挥作用;第二,decode 阶段每次只生成一个 token,每一步都要把模型权重和 KV cache 重新读一遍,瓶颈在内存带宽而不是算力,而 Cerebras 晶圆级芯片把大量 SRAM 放在片上,正是为这种带宽受限的负载设计的;第三,两段之间要传递 prefill 产生的 KV cache,所以网络能否高速完成 KV 传输,决定了这种拆分能不能成立。

文章提出,Cerebras 的参考设计允许数据中心运营商把 Nvidia GPU 和 Cerebras 系统部署在同一个互联集群里,网络架构支持两者之间的高性能 KV 传输,运营商还可以根据需求变化,把 GPU 在"给联合方案做 prefill"和其他工作负载之间灵活调配。初始方案预计今年通过 Cerebras Cloud 提供,客户自有数据中心里的部署已经开始;Cerebras 2027 年路线图会把参考设计扩展到 Nvidia Vera Rubin NVL72 以及 Cerebras CS-4、CS-5。Cerebras CTO Sean Lie 的解释是,推理模型生成更多 token,agent 在步骤之间携带更多上下文,每一代模型都在改变推理的形态;Nvidia 的 Ian Buck 则把它定位为长上下文、极低延迟的推理,用来扩大 agentic 服务的机会。需要说明的是,文中关于速度和每兆瓦吞吐的说法都是两家公司自己的表述,没有给出具体基准数字。

个人看法:先找瓶颈。agent 时代推理的瓶颈很具体:一个 agent 完成任务要连续跑很多步,每一步都是一次 decode 密集的生成,而且上下文越拖越长,所以真正卡住体验的是 decode 阶段的内存带宽和单 token 延迟,不是 prefill 的算力。这和之前写的 [d-Matrix 用堆叠 DRAM 解决推理内存带宽](2026-11-19-d-matrix-bets-stacked-dram-can-solve-inference-s-memory-bandwidth-problem.md) 是同一个瓶颈——那篇里 d-Matrix 也是通过 NVLink Fusion 接进 Nvidia 的 AI 工厂、负责解码阶段。两件事放在一起看,Nvidia 的策略已经很清楚:不去和每家替代芯片硬拼 decode,而是承认它们在某一段更强,然后用 Dynamo、互连和机架生态把它们收编成"Nvidia 系统的一部分"。这和当时财报复盘里"护城河是系统不是芯片"的判断一致。

所以对 AI板块,受益的层次会是:第一层是 decode 段的专用硬件,Cerebras 是最直接的一家,它此前的问题是 [积压订单高度集中在 OpenAI、新客户单子偏小](2026-11-12-surging-ai-chip-revenue-and-microsoft-deal-boost-cerebras-systems-stock-by-17.md),而接入 Nvidia 参考设计意味着它可以作为现有 GPU 集群的"加速插件"卖进去,不必说服客户整体替换,销售阻力明显变小;第二层仍然是 Nvidia 本身,prefill 继续用 GB300/Vera Rubin,而且 Dynamo 作为编排层把调度权留在自己手里,替代芯片越多,编排层的价值越高;第三层是集群内部的高速互连和网络,KV cache 在两种异构系统之间搬运,对交换芯片、光模块的带宽和延迟要求只会更高,Broadcom、Marvell、Arista 这类网络公司是确定性较高的一层,这和 [Arista 瞄准分布式推理网络](2026-11-17-arista-takes-aim-at-the-next-ai-network-battleground-distributed-inference.md) 讲的是同一件事;第四层是内存,decode 对带宽的渴求不管落在 SRAM 还是 HBM 上,都在推高存储与先进封装的需求。能源板块也能挂上,但机制要说清楚:"每兆瓦吞吐"成为两家公司主打的指标,说明推理的约束已经从芯片数量转向电力,数据中心拿到的每一兆瓦能产出多少 token 正在成为定价核心,这对电力设备和数据中心电源效率方案是间接支撑,影响比 AI板块本身要弱。

需要克制的是,这里没有任何性能数字,"每兆瓦更高吞吐"到底高多少、KV 传输带来多少额外延迟都还未知;另外 Nvidia 同时在和多家推理芯片公司走类似的路,Cerebras 拿到的未必是独占位置。值得跟踪的是 Cerebras Cloud 上这个联合方案的实际上线时间和定价,以及 2027 年 Vera Rubin + CS-4/CS-5 的组合有没有出现大型云厂商的公开订单。
