# Core AI Holdings forms JV with Radiant Space on plasma powered orbital data centers
https://www.datacenterdynamics.com/en/news/core-ai-holdings-forms-jv-with-radiant-space-on-plasma-powered-orbital-data-centers/

这篇报道值得写,不是因为这个合资公司本身有多可信,而是因为 DCD 的记者在报道里对它持明显怀疑态度,恰好帮我们检验一个问题:轨道数据中心的叙事里,"太空的电力是无限的"这个前提是不是开始松动了?如果连太空项目都开始讲"电力不足",那轨道数据中心真正的瓶颈就不是发射成本,而是功率密度和散热。

文章指出,AI 基础设施公司 Core AI Holdings 与 Radiant Space LLC 签了合资协议,成立新公司 Sapir Space,Core AI 持股 51%、Radiant 持股 49%。Sapir 打算开发三类技术:第一是在轨高带宽光通信;第二是激光能量传输;第三是以等离子体发电和等离子体电推进为基础的轨道数据中心。Radiant Space 称拥有乔治·华盛顿大学开发的"等离子体工程、推进和纳米技术"的全球独家授权。值得注意的几个背景:Core AI 隶属于纳斯达克上市的手游开发发行商 Core Gaming;这个 Radiant Space 与已经改名 Astracene 的 Radiant Space Systems、以及 Radiant Nuclear 都没有关系;合资的时间表没有公布,Sapir 也没有回应采访。

文章的怀疑主要有三点。第一,Sapir 没说明它的等离子体推进和 1960 年代就公开的霍尔效应离子推进有什么不同。第二,Sapir 自己的新闻稿一边强调太空太阳能充足,一边又要搞等离子体发电,逻辑上自相矛盾(文章还点出那份新闻稿是 AI 辅助写的)。第三,Sapir 引用了 BCG 2026 年 8 月的分析,称到 2040 年轨道数据中心可能占全球 AI 数据中心市场的 10% 到 15%,即 2400 亿到 3200 亿美元的潜在收入——但这只是市场空间估计,不是这家公司的能力证明。文章同时提到一个更有意思的现象:今年硅谷的太空公司反复在讲"太空电力约束",比如 Star Catcher 5 月融资 6500 万美元要建激光连接的在轨电网,联合领投方 Cerberus Ventures 雇用了美国太空军首任太空作战部长 John Raymond。文章推测,背后可能是有人想用专门的在轨太阳能电站通过激光给不带太阳翼的低轨卫星供电,以减少卫星面积和碎片碰撞风险,也可能是指向导弹防御(Golden Dome)这类高能耗的定向能卫星。

个人看法:这篇和之前那篇[更便宜的发射让航天器瓶颈从质量变成了表面积](2026-08-14-cheaper-launch-has-moved-the-spacecraft-bottleneck-mass-is-out-surface-area-is-in.md)其实是同一个逻辑的两面。轨道数据中心的约束是"表面积":太阳翼要面积,散热板要面积,面积越大碎片碰撞风险越高。所以"把发电集中到少数在轨电站、再用激光分配功率"的思路,本质上是在用能量传输换表面积。这和 Photonic 那篇"集中制冷、分布式冷量"的思路惊人地相似——都是把基础设施从每个节点里抽出来集中化。目前来看,解决轨道数据中心电力问题有三种路线:1. 大面积太阳翼加辐射散热,也就是 SpaceX Starmind 的主路线(参见[FCC 批准 SpaceX 部署最多 100 万个 Starmind 数据中心](2026-11-25-fcc-clears-spacex-to-put-up-to-1-million-starmind-data-centers-in-space.md)和 [Flexell Space 与 Alatyr 的轨道数据中心太阳能方案](2026-11-18-flexell-space-and-alatyr-sign-mou-to-explore-solar-power-solutions-for-orbital-d.md));2. 在轨核能,比如[Space Nuclear Power Corporation 拿到 DARPA 地面测试协议](2026-11-01-space-nuclear-power-corporation-awarded-darpa-agreement-for-ground-test-of-auton.md);3. 激光无线输电的在轨电网,也就是 Star Catcher 和这次 Sapir 讲的东西。

从太空经济板块看,先找瓶颈:卡住的是在轨功率和散热,而不是算力芯片。受益的层次会是:第一层是已经有发射能力和规模的平台方,SpaceX 依然是确定性最强的;第二层是航天电源和热控,比如太阳电池阵供应商(Rocket Lab 旗下的 SolAero 一类)和辐射散热板、热管技术;第三层是空间光通信与激光器件,因为无论是数据传输还是能量传输,激光链路都是共同底座,这一层也会带动能源板块里的"太空电力"细分方向。但对于 Sapir 这家公司本身,我会保持高度谨慎:一家手游公司的子公司、没有时间表、没有技术细节,更像是借轨道数据中心概念的炒作。值得跟踪的信号是 Star Catcher 这类在轨电网公司有没有做出真正的在轨激光输电演示,以及功率级别能到多少。
