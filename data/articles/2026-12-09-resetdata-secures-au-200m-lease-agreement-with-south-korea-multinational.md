# ResetData secures AU$200m lease agreement with South Korea multinational
https://www.datacenterdynamics.com/en/news/resetdata-secures-au200m-lease-agreement-with-south-korea-multinational/

这篇文章讲的是澳大利亚"主权 AI 算力"商业模式的一份具体合同。它背后的问题是:中等规模的 GPU 云能不能靠"电力 + 机房 + 资金 + 客户"的一体化打通商业闭环,而不是只靠政府补贴撑着。

文章指出,数据中心和云公司 ResetData 与一家"领先的投资级韩国上市跨国公司"签订了约 2 亿澳元(约 1.32 亿美元)的租赁协议,为期约三年,初始部署 2MW 的 Nvidia B300 GPU,位于澳大利亚的 AIF6 数据中心,预计 2027 年 2 月开始运营。信息来自 ResetData 的母公司 Centuria Capital Group 的公告,Centuria 将额外提供 8,000 万澳元资本为这次部署出资。此外,AIF1 二期的 Nvidia H200 部署预计 FY2027 第三季度投运,公司正和多家客户洽谈;Innovation Victoria 作为 ResetData 澳大利亚 AI 增长计划的基础合作伙伴,签了一份最高 5,000 万澳元的三年合同,为维多利亚州符合条件的机构提供主权 AI 基础设施的资助访问。Centuria 年报提到,FY2027 要扩大 AIF1、交付 AIF3 和 AIF6,推进第三方和自有电力合计 250MW 以上的 AI Factory 与数据中心容量;ResetData 和 CDC Data Centres 签了主服务协议,初始分配 7MW;Centuria 还锁定了 2028 年交付的 72MW 发电机组,并有可能再加速 30MW,称这能把部署时间表提前约两年。

把这个合同拆开算一下会更清楚:2 亿澳元对应 2MW、三年,相当于每 MW 每年约 3,300 万澳元收入,这是 GPU 算力租赁的价格,而不是传统机房的托管价格,所以 Centuria 需要额外拿出 8,000 万澳元来买 B300。这也说明合同的风险主要在 GPU 资产的折旧上:三年合同到期时,B300 是否还能以合理价格续租,是这类模式能否盈利的关键。

个人看法:先找瓶颈。文章里最有信息量的其实不是这份合同,而是 Centuria 说"锁定长交付周期的发电机组能把部署时间提前约两年"。这和我们反复看到的结论一致:AI 算力扩张的硬约束是电力设备的交付周期,不是 GPU。所以受益的层次会是:第一层是发电机组和电力设备厂商(年报没有点名供应商,但这一层通常是燃气发电机组和往复式发动机厂商如 Caterpillar、Cummins、Wärtsilä 这类),它们的订单已经排到 2028 年;第二层是 NVIDIA,B300 和 H200 都是它的产品,主权 AI 需求是它在美国以外的重要增量;第三层是 ResetData 这种区域性 GPU 云,它们靠绑定本地政府项目和投资级企业客户获得信用。和之前 [Sharon AI 在澳大利亚为 ESDS 部署 8,208 块 GPU](2026-11-26-8-208-gpus-deployed-by-sharon-ai-for-esds-software-solution-in-australia.md)、[AirTrunk 与 European Energy 签 1GW 能源协议](2026-11-13-airtrunk-signs-1gw-energy-deal-with-european-energy-australia.md) 放在一起看,澳大利亚正在形成从超大规模到中小型 GPU 云的多层次算力市场,但 [昆士兰推迟评估 Anthropic 的 1.4GW 数据中心](2026-12-03-australia-s-queensland-delays-assessment-of-proposed-1-4gw-anthropic-data-center.md) 也说明当地审批同样在收紧。

我会把它挂在 AI 板块和能源板块:AI 板块是因为一家投资级跨国企业愿意签三年 B300 算力合同,说明企业端的 GPU 需求是真实付费的;能源板块是因为自建 72MW 发电、提前两年上线的逻辑,再次证明电源才是部署速度的决定因素。但合同只有 2MW,客户身份没有公开,金额来自母公司公告,还谈不上验证了商业模式。值得跟踪的是 AIF1 二期 H200 能否按时找到客户,如果 H200 这种上一代卡的容量难以出租,就说明区域 GPU 云的折旧风险在上升。
