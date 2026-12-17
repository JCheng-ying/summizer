# Databricks raises $4B following latest revenue growth milestone
https://siliconangle.com/2026/12/16/databricks-raises-4b-following-latest-revenue-growth-milestone/

这篇文章背后更大的命题是:企业 AI 的价值究竟沉淀在哪一层。之前很多讨论都在担心企业 AI 转型落地不顺、AI 软件层赚不到钱,而 Databricks 给出的答案是——模型本身会商品化,真正有粘性的是企业的数据和"业务语义",也就是让 AI agent 理解"这家公司说的调整后利润到底是什么"的那一层上下文。如果这个判断成立,企业 AI 的主要受益者会是数据平台,而不是单一模型或单一应用。

文章指出,Databricks 以 2360 亿美元估值完成了 40 亿美元融资,距离上一轮数十亿美元融资只有四个月。上一轮时公司披露 ARR 超过 70 亿美元,现在 ARR 已经超过 80 亿美元,第三季度同比增速超过 70%。本轮由 TPG 领投,T. Rowe Price、Clearlake 和 J.P. Morgan 共同领投,另有约二十多家机构参与。这里的数字来自公司自己的披露,Databricks 尚未上市,没有经审计的公开财报可以核对。

Databricks 的平台让企业分析业务数据,同时把数据清洗、训练 AI 模型、做仪表盘等相邻工作也整合进来,新近推出的 Lakewatch 还把数据处理能力用在了检测网络攻击上。文章提出,这笔钱主要用于加强两个组件:Genie 和今天发布的 Unity Ontology。Unity Ontology 解决的问题很具体:AI agent 遇到含义模糊的业务术语时会出错,比如分析师让 agent 算"调整后盈利预测",agent 不知道该剔除哪些科目,因为每家公司算法不同。Unity Ontology 让企业建立公司内部业务术语的标准化定义,agent 依据这些定义理解提示词,输出质量随之提高。它是原有产品 Genie Ontology 的新版本,新增的能力是 AI agent 可以通过 MCP 连接反过来往业务定义库里贡献知识,支持 Claude 这类独立聊天机器人,也支持嵌在业务应用里的 agent。配套的 Ontology Manager 已经正式上线,用来集中审核和修正定义,内置的 Genie Code 助手会建议数据修改并自动完成部分编程工作。Genie 产品线还包括面向非技术员工的通用 Genie,以及针对特定任务定制的 Genie Agents。CEO Ali Ghodsi 的说法是,从 AI 中获得价值的最好方式是部署一个"横向上下文层",提升全公司所有 AI 的质量和效率。他还对华尔街日报表示,新资金可能用于收购网络安全和垂直行业软件领域的初创公司。

个人看法:这篇和之前写过的 [Snowflake 营收增长和指引超预期](2026-12-02-snowflake-s-shares-surge-as-strong-revenue-growth-and-guidance-outweigh-earnings.md)、[Dell 在企业 AI agent 和数据之间放一个统一网关](2026-11-17-dell-puts-a-single-gateway-between-enterprise-ai-agents-and-the-data-they-crave.md) 可以串成一条线:企业 AI 的瓶颈正在从"模型够不够聪明"转向"agent 能不能正确地拿到并理解企业自己的数据"。目前来看解决这个瓶颈有三种方式:1. 数据平台自己往上长,Databricks 的 Unity Ontology、Snowflake 都在做,优势是数据本来就在它们那里;2. 基础设施厂商从下往上做数据访问网关,比如 Dell 那篇;3. 以本体论(ontology)为核心卖点的应用平台,Palantir 是最典型的例子,而 Databricks 这次直接用"Ontology"命名产品,和 Palantir 的正面竞争会更明显。

从"先找瓶颈再找解决瓶颈的那一层"来看,70% 以上的增速说明企业确实在为"让 AI 能用自己的数据"付钱,这一点可以部分回应"企业 AI 转型失败"的担忧——至少在数据和上下文这一层,钱是真实流动的。受益的层次会是:第一层仍然是云和算力,Databricks 运行在 AWS、Azure、Google Cloud 之上,它的 ARR 增长会转化为云厂商的计算消耗,底层的 NVIDIA GPU 和数据中心同样受益;第二层是数据平台本身,Databricks 未上市,二级市场能直接对应的是 Snowflake 这类同业,行业整体的估值锚会被 2360 亿美元这个数字往上拉;第三层是协议和连接层,MCP 被 Databricks 明确用作 agent 与业务定义库之间的接口,说明这个开放协议在企业侧的渗透在加深,模型厂商(包括 Anthropic)因此更容易进入企业数据场景;第四层是被收购的对象,Ghodsi 点名的网络安全和垂直软件初创公司可能迎来并购退出。这对 AI 板块是利好,但要明确是利好"数据与上下文层 + 底层算力",而不是泛泛地利好所有 AI 应用。

需要提醒的是,四个月内连续两轮大额融资、估值跳到 2360 亿美元,一部分是对增长的定价,一部分也是一级市场对 AI 资产的追捧,风险在于这类私募估值缺乏公开市场的纪律。值得跟踪的信号是 Databricks 是否启动 IPO、以及它在网络安全方向的第一笔收购——前者会给整个数据平台赛道一个公开定价,后者能看出它是不是真的要从"数据平台"扩成"企业 AI 操作层"。
