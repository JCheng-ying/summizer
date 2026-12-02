# Starburst targets AI agent query bottlenecks with vectorized execution engine
https://siliconangle.com/2026/12/02/starburst-targets-ai-agent-query-bottlenecks-with-vectorized-execution-engine/

这篇是 Starburst 的产品发布报道,性能数字都来自公司自测,应按未经独立验证处理。但它背后的命题值得记下来:AI Agent 正在改变企业数据的消费方式,过去是人看仪表盘、一次发一条查询,现在是一个 Agent 为了完成一个任务连续发出一串相互依赖的查询,多个 Agent 同时运行时,查询引擎的效率就直接决定了 Agent 完成任务的速度。也就是说,Agent 时代的瓶颈不只在 GPU 上的推理,还在 CPU 上的数据检索。

文章指出,Starburst 推出了重新设计的查询引擎 Starburst Nitro,它基于开源分布式 SQL 引擎 Trino,公司称在 Apache Iceberg 查询上最多比开源 Trino 快三倍、CPU 时间减半,计划 2027 年初开放私有预览。技术核心是向量化执行:处理器不是一行一行顺序处理数据,而是一次对一批数据做同一个操作,利用现代 CPU 能同时对多个数值执行相同指令的能力。在此之上,Nitro 做了三件事来减少计算开销:第一,在支持的执行阶段始终保持紧凑的数据表示;第二,避免重复处理相同的值;第三,复用内存而不是不断重新分配。它优化的是存储在 Parquet 列式格式里的 Iceberg 表上的常见操作,包括扫描、过滤、聚合、连接、排序和窗口函数。

文章特别强调了一点:和基于缓存的优化不同,Nitro 的提速不依赖于查询是否执行过。这对 Agent 尤其重要,因为 Agent 经常生成从未出现过的新查询,缓存命中率天然很低。Starburst CTO、Trino 联合创始人 Martin Traverso 的说法是,每个 Agent 任务都是一串查询,所以引擎效率会被层层放大。部署上,客户不需要改 SQL、迁移数据或替换安全控制和连接器,Nitro 不支持的操作会在同一条查询里自动退回标准引擎。文章还提到,Starburst 正和 Nvidia 合作为 Vera CPU 优化 Nitro,公司自报的 TPC-H 测试中,在 Vera 上比标准引擎耗时少 54%、CPU 时间少 68%;此前它在 10 月发布了 GPU 原生分析引擎 Torin,称在 Nvidia RTX Pro 6000 Blackwell GPU 上最多提速七倍,现已正式可用;它还在评估把 Nvidia 的 Kumo 开放基础模型和 Agent 技能集成进自己的 AI Data Agent,用于客户流失预测、销售线索评分和欺诈检测这类预测任务。

个人看法:这和之前那篇 [AMD 推出面向 AI Agent 负载的 Epyc 6 处理器](2026-11-10-amd-introduces-epyc-6-processors-for-ai-agent-workloads.md)是同一个判断的两面:Agent 让 CPU 重新变得重要。推理在 GPU 上跑,但 Agent 的每一步"工具调用"——查数据库、跑 SQL、读文件——大多落在 CPU 上,所以 Nvidia 才会推 Vera CPU,AMD 才会专门给 Agent 负载做 Epyc。Starburst 这次的意义是把同样的逻辑推到软件层:在 CPU 数量一定的情况下,让每条查询少用一半 CPU,等价于给 Agent 扩容。[Nvidia 预览 Nemotron 推理与决策模型](2026-12-01-nvidia-previews-new-nemotron-reasoning-decision-models.md)那篇里提到的 Kumo,这次也出现在 Starburst 的集成计划里,说明 Nvidia 正在把"模型 + CPU + GPU"一起往企业数据栈里推。

按"先找瓶颈"的思路,企业 Agent 落地当下卡住的是三件事:数据能不能被实时访问(遗留系统)、查询够不够快够便宜、结果能不能被信任。Starburst 解决的是第二件。受益的层次大概是:第一层仍然是算力硬件,但这里是 CPU 而不只是 GPU,Nvidia(Vera)、AMD(Epyc)、以及云厂商自研的 Arm 服务器芯片都在这一层;第二层是开放数据湖格式和查询引擎,Iceberg 正在成为 Agent 访问企业数据的事实标准,Starburst、Databricks、Snowflake 这些围绕 Iceberg 竞争的数据平台会因为 Agent 带来的查询量增长而受益,但它们之间的竞争也会更激烈;第三层才是 Agent 应用本身。这条新闻主要落在 AI 板块,并且偏基础软件层,不是终端应用层。

需要保留的判断是,三倍提速和 CPU 减半都是公司自测,TPC-H 是标准化基准,和真实 Agent 生成的杂乱查询差异很大,而且 Nitro 要到 2027 年初才开放私有预览,现在只能观望。值得关注的信号是第三方基准测试结果,以及 Databricks、Snowflake 是否会以同样"面向 Agent 查询"的说法推出对应产品——如果几家都开始这么讲,说明 Agent 带来的数据查询量增长是真实的需求,而不是营销口径。
