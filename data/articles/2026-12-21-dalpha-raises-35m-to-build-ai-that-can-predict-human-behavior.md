# Dalpha raises $35M to build AI that can predict human behavior
https://siliconangle.com/2026/12/21/dalpha-raises-35m-to-build-ai-that-can-predict-human-behavior/

这篇文章背后的命题是:"world model"这个词正在从物理世界延伸到社会世界。机器人和自动驾驶领域的世界模型是让 AI 预测物体和环境会怎样变化,而这家公司想做的是预测人会怎样反应。如果这条路走得通,企业决策里最依赖经验和问卷的那一部分——定价、新品需求、市场反应——会变成一个可以反复模拟的推理问题,和用仿真代替真实试错的逻辑是同一个范式。

文章指出,总部在首尔的 Dalpha 完成 3500 万美元 A 轮融资,投资方包括游戏公司 Krafton、K2 Investment Partners、Legend Capital、NAU IB Capital、Pinot Partners、Mirae Asset Venture Investment、DSC Investment 和 Sazze Partners。Dalpha 开发的是所谓"社会世界模型",用来预测人的决策,例如消费者对涨价会怎样反应、对新产品的需求如何。文章的类比是,大语言模型从海量数据里学会预测下一个词,而 Dalpha 的模型希望从真实世界的行为数据里学会预测人在不同情境下的反应。文章提到,Dalpha 成立以来已经服务了 300 多家企业客户,以大中型企业为主,并与韩国科学技术院(KAIST)的 Hyunwoo Kim 和 Kijung Shin 两位教授的实验室开展研究合作,方向是模型架构、训练方法和评估基准。文章还把它放在一个更大的融资潮里:美国的 Simile 为个人构建"数字孪生"做预测,7 月以 20 亿美元估值完成 2 亿美元 B 轮;Aaru 2025 年 12 月的 A 轮据报道估值 10 亿美元。需要说明的是,这篇报道基本是融资新闻稿口径,300 多家客户、模型效果等都没有独立数据支撑。

把"预测人类行为"拆开看,它其实依赖三样东西:第一是行为数据,也就是真实的购买、点击、选择记录,这决定了模型能学到什么;第二是模拟方法,用模型生成大量虚拟个体或群体去推演不同决策下的反应,这和 Isaac Sim、数字孪生在机器人领域的角色类似;第三是验证,模拟结果和真实市场结果之间的偏差有多大,这一步最难,因为人类行为的分布会随着环境本身变化,而且预测一旦被用来决策,本身就会改变结果。

个人看法:这类公司真正的瓶颈我认为不在模型架构,而在第一和第三层——谁拥有足够独特、足够干净的行为数据,以及谁能证明模拟结果在真实决策里持续有效。从这个角度看,Krafton 出现在投资方里挺有意思,游戏公司天然拥有大量玩家决策数据,而且之前我写过 [Krafton-backed Ludo Robotics releases robot intelligence model](2026-11-01-krafton-backed-ludo-robotics-releases-robot-intelligence-model-designed-around-h.md),Krafton 似乎在系统性地布局各种"世界模型"方向,从物理到社会都有。投资角度上,这笔融资对 AI 板块是一个小的增量信号:受益的层次第一层仍是算力和云(大规模群体模拟是推理密集型负载),第二层是拥有行为数据的平台方和数据服务商,第三层才是 Dalpha、Simile、Aaru 这类建模公司本身,而它们之间很可能会在"谁的预测更准"上快速分化。现在还只是早期,3500 万美元的 A 轮规模也说明这个方向在韩国还处在验证阶段,值得关注的是这类公司能不能公开可对比的预测准确率基准,而不只是客户数量。
