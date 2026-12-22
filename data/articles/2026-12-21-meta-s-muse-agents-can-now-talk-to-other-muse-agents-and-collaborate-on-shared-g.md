# Meta’s Muse agents can now talk to other Muse Agents and collaborate on shared goals
https://siliconangle.com/2026/12/21/metas-muse-agents-can-now-talk-to-other-muse-agents-and-collaborate-on-shared-goals/

这篇文章背后的命题是:个人 AI agent 会不会像社交网络一样产生网络效应。到目前为止,agent 的价值主要取决于它自己有多聪明、能接多少工具,换一个 agent 的代价并不高;而一旦 agent 之间开始互相协作,它的价值就取决于"你认识的人用的是不是同一个 agent"。如果这件事成立,消费级 agent 的竞争会从模型能力转向社交关系链,而这正是 Meta 手里最难被复制的东西。

文章指出,Meta 首席 AI 官 Alexandr Wang 宣布了 Muse Network,用户可以把自己的 Muse 和朋友、同事、家人的 Muse 连接起来,让它们在后台协作完成共同目标,比如夫妻协调接孩子、朋友一起筹划生日派对或旅行、同事推进共同项目。Meta 给的例子是约朋友 Dalia 吃饭:用户的 Muse 去问 Dalia 的 Muse 下周哪几个晚上有空,对方返回可选日期,双方对出一个时间,但任何一方都不能直接访问对方的 Muse。同时推出的还有 Shared Spaces,用来共同维护购物清单、行程和活动安排,并且可以和自己 Muse Network 之外的人协作,例如朋友的朋友。

更值得看的是它的安全设计,文章提到的措施可以拆成四层。第一是准入,邀请只能发给 Facebook 好友或 Instagram 互相关注的人,陌生人无法直接找上你的 agent;第二是授权,每一条连接都有独立的共享规则,可以让配偶看到完整日历而不让别人看到,默认在发送私人内容之前先征求用户同意;第三是读写分离,负责读取对方消息的 agent 自己不能回复,只能提出一个回复草稿,由另一个独立的审查 agent 检查是否违反共享规则后才发出,拿不准就问用户;第四是隔离和可审计,每次交互都在独立沙盒里运行,用户可以看到双方 agent 的全部对话。其中第三层在技术上最关键:读取外部消息的 agent 接触的是不可信内容,对方的消息里可能夹带诱导它泄露信息的指令,也就是 prompt injection。把"读"和"发"拆给两个 agent,等于让最容易被污染的那一个没有对外发送的权限。需要说明的是,prompt injection 这一层解释是我补充的,文章只描述了机制,也没有给出任何测试数据来证明它的效果。

文章最后也保留了怀疑:竞争对手 Instinct 同样支持 agent 之间通信,所以这个概念并不新,Meta 的优势在于社交关系已经存在;而真正的问题是用户愿不愿意用,因为打电话约饭时顺便聊的那几句,本来就是维系关系的一部分。

个人看法:这篇要和 [Muse 混淆对话、暴露私人数据的报道](2026-11-19-meta-s-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report.md)放在一起读。一个月前的问题是 Muse 连单个用户自己的会话边界都可能守不住,现在 Meta 要让两个人的 agent 直接交换信息,出错的后果从"我看到了不该看到的内容"变成"我的熟人看到了我的内容"。而 [Cyberhaven 的测试](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md)(厂商研究,未经独立验证)提到过一个相关的现象:模型守得住文件,却会把文件里的数字说出去。放到这里就是,Muse 可能不会把整本日历交给对方,但一句"她周三晚上要去医院"就已经泄露了。审查 agent 能不能识别这种内容级的泄露,是这套设计真正的考验。

从竞争角度看,我认为 agent 之间的协作目前有两种路线:1. 封闭网络,双方必须用同一家的 agent,Muse Network 就是这样,从文章描述看它只支持 Muse 对 Muse;2. 开放协议,不同厂商的 agent 用统一标准互相通信,Google 发起的 A2A 协议属于这个方向。封闭网络起步快、权限好管,但会加深锁定。结合 [英国 CMA 要求 WhatsApp 向其他 agent 开放](2026-12-15-uk-s-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct.md)来看,Meta 一边在分发渠道上被要求开放,一边又在建立一个只属于自家 agent 的网络,以后监管如果把关注点从"渠道是否开放"延伸到"agent 之间是否互通",我不会意外。

投资角度先找瓶颈:这里卡住的不是模型能力,而是信任(敢不敢让 agent 代表自己对外说话)和密度(身边有没有足够多的人也在用)。对应到 AI板块,受益的层次大概是:第一层是手里有现成社交关系链的平台,也就是 Meta 自己,它直接解决的是密度问题,相比之下 Instinct 这样的独立 agent 有同样的功能,却要从零积累关系,而且[在多数市场刚被移出 WhatsApp](2026-12-15-meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp.md),压力会更大;第二层是 agent 的身份、权限和运行时审查,Meta 选择自研,所以第三方安全公司不会直接从这个产品拿到收入,但"读写分离加独立审查"如果成为通行做法,企业侧也会有类似需求;第三层是推理算力,一次约饭从原来的一个 agent 变成至少双方各一个 agent 再加审查 agent,单个任务的模型调用次数会成倍增加,方向上利好推理基础设施,不过这类请求都很轻,目前只是边际增量。

现在还早,文章没有披露 Muse Network 的用户数、开放地区,也没有提到收费方式。但值得关注的是两个信号:一是 Meta 之后会不会公布连接数或活跃数据,这能说明网络效应是真的还是只停留在演示里;二是上线后有没有出现跨用户的信息泄露,如果有,受影响的不只是 Muse,而是整个"让 agent 替你社交"的方向。
