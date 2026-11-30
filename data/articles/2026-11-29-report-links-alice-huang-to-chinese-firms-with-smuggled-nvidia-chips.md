# Report links Alice Huang to Chinese firms with smuggled Nvidia chips
https://siliconangle.com/2026/11/27/report-links-alice-huang-to-chinese-firms-with-smuggled-nvidia-chips/

这篇报道把英伟达丑闻从"CEO 私人问题"进一步推到"出口管制到底有没有被执行"的层面。如果最先进的 Blackwell 整机柜可以出现在中国境内的数据中心里，还被拿去当贷款抵押物，那么问题就不只是某一个人，而是整个 GPU 分销链条的可追溯性。

文章指出，Bloomberg 通过审阅中国的监管文件，把 Alice Huang 和多家据称持有走私英伟达芯片的中国公司联系起来。调查聚焦于中国的长三角数据中心园区（Yangtze River Delta Project），发现它与 Alice Huang 去年之前担任负责人的新加坡云服务商 Megaspeed 有关联，Megaspeed 曾把这个园区称为自己最大的数据中心；园区总裁 Kang Wei 此前被报道为 Alice Huang 的丈夫。

文章还提出了具体的硬件清单。第一，上海 Kezhan（据称是 Alice Huang 控制的一家日本公司的子公司）在文件中披露，在该园区托管了 32 台搭载 H200 的服务器，而 H200 不能合法出口到中国；第二，Kezhan 还托管了一个 GB200 机柜，每个 GB200 系统包含 72 颗 Blackwell B200；第三，另一家公司上海 Shuoyao 据称部署了一个 GB300 机柜，基于 Blackwell Ultra，是仅次于最新 Rubin 的英伟达第二快 GPU。两家公司都是在贷款文件里描述这些服务器的，把它们作为数百万美元债务融资的抵押物，Bloomberg 认为它们可能还持有没有用作抵押、因此没有披露的系统。文章最后提到，黄仁勋即将在众议院三个委员会和参议院银行委员会作证。

个人看法：这篇和之前几篇是同一条线索的延续，[US gov't adds Singapore's Megaspeed and subsidiaries to export block list](2026-11-24-us-gov-t-adds-singapore-s-megaspeed-and-subsidiaries-to-export-block-list.md) 说的是监管已经动手，[The questions Jensen Huang and Nvidia will still have to answer about Megaspeed](2026-11-25-the-questions-jensen-huang-and-nvidia-will-still-have-to-answer-about-megaspeed.md) 列的是悬而未决的问题，而这篇给出了具体到机柜型号的证据。我觉得最值得注意的细节不是芯片数量（32 台服务器加两个机柜，规模其实不大），而是这些 GPU 被当成了贷款抵押物。这说明在灰色市场里，高端 GPU 已经像房产一样成为可以抵押的金融资产，这本身就说明了它们的稀缺程度。

从投资角度看，先找瓶颈：现在英伟达面临的瓶颈不是需求，而是合规可信度和政策风险。这对 AI 板块的影响分两层：第一层是英伟达本身，听证会和调查带来的是治理折价和对华业务进一步收缩的风险，短期偏利空；第二层是能提供"可审计算力"的一方，包括美国本土的大型云厂商和合规的 neocloud，如果监管要求 GPU 去向可追溯，它们反而更有优势；第三层是中国本土替代方案，比如 [华为昇腾数据中心](2026-11-19-data-center-powered-by-huawei-ascend-chips-launches-in-china.md)，走私渠道被收紧会进一步加速国产替代，但这一层不在我关注的美股板块里，只作为背景。

现在下结论还太早，Bloomberg 的调查依靠的是文件关联，Alice Huang 本人的情报背景在美国官员之间也有分歧。值得跟踪的是这两次听证会上，英伟达会不会被要求建立 GPU 级别的序列号追踪或者终端用户审计机制，如果会，这会成为整个 AI 硬件分销链的新成本。
