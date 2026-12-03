# The most important indicator in AI hasn’t turned red yet
https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/

这篇文章讨论的其实是整个 AI 基础设施投资周期里最核心的一个问题：怎样在泡沫破裂之前看到预警信号。过去一个月 Nvidia 的丑闻、Megaspeed 走私案、对华限制加码，让市场开始担心 GPU 经济学是否要迎来"泡沫破裂时刻"。文章认为，比股价更早反映真实需求的指标是 GPU 的现货租赁价格——如果算力需求真的在萎缩，最先出现的会是租金下跌，而不是财报下修。

文章指出，目前 SemiAnalysis、SiliconData、Ornn 这几家算力价格指数都显示现货价格基本稳定。具体数字是：Ornn 的数据中，一块 Nvidia B200 每小时租金是 8.92 美元，三个月前是 6.38 美元；SemiAnalysis 的口径从 5.52 美元升到 6.62 美元，涨幅小一些，但方向一致；S&P 上周刚推出的 Platts 美国 GPU 算力价格指数给出的是 8.24 美元。也就是说，不仅没有崩，反而在涨。针对中国远程访问禁令，Ornn 的市场负责人表示按需市场出现过一次轻微下滑，但只是一次性的；SiliconData 的研究负责人也说，几周过去了没有看到任何需求层面的冲击。neocloud General Compute 的 CEO 估计，推理服务商切断中国客户之后大约会有 1GW 的算力回流到市场，"很多，但不足以造成严重过剩"。

文章同时提醒，这些指数之间的差异本身就说明算力市场仍然非常碎片化：数据主要来自 neocloud，而超大规模云厂商更多签的是长期合同，不在短期租赁市场里成交。所以这个指标更像是"边际价格"，而不是整个市场的平均价格。

为什么租金对 Nvidia 这么重要？文章的逻辑可以拆成三层。第一，租金决定 neocloud 能多快把借来买芯片的钱还给贷款方——按 Ornn 的测算，在当前价格下 B200 大约 9 个月就能回本。第二，正是这类回本测算支撑了 Nvidia 为客户兜底的决定：Nvidia 承诺为数据中心租约提供最高 1180 亿美元的担保，并承诺如果客户收入不足，最多向客户回购 320 亿美元的算力。第三，这就意味着 Nvidia 的风险敞口已经不只是"卖芯片"，而是和下游租金直接挂钩——如果它生产或融资了太多无法产生收入的芯片，它自己就会陷入麻烦。文章还指出一个"倒计时"：Nvidia 目前可以把原本流向中国用户的芯片转卖给其他客户来维持销量，但这个缓冲能持续多久并不清楚，尤其是市场担心未来几年交付的芯片会多于数据中心能安装和运营的数量。

文章也没有回避不乐观的数据。第一个问题是租金与 token 价格之间的剪刀差在扩大：token 价格在降，租金在涨，GPU 使用者需要更多的需求才能盈亏平衡。SiliconData 认为过去一年租金涨得比市场预期快，并且在经历了一个夏天的降价之后，前沿实验室模型的 token 价格已经趋稳。第二个问题是 OpenRouter 和 Ramp 这类衡量 AI 支出的机构看到 token 用量增长放缓、支出水平停滞。行业一直押注杰文斯悖论——效率越高、总消耗越多——但最新数据显示这个效应正在减弱。最后文章引用了 Leopold Aschenbrenner 的极端乐观观点：他认为"递归自我改进"（RSI）会让 GPU 租金涨到每小时数百美元，市场把租金上涨当成大宗商品周期是看错了。

个人看法：这篇文章其实给出了一个很好用的框架，判断 AI 基础设施有没有见顶，可以同时看三个价格：1. GPU 租金（算力的边际价格）；2. token 价格（推理服务的售价）；3. 企业 AI 支出（最终需求）。现在的状态是第一个在涨、第二个在降但开始企稳、第三个在放缓。这说明当前的瓶颈不在算力供给，而是在"把算力变成收入"的那一环——和之前 [Ramp data shows AI spending stalling just as Anthropic nears its IPO](2026-11-08-ramp-data-shows-ai-spending-stalling-just-as-anthropic-nears-its-ipo.md) 以及 [Tokenomics: putting a price on intelligence](2026-11-21-tokenomics-putting-a-price-on-intelligence.md) 里讨论的问题是同一个：中间那层的利润被两头挤压。

从投资角度先找瓶颈：短期内算力仍然稀缺，所以真正握有可交付 GPU 和电力的那一层还在受益，受益的层次会是：第一层仍然是 Nvidia 这类 GPU 厂商，以及 HBM 供应链（SK hynix、Micron）；第二层是已经拿到电力和机柜、能马上出租算力的 neocloud（CoreWeave、Nebius 这类），租金上涨直接改善回本周期；第三层反而是这篇文章里出现的"算力价格指数"本身——Ornn、SiliconData、S&P Platts 开始给 GPU 小时定价，意味着算力正在被金融化，未来可能出现算力期货、对冲工具，这是一个很值得关注的新基础设施层。利好 AI 板块，但要注意风险集中在哪里：和 [Nvidia clarifies when it will and won’t keep financing neoclouds](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md) 以及 [Anthropic’s IPO puts AI’s circular financing boom to the test](2026-11-19-anthropic-s-ipo-puts-ai-s-circular-financing-boom-to-the-test.md) 呼应，Nvidia 用 1180 亿美元租约担保把自己和下游租金绑在了一起，一旦租金拐头，风险会沿着融资链条反向传导到上游，而不是只停留在 neocloud 那一层。

至于 Aschenbrenner 的"每小时数百美元"，我认为更像是一种押注而不是预测，不应作为判断依据。现在只能说领先指标还没转红，但值得关注的是 Ornn、SemiAnalysis 和 S&P 三个指数在接下来几个月是否同步拐头，以及中国禁令释放出来的那约 1GW 算力被消化之后，B200 租金还能不能维持在 8 美元以上。
