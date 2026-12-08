# Instinct and DoorDash team up for agent-led deliveries
https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/

这篇文章表面上是一则合作消息,背后其实是消费级 AI agent 的一个老问题:技术上已经能替用户下单,但用户到底需不需要。文章自己就给出了一个很冷静的反证,所以它的价值不在于合作本身,而在于把"agent 商业"现在的真实渗透率摆了出来。

文章指出,AI agent 初创公司 Instinct 的 CEO Noah Shinn 周一宣布与 DoorDash 合作:用户只需绑定一次 DoorDash 账户,之后就可以直接给自己的 Instinct agent 发短信,让它从餐厅、超市和零售店下单配送,不必打开 DoorDash 应用。Shinn 举的例子是,让 agent 给朋友的节日派对送一瓶酒,它会从邀请里自动提取日期和地址;用户也可以发一张购物清单或菜谱的截图,agent 根据图片填好购物车。文章提到 Instinct 8 月以邀请制上线,已经获得数十亿美元估值,但仍在寻找消费者市场的立足点;同时 DoorDash 当天还宣布扩大与 Alphabet 旗下 Wing 的无人机配送合作。

不过文章也给出了两个不太好看的背景。第一是 DoorDash 上个月发生了数据泄露,姓名、邮箱、电话和实际地址都被暴露,据 Have I Been Pwned 统计受影响用户超过 2.73 亿,DoorDash 称黑客"使用 AI 工具获得访问权限"。第二是需求侧的数据:Uber CFO Balaji Krishnamurthy 在第三季度财报电话会上透露,Uber 和 Uber Eats 的 3.2 亿笔行程和订单里,只有 500 位用户通过 agent 下过单。

个人看法:这和之前写过的 [ChatGPT 推出钱包让 agent 自己结账](2026-11-13-chatgpt-s-new-wallet-lets-ai-agents-shop-and-check-out-for-you.md)、[Walmart 把黑五优惠接入 Meta 的 Muse](2026-11-24-walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse.md)是同一条线:平台都在抢着把自己接进 agent,但 Uber 的 500 比 3.2 亿说明需求还远没起来。按"先找瓶颈"来看,这里卡住的不是模型能力——从邀请里抽日期地址、看截图填购物车,今天的多模态模型都能做——而是两件事:第一是信任,让一个 agent 拿着你的账户和地址去花钱,在 2.73 亿用户数据刚泄露的背景下尤其难;第二是习惯,对外卖这种高频、低单价、已经很顺手的场景,省掉几秒钟点击的边际价值很小。[银行开始表示用 agent 被盗刷后果自负](2026-11-18-more-banks-say-customers-using-ai-agents-are-on-their-own-even-if-they-get-hacke.md)、[最好的 agent 也难以处理日常生活任务](2026-11-24-even-the-best-ai-agents-struggle-with-everyday-life.md)这两篇讲的都是同一个瓶颈的不同侧面。

所以投资角度我会比较克制:这条新闻对 AI 板块只能算边际信号,受益的不是 agent 应用本身,而是两层更确定的东西——第一层是为 agent 提供身份、支付授权和风控的基础设施,因为信任才是真正的瓶颈;第二层仍然是推理算力,只要消费 agent 的调用量起来,底层都要付算力账。同一天 DoorDash 和 [Wing](2026-11-09-alphabet-s-wing-to-invest-125m-in-new-delivery-drone-factory.md) 扩大无人机配送合作,反而是更实在的自动化进展,它利好机器人板块里的配送无人机和末端物流环节,但文章没有给出规模数字,只能先记一笔。值得跟踪的信号是下一次 Uber 或 DoorDash 财报里会不会再公布 agent 下单的数据,如果从几百变成几十万,才说明这个入口真的开始迁移。
