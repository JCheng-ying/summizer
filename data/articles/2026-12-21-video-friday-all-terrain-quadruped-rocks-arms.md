# Video Friday: All Terrain Quadruped Rocks Arms
https://spectrum.ieee.org/video-friday-quadruped-robot-arms

这一期 Video Friday 大多是演示视频,真正有信息量的是几条和"训练效率"以及"工厂落地"相关的内容,它们指向同一个命题:人形机器人的竞争正在从"能不能做出动作"转向"能多快把一个动作训练出来、能不能接进真实的生产系统"。

文章提到,第一,ROBOTIS 的开源人形机器人 AI Sapiens K1(基于 DYNAMIXEL-Q 执行器)用单块 GPU 在 8 分钟内训练出一个能完成 100 种舞蹈动作的控制策略,而它们之前的训练方案学一个动作就要大约 10 小时。第二,伦敦人形机器人公司 Humanoid 称,其 HMND 01 "Alpha Wheeled" 在一个机床上料任务中,在同样硬件上把每小时处理量从 412 个环提升到 595 个,提升 44%,增益来自在 NVIDIA Isaac Sim 和 Isaac Lab 里做强化学习、再做 sim-to-real 迁移——这是厂商自己发布的数据,未经独立验证。第三,Boston Dynamics 的 Atlas 在 HMGMA(现代汽车集团位于佐治亚州的工厂)完成了又一次概念验证部署,从制造执行系统(MES)接收任务、找到并放置特定零件、扫描条码、通过 Orbit 向操作员展示绩效数据,并自主处理掉件等异常;同时 Spot 已经在 Kia 佐治亚工厂的涂装车间巡检。其他条目包括 IIT 带双臂的模块化四足机器人 Kyon、UBTECH Walker S3 与救援人员协同的能力测试,以及 JPL 的 SkyFall 火星直升机风洞试验。

个人看法:Atlas 这条比舞蹈视频更重要,因为"从 MES 接任务、处理异常"意味着机器人开始被当成工厂信息系统里的一个节点,而不只是一个单独的演示工位,这和之前 [Atlas 新手可能优于仿人手设计](2026-10-01-atlas-robot-s-new-hand-may-outperform-humanlike-designs.md) 讲的硬件进展形成互补。ROBOTIS 和 Humanoid 两条则都说明仿真训练正在把"训练一个新技能"的成本压到分钟级,瓶颈从算法转向了仿真平台和真实世界的迁移。对机器人板块来说,受益的层次会是:第一层是仿真与训练平台,Nvidia 的 Isaac 体系在两条里都出现;第二层是执行器等核心零部件,比如 ROBOTIS 自家的 DYNAMIXEL;第三层才是整机厂,而整机厂里能拿到汽车厂真实部署的(Boston Dynamics 背后的现代汽车集团)比只做演示的更值得关注。不过这些仍然是 POC,值得跟踪的是 Atlas 在 HMGMA 能否从试点转为付费的规模化部署。
