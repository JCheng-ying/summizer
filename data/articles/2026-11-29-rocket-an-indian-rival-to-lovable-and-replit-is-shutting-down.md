# Rocket, an Indian rival to Lovable and Replit, is shutting down
https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/

这件事表面上是一家印度创业公司关门，背后的问题其实是 AI 应用层的估值到底建立在什么上面。vibe coding 这条赛道过去一年靠 ARR（年度经常性收入）的高速增长讲故事，而 Rocket 的结局说明，当资本开始做真正的财务尽调时，ARR 这个数字本身就可能是最脆弱的一环。

文章指出，Rocket 已通知用户将在 12 月 31 日关停，要求用户在此之前下载代码和数据，并已停止接受新的购买。公司发言人说，原因是联合创始人兼 CEO Vishal Virani 在 9 月下旬突发严重心脏疾病，投资人因此取消了计划中的融资轮，而公司当时只剩下"几个月的现金"。Rocket 前身是 2021 年成立的 DhiWise，去年 6 月转型推出 vibe coding 平台测试版，三个月后完成 1500 万美元种子轮，由 Salesforce Ventures 领投，Accel 和 Together Fund 跟投。当时 Virani 称用户超过 40 万、ARR 达到 450 万美元，并给出了 2025 年底 2000 万到 2500 万美元、一年内 6000 万到 7000 万美元的目标。

文章同时提到另一个版本的故事：印度媒体 Moneycontrol 上周报道，Rocket 正以约 5 亿美元估值寻求 4000 万到 5000 万美元新融资，向投资人展示的 ARR 约 6000 万美元，但财务尽调据称发现这个数字只有个位数百万美元，营销支出和供应商付款也存在差异。Rocket 否认存在差异，称按行业标准报告月度经常性收入，银行到账、账面和报告收入"没有不匹配"，但没有公布任何收入数字；它还表示 EY 负责的财务尽调因为 CEO 的健康问题没有完成，而律所的法律尽调没有不利发现。根据 Tracxn，Rocket 累计股权融资 2520 万美元，剩余资金将在外部机构监督下清算后分配给员工。

个人看法：这里要区分两个层面。第一层是这家公司自己的问题，CEO 健康和收入数字争议哪个才是真正原因，文章给出的是双方各自的说法，现在没办法判断，也不应该替任何一方下结论。第二层才是对行业更有意义的：vibe coding 产品的收入很大一部分来自个人和小团队的月度订阅，流失率高、口径很容易被做得好看，用 MRR 乘以 12 得到的 ARR，对这类产品来说本来就偏乐观。而这类产品的毛利还要扣掉付给 Anthropic、OpenAI 这些模型厂商的推理费用，所以应用层公司夹在中间，增长快但利润薄。

从投资角度看，先找瓶颈：vibe coding 赛道现在卡住的不是需求，而是差异化和单位经济。受益的层次会是：第一层仍然是模型和算力，不管 Rocket、Lovable、Replit 还是 Cursor 谁活下来，推理调用都流向模型厂商和背后的 GPU 云，这是 AI 板块里相对确定的一层；第二层是有自己分发渠道或者本身就是平台的公司，比如 Anthropic 最近推出的 [Claude Ship](2026-11-23-anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-cha.md) 和 [Claude 生成桌面应用](2026-11-24-anthropic-is-trying-to-kill-traditional-desktop-apps-with-claude-generated-deskt.md)，模型厂商正在直接向下吃掉应用层的功能，这对独立的 vibe coding 工具是长期压力；第三层的独立应用公司，只有留存和真实收入都经得起尽调的才有价值。这件事对 AI 板块整体是一个小的利空信号，不是因为需求消失，而是资本对应用层收入口径会更严格，估值会被压缩。这也和 [Ramp data shows AI spending stalling](2026-11-08-ramp-data-shows-ai-spending-stalling-just-as-anthropic-nears-its-ipo.md) 那篇说的企业 AI 支出放缓放在同一条线索里。

Rocket 规模不大，单独一家关停不足以说明整个赛道出了问题。但值得关注的是接下来几个月 vibe coding 公司的融资里，投资人会不会开始要求按银行到账收入而不是 ARR 来定价，如果这成为常态，应用层的估值重估才算真正开始。
