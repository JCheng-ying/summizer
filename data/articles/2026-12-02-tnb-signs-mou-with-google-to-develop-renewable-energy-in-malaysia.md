# TNB signs MoU with Google to develop renewable energy in Malaysia
https://www.datacenterdynamics.com/en/news/tnb-signs-mou-with-google-to-develop-renewable-energy-in-malaysia/

这篇新闻背后的命题是:当超大规模云厂商进入一个电网主要由国有公用事业公司掌控的新兴市场时,"拿电"的方式正在从"签一份购电协议"变成"和电网公司一起把发电和调度重新设计一遍"。马来西亚是东南亚数据中心增长最快的市场之一,Google 在这里的投入已经大到需要国家电力公司专门配合,这本身就说明 AI 数据中心的电力约束已经外溢到了东南亚。

文章指出,马来西亚国有电力公司 Tenaga Nasional Bhd(TNB)和 Google 签署了一份不具约束力的谅解备忘录(MoU),内容有两条线:一条是 TNB 为 Google 扩大清洁能源发电,另一条是 TNB 使用 Google Cloud 的 AI 服务来提升电网可靠性。合作被放在马来西亚的 Corporate Renewable Energy Supply Scheme(CRESS)框架下推进——这是一个政府主导的开放电网接入机制,允许第三方通过电网系统供电或购电,只需缴纳一笔系统接入费。文章提出,双方会评估"逐小时 24/7 清洁能源"方案的可行性,以及在 Google 新园区内部或紧邻园区的发电方案,形式可能包括现场发电和离网配置。

把这件事拆开看,其实是三个层面的问题。第一是电量,Google 在马来西亚的第一个园区规划容量 100MW,文章说预计今年完工,另外还计划在雪兰莪和森美兰建更多园区,并宣布 2027-2028 年在马来西亚投资 150 亿美元,这份 MoU 的定位就是给这些园区供电。第二是"24/7 清洁"这个更苛刻的标准,年度总量上的绿电匹配只需要多买光伏 PPA,而逐小时匹配要求夜间和无风无光时段也有清洁电力,这在以光伏为主的东南亚意味着必须配储能或者其他稳定的低碳电源。第三是电网本身,TNB 想用 Google 的 AI 做电网编排,也就是承认负荷结构变了之后,调度系统也需要升级。文章还提到 Google 此前已经在马来西亚签过两份光伏 PPA:与 TotalEnergies 的 21 年期 20MW 光伏协议(Citra Energies 电站,吉打州北部),以及与日本开发商 Shizen Energy 的 29.99MW 在建光伏项目协议(吉打州 Gurun)。

需要注意的是,这只是一份不具约束力的 MoU,没有披露装机规模、金额或时间表。和前面两份已经落地的 PPA 相比,它目前更像是一份意向框架。

个人看法:这篇和之前写过的 [Google 与 Quaise 在俄勒冈签 50MW 地热 PPA](2026-11-17-google-inks-50mw-geothermal-ppa-with-quaise-in-oregon.md)、[Google 出资 1080 万美元升级俄亥俄输电线路](2026-11-20-google-to-fund-10-8m-transmission-line-upgrade-for-ohio-power-in-columbus.md) 是同一条线索:Google 拿电的方式越来越"重",从买电到出钱建输电、再到和国有电网一起设计发电方案。逐小时 24/7 清洁能源这个目标在美国可以靠地热、核能这类稳定基荷去补,在马来西亚可选项少得多,短期内大概率还是光伏加储能,甚至需要过渡性的燃气。

按照"先找瓶颈"的思路,这里的瓶颈不是 GPU,也不是土地,而是"在一个国有电网主导的市场里,能不能按时、按小时拿到清洁电力"。所以受益的层次会是:第一层是能源板块里直接解决这个瓶颈的公司,也就是本地电网和发电方 TNB 本身,以及光伏、储能系统和电力电子供应商(东南亚光伏组件大量来自中国厂商,储能端可以关注 Fluence、Tesla Energy 这类系统集成商);第二层是 AI 板块的基础设施层,Google 在马来西亚的 150 亿美元投资最终还是落到 GPU/TPU、网络和液冷上,和此前 [阿里云在马来西亚上线第六个数据中心](2026-11-20-alibaba-cloud-launches-sixth-data-center-in-malaysia.md) 一起看,说明马来西亚作为区域算力枢纽的地位还在强化;第三层是电网软件,如果 TNB 真把 Google 的 AI 用在调度上,电网编排和预测软件会成为一个小而确定的方向。不过也要记住 [Nvidia 曾暂停向马来西亚等东南亚国家发货服务器](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md),东南亚算力的出口管制风险仍然存在,电力问题解决了不代表芯片供应没有变数。

现在这只是一份 MoU,还没有到能下判断的时候。值得跟踪的是后续是否有具体的装机容量和储能配置落地,以及 CRESS 框架下的接入费定价——这会决定东南亚其他市场能否复制这种"云厂商 + 国有电网"的模式。
