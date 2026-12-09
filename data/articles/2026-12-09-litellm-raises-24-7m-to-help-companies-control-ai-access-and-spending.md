# LiteLLM raises $24.7M to help companies control AI access and spending
https://siliconangle.com/2026/12/09/litellm-raises-24-7m-to-help-companies-control-ai-access-and-spending/

这篇文章背后的命题是:企业 AI 已经从试验变成了预算里的一个科目,而且是一个看不清楚的科目。当一家公司同时按 token 向多家模型厂商付费、通过云市场签合同、又在自己的 GPU 上跑模型,"谁花了多少钱、花在哪"就成了 CFO 和工程负责人共同的问题,而夹在应用和模型之间的网关层,可能会变成企业 AI 栈里一个新的控制点。

文章指出,开源 AI 网关/代理 LiteLLM 完成 2470 万美元 A 轮,由 Kleiner Perkins 领投,First Harmonic、Y Combinator、Gravity Fund 和 Pioneer Fund 参投。它的定位是所有模型请求都必须经过的单一网关:记录 token 流向哪个应用、哪个 agent、哪个用户,怎么花的,并做审计;请求可以按企业设定的规则路由(最低成本或最快响应),某家供应商宕机时自动切到备份。它是自托管的开源软件,通过一个 API 接入 140 多家模型提供方,可以跑在裸金属、企业自有云上,甚至完全断网运行,因此能放进主权基础设施里。公司称 2023 年成立以来,超过一半的财富 500 强在用它做 AI 流量路由和审计,Docker 镜像下载超过 5 亿次,Nvidia、Netflix、Okta、AT&T 和 IBM 的工程团队在生产环境中使用(以上为公司口径)。CEO Krrish Dholakia 说工程负责人问得最多的是"上线后会不会收到一张天价账单";新资金将用于从"追踪支出"走向"主动降低支出",投入可观测性、自动路由和模型评估,给自动化和 agent 任务做智能路由。

个人看法:这篇和之前写过的 [token 账单冲击推动企业转向开源权重模型](2026-11-17-token-sticker-shock-pushes-enterprises-from-frontier-labs-toward-open-weight-ai-.md)、[Tokenomics](2026-11-21-tokenomics-putting-a-price-on-intelligence.md) 是同一条线索的不同侧面:那两篇讲的是成本压力本身,这篇讲的是谁来管这个成本。目前企业控制 AI 支出大致有三种方式:1. 换更便宜的模型,也就是转向开源权重模型或小模型;2. 换更便宜的算力,比如 [AWS Bedrock 降推理成本的工具](2026-12-01-aws-debuts-new-amazon-bedrock-tools-for-reducing-inference-costs.md);3. 在应用和模型之间加一层路由和治理,按任务动态选模型——LiteLLM 是第三种。第三种的意义在于它让"选哪个模型"从一次性采购决策变成每个请求的实时决策,Dholakia 那句"最适合某个任务的模型每几周就会变"正是这个逻辑。

投资角度先找瓶颈:企业 AI 从试点走向规模化,卡住的不是模型能力,而是成本不可预测和治理缺位。解决这个瓶颈的层次会是:第一层是网关、可观测性和 FinOps 这类中间层软件,LiteLLM、[Dell 的 Agentic Data Gateway](2026-11-17-dell-puts-a-single-gateway-between-enterprise-ai-agents-and-the-data-they-crave.md) 以及 Datadog 这类可观测性公司都在往这里挤,但开源网关本身很难锁定客户,商业化能力还要看企业版;第二层是推理算力本身,路由降低的是单次成本,但通常会释放更多调用量,总 token 需求未必下降,Nvidia 等算力层仍是确定性受益方;第三层值得注意的反向影响是,当路由变得标准化,前沿模型厂商的定价权会被削弱,企业更容易在 OpenAI、Anthropic、Google 和开源模型之间切换,这对模型层是边际利空。整体挂在 AI板块,主要是 AI 基础设施软件层。现在还在早期,值得关注的是 LiteLLM 的"主动降本"功能上线后,企业是否真的把一部分流量从前沿模型迁到更便宜的模型上,以及这类网关会不会被云厂商或可观测性公司收购整合。
