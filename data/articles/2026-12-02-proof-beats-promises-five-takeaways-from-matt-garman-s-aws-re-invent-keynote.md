# Proof beats promises: Five takeaways from Matt Garman’s AWS re:Invent keynote
https://siliconangle.com/2026/12/02/proof-beats-promises-five-takeaways-from-matt-garmans-aws-reinvent-keynote/

(说明:这是 ZK Research 分析师 Zeus Kerravala 为 SiliconANGLE 写的 re:Invent 主题演讲点评。SiliconANGLE 文末推广 AWS Marketplace 购买链接,和 AWS 有商业关系;文中的产能、芯片部署速度、客户准确率提升等数字都来自 AWS 台上的说法,未经独立验证。Greenlight、Ergo、DuckDB、AWS Context 这几项产品已经在 [Garman 专访](2026-12-01-exclusive-aws-ceo-matt-garman-reveals-the-next-cloud-platform-shift-ai-agents-be.md) 和 [Amazon 发布开源权重模型 Ergo](2026-12-01-amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust.md) 里写过,这里只展开新增的信息。)

这篇点评把整场两个多小时的演讲归结成一句话:在 agent 时代,赢家是能"证明"而不是"承诺"的厂商。我觉得它背后真正的命题是,企业 AI 的瓶颈已经从"模型够不够聪明"转移到了两件更物理、更制度化的事情上——一是 agent 长链条执行时的可靠性能不能被证明,二是算力能不能被稳定地拿到。前者决定企业敢不敢上生产,后者决定上了生产之后成本能不能控制住。

文章指出,演讲里最有意思的一页幻灯片是一道数学题:agent 是循环执行的,小的错误率会复合累积,Garman 的原话是"0.1% 的错误率经过 1,000 次循环,成功率只剩约 35%"。这个数字可以验算:0.999 的 1000 次方约等于 0.368。它精确地说明了为什么聊天场景里几乎感觉不到的错误率,到了 agent 场景会变成致命问题——单步可靠性和整条任务的可靠性是指数关系,不是线性关系。AWS 的回应是一套叫 Trust in Depth 的分层框架,核心是用自动推理强制执行规则的 Greenlight,配合给每个 agent 一个可验证身份的 IAM for agents,以及持续收集审计证据的 AWS Assurance。文章引用了 Allianz 首席运营官的一句话作为总结:agent 行动之前要回答两个问题——它被允许做什么,你能不能向审计师证明;"prompt 不是控制,policy 才是"。作者的判断是 Greenlight 是这次最具战略意义的发布,但也提醒它只能证明 agent 守了规矩,不能证明它把事情做好了,而且规则的质量取决于写规则的人。

第二个要点是产能已经成了竞争武器,这是专访里没有展开的新信息。文章指出 Garman 花了不少时间讲供应链:芯片和内存都很稀缺,本地部署服务器的成本已经涨了将近三倍;AWS 每 14 秒就在数据中心里装上一颗 AI 芯片,计划未来两年新增 200 万块 NVIDIA GPU,Bedrock 上大部分客户用量已经跑在自研的 Trainium 上。作者的评价很中肯:AWS 作为最大的云厂商当然会说现在自建不划算,但这不代表它说错了——对大多数公司来说,AI 基础设施的"自建还是购买"已经明确倒向购买,代价是依赖,当少数几家厂商控制算力入口时,产能本身就成了供应链风险,董事会应该要求供应商给出书面的产能承诺。

其余三点文章讲得比较快:第一,Amazon 用 Ergo 重回模型竞争,打的是价格牌,作者认为大多数企业 agent 工作不需要最聪明的模型,而需要够用、快、便宜的模型,因为 agent 消耗 token 的速度远超人类,Bedrock Gateway 和按用户预算也是为此服务;第二,数据栈正在为"非人类用户"重建,DuckDB 推出分布式版本 DuckDB Scales,AWS Context 正式可用,BBVA 在贷款风险评估上的 agent 准确率从原始数据下的 54% 提高到 89%,作者提醒这是一场对语义层的"圈地",客户要先问清楚这张上下文图谱能不能迁移;第三,安全变成了"机器速度"的对抗,2020 年全行业一年新增约 18,000 个漏洞,现在每个月就有这么多,AWS 的诱饵系统在漏洞披露后 90 秒内就记录到了利用尝试,OpenAI 的安全专用模型 GPT-6 Cyber 也上架 Bedrock。

个人看法:这篇我最想记下来的是"0.1% × 1000 次循环 = 35%"这个算式,因为它把 [style_reference 第五篇](../../style_reference.md) 那个 Stroop Test 的结论量化了——Transformer 在长任务里会逐步偏离目标,而 agent 的错误是复合的,所以单步准确率哪怕到了 99.9% 都不够。目前看解决这个问题有三种思路:1. 提高单步可靠性(更强的模型、更长的有效上下文,比如今天读到的 [Subquadratic 的 Savant](2026-12-02-subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reaso.md));2. 减少循环次数(更好的规划、把任务拆短);3. 在模型外部加确定性的护栏,让错误不至于造成后果——AWS 押的是第三种。三种路线并不互斥,但第三种最容易被大型云厂商做成平台功能。

另一个值得串起来的线索是产能。"本地服务器成本涨了近三倍"和之前读到的 [AI 服务器 OEM 因内存短缺涨价 45%](2026-11-23-ai-server-oems-hiking-prices-by-45-as-memory-shortage-bites-report.md)、[网络设备交付等待长达 18 个月](2026-11-30-ai-data-centers-force-network-operators-to-wait-up-to-18-months-for-equipment.md) 是同一个故事:瓶颈从 GPU 扩散到了内存、网络设备,最后传导到企业的自建成本上。按"先找瓶颈再找解决瓶颈的那一层"来拆,AI板块里的受益层次是:第一层是掌握稀缺零部件的上游,也就是 HBM 和 DRAM(SK hynix、Samsung、Micron)以及 GPU 本身(NVIDIA),200 万块 GPU 的两年采购计划是非常具体的需求信号;第二层是有能力自研芯片、把成本压下来的超大规模云厂商,Trainium 承担 Bedrock 大部分负载说明 AWS 的自研芯片已经不是 PPT,这对 Trainium 的代工和设计伙伴(TSMC、Marvell、Alchip)也是需求;第三层是正在解决"信任"瓶颈的治理和安全层,但文章也点出 AWS 想自己当安全厂商,包括管理其他云上的 agent,这会直接挤压在 Marketplace 上卖货的安全公司,所以这一层对独立安全厂商是喜忧参半。产能集中在少数云厂商手里这件事,对能源板块也是间接利好——每 14 秒一颗芯片最终都要变成电力需求,和 [AWS 印第安纳 70 亿美元数据中心](2026-11-16-aws-breaks-ground-on-7bn-data-center-in-indiana.md) 这类项目是同一条需求链。

不过要保持克制:点评文章本身偏向认可 AWS 的叙事,Greenlight 仍在预览阶段,BBVA 的准确率提升是 AWS 台上给的客户案例。值得跟踪的信号是 AWS 下一季财报里 Trainium 的规模化数据,以及企业是否真的开始要求云厂商给出书面产能承诺——如果"产能条款"开始出现在大合同里,就说明算力已经从商品变成了战略物资。
