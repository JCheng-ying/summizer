# Oracle reportedly borrowing up to $15.7B from Broadcom to buy OpenAI chips
https://siliconangle.com/2026/12/30/oracle-reportedly-borrowing-up-to-15-7b-from-broadcom-to-buy-openai-chips/

这篇短讯背后的命题是:当模型公司自己借不到足够便宜的钱时,自研芯片要靠谁的资产负债表才能落地?如果报道的安排成立,答案是芯片设计方出钱、云厂商背债、模型公司租用。芯片能不能规模部署,除了看性能和良率,还要看有没有人愿意在中间承担这笔债务。

文章指出,Oracle 在周二的监管文件中披露了一笔来自 Broadcom 的贷款,用来购买数据中心设备。具体条款有四点:第一,额度最高 157 亿美元,可以在 2029 年 3 月 29 日之前分批提取;第二,年利率 5.5%;第三,最多分 20 期偿还;第四,用这笔钱买来的设备本身作为抵押物。这里要分清哪些是披露、哪些是报道:文件确认了贷款和条款,但没有说明买什么硬件。"可能用来购买 OpenAI 的 Jalapeño 芯片,再由 OpenAI 从 Oracle 租回去跑内部负载"这一部分,来自 The Information 的报道。文章认为,Broadcom 之所以参与,大概是因为它帮助 OpenAI 开发了这颗芯片,所以借出去的钱有一部分可能会以硬件收入的形式回到自己手里。

文章还交代了两家公司的绑定程度。据《华尔街日报》,OpenAI 承诺未来五年在 Oracle 云服务上花费 3000 亿美元,核心项目是德州 Abilene 的八栋楼园区,本月初投入使用,目前装有 45.5 万颗 Nvidia GB200 加速器。至于 Jalapeño,OpenAI 在 8 月公布的基准测试称,它的解码吞吐量约为"现有最佳"硬件的三倍。解码是模型处理提示词时的主要计算环节之一,OpenAI 把优势部分归因于减少了机架内的数据搬运:数据没到位,计算单元就只能空等,而少搬数据也更省电。这些是 OpenAI 自己的测试结果,文章没有给出独立验证。OpenAI 还表示后两代 Jalapeño 已经在研发,文章据此推测 Oracle 将来可能继续部署新一代,OpenAI 也可能向其他云厂商开放自研芯片,用来弥补近期的收入放缓。消息当天 Oracle 股价下跌 1.4%。

个人看法:这篇基本补上了之前留下的一个问题。12 月 14 日写 [Oracle 称资金到 2030 年全部到位](2026-12-14-oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai.md) 时,CFO 提到有一笔 157 亿美元的供应商授信会在 10-Q 里披露,但没有说是谁,当时我把供应商身份列为跟踪点。现在金额完全对得上,应该就是同一笔,供应商是 Broadcom。这也意味着它不是新增的融资,而是已经算进"资金全部到位"里的一块,不能重复计算成新的利好。它同时呼应了 [放贷方对 OpenAI 收紧条款](2026-12-20-report-open-ai-lenders-demanding-shorter-repayment-periods-stricter-terms-to-pro.md) 那篇里的说法,即 Broadcom 已同意为 Jalapeño 部署所需资金的大部分提供融资支持,只是如果用途属实,借款人不是 OpenAI,而是 Oracle。

我觉得最值得琢磨的是利率。5.5% 明显低于 [Oracle 为 OpenAI 项目融资](2026-11-23-oracle-secures-funding-needed-for-openai-buildout.md) 时 7% 到 8.65% 的票据利率,更低于 [SB Energy 部署 Jalapeño](2026-12-03-openai-in-talks-with-sb-energy-for-300mw-jalape-o-chip-deployment-at-freebird-da.md) 洽谈中百分之十几的借款成本。期限和抵押条件不同,不能直接比较,但方向很清楚:Broadcom 不是按纯粹的放贷人在定价,更像是用较低的利息换芯片出货。代价是风险叠加。抵押物是芯片,如果买的真是 Jalapeño,它是围绕一家公司的需求设计的,转手市场会比 Nvidia GPU 窄得多;一旦 OpenAI 缩减租用,Oracle 的还款来源和 Broadcom 手里抵押物的价值会同时受损。

先找瓶颈:Jalapeño 这里卡住的不是芯片设计,而是谁来为部署垫钱。按这个思路,第一层是 Broadcom,它直接解决了这个瓶颈,短期订单能见度提高,但收入里有一部分由自己的贷款支撑,质量要打折扣,和 [Anthropic IPO 那篇讲的循环融资](2026-11-19-anthropic-s-ipo-puts-ai-s-circular-financing-boom-to-the-test.md) 是同一类结构;第二层是定制芯片背后的台积电先进制程与封装,以及 SK hynix、Samsung、Micron 的 HBM,只要芯片真的出货,它们收的是货款,不用承担这笔贷款的信用风险,我认为是相对更干净的受益方;第三层是 Oracle,拿到了较便宜的资金,但债务和对 OpenAI 的客户集中度也一起上升;第四层是 OpenAI,用租赁代替购买,省下了前期现金,却没有减少长期的付款义务。对 Nvidia 来说,推理负载被分流的方向更明确了,不过 Abilene 仍是 45.5 万颗 GB200,现阶段更像补充而不是替代。所以我把它挂在 AI板块,判断是中性偏多:利好定制芯片供应链,但利空信用质量,尤其是 [OpenAI 年化收入停在 500 亿美元](2026-12-28-stalled-growth-and-soaring-costs-reportedly-threaten-openai-s-1t-ipo-plan.md) 的情况下,整条链最终依赖的还是同一个付款人。

现在芯片用途还只是报道,157 亿美元也只是上限,不等于已经提款,只能继续观察。值得关注的是 Oracle 后续季报里实际提取了多少,以及 Broadcom 下一季会不会单独披露客户融资的规模。如果提款很快、而 OpenAI 的收入仍没有起色,那么风险就是在往供应商这一侧累积。
