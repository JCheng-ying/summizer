# Meta brings Muse to India after forcing Instinct off WhatsApp
https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/

这篇和今天早些时候的 [英国 CMA 要求 WhatsApp 向其他 AI agent 开放](2026-12-15-uk-s-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct.md) 放在一起看才完整:一边是监管在英国把门撬开,一边是 Meta 在 WhatsApp 最大的市场印度,刚把第三方 agent 移出去,就把自家 Muse 送了进来。它背后更大的命题是,消费级 agent 的竞争到底是在比产品,还是在比谁掌握分发入口,以及谁付得起推理成本去换增长。

文章指出,Meta 在印度上线了 Muse,印度是 WhatsApp 用户超过 5 亿的最大市场,距离 Muse 在美国首发已经三个多月,而且恰好在 Instinct、Twin 等竞争对手的 agent 被切出 WhatsApp 之后。Muse 先上 iOS,之后才扩展到占印度智能手机九成以上份额的 Android。功能上,它能帮用户购物、生成每日和每周简报、管理日程和邮件、省钱,除了 Meta 自家应用,还可以连接 Gmail、Drive、GitHub、Canva、Asana、Todoist、Calendly、Spotify 等工具。定价方面,印度的 Power 档每月 1,799 卢比、Maximum 档每月 8,999 卢比,大体对应美国的 20 美元和 100 美元;作为对比,OpenAI 的 agent Dots 包含在 ChatGPT Plus 订阅里,在印度每月 1,999 卢比。文章还提到,最近几个月 OpenAI 的 Dots 和 Anthropic 的 Claude duet 也已在印度向付费用户开放,而 Muse 的基础档是免费的,Meta 显然想用几亿印度用户的存量去推动采用。至于为什么印度这么晚才拿到 Muse,文章的推测是 Meta 需要时间算清算力成本和处理模型安全问题。

文章接着交代了 Instinct 那一侧的处境:由于 WhatsApp 针对第三方 AI 聊天机器人的政策,Instinct 不得不停掉在 WhatsApp 上的服务,这切断了 AI 初创公司"不用让用户另外下载 App 就能触达消费者"的分发渠道。Instinct 转向 Signal、Telegram 和自有独立 App,也上线了 RCS,但 RCS 只在美国可用。文章特别提到,在 WhatsApp 是日常生活核心的印度,这次下架引发了用户的担忧。Meta 则表示 Muse 虽然在 WhatsApp 上可用,但并不依赖 WhatsApp Business API。

更值得注意的是文章给出的增长数据,来自市场情报公司 Sensor Tower 的估算(第三方估算,不是 Meta 披露):Muse 自 9 月上线以来全球下载约 3500 万次、应用内净收入约 310 万美元,其中北美贡献了 2400 万次下载和 260 万美元收入;10 月上线头 40 天美国下载达到 1000 万次,但之后增长放缓。第一,全球约 64% 的下载来自付费广告;第二,Sensor Tower 估计本季度至今 Meta 把 41% 的广告投放花在推广 Muse 上,9 月这一比例还是 27%。

个人看法:把这几组数字拼起来,我看到的瓶颈不是"Meta 做不出好 agent",而是消费级 agent 的单位经济学还没跑通。3500 万下载对应 310 万美元净收入,平均每次下载约 0.09 美元,而三分之二的下载是花钱买来的;agent 又比聊天机器人更贵,因为一次任务往往要多轮调用模型、调用外部工具。文章说 Meta 晚进印度可能是在算算力成本,这一点我觉得是关键——在一个 ARPU 远低于美国的市场,免费档的推理成本由谁承担,决定了谁能撑得久。这也解释了为什么 Meta 一直在推更省钱的模型,和之前 [Muse Ember 主打低成本 agent](2026-11-09-meta-introduces-muse-ember-to-power-cost-efficient-ai-agents.md)、[Muse Ember 1.1 效率提升](2026-12-08-meta-launches-muse-ember-1-1-with-major-efficiency-improvements.md) 是同一条线。

所以目前来看,消费级 agent 的玩家大致分三类在打这场仗:1. 渠道型,Meta 拥有 WhatsApp 这样的入口,用免费档加广告预算换规模,同时用平台政策把对手挡在外面;2. 订阅捆绑型,OpenAI 的 Dots 打包进 ChatGPT Plus,Anthropic 的 Claude duet 面向付费用户,靠已有的付费用户基础摊薄获客成本;3. 独立初创型,Instinct、Twin 这类没有自己的入口,只能借别人的渠道,渠道一断就要重新获客,这正是 [Instinct 推出独立 App](2026-12-11-ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal.md) 时我说的分发瓶颈。英国 CMA 的临时命令说明第三类的生存空间取决于监管,而印度目前没有类似动作,这让印度成了 Meta 渠道优势最完整的市场。

先找瓶颈再找解决瓶颈的那一层,落到 AI板块:第一层仍然是推理算力,不管 Muse、Dots 还是 Claude duet 胜出,印度几亿潜在用户一旦真的用 agent 办事,推理调用量都要落在 GPU 和数据中心上,这和之前 [AirTrunk 在安得拉邦签 1.8GW 意向](2026-11-14-airtrunk-signs-mou-for-1-8gw-of-data-center-capacity-in-andhra-pradesh-india.md)、[STT GDC 在诺伊达上线 22MW 数据中心](2026-11-13-sttgdc-launches-22mw-data-center-in-noida-india.md) 这类印度本地算力投资是呼应的,本地推理容量越充足,低 ARPU 市场的服务成本越低;第二层是能把推理成本压下来的那一层,包括更高效的小模型和推理优化,因为在印度这样的市场,成本而不是能力才是决定 agent 能否免费铺开的瓶颈;第三层才是应用层的 agent 本身,但这里我反而偏谨慎——Muse 的数据显示消费者愿意下载,却未必愿意付费,而广告预算占比从 27% 涨到 41%,说明 Meta 是在用自己的现金流补贴增长。对 Meta 来说,印度这一步短期看是渠道优势的兑现,长期看要看它能不能像 Instinct 设想的那样从购物和交易里抽成,把 agent 变成真正的收入来源。

现在还是早期,Sensor Tower 的数字也只是估算。值得跟踪的信号是 Muse 在印度上线 Android 之后的下载和付费转化,以及印度监管机构是否会对 WhatsApp 下架第三方 agent 采取类似 CMA 的动作;如果 Meta 的广告投放占比继续上升而收入没有跟上,那就是消费级 agent 商业模式还没成立的一个明确信号。
