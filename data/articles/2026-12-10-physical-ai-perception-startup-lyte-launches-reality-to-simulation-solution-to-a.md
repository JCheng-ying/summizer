# Physical AI perception startup Lyte launches reality-to-simulation solution to assist robotic training
https://siliconangle.com/2026/12/10/physical-ai-perception-startup-lyte-launches-reality-to-simulation-solution-to-assist-robotic-training/

（说明：本文基于 Lyte 的产品发布报道，产品能力按公司口径转述，未经独立验证。）

这条产品发布背后的命题是"Sim-to-Real"之前还有一步经常被忽略的"Real-to-Sim"：机器人在仿真里训练得再好，如果仿真环境本身和真实工厂对不上，训练出来的策略到现场照样会失败。Lyte CEO Alexander Shpunt 的说法很准确："把一个地方搬进仿真，难点不在渲染，而在测量——知道东西在哪、是什么、怎么动。"

文章指出，Lyte 推出的方案可以采集一个物理空间、做三维重建，再转换成可直接用于仿真的环境，底层用的是它给现场机器人提供的同一套多模态感知平台 LyteVision。技术上，Lyte 把相机图像和调频（FM）激光雷达融合，可以给出房间里每个特征点的位置和速度，因此能在仓库正常运转时采集，把叉车、行人这类移动物体排除掉，只留下静态结构的模型，同时也能把交通区域映射进仿真，不需要清场。文章强调，光有三维场景不够，仿真需要的是被拆分成一个个离散物体、并带有属性的场景：LyteVision 记录几何、外观和运动，再由 AI 工具把重建环境里的物体标注上质量、摩擦力等估计属性，最终场景可以直接导入 Nvidia 的 Isaac Sim。公司还以公开许可发布了首个室内 real-to-sim 数据集，包含原始传感器数据、中间结果和最终仿真环境。

个人看法：这条和 [AMD 收购机器人测试公司 Robotec.ai](2026-12-07-amd-buys-robot-testing-startup-robotec-ai-to-push-further-into-physical-ai.md)、[Mistral 推出面向汽车工程的物理仿真 Crashtral](2026-12-03-mistral-introduces-crashtral-to-bring-physics-ai-simulations-to-automotive-engin.md) 属于同一个方向：仿真正在从"研究工具"变成机器人部署流水线里的标准环节。它也和同批的 [ZaiNar 用无线网络给机器人定位](2026-12-10-zainar-reels-in-190m-to-track-robots-location-with-wireless-networks.md) 形成互补——一个解决"部署前环境建模"，一个解决"部署后实时定位"，两者都在补机器人本体之外的空间基础设施。

先找瓶颈：机器人规模化部署的瓶颈之一是每个新场地都要重新调试，而 sim-to-real gap 很大程度上来自仿真环境不准确。Lyte 解决的是"场景数字化"这一层，而且它特别强调给物体标注质量和摩擦力这类物理属性，这正是仿真训练抓取和搬运时最影响结果的参数。受益的层次会是：第一层是仿真平台本身，Lyte 的输出直接对接 Isaac Sim，再次说明 Nvidia 在机器人仿真这一环已经成为事实标准，这是 AI 板块基础设施在机器人领域的延伸；第二层是感知硬件，FM 激光雷达能同时测位置和速度，这类传感器的需求会随 real-to-sim 流程普及而增长，利好机器人板块的上游；第三层是仓储和工厂里大规模部署移动机器人的运营方，场地上线时间缩短直接降低部署成本。

但文章没有给出精度数据，也没有披露客户，物理属性是"估计值"，能估多准决定了仿真训练效果。现在还在观望阶段，值得关注的是公开数据集发布后，第三方开发者用它在 Isaac Sim 里训练出的策略迁移到真实场景时的成功率。
