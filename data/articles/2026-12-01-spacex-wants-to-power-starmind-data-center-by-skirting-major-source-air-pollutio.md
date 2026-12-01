# SpaceX wants to power Starmind data center by skirting major source air pollution regulations
https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/

这条消息和今天早些时候那篇 [SpaceX to deploy Bloom fuel cells at Starbase data center in Texas - report](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md) 说的是同一个项目,但多出了一个更有意思的侧面:当 AI 园区选择自建电厂绕开电网时,真正的约束就从"电网排队"转移到了"空气污染许可",而这个许可能不能快速拿到,可能取决于对联邦法规里一个分组条款的法律解释。换句话说,表后发电并没有消灭监管瓶颈,只是把它换了一个形状。

文章指出,SpaceX 计划用 4.3GW 的 Bloom 燃料电池为德州 Boca Chica 的 Starmind 数据中心供电,一共超过 13,000 台燃料电池。这个地面 Starmind 会部署 SpaceX 正在为轨道数据中心设计的专用芯片,用来训练将来在卫星上运行于同款芯片的 AI 模型——这是此前几篇报道里没有出现过的细节,意味着地面园区本身就是轨道算力的训练和验证场。文章给出的排放数字是:燃料电池一年会产生 57 吨氮氧化物、188 吨挥发性有机物、245 吨一氧化碳。关键在于联邦法规对年排放低于 250 吨的项目要求宽松得多,而 245 吨恰好卡在门槛下面。

问题出在同一块地上的另一个项目。文章提出,SpaceX 还在这里安装了 35 台燃气轮机,其中 8 台会保留下来,为另一座使用常规芯片的 AI 数据中心供电,这 8 台每年排放 244 吨氮氧化物、89 吨挥发性有机物、156 吨一氧化碳。两部分加起来就超过了 250 吨的门槛。SpaceX 的论点是两个项目"经济上相互独立",彼此不依赖,因此不需要合并走更严格的"主要排放源"审批,这个说法在联邦公报里确有依据;但联邦法规同时规定,如果污染活动属于同一所有者、同一行业分类、并且位于"相连或相邻"的地块上,就可以合并计算。两个项目都在 SpaceX 自己的地上、紧挨着,最终由德州环境监管机构裁定适用哪一条,TechCrunch 联系该机构未获回复。

文章也顺带交代了 Bloom 为什么能连续拿下大单。Bloom 高级副总裁 Bill Thayer 在 TechCrunch Disrupt 上表示,公司预计到明年底燃料电池产能达到每年 4 到 5GW,是现在的两倍;而传统燃气轮机的订单积压已经排到 2030 年代初,部分原因是轮机制造很难快速扩产。他的原话是"time to power, time to tokens"很重要。燃料电池的排放远低于轮机,但烧天然气时也不是零排放,上面那组数字就是证明。

个人看法:先找瓶颈。在这个项目里,资金和 GPU 都不是问题,电网接入也被"自发电"绕开了,剩下的瓶颈其实有两个:第一是发电设备的交付速度,燃气轮机排产到 2030 年代,这正是 Bloom 产能翻倍的意义所在;第二是空气许可,而这篇文章说明第二个瓶颈比想象中更难绕——单独看燃料电池可以卡在门槛下,但只要监管方认定和旁边的轮机是同一个排放源,整个园区就要走更长的审批流程。这和 [Securing the turbine is only half the battle: the emissions monitoring path to data center power](2026-11-21-securing-the-turbine-is-only-half-the-battle-the-emissions-monitoring-path-to-da.md) 的判断是一致的:拿到发电设备只是一半,排放合规是另一半。也和 [Texas environmental regulator resumes data center permitting following ERCOT review](2026-11-18-texas-environmental-regulator-resumes-data-center-permitting-following-ercot-rev.md) 连起来,德州监管方的态度会直接决定这批表后电厂的节奏。

对能源板块来说,这条消息的含义是双向的。利好的一面是,燃料电池相对轮机的排放优势在许可层面被具体量化了——同样的现场发电,燃料电池更容易卡在宽松审批的门槛之下,这会继续强化 Bloom 在 AI 园区里的位置,结合 [NTT DATA signs 900MW fuel cell supply deal with Bloom Energy](2026-11-08-ntt-data-signs-900mw-fuel-cell-supply-deal-with-bloom-energy.md) 和 [Quanta inks $367m deal with Bloom Energy](2026-11-26-quanta-inks-367m-deal-with-bloom-energy-for-two-fuel-cell-anchored-microgrid-sys.md),Bloom 的订单线索越来越清楚;受益层次上,第一层是 Bloom 这样能快速交付的现场发电设备商,第二层是排放监测和后处理设备(选择性催化还原、连续排放监测系统这类),因为合规本身正在变成刚需,第三层才是天然气中游。需要警惕的一面是,如果"相邻地块合并计算"的解释成立,依靠拆分项目来规避主要排放源审批的做法就会失效,这对所有"燃料电池 + 轮机"混合供电的园区都是一个先例。

现在 SpaceX 的法律论点能不能成立还完全不确定,值得跟踪的是德州监管方的最终裁定:如果认定为同一排放源,Starmind 的时间表会被拉长,也会让其他园区重新评估混合供电的设计。
