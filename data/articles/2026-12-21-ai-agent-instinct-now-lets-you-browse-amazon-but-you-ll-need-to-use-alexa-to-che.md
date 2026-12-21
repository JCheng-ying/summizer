# AI agent Instinct now lets you browse Amazon, but you’ll need to use Alexa to check out
https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-you-ll-need-to-use-alexa-to-check-out/

这篇文章背后的命题是:agentic commerce(由 AI 代理替用户购物)真正的瓶颈不是模型能力,而是"谁控制结账这一步"。第三方 agent 能看到多少商品、能不能替用户下单、交易抽成归谁,这些规则由平台而不是 agent 开发者决定。Amazon 和 Instinct 这笔交易给出了一个很清楚的答案:Amazon 愿意开放货架,但不愿意开放收银台。

文章指出,Amazon 周一宣布与 AI 代理开发商 Instinct 签约,允许 Instinct 的 AI 助手浏览 Amazon 的在线商品目录,首批面向美国用户,通过 iOS 和 Android 上的 iMessage 和 RCS 使用。Instinct 可以把对用户需求和偏好的理解与 Amazon 数亿件商品的目录结合起来给出个性化推荐,但到了结账环节,对话会被转交给 Alexa——Amazon 会给 Instinct 用户一个链接,让他们在 Amazon 网站或 App 上继续和 Alexa for Shopping 对话,包括找相关商品和下单。技术上,这套体验由 Amazon 的 Shopping Model Context Protocol(MCP)支撑,用户不需要登录或绑定 Amazon 账户。文章的判断是,Amazon 本质上是把 Instinct 当作获客渠道,即 lead generation。

文章还把这件事放在 Amazon 与 Meta 的对峙里来看。Amazon 在 9 月封锁了 Meta 的 AI 代理 Muse,至今没有和 Meta 达成协议;而 Meta 说过 Muse 未来可能通过对其促成的在线交易抽取一定比例来赚钱。文章认为 Amazon 显然不想不经谈判就把这部分收入让出去。交易条款没有披露,但 Amazon 告诉 The Aisle,在 Amazon 上付费推广商品的卖家,其广告也可以出现在 Instinct 的推荐里。Amazon AI Commerce 副总裁 Ed Banti 的表态则是标准的公关措辞,强调选品、低价和配送速度。

这里的机制可以拆成三层来理解。第一层是"发现",也就是用户表达需求、agent 理解偏好并在目录里检索,这一层 Amazon 通过 MCP 开放给了 Instinct;第二层是"转化",即加购、比价、下单、支付,这一层被 Amazon 牢牢留在自家 Alexa 和 App 里;第三层是"变现",也就是交易佣金和广告,Amazon 不仅保住了交易本身,还把自家广告系统延伸进了第三方 agent 的推荐结果。换句话说,第三方 agent 拿到的是一个入口,而 Amazon 拿到的是流量加广告位。MCP 在这里扮演的角色和 Anthropic 当初提出它时的设想一致——一个标准化的工具/数据接口——但接口开到哪一步,完全由数据所有者决定。

个人看法:把这几周的文章串起来看,agentic commerce 的格局已经很清楚地分成了三种模式。第一种是"agent 自带收银台",比如 [ChatGPT 推出钱包让 agent 直接购物结账](2026-11-13-chatgpt-s-new-wallet-lets-ai-agents-shop-and-check-out-for-you.md),agent 方想把支付和抽成握在自己手里;第二种是"平台对抗",比如 Amazon 封锁 Muse、[两家传出谈判解封](2026-11-25-amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse.md)但至今未果,以及 Meta 反过来[把 Instinct 赶出 WhatsApp](2026-12-15-meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp.md)、随后[英国 CMA 要求 WhatsApp 允许其他 AI 代理接入](2026-12-15-uk-s-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct.md);第三种就是这篇的"有条件开放",平台开放检索、保留结账。Instinct 这家公司本身很有意思:它被 Meta 赶出 WhatsApp 之后,[推出了自己的 App](2026-12-11-ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal.md),又先后和 [DoorDash](2026-12-07-instinct-and-doordash-team-up-for-agent-led-deliveries.md)、Amazon 签约,走的是"做所有平台的中立前端"路线。但这篇文章恰恰说明了中立前端的弱点:它的价值取决于平台给多少权限,而平台给的权限只到不威胁自己变现的那一步为止。

从投资角度先找瓶颈:这里卡住的不是模型能不能理解"帮我找一双适合跑马拉松的鞋",而是平台的数据和交易闭环不对外开放。谁在解决这个瓶颈、或者说谁握着瓶颈,才是受益方。所以对 AI 板块,受益的层次大概是:第一层是同时握有商品目录、支付、物流和广告系统的大平台,也就是 Amazon(以及 Walmart、Shopify 这类),它们在 agent 时代反而强化了议价权,广告业务还多了一个分发渠道;第二层是 agent 接入的标准化基础设施,MCP 这类协议成为平台对外开放的默认接口,对做 agent 工具链、身份和权限管理的公司是方向性利好;第三层才是独立 agent 开发商,像 Instinct 这样的公司获得了渠道,但没有拿到交易抽成,商业模式仍不清楚,目前看更像是在给平台引流。至于底层算力,这类购物推荐属于高频但单次轻量的推理请求,对推理侧算力需求是边际增量,不改变大局。

现在还早,交易条款没披露,也不知道 Instinct 用户最终有多少会真的跳转到 Alexa 下单。值得跟踪的信号是:Amazon 和 Meta 关于 Muse 的谈判最后是不是也落到"只开放浏览、不开放结账"的同一模板上;以及有没有监管机构像英国 CMA 对 WhatsApp 那样,开始把"平台是否必须允许第三方 agent 完成交易"当成竞争问题来审查——那会直接改变这一层的利益分配。
