# US House passes bill to overhaul federal permitting and make data centers cover generation and transmission costs
https://www.datacenterdynamics.com/en/news/us-house-passes-bill-to-overhaul-federal-permitting-and-make-data-centers-cover-generation-and-transmission-costs/

这是 [参议院 11 月通过 BAAJA](2026-11-20-us-senate-passes-bill-requiring-data-centers-to-pay-more-for-grid-infrastructure.md) 之后的下一步:众议院也通过了,法案只差总统签字。这意味着"AI 数据中心的电网成本由谁来付"这个问题,第一次要以联邦法律的形式落地,而且落地的版本比参议院当时的文本更严格。

文章指出,《两党美国可负担性与就业法案》在众议院以 249 比 176 通过,接下来提交特朗普总统签署,总统已表示会签署、不会否决。法案最初由 Martin Heinrich、Mike Lee、Shelley Moore Capito 和 Sheldon Whitehouse 四位参议员在 9 月底提出,目标是解决美国能源基础设施的几个长期瓶颈:简化联邦环境审查和许可、加快输电建设、推动新发电部署、减少电力和输电项目因诉讼产生的延误。具体内容包括扩大 FERC 对部分州际输电项目签发建设许可的权力,取消非联邦土地上陆上油气钻探的许可要求,加快可再生能源、地热、水电和海上能源项目。

针对数据中心的条款可以拆成四点。第一,FERC 要修改输电定价政策,符合条件的数据中心不仅要为使用现有输电设施付费,还要承担为满足其用电需求而产生的增量成本。第二,修改《联邦电力法》,防止其他零售电力用户补贴数据中心的增量成本,范围覆盖输电、发电、储能和配电基础设施。第三,州可以在这个最低要求之上加码,向数据中心收取高于服务成本的费用,多出来的收入用于降低其他用户的电价。第四,也是这一版最关键的变化,删掉了 20MW 的门槛,零售保护规则覆盖所有数据中心,不论规模大小。文章还提到,北卡罗来纳州最近刚获批为大负荷数据中心设立新的费率类别,此前弗吉尼亚、俄亥俄、俄勒冈等州已经实施了类似规则。

把这份法案和前几天的 [H.R. 8033 无害数据中心法案](2026-12-01-us-representatives-introduce-bill-to-give-federal-regulators-data-center-rate-cl.md) 放在一起看,差别就清楚了:BAAJA 仍然是一个交换,数据中心多付钱,换来输电和发电审批提速、诉讼减少;而去掉 20MW 门槛、并明确"增量成本不得转嫁"之后,这个交换里"付费"那一半比参议院最初的版本更重了,已经在向 H.R. 8033 的"全部增量成本自担"靠拢。

个人看法:用"先找瓶颈,再找解决瓶颈的那一层"来拆,这份法案同时动了两个瓶颈。第一个是物理瓶颈,也就是输电线和并网审批太慢,这一点和 [PJM 计划把并网时间缩短到 12 个月](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md) 是同一个方向,FERC 拿到州际输电许可权,针对的正是跨州输电线经常被单个州卡住的问题。第二个是社会许可瓶颈,也就是社区不愿意让数据中心推高自己的电费,法案用"数据中心自己付"来换取社区不再反对。

所以对能源板块是偏利好的,但受益层次要分清:第一层是电网建设,包括变压器、高压开关、输电工程,比如 Quanta Services、GE Vernova、Hitachi Energy、Eaton,审批提速直接转化成订单节奏;第二层是发电侧,天然气、地热、水电、海上能源审批都会更快,燃气轮机和地热开发商受益;第三层是表后电源,包括燃料电池、现场燃气发电、储能,因为当数据中心必须为电网升级全额买单时,自建电源的相对经济性会变好,这和之前 [Anthropic 签 34 亿美元燃气发电机协议](2026-11-09-anthropic-signs-3-4bn-gas-generator-deal-to-support-1-7gw-of-data-center-power.md)、[Quanta 与 Bloom Energy 的燃料电池微电网](2026-11-26-quanta-inks-367m-deal-with-bloom-energy-for-two-fuel-cell-anchored-microgrid-sys.md) 是同一个逻辑。对 AI 板块则是中性偏利空的成本项:数据中心运营商和背后的超大规模云厂商的单位电力成本会上升,而且现在连小型设施也逃不掉,对中小型托管商和边缘数据中心的影响反而比对超大规模园区更明显,因为后者本来就已经在很多州被单独定价了。

不过法案落地之后还需要 FERC 写具体的定价规则,"增量成本"怎么计算、怎么分摊,才是真正决定数据中心每兆瓦多付多少钱的地方。现在只能说方向确定了,值得跟踪的是 FERC 后续的规则制定时间表,以及各州有没有利用"可以加码"的条款对数据中心额外收费。
