# EIA: Data center demand drives planned 1GW expansion of US nuclear capacity through uprates
https://www.datacenterdynamics.com/en/news/eia-data-center-demand-drives-planned-1gw-expansion-of-us-nuclear-capacity-through-uprates/

谈到 AI 和核电,大家首先想到的往往是小型模块化反应堆,但这篇文章说明,2030 年前后真正能落地的新增核电,很大一部分会来自已经运行了几十年的老电站。增容(uprate)指的是改造在运机组的现有设备,让同一座反应堆发出更多的电,不需要新的厂址,也不需要新建反应堆。如果这条路走得通,科技公司的长期购电协议就不只是在"抢"存量电力,而是在为增量出钱。

文章指出,根据美国能源信息署(EIA)的研究,美国核电运营商预计到 2034 年通过增容新增超过 1GW 装机,驱动力是数据中心用电需求,其中约 60% 集中在 PJM 电网区域。Duke Energy 约占目前已申报计划的四分之一;Energy Northwest 计划 2031 年把华盛顿州的 Columbia 电站提高 162MW;PJM 内最大的一项是 Vistra 在俄亥俄州的 Perry 电站,到 2031 年 7 月增加 213MW,增幅 16%。作为对比,2008 到 2025 年这十八年里,全美通过增容一共增加了约 2.74GW。

更重要的是 EIA 数字之外的部分。文章把云厂商背书的增容协议逐个列了出来:Meta 与 Vistra 的 20 年协议共 2.6GW,其中 433MW 是 Perry、Davis-Besse 和 Beaver Valley 三座电站的增容;Google 10 月与 Constellation 签下 890MW 新增容量的 20 年协议,对应 11 台反应堆、超过 40 亿美元的设备升级,首个项目预计 2028 年完成;Amazon 与 Constellation 的 690MW 协议支持 Calvert Cliffs 在 2030 到 2032 年间增加 190MW;Google 还通过 Georgia Power 的认购式电价支持 Vogtle 和 Hatch 两座电站增加 96MW;Meta 去年与 Constellation 就 Clinton 电站签的协议带来 30MW。五项加起来约 1.64GW,而 Google 和 Amazon 与 Constellation 的那两项合计 1.08GW,完全没有计入 EIA 的统计。需要注意的是,1.64GW 不能直接和 EIA 的 1.05GW 相加,因为 Perry 的 213MW 已经在 EIA 的数字里;能放心加上去的是那 1.08GW,也就是总量大约在 2.1GW。

资金端政府也在进场。文章提到,美国能源部 10 月宣布了有条件的贷款承诺,Vistra 最多 42 亿美元,Constellation 50 亿美元,用于现有核电机组的现代化和扩容,目标是通过增容新增 5GW。

个人看法:昨天写 [Amazon、Vistra 与 X-energy 在 Beaver Valley 的 960MW SMR 项目](2026-12-21-amazon-partners-with-vistra-and-x-energy-on-960mw-smr-project-at-beaver-valley-n.md) 时,我把科技巨头锁定核电的方式分成三种:包下存量、给存量增容、在原厂址新建 SMR。当时我说增容规模不大,这篇给了更具体的尺度:单个项目确实只有几十到两百多兆瓦,但汇总起来已经接近过去十八年增容总量的八成。拿 Google 那笔粗算,40 亿美元除以 890MW,每千瓦大约 4,500 美元,这不算便宜,但买到的是全天候、已有并网点、几年内可以交付的电,这是 SMR 目前给不了的。同时也要看到上限,离政府 5GW 的目标还差一半以上,而且和单个数据中心园区动辄 GW 级的需求相比,2GW 分摊到将近十年里并不多。增容解决的是一部分缺口,不是全部。

按先找瓶颈的思路,这里卡住的是短期内能接入电网的稳定电力,PJM 尤其紧张。[PJM 缩短并网时间的方案](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md) 是从排队流程上解决,增容则是从已有节点上多挤出电来。受益的层次会是:第一层是拥有存量机组的运营商,Constellation 和 Vistra 最直接,一边有云厂商 20 年的合同锁定收入,一边有政府贷款降低融资成本,Duke Energy 属于受监管公用事业,弹性会小一些;第二层是真正做改造的设备和工程公司,增容往往要更换汽轮机、发电机、蒸汽发生器和主变压器,西屋、GE Vernova、BWX Technologies 这类公司会拿到订单,但机组只能在换料停堆的窗口期施工,工程能力本身可能成为下一个瓶颈;第三层是核燃料,同一座堆要发更多的电就需要更多浓缩铀,Cameco、Centrus 是间接受益方;第四层才是 AI 算力基础设施,电力约束松动一点,数据中心的扩张节奏就稳一点。

所以这篇明确利好能源板块,机制是长期购电协议加政府贷款把增容项目的融资风险降了下来;对 AI板块是间接利好。还是要克制一点,多数项目在 2030 年之后才投运,能源部的贷款也只是有条件承诺。值得跟踪的是 Google 与 Constellation 的首个增容项目能否在 2028 年按时完成,以及核管会对这一批增容申请的审批速度。
