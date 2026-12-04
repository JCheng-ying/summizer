# Amazon inks 20-year Malaysian solar and storage PPA with Solarvest and Brookfield
https://www.datacenterdynamics.com/en/news/amazon-inks-20-year-malaysian-solar-and-storage-ppa-with-solarvest-and-brookfield/

这篇新闻的命题是:在东南亚,超大规模云厂商给数据中心拿电的标准做法正在固定成"光伏 + 储能 + 长约",而马来西亚的 CRESS 机制让这种做法第一次可以直接复制。两天前写过 Google 和马来西亚国家电力公司签 MoU,今天轮到 Amazon,而且是一份有具体项目、有期限的 PPA,两家几乎在同一个框架下抢同一类电源。

文章指出,Amazon Data Services 签了一份 20 年期购电协议,电力来自马来西亚森美兰州一个 114MWac 的光伏加电池储能项目,开发方是 Solarvest 和 Brookfield 的合资公司 Vesfiel Angelim Sdn. Bhd(Solarvest 持股 51%,Brookfield 49%)。协议预计 2029 年底随项目商运开始执行,另有两次各五年的延期选项,PPA 金额和 Amazon 实际签下的容量没有披露,EPC 合同仍在谈判。这份协议是在马来西亚 2024 年 9 月推出的 Corporate Renewable Energy Supply Scheme(CRESS)框架下签的:企业可以直接和独立发电商谈双边 PPA,通过国家电网输电,只需缴纳系统接入费。两家合资方 2025 年 9 月开始合作,目标是三到五年内在马来西亚开发至少 1.5GW 的大型光伏和储能项目,主要瞄准 CRESS 机会。

需求侧也有具体对应。文章提到,建设记录显示 Amazon Data Services Malaysia 在森美兰正在开发一个两栋楼的数据中心园区;AWS 自 2024 年 8 月起在马来西亚运营一个有三个可用区的云区域;10 月又在吉隆坡外购入约 200 万平方英尺土地建新数据中心。供给侧的 Solarvest 是 2012 年成立的雪兰莪本地光伏开发商,业务覆盖亚太八个国家,去年 12 月 Google 签下的吉打州 Gurun 29.99MW 光伏项目,Solarvest 就是持股 33% 的联合体成员。

把这份协议拆开看,有三点值得注意。第一是储能,项目是光伏加电池储能,而不是纯光伏,这说明在以光伏为主的东南亚,云厂商已经默认需要储能来平滑出力,和 Google 在 MoU 里提的"逐小时 24/7 清洁能源"是同一个方向。第二是时间,2029 年底才开始供电,而 AWS 在当地的数据中心在建,这意味着这几年的实际用电大部分仍要从电网拿,这份 PPA 更多是锁定未来的绿电和价格。第三是金融结构,本地开发商控股、Brookfield 这样的全球基础设施基金出钱,这是新兴市场可再生能源项目最常见的组合,本地方解决许可和施工,外资方解决资本成本。

个人看法:这篇和 [TNB 与 Google 签 MoU 开发马来西亚可再生能源](2026-12-02-tnb-signs-mou-with-google-to-develop-renewable-energy-in-malaysia.md) 放在一起看很清楚:同一个 CRESS 框架下,Google 走的是"和国有电网一起设计"的路线,Amazon 走的是"直接找独立发电商签长约"的路线,两条路其实互补。再往前,Amazon 之前已经宣布 [到 2030 年在印度可再生能源项目投资 70 亿美元](2026-11-17-amazon-to-invest-7bn-into-indian-renewable-projects-by-2030.md),说明 Amazon 在新兴市场的做法是先把电源锁住,再铺数据中心。马来西亚作为区域算力枢纽的地位,和 [阿里云在马来西亚上线第六个数据中心](2026-11-20-alibaba-cloud-launches-sixth-data-center-in-malaysia.md) 一起看,还在强化。

先找瓶颈:这里的瓶颈不是 GPU,而是"在一个电网由国企主导、光伏出力不稳定的市场里,能不能拿到长期、可调度的清洁电力"。解决这个瓶颈的那一层才是确定性受益方。受益的层次会是:第一层是能源板块里的储能和电池系统,这份协议明确带了储能,东南亚光储项目的电芯和系统集成大量来自中国厂商,也可以关注 Fluence、Tesla Energy 这类集成商;第二层是像 Brookfield 这样能提供长期低成本资本的基础设施投资方,以及 Solarvest 这类本地开发商,1.5GW 的项目储备如果陆续找到 Amazon、Google 这样的 20 年期买家,现金流确定性会大幅提高;第三层才是 AI 板块的基础设施,AWS 在马来西亚的扩张最终还是落到芯片、网络和冷却上。不过要记住 [Nvidia 曾暂停向马来西亚等东南亚国家发货服务器](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md),电力锁住了,芯片供应仍有出口管制变数。

协议金额和容量都没披露,供电要到 2029 年底才开始,现在只能算是一个方向性信号。值得跟踪的是 EPC 合同签给谁、储能配置的具体时长,以及 Vesfiel 的 1.5GW 储备里还有多少能找到云厂商买家——这会决定 CRESS 能不能成为东南亚数据中心拿绿电的标准模板。
