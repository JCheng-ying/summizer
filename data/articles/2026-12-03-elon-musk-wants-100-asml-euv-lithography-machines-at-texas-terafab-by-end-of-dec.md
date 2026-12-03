# Elon Musk wants 100 ASML EUV lithography machines at Texas TeraFab by end of decade – report
https://www.datacenterdynamics.com/en/news/elon-musk-wants-100-asml-euv-lithography-machines-at-texas-terafab-by-end-of-decade-report/

这篇文章背后的命题是:当 AI 芯片的需求方开始自己建晶圆厂,半导体产业链里真正决定"能不能建成"的那一层到底是谁。答案在这则报道里非常直白——不是资金,也不是土地和税收优惠,而是全球唯一一家能造 EUV 光刻机的 ASML 愿不愿意、能不能把产能分给一个新进入者。

文章援引 The Information 的报道指出,Musk 已经和 ASML 谈过,希望在本十年结束前为 TeraFab 拿到 100 台 EUV 光刻机,按标准 EUV 每台约 3.7 亿美元计算,这笔订单总额约 400 亿美元,High NA EUV 的单价还要再翻一倍左右。但关键的细节是,ASML 并没有把 Musk 的这部分需求纳入内部预测。文章同时提到,两边的时间表都在滑动:ASML 原本预计 2026 年第四季度交付的一台 EUV 扫描仪已推迟到 2027 年初;而 Tesla 则在和 Intel Foundry 合作生产即将推出的 AI5 定制芯片,作为 TeraFab 投产延期时的备选方案。另一个值得注意的信息是,Tesla 已经因为开发过程中遇到内存带宽问题放弃了车用 AI4.5 芯片,正在考虑开发 AI5、AI6 的低功耗版本——而 AI5、AI6 原本是为数据中心和 Optimus 人形机器人设计的。

文章回顾了 TeraFab 的来龙去脉:Musk 在 2025 年 11 月的股东大会上首次提出这个想法,理由是即便按供应商最乐观的产能外推,芯片仍然不够用;2026 年 3 月确认在德州 Grimes County 建厂,紧邻 Tesla 总部,由 Tesla 和 SpaceX 合资运营;4 月 Intel 宣布加入,Musk 随后称工厂将使用 Intel 的 14A 工艺;6 月项目获得 100% 的房产税减免。文章还援引 Nikkei Asia 的报道,TeraFab 告诉设备供应商,目标是 2032 年达到每月 100 万片晶圆的产能,其中 70 万片用于存储芯片,30 万片用于逻辑芯片。

把这些信息拆开看,TeraFab 要成立需要同时满足四个条件:第一是光刻设备,EUV 是 3nm、5nm 先进制程的必要条件,而 ASML 是唯一供应商,它的产能分配和交付节奏决定了任何新晶圆厂的上限;第二是工艺技术,TeraFab 本身没有先进制程的工艺积累,所以需要借用 Intel 的 14A,这意味着 Intel 不只是代工备选方,而是技术来源;第三是芯片设计本身,AI4.5 因为内存带宽问题被放弃,说明瓶颈不只在制造端,设计端同样在碰壁;第四才是资本和场地,这一项反而是 Musk 最容易解决的。

个人看法:这篇报道最值得读的一句话其实是"ASML 没有把这部分需求纳入预测"。这说明供应链本身对 TeraFab 的规模是打折扣的。和 [Nanya 与 Winbond 向 ASML 采购 EUV 设备](2026-11-16-nanya-and-winbond-to-purchase-euv-tools-from-asml-to-boost-dram-production-in-ta.md)那篇放在一起看,很能说明问题:存储厂商也在抢 EUV 产能,而 TeraFab 规划里 70% 的晶圆是存储芯片,这意味着 Musk 要和整个 DRAM 行业抢同一批机器。按照"先找瓶颈,再找解决瓶颈的那一层"的思路,这里的瓶颈非常清楚是 EUV 光刻机,受益层次会是:第一层是 ASML 本身,不管 TeraFab 最终建成多少,它都把 EUV 的稀缺性又推高了一层,同时 ASML 的上游如蔡司的光学系统、Cymer 的光源也在同一条链上;第二层是工艺授权方 Intel,结合之前 [Intel 18A-P 拿到首个外部客户](2026-11-19-intel-secures-first-external-customer-for-18a-p-process-node.md)来看,Intel Foundry 正在一点点把"有人愿意用"的证据攒起来,TeraFab 使用 14A 是更远期但规模更大的一张牌,不过 [Intel 因指引疲弱股价暴跌](2026-11-01-intel-shares-plummet-30-following-weak-guidance-blamed-on-pc-market-slowdown.md)也提醒我们它自身的执行风险并不小;第三层是半导体设备的其他环节,比如 Applied Materials、Lam Research、Tokyo Electron 这类沉积和刻蚀设备商,一座每月百万片晶圆的工厂对它们的需求同样巨大。

板块层面,这篇主要挂在 AI 板块和机器人板块。AI 板块是因为 TeraFab 的根本动机是"算力芯片不够用",这再一次印证了算力需求端对上游制造能力的挤压;机器人板块则是因为 AI5、AI6 本来就是为 Optimus 设计的,Tesla 现在考虑做低功耗版本、并用 Intel 代工兜底,说明人形机器人的"大脑芯片"供应仍然是 Tesla 机器人计划的一个现实约束。不过我对 TeraFab 本身的时间表持保留态度,"50 倍五角大楼"这类表述更多是愿景而不是计划,值得跟踪的具体信号是:ASML 是否在之后的财报或订单披露里正式出现来自 TeraFab 的 EUV 订单,以及 AI5 最终是在 Intel 还是在 TeraFab 流片。
