# Black Forest acquires frontier robotics lab Mimic to build next-gen learning systems
https://siliconangle.com/2026/12/10/black-forest-acquires-frontier-robotics-lab-mimic-to-build-next-gen-learning-systems/

这笔收购背后的命题是：做视频生成的公司，正在成为机器人基础模型的有力竞争者。逻辑很简单——要生成一段物理上合理的视频，模型必须理解物体怎么运动、怎么相互作用；而机器人要完成一个操作任务，也需要同样的理解。如果视频生成模型可以直接迁移到机器人控制，那么机器人基础模型的竞争格局就不只是 Physical Intelligence、Figure、Nvidia GR00T 之间的事，而是要把所有头部视频生成公司也算进去。

文章指出，以开源图像和视频生成模型 FLUX 闻名的 Black Forest Labs 收购了苏黎世的机器人学习公司 Mimic Robotics，金额未披露，只称是"九位数交易"，是欧洲迄今最大的机器人初创公司收购。Mimic 2024 年从 ETH Zurich 软体机器人实验室分拆出来，专注于用于机器人的视频-动作模型，7 月推出了外观和行为都接近人手的灵巧机械手。文章解释了这类"视觉动作模型"（VAM）和传统 VLA（视觉-语言-动作）模型的区别：VLA 从主要基于静态图像和文本训练的视觉语言模型出发，而 VAM 以视频生成预训练为基础去学机器人控制，这样模型可以从视频中直接获得运动的主干表示，而不是从静态快照中推断物理。Black Forest 今年发布的 FLUX 3 是在统一架构下处理图像、视频、音频和动作预测的多模态模型，同时发布了基于同一基础的 70 亿参数开源权重机器人控制模型 FLUX 3 Action；两家公司 7 月推出的世界-动作模型 FLUX-mimic 已经可以运行在 Audi 测试和部署的机器人上，Audi 生产实验室的机器人专家称这些机器人解决了传统机器人"根本不可能"完成的软体操作任务。文章还称 FLUX 3 目前在 Google DeepMind 的 Physics-IQ 基准（衡量视频模型预测物理规律的能力）上排名第一。收购后 Mimic 的 60 多名员工全部加入，苏黎世成为 Black Forest 继弗莱堡、旧金山之后的第三个中心，总人数超过 175 人；新的机器人部门会为制造商部署端到端机器人系统，也会和机器人公司合作。

个人看法：这条和 [Reflection Robotics 想用新模型一次性搞定电子制造](2026-12-09-reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing.md) 一样，都在说明机器人基础模型的路线还远没有收敛。NVIDIA GR00T 走的是"先学大量机器人动作再针对场景微调"的迁移学习范式，Black Forest 的做法可以看成同一范式的另一个变体：预训练数据不是机器人动作，而是互联网规模的视频，再用少量机器人数据微调到动作空间。目前来看机器人基础模型有三条预训练路线：1. 从语言/视觉语言模型出发（VLA，Google RT 系列、Physical Intelligence 的 π 系列）；2. 从视频生成/世界模型出发（Black Forest、以及 Nvidia Cosmos 这类）；3. 从大规模真实机器人数据出发。第二条路线的优势是视频数据几乎无限，劣势是视频里没有力和触觉信息——这和之前读过的 RoboReward 那篇讲的问题一样，拿纸杯和拿树莓视觉上一样，决定成败的是抓取力度。Mimic 的灵巧手硬件也许正是 Black Forest 用来补这块数据短板的。

先找瓶颈：机器人基础模型的瓶颈是高质量的物理交互数据和灵巧操作硬件。受益的层次会是：第一层仍然是算力，视频生成预训练是最吃 GPU 的训练任务之一，这个路线越成功，训练算力需求越大，利好 AI 板块基础设施；第二层是灵巧手和触觉传感器硬件，软体操作是 Audi 背书的具体场景，这一层利好机器人板块；第三层是汽车等高端制造的自动化需求方。开源权重这一点也值得注意，70 亿参数的开源机器人控制模型可以在本地部署，对机器人端侧推理芯片（Nvidia Jetson Thor、高通机器人平台这一类）是潜在利好，可以挂到 edge AI 板块。

不过 Physics-IQ 排名和 Audi 的评价都来自公司方面的引述，FLUX-mimic 在 Audi 是"测试和部署"，没有披露规模。现在还早，值得跟踪的信号是 Black Forest 能不能拿到 Audi 之外的工业客户、以及有没有公开的真实产线部署数据。
