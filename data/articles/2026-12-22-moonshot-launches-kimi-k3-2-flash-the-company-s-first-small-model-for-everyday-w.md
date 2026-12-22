# Moonshot launches Kimi K3.2 Flash, the company’s first small model for everyday work
https://siliconangle.com/2026/12/22/moonshot-launches-kimi-k3-2-flash-the-companys-first-small-model-for-everyday-work/

这篇文章背后的命题是,模型公司的竞争正在从"单个模型有多强"转向"一个大模型能指挥多少个便宜的小模型"。如果这种分工成立,决定企业账单的就是完成一个任务总共要花多少 token,而不只是每百万 token 的标价。Kimi K3.2 Flash 恰好把这两个数字的矛盾摆了出来:单价很低,用量很高。

文章指出,Moonshot AI 发布了公司第一款主打速度和成本的小模型 Kimi K3.2 Flash,支持 100 万 token 上下文以及图像和视频输入,面向摘要、文档处理、信息抽取、分类和轻量编程这类高频任务。公司的设计思路是让旗舰 K3.1 Pro 负责拆解任务、规划和审查,再调度一批 Flash 子 agent 并行执行,比如在软件工程里分头阅读代码库、改代码和跑测试。Moonshot 也承认,复杂任务仍然是 K3.1 Pro 更强,Flash 和其他前沿模型之间还有差距。

性能和价格要分开看。性能上,Flash 在多模态推理基准 MMMU-Pro 上得分 83.9,GPT-6.2 Sol 是 87.6,Claude Opus 5.5 是 87.7,文章说明这些是公司内部报告,应按未经独立验证处理。价格上,Flash 每百万输入 token 0.3 美元、输出 1.2 美元、缓存输入 0.6 美分,GPT-6.2 Sol 对应是 2 美元、10 美元和 10 美分,输出单价大约是对方的八分之一。

问题出在用量。文章引用 Artificial Analysis 的独立评测,K3.2 每个任务平均生成 27.7 万 token,而中位数是 7.97 万,接近 3.5 倍,Moonshot 自己也说模型有过度解释、过度思考的倾向。粗略算一下,只看输出,27.7 万 token 按 1.2 美元计价约 0.33 美元;如果另一个模型用中位数的 token 量、按 Sol 的价格计费,约 0.8 美元。也就是说它仍然便宜,但差距从八倍缩小到两倍多。这里的假设是对手正好处在中位数,原文没有给出 Sol 的实际用量。如果拿来比较的是同样低价、但更简洁的小模型,优势就可能消失,文章也提醒,不控制推理和回答长度,它反而可能更贵。

个人看法:这和 [Tokenomics](2026-11-21-tokenomics-putting-a-price-on-intelligence.md) 那篇讲的按 token 计价是同一个问题的两面。按 token 收费对客户看起来公平,但模型啰嗦的成本也由客户承担,所以更合理的比较单位应该是"每完成一个任务多少钱"。多 agent 架构会放大这一点,一个 Pro 带十个 Flash,每个都多想三倍,省下的单价很快就会被吃掉。另外 token 多也意味着生成时间长,和它主打的速度有一定矛盾。开源权重阵营里 [Mistral 上周发布的 Nano 和 Flash 5](2026-12-17-mistral-takes-aim-at-china-s-open-ai-dominance-with-two-new-models.md) 走的是减少参数量的路线,同样在争夺这类高频任务。这篇原文没有说明 K3.2 Flash 的参数规模,也没有提是否开放权重,目前不能直接默认它和之前的 K3 一样可以自己部署。

更值得注意的是文章最后一句:这个模型在设计上支持华为 Ascend 950DT 和阿里巴巴的 Zhenwu M890。之前那篇[出口受限的 Nvidia 芯片](2026-11-13-export-banned-nvidia-chips-are-behind-china-s-most-powerful-ai-models-uh-oh-jens.md)提到,有研究认为 Kimi K3 系列带有在 Blackwell 上训练的痕迹;[汕头的 Ascend 950DT 数据中心](2026-11-19-data-center-powered-by-huawei-ascend-chips-launches-in-china.md)则显示国产芯片先从推理切入。把它们放在一起,我的理解是中国模型公司正在把训练和推理分开处理:训练仍然需要最强的芯片,推理尽量迁到国产芯片上。小模型对单卡性能要求低、调用量大,是最适合先迁移的一类。文章只说"支持",没有说训练用了什么芯片,也没有给出在国产芯片上的实际速度。

先找瓶颈。对 Moonshot 来说,瓶颈是拿不到足够的先进芯片来承接大规模推理。受益的层次会是:第一层是国产推理芯片和配套的内存,也就是华为 Ascend 和阿里巴巴旗下的芯片业务,模型在发布时就完成适配,能减少客户迁移的麻烦;第二层是推理优化和 agent 调度软件,能控制输出长度、把任务分给合适模型的那一层,直接决定低价能不能变成低成本;第三层是使用这些模型的应用公司,它们拿到了更便宜的选项。相对承压的是 Nvidia 在中国的推理份额,以及同价位的小模型厂商。

板块上利好 AI板块,机制是单价下降和多 agent 并行会推高总的推理量,中国算力链条的弹性更大。但对模型公司自己的利润率,这更像价格战的延续。

它的 API 还没有正式上线,文章说很快开放,所以真实成本要等开发者跑过才知道。值得关注的是第三方测出的单任务总成本,以及有没有云厂商公布它在 Ascend 或 Zhenwu 上的实际吞吐。
