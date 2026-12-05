# F5 to acquire AI agent security specialist Zenity for $700M
https://siliconangle.com/2026/12/04/f5-to-acquire-ai-agent-security-specialist-zenity-for-700m/

这篇文章背后的命题是:AI agent 的安全正在从一个独立的初创赛道,变成传统网络和安全大厂必须补齐的一块。当企业开始让 agent 自己调用工具、读写数据库,"谁在监管 agent 的每一步动作"就成了安全预算里的新科目,而大厂选择用收购而不是自研来抢时间。

文章指出,纳斯达克上市的 F5 将以约 7 亿美元收购 Zenity,据 CTech 这比 Zenity 上一轮估值高 2 亿美元,F5 用 5 亿美元贷款和自有现金支付。Zenity 的平台做几件事:第一是自动发现企业网络里的所有 AI agent,记录它们的配置、能调用的工具和处理的数据;第二是找出弱点,比如运行在不安全基础设施上的 agent,或者权限过宽的 agent——例如只需要读权限却能修改数据库;第三是策略执行,管理员用自然语言描述要阻止的行为,内置 AI 助手把它们转成安全规则,并在新增应用时自动更新,每个 agent 动作都要对照规则检查,按严重程度要么拦截单个动作、要么直接关停 agent;第四是审计,记录导致违规的每一步推理过程,以及发起 agent 的应用和用户会话。F5 CEO François Locoh-Donou 的说法是,Zenity 知道每个 agent 本应做什么,F5 已经在保护 agent 依赖的应用、API 和模型。F5 计划把 Zenity 与自己的网络和安全软件整合,并用自身产品的网络遥测数据增强 Zenity 的检测模型。

财务影响也写得很清楚:整合投入会压低利润率,F5 把全年调整后 EPS 指引中值下调 4.1%,预计 2029 财年恢复利润率增长;同时把全年收入增长指引上调 1 个百分点至 9%-10%,理由是 Zenity 贡献的 2,000 万美元和对 2027 年更好的可见度。交易预计明年 4 月完成。文章把它放进安全行业的整合潮:CrowdStrike 11 月同意以 439 亿美元收购 Zscaler,再早一周 Palo Alto Networks 宣布以 45 亿美元收购 Applied Compute。

这和 [CrowdStrike to buy Zscaler in record-setting $43.9B cybersecurity deal](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md)、[Palo Alto Networks bets $4.5B on AI startup Applied Compute as earnings top forecasts](2026-11-18-palo-alto-networks-bets-4-5b-on-ai-startup-applied-compute-as-earnings-top-forec.md) 是同一条整合线,也和 [AI agents leaked confidential data in 87% of 100 test runs, Cyberhaven finds](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md) 里 agent 泄露数据的问题直接对应——Zenity 卖的就是那个问题的解法。

个人看法:先找瓶颈。企业 agent 大规模部署现在卡住的不是模型能力,而是"敢不敢给它权限"。今天 [OpenAI is restricting its independent evaluators, Apollo Research exec says](2026-12-04-openai-is-restricting-its-independent-evaluators-apollo-research-exec-says.md) 讨论的是模型层面能不能验证不越界,而 Zenity 解决的是企业自己这一侧:不管模型本身对齐得怎么样,至少在执行层面把权限收窄、把每一步记下来。目前看 agent 安全有三种做法:1.在模型里做(模型公司自己的分类器和监控);2.在身份和权限层做(给 agent 发身份、最小权限);3.在网络和运行时做(F5 + Zenity 这种,看流量、看动作、实时拦截)。第三种的好处是与模型厂商无关,企业同时用 OpenAI、Anthropic 和开源模型时也只需要一套。

从 AI板块 的分层看:第一层仍然是模型和算力,agent 越多 token 越多;第二层是 agent 治理和安全,这一层正在被平台型安全公司快速收编,独立初创的退出路径就是被收购,估值溢价(这次比上一轮高 2 亿美元)说明买方愿意为时间付钱;第三层是网络基础设施公司,F5 本来卖负载均衡和应用交付,现在用 agent 安全给自己加一个新叙事。但 F5 自己也承认利润率要到 2029 财年才恢复增长,说明这个市场现在还是收入很小的早期阶段(Zenity 只贡献 2,000 万美元)。值得关注的是明年 4 月交割后整合产品的推出,以及其他网络厂商会不会跟进类似收购。
