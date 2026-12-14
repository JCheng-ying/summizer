# Shanghai Electric to develop solid state transformer solution for AI data center sector
https://www.datacenterdynamics.com/en/news/shanghai-electric-to-develop-solid-state-transformer-solution-for-ai-data-center-sector/

这条新闻篇幅很短,但它补上了固态变压器(SST)这条赛道上一直缺的一块拼图:中国的大型国有电力装备集团开始正式入场。过去一个月里,SST 的新闻几乎都是美国公司,如果中国这边的传统电力设备巨头也把 SST 当成 AI 数据中心的专门产品来做,意味着这个品类正在从个别厂商的差异化卖点,变成全球电力装备行业公认的下一代标准品。

文章指出,上海电气(Shanghai Electric)正在为 AI 数据中心开发一整套设备和集成系统,核心是固态变压器,由旗下的输配电集团负责,该集团副总裁李晓明表示近期会发布一款专门面向 AI 数据中心的 SST 样机。文章对 SST 的解释是:它用电力电子器件和高频变压器来变换和调节电能,替代传统的工频(低频)变压器;支持者认为它的优势有三点,第一是对功率流的控制更精细,第二是体积更小,第三是能直接在交流和直流之间转换——最后这一点对 AI 数据中心尤其关键,因为机柜供电正在往高压直流方向走。文章也列出了竞争格局:ABB、Vertiv、Eaton 等老牌电力设备商近几个月都发布了 SST 产品,新玩家则有 DG Matrix 和 Heron Power。

除了 SST,文章还提到上海电气计划在佛山投资 10 亿元人民币(约 1.49 亿美元)建设输配电产业园,产品包括 ±800kV 换流变压器;并且它最近和 DayOne 签了合同,为后者在芬兰拉赫蒂的超大规模数据中心园区供应高低压开关柜。

这一篇和之前写过的几篇是同一条线索的延续。[Tesla 发布 Powercore 固态变压器平台](2026-11-19-tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers.md) 那篇里,Tesla 把 SST 包装成绕开传统变压器最长四年交付周期的方案;[Intersect 与 Heron Power 签下 1.5GW 变压器供货协议](2026-11-17-intersect-signs-1-5gw-transformer-supply-deal-with-heron-power.md) 说明初创公司已经拿到了大单;[Vertiv 推出面向 AI 数据中心的中压 UPS](2026-11-23-vertiv-launches-medium-voltage-ups-for-ai-data-center-sector.md) 则是传统电源厂商在同一段供电链路上的另一种改造思路。现在上海电气入场,美国初创、美国科技公司、欧美老牌电力设备商、中国国企四类玩家都已经站到同一个品类里了。

个人看法:先找瓶颈。AI 数据中心的电力瓶颈有两段:一段是发电和并网(有没有电),另一段是中压到机柜的配电链路(电怎么进机柜)。SST 解决的是后一段,而这一段的具体约束是传统变压器的交付周期和多级变换带来的损耗与占地。所以要问的是:谁能把 SST 做到量产、可靠、价格可接受?从这个角度,受益的层次会是:第一层是 SST 上游的功率半导体,不管最后是 Tesla、ABB 还是上海电气的整机胜出,核心开关器件都是高压 SiC 和 GaN,这一层是相对确定的受益方——海外是 Wolfspeed、onsemi、Infineon、STMicro,中国本土则有三安光电、天岳先进这一类 SiC 产业链公司,中国厂商做 SST 大概率会优先采用国产器件;第二层是整机厂商,这一层竞争会很激烈,中国厂商的典型优势是成本和产能,劣势是在北美市场受到贸易和安全审查的限制,所以上海电气的 SST 更可能先服务中国和"一带一路"、欧洲的数据中心市场,和 ABB、Eaton、Vertiv 在美国本土的竞争重叠有限;第三层是 800VDC 机柜供电生态,服务器电源、母线和直流保护都要重新设计。

所以这篇主要利好能源板块,机制是 AI 负荷正在逼着配电设备换代,而电力设备是能源板块里最直接吃到 AI 资本开支的那一段;对 AI 板块是侧面印证——全球主要电力装备商都在为 AI 数据中心专门开发产品,说明他们对数据中心资本开支的持续性有信心。但要克制:上海电气目前只是"将要发布样机",没有给出功率、电压等级、效率等任何参数,也没有客户订单,和 Tesla、Heron Power 已经给出规格或拿到订单相比还处在更早的阶段。值得关注的是样机发布时的具体规格,以及它会不会和 DayOne 这类已有客户一起出现在第一个 SST 实际部署项目里。
