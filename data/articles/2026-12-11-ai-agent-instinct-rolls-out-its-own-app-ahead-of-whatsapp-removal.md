# AI agent Instinct rolls out its own app ahead of WhatsApp removal
https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/

这篇文章讲的是一家初创公司被迫换渠道,背后其实是消费级 AI agent 的一个更大的问题:agent 想触达用户,最顺手的入口是别人家的聊天软件,而入口的主人自己也在做 agent。当 Meta 一边把第三方 agent 移出 WhatsApp、一边推广自己的 Muse,争论就从"agent 好不好用"变成了"分发渠道归谁、监管允不允许平台自我优待"。

文章指出,Instinct 的 CEO Noah Shinn 表示,公司的个人 agent 将在 12 月 14 日从 WhatsApp 下架,但欧洲、巴西、土耳其等地除外,因为那里的监管机构已经出手,阻止 Meta 把竞争对手的 AI 助手挡在门外。Instinct 的应对是多渠道分散:这周在美国上线了 RCS(升级版短信),之后会扩展到其他国家;同时发布了 Android 应用,iOS 版开放早期测试;agent 本身也已经接入 Telegram 和 Signal。文章提到 Instinct 并不是唯一受影响的公司,另一家 agent 公司 Twin(从 Betaworks、Mozilla Ventures 等投资方融了超过 900 万美元)的 CEO Hugo Mercier 在 X 上说也收到了下架通知;去年 Poke(现在已经并入 Cognition)也遇到过类似问题。

文章同时给出了 Meta 这一侧的背景。第一是政策时间线:WhatsApp 去年 10 月宣布禁止第三方通用 AI 聊天机器人,今年生效,这次是把限制延伸到 agent;意大利、巴西、欧盟和土耳其的监管机构已经迫使 Meta 在当地允许竞争对手的 AI 助手;WhatsApp 还推出了一个实验功能,允许用户用 API key 在应用内调用 agent。第二是监管动作:本周英国竞争与市场管理局(CMA)已经就 Meta 在 WhatsApp 上屏蔽其他 agent 的做法启动调查。第三是 Meta 自己的 agent Muse 正在扩张,已经在欧盟、巴西、澳大利亚、韩国、台湾和海湾六国上线;Sensor Tower 的数据称 Muse 下载量超过 3500 万、日活 690 万,但在北美等成熟市场增长放缓。最后,文章援引 Shinn 接受 Bloomberg 采访的说法:Instinct 有数百万用户,随着规模增长,免费服务的成本在下降,未来可以从用户的购买和交易中抽成 20% 到 30% 来覆盖免费服务。

个人看法:这篇和之前写过的 [Instinct 与 DoorDash 合作做 agent 下单](2026-12-07-instinct-and-doordash-team-up-for-agent-led-deliveries.md) 正好是同一家公司的两面,一边在补供给侧(能替用户下什么单),一边在补分发侧(用户在哪里找到它)。按"先找瓶颈"来看,消费级 agent 现在卡住的环节我会分成三个:第一是需求,DoorDash 那篇里 Uber 3.2 亿笔订单只有 500 位用户用 agent 下单,说明习惯还没形成;第二是信任和责任,也就是之前 [亚马逊与 Meta 就 Muse 接入谈判](2026-11-25-amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse.md) 里"下错单谁负责、广告归谁"的问题;第三就是这篇暴露的分发,初创 agent 没有自己的入口,只能寄居在 WhatsApp、短信这类别人控制的通道上。有意思的是,上面亚马逊那篇是平台挡住 Meta 的 Muse,这篇则是 Meta 用 WhatsApp 挡住别人的 agent,大平台之间互相设卡的逻辑是一样的,区别只在谁手里握着入口。

所以投资角度落在 AI板块,但我会比较克制,而且要分清谁真正受益。第一层是握有入口的平台本身,Meta 用 WhatsApp 的分发给 Muse 铺路,短期看是确定性优势,但 CMA 的调查和多地监管先例意味着这种优势有被强制打开的风险,监管才是这里真正的变量;第二层是"中立通道",也就是 RCS 背后的运营商和 Google、Telegram、Signal 这类不和 agent 直接竞争的渠道,以及之前写过的 [AgentPhone 给 agent 分配电话号码](2026-12-09-agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers.md) 这种专门解决 agent 触达问题的基础设施,它们是在解决"分发"这个具体瓶颈;第三层仍然是推理算力,Shinn 说免费服务的成本在下降,这既是模型和推理效率在进步,也说明 agent 公司的商业模式高度依赖单位推理成本继续下降。至于 Instinct 这类应用层公司本身,被渠道方一纸政策就能切掉一部分用户,这恰恰说明应用层的护城河还很薄。

现在还很难说 Meta 的做法会在多少市场被监管推翻。值得跟踪的信号是英国 CMA 调查的进展,以及 Instinct 在下架之后能保住多少用户:如果用户大部分随 RCS 和独立 App 迁移过去,说明 agent 本身有黏性;如果大量流失,说明今天消费级 agent 的价值很大程度上还是借了聊天软件的入口。
