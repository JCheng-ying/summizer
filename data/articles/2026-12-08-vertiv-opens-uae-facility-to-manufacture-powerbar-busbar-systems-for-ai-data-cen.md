# Vertiv opens UAE facility to manufacture PowerBar busbar systems for AI data center sector
https://www.datacenterdynamics.com/en/news/vertiv-opens-uae-facility-to-manufacture-powerbar-busbar-systems-for-ai-data-center-sector/

这篇新闻规模不大,但它说明的是 AI 数据中心供应链里一个容易被忽略的约束:不只是 GPU 和变压器缺货,连"把电从配电柜送到机柜"的那一段也需要靠扩产来跟上交付节奏,而且扩产正在往需求所在地靠近。

文章指出,Vertiv 在阿联酋拉斯海马经济区(RAKEZ)的 Al Hamra 开设了在阿联酋的第二座工厂,生产关键配电设备,包括最长 7.3 米的 PowerBar 模块化母线槽(busbar)配电系统。母线槽在数据中心里位于开关柜、UPS 这些关键电气设备和 IT 设备之间,负责最后一段的电力分配。Vertiv 称新工厂将使该产品在当地区域的产能提升 120%。Vertiv EMEA 总裁 Paul Ryan 的说法是,把制造放到离客户更近的地方,可以改善"time to token"并增强区域供应链韧性。文章还回顾了 Vertiv 2026 年在关键电力领域的一系列发布:5 月的 PowerDirect 5000 Power Rack、上月扩展的 800VDC 产品组合,以及面向 AI 数据中心的中压 UPS。这些信息都来自 Vertiv 自己的声明,产能数字未经独立验证。

把数据中心供电链条拆开看,从电网到 GPU 大致有四段:第一是中高压接入,变电站和变压器;第二是不间断与备用电源,UPS、电池、发电机;第三是配电,开关柜、母线槽、PDU;第四是机柜内的电源转换,也就是现在正在从交流/低压直流向 800VDC 迁移的那一段。母线槽属于第三段,技术上不算复杂,但随着单机柜功率从几十千瓦升到上百千瓦,电缆配电越来越不经济,母线槽的用量和规格都在往上走。

个人看法:这和我前面整理的 [Vertiv 中压 UPS](2026-11-23-vertiv-launches-medium-voltage-ups-for-ai-data-center-sector.md)、[800VDC 入门](2026-12-07-an-introduction-to-800vdc-in-the-data-center.md) 是同一条线:AI 数据中心的瓶颈已经从"有没有 GPU"转到"多快能把电送到 GPU 旁边"。Vertiv 一年内在电源链条上连续补齐中压 UPS、800VDC 机架、母线槽产能,说明它在押注的不是某一个产品,而是把第二到第四段打包交付。按"先找瓶颈再找解决瓶颈的那一层"的思路,受益的层次会是:第一层是能把整条电力链交付出来的系统厂商,Vertiv、Schneider Electric、Eaton、ABB;第二层是上游的铜、电工钢和开关元件供应,母线槽本质上是大量铜排加绝缘外壳;第三层是电源半导体,800VDC 迁移会拉动 SiC/GaN 功率器件,Infineon、onsemi、Navitas 这类公司。这些都挂在能源板块上,因为它解决的是 AI 用电的"最后几十米";同时作为基础设施配套,也间接支撑 AI 板块。

另一个值得注意的是地点。中东的 AI 数据中心投资在加速,Vertiv 选择在当地建第二座工厂而不是从欧洲或亚洲出货,说明区域内需求已经足以支撑本地制造。不过一座母线槽工厂对 Vertiv 整体营收的影响有限,这条更像是一个需求侧的温度计。后续值得跟踪的是 Vertiv 下一季财报里 EMEA 地区的订单增速和积压订单变化,如果中东订单明显放量,才能说明这里的产能扩张是被真实需求推着走的。
