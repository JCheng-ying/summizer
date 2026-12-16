# AWS signs agreement to establish 100MW of data center capacity in Singapore
https://www.datacenterdynamics.com/en/news/aws-signs-agreement-to-establish-100mw-of-data-center-capacity-in-singapore/

(说明:原文正文说的是 100MW,但倒数第二段又写"不清楚 Amazon 如何在现有分配流程之外部署 200MW 新增容量",前后数字对不上,本文按标题和正文主体的 100MW 处理。)

这条消息表面上是一份不具约束力的备忘录,但它触及的是东南亚算力供给里最硬的那个约束:新加坡的数据中心容量不是市场能自由扩张的,而是政府按配额分配的稀缺资源。当 hyperscaler 开始绕开(或者至少是并行于)公开分配流程,直接和经济发展局签 MoU 拿容量时,说明在新加坡这样的市场,"拿到电和牌照"已经比"买到 GPU"更决定谁能扩张。

文章指出,Amazon Web Services 与新加坡经济发展局(EDB)签署了不具约束力的谅解备忘录,计划在新加坡建立 100MW 数据中心容量,用于扩展 AWS 在当地的云和 AI 算力,服务区域内的企业和公共部门;双方还会合作推动 AI 采用、发展新加坡的 AI 生态和人才,配合新加坡的"国家 AI 任务"。背景数字方面,AWS 自 2010 年起在新加坡设有云区域,2018 年上线第三个可用区,2024 年宣布投资 90 亿美元,到 2028 年累计投资约 230 亿新元(约 177 亿美元)。AWS 披露其新加坡数据中心 2025 年平均 PUE 为 1.3(2024 年为 1.32),WUE 为每千瓦时 1.57 升(2024 年为 1.68 升),全部使用再生水冷却,并且是当地两个太阳能项目的主要购电方,分别是 EDPR 的 62MW 和 Sembcorp 的 17.6MW。

文章交代的制度背景是理解这件事的关键。新加坡自 2019 年起暂停新建数据中心(已批项目可继续建设),近年才有限度放开:2023 年 Equinix、GDS(现 DayOne)、Microsoft 以及 AirTrunk 与字节跳动的联合体共分得 80MW;今年夏天 Digital Realty、Equinix、Keppel Data Centers 和 STTGDC 又各分得 50MW。文章明确表示,不清楚 Amazon 如何在现有分配流程之外部署这部分新增容量。另外,Sea Limited 也在规划一座 40MW 的 AI 数据中心,服务其新的云业务。

把这些数字放在一起比较就能看出这份 MoU 的分量:2023 年一整轮分配给四家共 80MW,今年夏天一轮四家各 50MW,而 AWS 一家通过 MoU 就要拿 100MW。也就是说,新加坡的数据中心容量分配正在从"公开招标、多家分配"向"和战略客户一对一谈"倾斜,至少在 hyperscaler 这一级是如此。

个人看法:这篇和最近几篇新加坡相关的文章是一条线索。[Sea 获批在新加坡建 40MW 数据中心](2026-12-11-sea-gets-approval-for-40mw-data-center-in-singapore.md)那篇里,Sea 拿的是裕廊岛数据中心园区的容量,园区设计上限 700MW,目标是低碳;[Equinix 支持 Amogy 在裕廊岛做氨发电试点](2026-12-15-equinix-backs-amogy-ammonia-to-power-pilot-project-at-jurong-island-in-singapore.md)则说明新加坡在为这些新增容量找低碳电源。AWS 这次没有说明 100MW 放在哪里、用什么电,但它在 MoU 里强调 PUE、WUE、再生水和太阳能 PPA,显然是在回应新加坡对"绿色数据中心"的审批要求。另一条线是地缘:[美国把新加坡的 Megaspeed 列入出口管制清单](2026-11-24-us-gov-t-adds-singapore-s-megaspeed-and-subsidiaries-to-export-block-list.md)、[Nvidia 暂停向马来西亚、新加坡、泰国和印尼发货服务器](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md)之后,新加坡作为 AI 枢纽的 GPU 供给是有不确定性的,而 AWS 作为美国 hyperscaler,在合规和拿芯片上比本地玩家更有确定性——EDB 在声明里特意提到"先进芯片技术和 AI 的可信、互联的数字枢纽",我理解这层含义就在这里。

按"先找瓶颈再找解决瓶颈的那一层"来看,新加坡的瓶颈非常清晰:不是需求、不是资金,而是土地和电力受限下的政府配额,再加上高温高湿气候下的能效门槛。所以受益的层次会是:第一层是已经手握新加坡容量配额的数据中心运营商,Equinix、Digital Realty、Keppel、STTGDC 这些名字在配额制度下的资产稀缺性只会更高,而 AWS 这类大客户即便在现有配额流程之外另拿容量,短期内也不会削弱它们的定价权,因为整体容量仍然远小于需求;第二层是能帮数据中心在热带气候下压低 PUE 和用水的散热和电源设备商,液冷、高效冷水机组和电力电子这一层(Vertiv、Schneider、Trane 这类),新加坡的审批标准本质上就是在为这些技术设门槛;第三层是本地能源方,包括为数据中心提供绿电 PPA 的 Sembcorp,以及裕廊岛上的低碳发电试点,因为新加坡本土可再生能源资源极有限,每一兆瓦绿电都是稀缺品。这条消息对 AI 板块是确认东南亚算力需求仍在扩张的边际信号,对能源板块是"电源决定算力布局"这一判断的又一个例子。不过这只是不具约束力的 MoU,没有时间表、没有选址、也没有投资额,只能观望。值得关注的是新加坡后续是否公布新一轮容量分配,以及 AWS 这 100MW 最终是在裕廊岛园区内还是另起炉灶——前者意味着配额制度仍然有效,后者则意味着大客户已经可以直接和政府谈出特例。
