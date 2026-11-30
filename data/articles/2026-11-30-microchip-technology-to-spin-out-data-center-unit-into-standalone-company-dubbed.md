# Microchip Technology to spin out data center unit into standalone company dubbed PMCS
https://www.datacenterdynamics.com/en/news/microchip-technology-to-spin-out-data-center-unit-into-standalone-company-dubbed-pmcs/

这条新闻背后的命题是:AI 数据中心的估值溢价已经大到让一家综合型芯片公司愿意把其中一块业务单独拆出来上市。母公司把一个业务分拆,通常意味着管理层认为资本市场对这块业务的定价,远高于它在一家"微控制器 + 模拟芯片"公司里被平均掉之后的定价。这本身就是一个关于 AI 基础设施周期的信号。

文章指出,Microchip Technology 宣布把旗下数据中心解决方案业务部(DCS)拆分成独立公司,命名为 PMC Solutions Inc.(PMCS),由公司副总裁 Brian McCarson 出任 CEO,预计 2027 年 4 月 1 日开始独立运营,计划在 12 到 18 个月内 IPO,IPO 后 Microchip 仍保留 80% 股权。Microchip CEO Steve Sanghi 的说法是,独立运营和直接进入资本市场能让 PMCS 有足够的独立性去继续在数据中心市场抢份额,并做长期所需的投资;而 Microchip 自己则专注于五大支柱:微控制器、模拟与电源、网络与连接、高性能计算以及边缘 AI。同时 Microchip 把截至 2026 年 12 月 31 日的第三财季净销售指引下调 1%,对应环比增长 1%。文章还回顾了 PMC 这个名字的来历:Sierra Semiconductor 1992 年孵化出 PMC,1994 年完全收购,合并后的无晶圆厂公司 PMC-Sierra 为 HP、EMC、华为、思科等提供宽带通信和存储芯片;2015 年 Microsemi 以 25 亿美元击败 Skyworks 收购 PMC-Sierra,2018 年 Microchip 又以约 100 亿美元收购了 Microsemi。

个人看法:这个结构值得拆一下。第一,保留 80% 意味着这不是"卖掉",而是"给它一个独立估值";母公司继续并表,同时让市场单独给数据中心业务定一个 AI 基础设施的倍数,这和过去几年很多工业集团把电力、电网业务分拆上市的逻辑是一样的。第二,原文没有列出 DCS 的具体产品,但从 PMC-Sierra 的历史看,这条产品线的根在存储和通信芯片,也就是服务器里那些不起眼但必须有的控制器和连接芯片。这正好和[今天另一篇 DCD 报道里 RETN 白皮书提到的网络设备交期拉长到 18 个月](2026-11-30-ai-data-centers-force-network-operators-to-wait-up-to-18-months-for-equipment.md)呼应:那篇点名了"用于网络和存储控制器的可编程逻辑器件"也在缺货。第三,Microchip 把"边缘 AI"留在母公司五大支柱里,说明它自己也认为数据中心和边缘是两种不同的生意——前者跟着超大规模资本开支走,后者跟着工业和汽车周期走。

投资角度,先找瓶颈:AI 服务器当下的瓶颈不只是 GPU,还有把 GPU、内存、存储连起来的那一层——PCIe/CXL 交换、存储控制器、网卡,以及[已经涨价 45% 的内存](2026-11-23-ai-server-oems-hiking-prices-by-45-as-memory-shortage-bites-report.md)。受益的层次第一层是 GPU 和加速器本身,Nvidia、AMD;第二层是数据移动和连接芯片,Broadcom、Marvell、Astera Labs 这一类,PMCS 上市后也会落在这一层,利好 AI板块里"非 GPU 的半导体"这一支;第三层是 Microchip 留下来的边缘 AI 和微控制器业务,对应 edge AI板块,但那一块的复苏取决于工业和汽车库存周期,这次分拆并不直接改变它。需要注意的是指引下调 1% 本身说明母公司的核心业务还没走出低谷,分拆也有"把好资产拿出来讲故事"的成分。现在离 IPO 还有一年多,只能观望;值得跟踪的是 PMCS 招股前披露的营收规模和增速——如果数据中心业务增速明显高于母公司,这次分拆的估值逻辑才算成立。
