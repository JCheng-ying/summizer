# UK’s CMA orders WhatsApp to allow other AI agents after it blocked Instinct
https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/

这是 [Instinct 推出独立 App 应对 WhatsApp 下架](2026-12-11-ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal.md) 的直接后续。上一篇我说消费级 agent 的一个核心瓶颈是分发,而监管是这里真正的变量;这篇就是变量开始动了——英国竞争监管机构在调查结束之前就先出手,要求 Meta 把门打开。它背后更大的命题是:在 agent 时代,聊天软件会不会被当作需要开放的"关键分发渠道",就像当年的应用商店和操作系统默认设置一样。

文章指出,Meta 去年出台政策,禁止企业通过 WhatsApp Business API 向用户提供通用聊天机器人,这一政策在全球多地遭到政府反对,但 Luzia、Zapia 等 agent 公司仍然受到影响。上周 Instinct 创始人 Noah Shinn 表示 Meta 限制了它通过 WhatsApp 和用户沟通,用户可以转到 Signal、Telegram、iMessage 或它新推出的 Android 应用。作为回应,英国竞争与市场管理局(CMA)要求 Meta 在现有反垄断调查进行期间,允许其他公司的 AI agent 进入 WhatsApp。CMA 首席执行官 Sarah Cardell 表示,AI agent 发展很快,英国市场上已有包括 Meta 自家 Muse 在内的多款产品,担心 Meta 可能在这些服务刚进入市场的关键时刻,阻止消费者通过 WhatsApp 使用竞争对手的 agent。

文章也给出了 Meta 的反驳:人们仍然可以从应用商店、操作系统、设备、网站和行业合作中使用各种 AI 助手,CMA 的逻辑错误地假设 WhatsApp Business API 是这些聊天机器人的关键分发渠道;Meta 还称禁令适用于所有 AI 助手,Muse 本身也不通过这个 API 服务用户,此前还说过用 Business API 分发 agent 会给它的基础设施带来负担。但文章随后点出了不对称:Meta 允许用户通过 API key 把最多五个个人 agent 接入 WhatsApp,但这种方式接入的 agent 只能访问和用户的那一个对话,不能被拉进群聊、不能回答关于其他对话的问题,而且只在少数国家可用;Meta 自己的 Muse 则可以做到这些,甚至更多。

个人看法:Meta 的辩护在字面上是对的——Muse 确实不用 Business API——但它回避了真正的问题:平台的第一方 agent 拿到的是群聊、跨对话上下文这些系统级权限,第三方 agent 拿到的是被隔离的一条对话。这和之前 [亚马逊与 Meta 就 Muse 接入购物谈判](2026-11-25-amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse.md) 是镜像关系:在那里亚马逊是入口的主人、Muse 是被挡在外面的一方。所以我会把 agent 分发的竞争格局归纳成三种模式:1. 封闭入口,平台只让自家 agent 拿到完整权限,WhatsApp 目前就是这样;2. 谈判开放,平台之间互相授权、分成,像亚马逊和 Meta 的谈判;3. 监管强制开放,像这次 CMA 以及之前意大利、巴西、欧盟和土耳其的做法。第三种一旦在主要市场成为常态,agent 时代的"自我优待"空间就会比移动互联网时代小得多。

先找瓶颈再看受益层次,落到 AI板块:第一层是独立的应用层 agent 公司,Instinct、Luzia、Zapia 这类直接受益于渠道被强制打开,但要注意这只是临时措施,在调查有结论之前随时可能变;第二层是那些本身不做通用 agent、只做通道的平台和运营商,比如 RCS 背后的电信运营商和 Signal、Telegram,如果大平台被迫开放,它们作为"中立通道"的独特性反而下降;第三层仍然是推理算力,agent 渠道越开放,第三方 agent 的调用量越大,最终都会转化为对推理服务的需求,这一层不管谁赢都受益。对 Meta 本身,我认为是边际利空,不是因为 Muse 会因此失败,而是"用渠道给自家 agent 铺路"这条捷径在越来越多的市场被堵上,Muse 必须靠产品本身和别人竞争。

现在只是临时命令,不是调查结论。值得跟踪的信号是 Meta 会不会在英国真正给第三方 agent 开放和 Muse 对等的权限(比如群聊),还是只做最低限度的合规;以及英国之后,美国是否会出现类似的监管动作——按上一篇的信息,欧洲、巴西、土耳其之外的市场(包括美国)都在这次下架范围内。
