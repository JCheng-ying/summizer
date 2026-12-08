# Nvidia, Microsoft, OpenAI and Notion form AI data interoperability consortium
https://siliconangle.com/2026/12/07/nvidia-microsoft-openai-and-notion-form-ai-data-interoperability-consortium/

这条新闻篇幅不长,但背后的命题是:当企业里同时跑着很多个不同厂商的 AI agent 时,真正的摩擦已经不是"单个 agent 够不够聪明",而是 agent 之间能不能交接工作。如果上下文(context)能像文件一样在不同 agent 之间无损流动,agent 就从一个个封闭的应用,变成可以组合的流水线;反过来,如果交接一直要靠人工或者再调一次大模型来"翻译",那多 agent 协作的成本和出错率会一直压着整个应用层的落地速度。

文章指出,Microsoft、Nvidia、OpenAI 和 Notion Labs 今天成立了一个名为 Interoperable Context 的工作组,目标是降低在不同 AI agent 之间迁移上下文的难度。文章对"上下文"的界定比较宽:第一是 agent 处理的文件;第二是用户给出的、说明怎么处理这些文件的指令;第三是 agent 自己生成的输出;第四是 skills 和 plugins 这类开发者为扩展 agent 能力而做的技术资源。文章举的例子是,开发者可能想先用一个找漏洞的 agent 扫一遍代码库,再交给一个性能优化 agent,但前一个 agent 能理解的上下文,后一个不一定能处理。现在的解决办法有两种:一是人工把文件转成接收方支持的格式,费时且需要专门技能;二是交给另一个 AI 工具去转,文件大的时候成本可观,而且有幻觉风险。

文章提出,工作组的做法是为 agent 上下文制定通用文件格式,让源 agent 和目标 agent 都能直接读写,省掉中间的转换环节;同时优先采用 MCP 这类已经存在的、让 agent 以标准化方式访问数据的协议。四家公司在公开信里的说法是:已有标准就采用并扩展,没有的就随着 AI 发展一起制定。文章还回顾了几项相关标准:Microsoft 和 OpenAI 此前共同做了 Agent Plugins,这是一种 agent 插件的通用文件格式,插件里打包了用户指令、代码片段、应用集成等资源;OpenAI 主导了 AGENTS.md,用来存放编码 agent 的指令,比如应该用哪些开源库、跑哪些测试、输出什么格式。文章特别点出 Anthropic 没有出现在这个联盟里——而 MCP 和 Agent Skills 恰恰是 Anthropic 开发的,后者还是 Microsoft 和 OpenAI 那套 Agent Plugins 标准的基础规范。

个人看法:我觉得可以把 agent 之间的"接口层"现在的状态分成三层来看。第一层是工具/数据访问,这一层 MCP 已经基本成了事实标准;第二层是能力打包,也就是 skills、plugins、AGENTS.md 这类"怎么做某件事"的说明;第三层才是这次工作组瞄准的"工作中的上下文"——文件、中间产物、对话历史这些动态状态如何交接。前两层主要解决"一个 agent 能用什么",第三层解决的是"多个 agent 怎么接力",难度更高,因为它涉及权限、版本和数据归属。这和 [Salesforce gives AI agents identities of their own and a collective memory](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md) 里讨论的"谁来管理一群 agent 的记忆和权限"是同一个问题的两个方向:Salesforce 是想在自己平台内部做一层统一记忆,这个工作组则是想在平台之间定格式。今天上午写的 [Viktor](2026-12-07-ai-employee-startup-viktor-bags-100m-in-fresh-funding.md) 那类"组织共享数字员工"如果要跨系统干活,本质上也依赖这一层。

另外一个值得想的是参与者的组合。Notion 作为大量企业文档和知识的存放地,本身就是"上下文的源头",它加入说明工作组想把知识库纳入 agent 可直接读取的范围;Microsoft 和 OpenAI 有现成的应用和模型入口;Nvidia 不卖 agent,但 agent 之间交接越顺畅、多 agent 流水线跑得越多,推理调用量就越大。至于 Anthropic 不在其中,文章没有给出原因,我也不想过度解读——它可能只是时间问题,也可能反映了标准主导权的竞争。考虑到 MCP 本来就是各方都在用的底层协议,短期内更可能的结果是在既有协议上叠加新格式,而不是另起炉灶。

从投资角度,先找瓶颈:多 agent 落地现在卡住的不是模型能力,而是交接成本(人工转换或额外调用模型)和交接过程中的出错/幻觉风险。解决这个瓶颈的层次大致是:第一层是推理算力,交接成本下降意味着更多 agent 串联调用,Nvidia、AMD 以及 CoreWeave 这类推理云仍是最确定的受益方;第二层是存放上下文的数据平台和知识库(Notion、Microsoft 365 这类,以及 Snowflake、Databricks 这类企业数据平台),上下文格式标准化后,谁手里有高质量、结构化的上下文,谁就更容易被各家 agent 调用;第三层是围绕跨 agent 数据流动的权限、审计和安全工具——上下文能自由流动,也意味着敏感数据更容易被带到不该去的 agent 那里,这一层的需求会跟着起来。这些都落在 AI板块,而且主要是 AI 应用和数据基础设施这一侧,不直接影响硬件以外的其他板块。

现在只是一个工作组和一封公开信,还没有任何具体格式发布,能不能成为标准要看后续有没有更多厂商加入、以及第一版规范出来后主流 agent 产品是否真的支持。值得跟踪的信号是:第一版格式何时发布,以及 Anthropic、Google 等没有出现在名单里的公司会不会加入。
