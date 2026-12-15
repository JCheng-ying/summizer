# Neuralwatt says it can double inference capacity without new power plants — here’s how
https://techcrunch.com/2026/12/15/neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-heres-how/

这篇文章的命题是对"AI 算力 = 更多电厂"这条主线的一个反向押注:如果电力是 AI 扩张的瓶颈,那除了去找更多电,还有一条路是让每一度电跑出更多推理。Neuralwatt 的说法是,只靠软件就能在不增加功耗的前提下把推理容量翻倍。需要说明的是,"翻倍"和下面的试点数字都是公司自己的估计和自述,是 TechCrunch 独家报道里公司给出的说法,没有第三方验证。

文章指出,这个思路依赖一个物理特性:芯片的性能和能耗并不是同比例升降的,大多数芯片在部分负载下的能效远高于满负荷运行。Neuralwatt 利用这一点,让 GPU 的目标从"尽可能快"变成"尽可能节能"。因为推理请求量本身起伏不均,而且用户并不总是需要立即得到结果,所以可以在保证响应时间不超出服务承诺的前提下,把 GPU 降速省电。核心产品叫 Optimize,是一组定制的"功率调速器"(power governors),每 100 毫秒调整一次 GPU 的用电量,CTO Scott Chamberlain 的说法是它控制的是硬件的功耗—性能取舍。在与 Mercury Computing 和一家大型美国电力公司的实际试点中,整组服务器用电减少了 23.3%,公司称服务没有变慢。

文章还交代了几个背景。第一是融资:Neuralwatt 完成 700 万美元种子轮,由 Blue Bear Capital 领投,Powerhouse Ventures、Remarkable Ventures Climate、Translink Capital 和 Banyan Ventures 跟投。第二是产品线:除了 Optimize,还有帮助在现有数据中心部署 Optimize 的 Deploy,以及把 AI 请求路由到能效最高的数据中心的 Cloud。第三是定位:两位创始人在 Microsoft 相识,Chamberlain 在那里做过最早一批衡量计算和数据中心环境影响的方法;公司的目标是把万亿级超大规模云厂商内部使用的工具提供给更广泛的数据中心运营商,Chamberlain 称已经看到 Meta 和 Microsoft 公开表示在做类似的事情。文章同时提到,电力短缺已经是 AI 算力扩张的关键障碍,Amazon、Microsoft、Google 等在抢一切可能的电源,包括燃气轮机和改装的旧喷气发动机,后者还引发了诉讼。

个人看法:这篇和之前 [从插座到甲烷泄漏,每一点电力都被 AI 盯上](2026-11-18-from-store-outlets-to-methane-leaks-every-scrap-of-power-is-now-fair-game-for-ai.md)、[欧洲的 AI 雄心撞上电力瓶颈](2026-11-01-europe-s-ai-ambitions-are-hitting-a-power-bottleneck.md) 是同一个瓶颈的不同解法,和 [推理已占 AI 工作负载三分之二](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md) 也直接相关——正因为推理占比越来越高,而推理负载天然有波峰波谷和延迟容忍度,这种"按需调功耗"的方法才有空间;训练任务是满负荷长跑,就很难这样省。目前解决 AI 电力瓶颈的路径我会分成三类:1. 增加供给,建燃气、核电、储能,这是能源板块的主线;2. 提高单位能耗的算力,包括新芯片架构、光互联、液冷,这是硬件层的路线;3. 提高现有硬件的利用效率,也就是调度和功耗管理软件,Neuralwatt 属于这一类,之前 [Inco AI 用 agent 加速推理](2026-12-08-inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents.md) 也在这一层。第三类成本最低、部署最快,但天花板也最受限于负载特征。

先找瓶颈:电力是真瓶颈,但 23.3% 的试点节电和"容量翻倍"之间还隔着很大的距离,前者是一次试点的实测(公司自述),后者是外推到所有推理数据中心的估计。所以落到板块上要分开看。AI板块:受益的第一层是推理服务商和 neocloud,同样的电力接入下能卖出更多推理容量,直接改善单位经济;第二层是调度、编排和功耗管理软件这一层,包括 Neuralwatt 这类初创公司,以及 GPU 厂商自己的功耗管理工具,这和之前腾讯 ARGUS 那篇的逻辑一样——GPU 数量之外,管理 GPU 的软件越来越值钱;第三层仍然是 GPU 本身,能效提升会刺激更多推理需求,不会减少 GPU 采购。能源板块:我认为这类软件是边际中性偏轻微利空——如果真能在不加电的情况下扩容,对新增发电和电网接入的紧迫性会有所缓解;但从现实看,需求增长远快于这类优化能省下的部分,Chamberlain 自己也说超大规模厂商已经在做类似的事,而它们照样在抢燃气轮机,所以短期内不会改变能源这一层的确定性。

现在只是一笔 700 万美元的种子轮,只能观望。值得跟踪的信号是 Neuralwatt 能不能拿到一家 neocloud 或主机托管运营商的规模化部署,并公开在真实生产负载下节电比例和延迟 SLA 达成率——这比"翻倍"的口号更能说明这条路线的上限。
