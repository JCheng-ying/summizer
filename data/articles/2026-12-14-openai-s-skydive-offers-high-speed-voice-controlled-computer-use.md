# OpenAI’s Skydive offers high-speed voice-controlled computer use
https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/

这篇文章背后的命题是:Computer Use 这类 Agent 产品的竞争,正在从"能不能做对"转向"能不能做得比人快",而"快"不是模型单方面的能力,是模型、网络、客户端和安全系统整条链路一起压低延迟的结果。如果这条路线成立,Agent 的单位时间算力消耗会远高于今天的聊天,推理侧的算力需求会被重新抬高一个量级。

文章指出,OpenAI 今天在 ChatGPT 桌面应用里上线了 Skydive,用户可以直接用语音指挥模型操作电脑。OpenAI 称它比现有的 Voice 功能快 17 倍;研究团队的 Hanson Wang 说,在"最快"模式下 Skydive 每分钟可以点击 300 次,约是 ChatGPT 里 Terra 模型的 26 倍。文章认为 OpenAI 本来就分别有 Computer Use 和语音产品,Skydive 真正的突破是把两者在低延迟下合在一起,这既需要 Astra 这样能力足够强的模型,也需要基础设施侧的投入。负责产品和工程的 Ryan Hileman 的原话大意是:模型、网络和客户端都必须极快,任何一环慢下来整个系统就慢下来。

这里可以做一个第一性原理的拆解:一个实时语音操控电脑的 Agent 至少由四层串联而成,第一是语音识别和理解,第二是模型推理和动作规划,第三是网络往返和客户端执行(截屏、点击、键入),第四是安全审查。串联系统的总延迟由最慢的那一环决定,所以文章特别强调的是第四层。文章指出,因为交互是实时的,OpenAI 其他产品里"逐个 prompt 审查"的做法在这里行不通,于是重新做了一套两阶段安全栈:第一阶段是一个探针(probe),直接读取模型内部激活值,标记可能的异常行为;被标记的再交给第二阶段的推理系统复核。一位只披露名字为 Tomer 的安全工程师说,他们把探针做得比通常更大,准确率提高到足够实用,同时仍能实时运行,并尽量加速第二阶段,因为用户说"发一笔付款"时不能等太久。这种基于内部激活的探针,本质上和可解释性研究里的 linear probe 是同一类方法,只是被搬进了生产环境的关键路径上。

成本方面文章给出的信息很直接:Skydive 只对 Pro 用户开放,而且非常耗 token。负责前沿交互团队的 Ari Weinstein 称它"运行起来有点算力密集",文章认为这是轻描淡写——每月 100 美元的方案每周只能用 5 小时就会耗尽额度,500 美元方案每周 25 小时,意味着它主要会被短时、突发地使用。文章也提到了无障碍场景:Hileman 本人手部有严重疼痛的病症,OpenAI 还展示了肌营养不良患者用语音通过 Skydive 操作视频剪辑软件的视频。

个人看法:这篇和之前几篇放在一起看会更清楚。和 [Apple may be developing its own AI agent that runs your Mac](2026-11-19-apple-may-be-developing-its-own-ai-agent-that-runs-your-mac.md) 对照,桌面 Agent 的入口之争已经很明确,Apple 一边自研 Agent、一边在 macOS 27.3 里对第三方 Agent 的完全访问权限加警告,而 Skydive 恰恰是一个需要深度控制电脑的第三方 Agent,平台方的权限规则会直接影响它在 Mac 上的体验。另外,和 [OpenAI reportedly sees major revenue slowdown](2026-12-12-openai-reportedly-sees-major-revenue-slowdown.md) 联系起来,OpenAI 正寄望 6.3 Astra 扭转收入放缓,Skydive 这种高价、高消耗、绑定 Pro 订阅的功能,可以理解为提高单用户收入的一次尝试,但它能不能拉动订阅还是未知数。

先找瓶颈:Skydive 暴露出来的瓶颈有两个。第一是推理成本,每周 5 小时就用完 100 美元的额度,说明高频操作型 Agent 的单位小时算力消耗极高,这和 [ChatGPT 单次查询耗电](2026-12-10-openai-average-chatgpt-query-consumes-2-9-watt-hours-of-electricity-and-0-91-mil.md) 那篇里"长尾的重任务吃掉大部分电力"的结论是一致的——Agent 越普及,推理需求越由这条尾巴决定。第二是延迟,而且是包含安全审查在内的端到端延迟。受益的层次会是:第一层是推理算力本身,NVIDIA 的 GPU 以及 Cerebras、Groq 这类主打低延迟推理的芯片,低延迟正好是它们的卖点,利好 AI板块;第二层是数据中心和网络,实时交互对网络往返时延敏感,靠近用户的推理节点和高速互联(Broadcom、Arista 这类)会更重要;第三层是 Agent 安全和监控这一层,OpenAI 自己把激活探针放进了关键路径,说明"实时、低开销的 Agent 监督"本身就是一个技术瓶颈,之前写过的 Agent 安全创业公司如果做不到实时,可能会在这类场景里被边缘化。这里不挂 edge AI板块,因为文中 Skydive 明确是靠云端模型和网络完成的,端侧只是客户端执行。

现在还早,Skydive 只开放给 Pro 用户,使用时长被额度卡得很死,文中所有速度数字都是 OpenAI 自己给的,也没有独立测试。值得跟踪的信号是:后续 OpenAI 会不会下调 Skydive 的 token 消耗或者把它放进更便宜的套餐——如果成本能快速降下来,说明推理效率的进步跑赢了 Agent 的算力胃口;如果一直只能在高价套餐里限时使用,那它对收入的拉动就很有限。
