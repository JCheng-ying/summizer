# AWS debuts new Amazon Bedrock tools for reducing inference costs
https://siliconangle.com/2026/12/01/aws-debuts-new-amazon-bedrock-tools-for-reducing-inference-costs/

这篇文章讲的是 AWS 在 re:Invent 上给 Bedrock 加的两个降推理成本的工具，背后的命题是：企业 AI 的主要矛盾正在从"能不能用上最强的模型"变成"用得起多少 token"，于是推理这一层开始长出自己的"财务和交通管理"软件，也就是谁能用哪个模型、每个请求该送到哪个模型去。

文章指出，第一个工具是 Amazon Bedrock Gateway，它不仅能管 Bedrock 上的模型，也能接其他厂商托管的大模型，甚至企业自己内部基础设施上跑的模型。管理员可以规定哪个员工能用哪个模型，并给用户和用户组分配预算；当某个用户快要触及公司设定的推理支出上限时，Gateway 会通知管理员或者直接屏蔽访问。它通过 AWS IAM 或 Okta、Microsoft Entra ID 这类身份服务来识别用户。AWS 首席 AI 与技术官 Matt Wood 在博客中写到，新的细粒度成本控制可以按模型、提供商、token 类型和身份来展示支出，对用 Bedrock AgentCore 构建的 agent，还能按 agent 和会话估算成本。第二个工具是智能路由（smart routing）：应用把推理请求发给 Bedrock 后，系统会找出最适合处理它的模型，把简单请求分给比前沿大模型便宜的轻量模型。文章认为企业理论上可以自己做路由器，难点在于各家实验室每几周就发新模型，每接入一个都要大量集成工作；AWS 称接入只需要很小的代码改动，并且比把所有请求都发给最强模型便宜最多 50%，还可以先以"影子模式"对生产流量试跑，看它会怎么分配再切换。两个工具目前都处于限量预览阶段。

个人看法：这和同一天 [Amazon 发布开放权重模型 Ergo](2026-12-01-amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust.md) 以及之前 [Token sticker shock pushes enterprises toward open-weight AI](2026-11-17-token-sticker-shock-pushes-enterprises-from-frontier-labs-toward-open-weight-ai-.md) 是同一个瓶颈的不同解法。先找瓶颈：agent 落地现在卡住的不是模型能力，而是单位任务的 token 成本和成本的不可预测性——一个 agent 在后台循环调用模型，财务部门根本不知道月底账单会是多少。目前来看降成本有三种方式：1. 换更便宜的模型，也就是开放权重和小模型，Ergo 是这个思路；2. 换更便宜的芯片，Trainium、TPU 这类定制 ASIC；3. 在模型之上加一层调度，把请求按难度分流，再加预算闸门，这篇的 Gateway 和路由就是这一层。第三种方式有意思的地方在于它本身就把前两种串起来了：路由器决定的是"这个请求值不值得送给 Claude 或 GPT"，一旦大部分简单请求被分到便宜模型上，而便宜模型又恰好跑在 Trainium 上，路由层就成了云厂商给自研芯片导流量的入口。还要注意，Gateway 的身份和预算控制和之前 [Okta 财报那篇](2026-12-01-okta-shares-fall-as-soft-fourth-quarter-profit-forecast-overshadows-third-quarte.md) 里提到的 agent 身份管理是重叠的，这次 AWS 选择接入 Okta 和 Entra 而不是替代它们，短期看是合作关系，但"谁控制 agent 的权限和预算"这个位置以后可能会有竞争。

从 AI 板块分层看，受益的层次会是：第一层仍然是算力，但这里的结构性变化是推理负载会更多流向便宜模型和定制芯片，对 NVIDIA 是份额问题不是总量问题，因为路由降低的是单次成本，往往换来更大的调用量；第二层是云平台本身，Amazon 通过 Gateway 把其他厂商甚至企业自建的模型也纳入自己的管理面，等于把 Bedrock 从"模型货架"升级成"推理控制平面"；第三层是独立的模型网关/路由创业公司，它们会直接感受到压力，因为最大的云厂商把这个功能做成了标配。对前沿模型实验室来说影响偏中性偏负面：最难的请求仍然会送给它们，但"所有请求都默认走最强模型"的时代可能会结束。

现在还只是预览，"最多便宜 50%"是 AWS 自己的数字，实际节省取决于企业负载里简单请求占多大比例，没有独立验证。值得跟踪的是正式发布后有没有客户披露真实的路由比例，以及 Azure、Google Cloud 会不会很快跟进同类功能——如果三家都做，模型路由就会变成云平台的标准层。
