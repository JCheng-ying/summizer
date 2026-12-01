# AWS is making Anthropic Claude available on-premises for the first time
https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/

这条新闻篇幅很短,但它回答了一个闭源大模型公司一直绕不过去的问题:最受监管、最在意数据的那批企业客户,本来是开源权重模型的天然地盘,闭源模型要怎么进去?AWS 和 Anthropic 给出的答案是,把"云"本身搬进客户的机房。

文章指出,AWS 和 Anthropic 在 re:Invent 上宣布,企业客户第一次可以在自己的数据中心里运行 Claude,渠道是 AWS 的 AI Factories 和 Bedrock。AI Factories 实际上就是以前所说的私有云:AWS 把一整套托管的 AI 系统和配套基础设施放进客户自己的数据中心,包括自研的 Trainium 芯片和/或 Nvidia GPU,以及网络、存储、数据库等原本在云上运行的服务;客户只提供电力和机房空间,其余由 Amazon 提供和管理。同时双方还推出了 Claude Managed Agents for Amazon Bedrock,让企业在自己的 AWS 基础设施里运行基于 Claude 的 Agent。

关键的技术前提是新一代 Nitro v7 硬件。文章指出,Nitro v7 把工作负载隔离开,企业的数据,包括提示词、输出和上传文件,模型提供方和 AWS 都无法访问,也就是说两家都拿不到所谓的"context exhaust"去训练新模型或做竞品。Amazon 说这正是 Anthropic 第一次同意本地部署 Claude 的原因之一。从另一个方向看,文章也点出了 Anthropic 的动机:越来越多企业采用可以跑在自己硬件上的开源权重模型,不需要信任任何一家闭源实验室,而通过 AI Factories,闭源的 Claude 可以进入原本进不去的、最大最受监管的组织的数据中心。

个人看法:这件事可以拆成三个层面来理解。第一是模型分发方式的变化:过去闭源模型只能"你来我的云上调 API",现在变成"我的模型以一个硬件隔离的黑盒形式进你的机房",这和之前 [Sovereign or not? The 2026 Hyperscaler Buyer’s Guide](2026-11-13-sovereign-or-not-the-2026-hyperscaler-buyer-s-guide.md) 讨论的主权云需求是同一股力量。第二是 Amazon 和 Anthropic 的绑定在加深:之前 [Amazon and Google will together own nearly 30% of Anthropic after its IPO](2026-11-17-amazon-and-google-will-together-own-nearly-30-of-anthropic-after-its-ipo.md) 讲的是股权层面,这次是产品和硬件层面,Claude 的本地部署是通过 AWS 的硬件和管理栈来实现的,而不是 Anthropic 自己卖软件许可。第三是对开源模型的竞争压力:如果"数据不出机房"这个理由被硬件隔离解决了,企业选开源模型的一个重要动机会被削弱。

从投资角度,先找瓶颈:受监管行业(政府、金融、国防、医疗)采用前沿模型的瓶颈不是模型能力,而是数据主权和信任。解决这个瓶颈的那一层,是能提供"硬件级隔离 + 本地托管"的基础设施,这次是 AWS 的 Nitro 和 AI Factories。所以挂到 AI 板块上,受益的层次是:第一层是 Amazon 自己,AI Factories 让它把云收入的触角伸进客户机房,Trainium 也多了一个出货渠道;第二层仍然是加速芯片,Nvidia GPU 同样是 AI Factories 的可选配置;第三层是 Anthropic,虽然还没有体现在公开市场的单独标的上,但它打开了一个原本被开源模型占据的市场。另外值得一提的是,文章明确说了客户自己提供电力和机房空间,这意味着本地 AI 部署的电力和散热负担转回到企业自身,对数据中心电力设备、液冷和托管机房(比如 Equinix、Digital Realty 这一层)也是间接的需求支撑,所以也可以轻微挂在能源板块上,但这个机制比较间接,文章本身没有展开。

现在还早,文章没有给出价格、首批客户和上线时间。值得跟踪的信号是:首批公开的 AI Factories + Claude 客户是不是政府或大型金融机构,以及 Microsoft、Google 会不会跟进推出类似的"闭源前沿模型本地部署"方案——如果跟进,说明这是一个真实的需求拐点,而不只是 re:Invent 上的一次发布。
