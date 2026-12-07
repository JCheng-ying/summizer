# Texas PUC approves 366MW natural gas facility for up to 1GW Meta data center in El Paso, Texas
https://www.datacenterdynamics.com/en/news/texas-puc-approves-366mw-natural-gas-facility-for-up-to-1gw-meta-data-center-in-el-paso-texas/

这条新闻表面上是一次地方电力审批,背后其实是 AI 数据中心电力问题正在形成的一套"标准解法":数据中心旁边就地建燃气电厂,由超大规模云厂商自己掏钱,监管机构用"不准把成本转嫁给居民用户"作为放行条件,再用资产管理公司的钱把数据中心本身从资产负债表上挪出去。电力、监管、资本这三件事在同一个项目里被同时解决,这比单纯多了 366MW 更值得注意。

文章指出,德州公用事业委员会(PUC)批准了 McCloud Generation 发电设施,这是一座 366MW 的天然气电厂,建在 Meta 位于埃尔帕索东北部的数据中心旁边,预计 2027 年开始商业运营。项目由德州公用事业公司 El Paso Electric(EPE)建设,造价约 5 亿美元;EPE 把实际建设外包给了休斯顿的 Enchanted Rock,而这家公司是 Meta 自己挑选的。电厂占地 31 英亩,工期约十个月,据报道将由 813 台天然气发电机组成。文章特别强调了这次审批附带的"电价用户保护":电厂建设费用由 Meta 承担,避免转嫁给 EPE 的其他用户;在电厂接入电网之前(预计五年内),运营成本也由 Meta 支付。埃尔帕索市检察官的表态也很直接——今后任何把这些成本转给现有用户的尝试,都要受到监管审查。

但这座电厂只覆盖了一部分需求。文章指出,这个园区满负荷建成后需要超过 1GW 的电力,366MW 大约只是三分之一出头。园区本身的资本结构同样值得拆开看:第一,它是 Meta 和 BlackRock 的合资项目,BlackRock 旗下基金持有 80%,Meta 只持有 20%;第二,Meta 以土地和在建资产作价 23 亿美元出资,BlackRock 出资 49 亿美元现金;第三,建成后 Meta 再以初始四年、附带四次续期选项的租约把整个园区租回来使用,合资公司预计 2028 年开始陆续投产。时间线上,Meta 2023 年底开始规划这片 1000 英亩的场地,2025 年 10 月动工,2026 年 4 月又申请在园区增建 12 栋数据中心建筑和 5 座变电站。

个人看法:把这篇和之前几篇放在一起看,线索很清楚。[ERock 为 486MW 过渡供电项目供应燃气发电机](2026-12-04-erock-to-supply-natural-gas-generators-for-486mw-bridge-to-grid-project-planned-.md)那篇提到 ERock 已经和 Meta 签过发电设备供应协议,而 ERock 正是 Enchanted Rock 的简称,这次埃尔帕索的 813 台机组大概率就是那份协议落地的一部分;813 台对应 366MW,平均单机不到 0.5MW,这也印证了之前 [Anthropic 34 亿美元燃气发电机组订单](2026-11-09-anthropic-signs-3-4bn-gas-generator-deal-to-support-1-7gw-of-data-center-power.md)那篇的判断——大型燃气轮机排不上队,AI 公司只能用大量小型模块化机组堆出电力。和 [俄亥俄批准为 EdgeConneX 数据中心供电的 800MW 燃气电厂](2026-11-25-ohio-regulators-approve-up-to-800mw-gas-plant-set-to-power-edgeconnex-data-cente.md)一样,监管机构已经从"要不要批"转向"批的时候谁来付钱"。这和 [Meta 警告选举反弹可能让 AI 扩张更难](2026-11-05-meta-warns-that-election-backlash-against-data-centers-could-make-ai-expansion-h.md)那篇是一体两面:居民对电价上涨的反弹越强,超大规模云厂商就越要主动承担电厂成本来换取审批,电力成本从"公共电网分摊"变成了"项目自担"。

另一个值得注意的是资本结构。Meta 只拿 20%、由 BlackRock 出大头,再回租使用,这和 [Meta 与 Blackstone 支持的 Crux AI 谈判租用 375MW](2026-12-03-meta-negotiating-deal-with-blackstone-backed-neocloud-crux-ai-to-lease-375mw-of-.md)是同一个思路:Meta 在把数据中心的重资产交给另类资产管理公司,自己保留运营权和租约。这能减轻资本开支压力,但四年初始租期加续期选项的结构也说明,Meta 自己对这些资产的长期使用并没有完全锁死。

按"先找瓶颈,再找解决瓶颈的那一层"来拆:这个项目当下卡住的不是 GPU,而是 2027 到 2028 年投产窗口里电网给不了的电,以及地方对电价转嫁的政治阻力。所以在 **能源板块** 里,受益的层次会是:第一层是能在十个月内交付和安装的模块化燃气发电设备商,也就是 Enchanted Rock 本身,以及做往复式发动机和小型机组的 Caterpillar、Cummins、Wärtsilä 这一类;第二层是像 El Paso Electric 这样能拿到建设和运营角色、而且成本由大客户兜底的公用事业公司,它承担的风险比自己投资建厂小得多;第三层是二叠纪盆地的天然气供应和管道,德州西部的数据中心天然靠近气源;第四层是变电站和输配电设备,园区还申请了 5 座变电站,将来并网时 Schneider、Eaton、Vertiv 这类电力设备商仍然绕不开。对 **AI板块** 来说是温和正面的信号:Meta 愿意自掏 5 亿美元建电厂、还要承担并网前的运营成本,说明它对 2028 年后算力需求的判断没有动摇;但资产大量交给 BlackRock 持有,也提醒我们超大规模云厂商在资本开支上开始更讲究财务结构。

需要保留的不确定性是,813 台机组的排放、噪声和天然气价格风险都没有在文章里展开,366MW 之外剩下六成多的电力从哪来也还不清楚。值得跟踪的信号是 2027 年 McCloud 电厂能否按十个月工期如期投运,以及剩余的电力缺口是通过电网扩容、更多现场燃气机组还是储能来补——这会决定"现场燃气 + 大客户自担成本"这种模式能否被复制到更多州。
