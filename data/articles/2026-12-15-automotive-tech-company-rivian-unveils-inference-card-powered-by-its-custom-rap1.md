# Automotive tech company Rivian unveils inference card powered by its custom RAP1 chip
https://www.datacenterdynamics.com/en/news/automotive-tech-company-rivian-unveils-inference-card-powered-by-its-custom-rap1-chip/

这条新闻背后的命题是:当一家车企把同一颗自研芯片同时放进车里和机房里,它其实是在把"车端推理"和"数据中心仿真"合成一套闭环。如果这条路走通,自动驾驶公司的核心资产就不再只是模型,而是"车队数据 → 仿真回放 → 模型迭代"这条流水线本身,而车端芯片也会顺势变成数据中心里的一种专用推理硬件。

文章指出,Rivian 的自研 RAP1(Rivian Autonomy Processor)芯片已经进入量产,更大范围的客户交付安排在 2027 年。在上周的 Autonomy and AI Day 2026 上,Rivian 还发布了由 RAP1 驱动的 STAR(Simulated Testing with Augmented Replay)推理卡,定位是车队采集的数据和公司内部仿真基础设施之间的接口。RAP1 早在 2025 年的同名活动上就已亮相,当时 Rivian 称它代表"轮子上的数据中心"理念的成熟。硬件参数方面,文章提到它采用 TSMC 5nm 工艺和 Armv9 架构,集成 14 个 Cortex-A720AE(汽车增强版)CPU 核心,在新的 Autonomy Compute Module 3 里以双 RAP1 配置可以提供 1,600 sparse INT8 TOPS;Rivian 称其性能是第二代计算硬件的 4 倍,预留了 75% 的余量给新功能,每瓦性能比此前基于 Nvidia 的 Gen 2 系统高约 2.5 倍。这些数字都来自公司自己的声明,没有第三方测试。

真正值得拆开看的是 Rivian 那句话:车上和机架上都用 RAP1,就形成了 1:1 的测试与验证环境,用来处理 edge case。这个设计解决的是自动驾驶仿真里一个具体的问题:第一,仿真里跑的模型如果和车上部署的模型运行在不同硬件上,量化精度、算子实现、延迟都会有差异,仿真结果和实车表现之间就会有一道"硬件鸿沟";第二,车队回传的长尾场景需要被"增强回放",也就是在真实录像基础上改变条件反复测试,这本身是大规模推理负载;第三,用同一颗芯片做这件事,等于把仿真集群变成了一支"虚拟车队",新模型在机房里跑过的结果可以直接代表车上的行为。这和 Tesla 用自研 FSD 芯片做车端、再用训练集群做数据闭环的思路同源,但 Rivian 更进一步把车端芯片本身搬进了机架。

个人看法:先找瓶颈。自动驾驶今天卡住的不是平均场景的能力,而是长尾 edge case 的验证成本——每一次模型更新都要在海量回放场景里证明"没有变差",而这个验证必须在与车端一致的硬件上做才可信。Rivian 的答案是让"解决验证瓶颈的那一层"由自己的芯片承担,这对 edge AI 板块是一个明确的信号:车规级推理芯片的价值正在从"车里那一颗"扩展到"车里那一颗加机房里的一排"。受益的层次会是:第一层是晶圆代工和 IP 授权,TSMC 的 5nm 产能和 Arm 的 Armv9/汽车增强核心是任何自研车规芯片绕不开的底座,自研芯片越多,Arm 的授权和版税基数越大;第二层是车端 edge AI 芯片本身,包括自研路线的 Tesla、Rivian,以及给其他车企供货的 Nvidia DRIVE、Qualcomm Snapdragon Ride、Mobileye 和中国的地平线,但要注意 Rivian 的案例对 Nvidia 车端业务是一个反向信号——文章明确说 RAP1 替代的就是此前基于 Nvidia 的 Gen 2 系统;第三层是仿真与数据闭环基础设施,即使推理卡用的是自研芯片,数据存储、网络和训练集群仍然要靠 GPU 和数据中心厂商,这一层对 AI 板块的确定性不受影响。

和之前写过的 [ASIC Ambition](2026-11-13-asic-ambition.md) 放在一起看,两篇讲的是同一股趋势的不同侧面:越来越多拥有稳定、大规模推理负载的公司开始用自研芯片替换通用 GPU,在 Google、OpenAI 这些 AI 公司那里是 TPU 和定制推理处理器,在车企这里是车规推理芯片"上架"。现在还早,STAR 推理卡只是 Rivian 内部仿真用,没有对外销售的迹象,1,600 TOPS 和 2.5 倍能效也有待实车验证。值得跟踪的是 2027 年 RAP1 大规模上车之后,Rivian 的辅助驾驶迭代速度有没有明显加快,以及是否会有其他车企效仿"车端芯片进机房"这种做法。
