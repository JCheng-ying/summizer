# AI agent swarm startup All Purpose raises $180M from prominent investors
https://siliconangle.com/2026/12/15/ai-agent-swarm-startup-all-purpose-raises-180m-from-prominent-investors/

这笔融资背后的命题是:AI 的下一阶段不一定是"一个更大的模型",而可能是"一群模型被组织起来协同工作"。如果这个判断成立,那么价值会从单个模型本身,部分转移到组织多个模型、工具和记忆系统的那一层——也就是 agent 集群的编排和工程化。

文章指出,AI 初创公司 All Purpose Inc. 宣布获得 1.8 亿美元融资,估值超过 10 亿美元。据《华尔街日报》报道,这笔钱分三轮募集,最近一轮 A 轮由 NEA 领投,投资方还包括 Mozilla Ventures、Databricks 联合创始人 Ion Stoica、Palo Alto Networks CEO Nikesh Arora 以及二十多位其他投资人。公司 CEO 是 Andrew Schoen,CTO 是马里兰大学计算机科学教授 Furong Huang,创始团队里还有来自 Google、IBM 等公司的前员工。值得注意的一点是,Schoen 本人就是 NEA 的合伙人,而 NEA 又领投了这一轮,这是一层明显的利益关联,估值数字也只来自公司和媒体报道,没有更多财务信息。

文章介绍,All Purpose 的业务是帮助企业构建 AI agent 集群(swarm),它的研究人员会为每个客户的集群寻找大语言模型、工具和 harness 的最优组合。文章对 harness 的解释是:由开发者提供的一组文件,用来引导 agent 的工作,并且可以降低推理成本——比如一个负责排查服务器故障的 agent 集群,可以预先配备一组错误诊断脚本,这样就不必每个项目都重新生成一遍排查流程,从而节省相应的 token 消耗。除此之外,公司还要优化集群的其他组成部分,可以拆成三块:第一是 agent 存放数据的记忆系统,第二是 agent 之间共享数据的通信协议,第三是让人类能够监督模型的机制。

公司计划在商业项目之外并行做 AI 研究,重点有两个方向:一是集群规模扩大时 agent 之间如何协调工作,二是集群里会出现哪些错误,特别是一个 agent 犯的错如何影响其他 agent 的工作——把错误的传播路径摸清楚,修起来才更容易。Schoen 的表述是,他们设想的未来是多种形式的智能各自因其独特优势被看重,并被部署在比今天"单一整体模型范式"更安全、更有能力的系统里。融资将用于扩充研究和部署团队、购买更多计算基础设施、开展学术合作,以及和一小批设计合作伙伴(通常是帮助打磨产品的早期客户)一起工作。

个人看法:这篇和今天写的 [AI agents are running into a busywork problem](2026-12-15-ai-agents-are-running-into-a-busywork-problem.md) 放在一起读很有意思。那篇里 Anthropic 自己的数据说明,agent 数量上去以后,瓶颈立刻变成组织问题——一个 agent 团队一天发起 61,435 次许可请求,多加 agent 反而变慢;而 [Import AI 475 里 Toby Ord 的 swarm scaling 分析](2026-10-14-import-ai-475-swarm-scaling-google-deepmind-watermarks-biology-and-the-ai-scienc.md) 也指出,agent 数量扩大 10 倍,效果只有 3 到 5 倍,协调"税"随规模累积。All Purpose 要研究的"集群扩大后如何协调"和"错误如何在 agent 之间传播",恰好就是这两篇文章指出的瓶颈本身。所以投资逻辑可以这样理解:这笔钱押注的不是"agent 越多越好",而是"谁能把 agent 之间的协调税降下来"。

按照"先找瓶颈再找解决瓶颈的那一层"的思路,AI 板块里受益的层次会是:第一层仍然是算力,不管集群协调得好不好,多 agent 系统的 token 消耗天然高于单 agent,而 All Purpose 自己也说要拿融资去买计算基础设施,Nvidia 和各家云厂商是确定性受益方;第二层是编排和数据平台,Databricks(联合创始人 Ion Stoica 个人参投)、之前写过的 [LangChain](2026-11-13-ai-agent-startup-langchain-hits-3b-valuation.md) 这类提供 agent 框架、记忆和数据底座的公司;第三层是 agent 安全和监督,Palo Alto Networks CEO 个人参投、All Purpose 强调人类监督机制,都说明多 agent 系统的错误传播和权限问题会成为企业采购时的硬门槛。但也要看到,1.8 亿美元、10 亿美元估值对一家还处在"设计合作伙伴"阶段、没有公开产品和收入的公司来说,更多是对团队和方向的定价,而且领投方和 CEO 之间存在关联。现在还早,值得关注的是它第一批设计合作伙伴的落地案例里,能不能拿出"集群比单模型更便宜或更可靠"的量化结果。
