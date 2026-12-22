# DataOne hit with $2m fine for operating gas generators at Vineland, New Jersey, data center without a permit
https://www.datacenterdynamics.com/en/news/dataone-hit-with-2m-fine-for-operating-gas-generators-at-vineland-new-jersey-data-center-without-a-permit/

过去两年 AI 数据中心抢时间的常用办法是"先用现场燃气发电顶上,等电网或永久电源到位再换"。这篇文章的重要性在于,它给这种办法标出了代价:罚款本身不大,真正有分量的是监管给临时发电设了一个关停日期。如果其他州也这样做,"先运行、后补许可"就不再是一条可以默认使用的捷径。

文章援引 WHYY News 的报道指出,DataOne 为 Nebius 开发的新泽西 Vineland 数据中心(300MW)因为在没有许可的情况下运行 62 台天然气发电机,被环境监管部门处以超过 200 万美元的罚款,州官员称这是数据中心受到的最大罚单之一。事情的经过是,州环保部门 7 月现场检查时就看到了发电设备,8 月媒体 Floodlight 公开了影像,显示至少 45 台在无证运行,当时的报道称 DataOne 连许可申请都没有提交。

处罚可以拆成三部分。第一是现金,DataOne 需要立即支付 48.6 万美元。第二是约 140 万美元用于周边社区的环境治理项目。这两项相加约 189 万美元,和"超过 200 万"的说法略有出入,原文没有解释差额。第三是停机时间表,现场已经拆走 4 台,剩下 58 台里有 16 台必须在 1 月 1 日前停止运行,全部发电机要在 4 月 16 日前停下。DataOne 的回应是,这些发电机只是部署 Bloom Energy 燃料电池之前的过渡措施,但文章指出公司没有给出燃料电池的明确部署时间。

个人看法:这篇要接着之前的两篇看。[Nebius 三季报那篇](2026-11-12-nebius-tests-the-neocloud-playbook-with-40-billion-in-planned-spending.md)提到,Vineland 站点从临时发电转向燃料电池,已经让约一半的微软容量推迟到 2027 年二季度,合同里还有延迟罚款和宽限期后的终止条款,当时报道的罚款是 110 万美元;[12 月居民起诉那篇](2026-12-17-microsoft-data-centers-in-new-jersey-and-france-face-lawsuits.md)则是噪声问题。现在罚款数字变大,又多了一个硬性的截止日。对 Nebius 来说,200 万美元和最高 194 亿美元的微软合同相比可以忽略,但 4 月 16 日正好落在二季度刚开始的时候:如果燃料电池届时没有接上,中间就可能出现供电缺口。这是我根据两篇文章的时间点做的推断,原文没有谈到对微软交付的影响。

先找瓶颈。这里卡住的不是发电设备,62 台机器已经在现场运行了,缺的是合法运行的资格和替代电源的到位时间。这和[排放监测那篇专栏](2026-11-21-securing-the-turbine-is-only-half-the-battle-the-emissions-monitoring-path-to-da.md)的观点对上了:设备可以加钱买,许可和认证的时间很难压缩。按这个思路,受益的层次会是:第一层是更容易拿到空气许可的现场电源,Bloom Energy 是这个项目里直接的替代方案,[SpaceX 在 Starbase 的燃料电池计划](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md)也是先提交许可申请再动工,不过燃料电池多数仍然烧天然气,同样要走审批;第二层是储能和并网设备,能缩短对临时发电机的依赖;第三层是许可咨询、排放监测这类小环节,需求由监管强制拉动。相对承压的是移动式燃气发电机的租赁模式,以及把供电外包给第三方、自己又背着交付日期的 neocloud。

落到板块上,能源板块是结构性利好,机制是监管把需求从无证的临时燃气机组推向有许可的燃料电池、储能和电网接入。AI板块是小幅利空,因为算力上线的时间会更受许可约束,需求本身没有变化。

单张罚单还不能说明监管已经全面收紧,而且新泽西州长在声明里明显把它当作 AI 和数据中心监管的政绩。值得关注的是 1 月 1 日第一批 16 台是否如期停下,以及 DataOne 或 Bloom 会不会在 4 月之前公布燃料电池的投运时间。
