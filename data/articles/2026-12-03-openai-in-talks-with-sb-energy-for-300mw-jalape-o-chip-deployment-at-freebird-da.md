# OpenAI in talks with SB Energy for 300MW Jalapeño chip deployment at ‘Freebird’ data center in Texas - report
https://www.datacenterdynamics.com/en/news/openai-in-talks-with-sb-energy-for-300mw-jalape%C3%B1o-chip-deployment-at-freebird-data-center-in-texas-report/

这篇报道的意义在于,OpenAI 的自研芯片第一次有了一个具体的、百兆瓦级的部署地点。过去一年 OpenAI 一直在讲"自研加速器",但芯片真正改变产业格局的时刻不是发布,而是成规模装进机房、接上电、跑真实负载的时候。

文章指出,据 The Information 报道,OpenAI 正与软银子公司 SB Energy 洽谈,在德州 Milam County 的 1.2GW Stargate 数据中心"Freebird"部署约 300MW 的自研 AI 加速器 Jalapeño,SB Energy 负责该园区的建设和运营,并正在和贷款方商谈数十亿美元借款,利率据称在百分之十几的高位,尚未敲定。文章回顾,OpenAI 在 2025 年 9 月把 Milam County 列为 5000 亿美元 Stargate 项目的五个站点之一,当时 SB Energy 定位为提供"带电基础设施";2026 年 1 月 OpenAI 和软银各向 SB Energy 投入 5 亿美元。德州监管备案显示一期是约 5.5 万平方英尺、四个数据厅的单层建筑,预估成本 4.7 亿美元,原定 10 月 15 日完工,但尚无官方消息。文章还给出了 Jalapeño 的规格:与 Broadcom 合作设计,单颗 700W,机架 128 颗芯片、pod 2048 颗 ASIC;128 颗芯片可提供 1.7 exaflops 的 4-bit 算力,配 27.5TB HBM4,每个封装 15.4TBps 内存带宽。此外 OpenAI 上月披露曾在 2025 年初用自家模型辅助设计这颗芯片,o3-mini 带来了"不小的 PPA 改进",包括向量单元标准单元面积减少 13%、矩阵单元减少 10%——这正是我们之前写过的 [OpenAI 称模型带来芯片设计改进](2026-11-19-openai-claims-its-models-have-delivered-chip-design-improvements-across-both-in-.md) 那篇的后续。

拆开看这笔交易有三个值得注意的地方。第一,电力方是太阳能和储能开发商出身的 SB Energy,这说明 Stargate 的选址逻辑是"先有电,再放芯片",和之前 IEEE Spectrum 那篇 AI 重塑能源系统的文章里讲的"数据中心必须与电网容量同步规划"一致。第二,融资利率在高十几,远高于超大厂自建数据中心的资金成本,说明即便是 OpenAI 的项目,开发方承担的风险溢价也很高。第三,300MW 只是 1.2GW 园区的四分之一,意味着同一园区里自研芯片与其他加速器大概率会并存,自研芯片是补充而不是替代。

个人看法:这件事的瓶颈其实有两个:一是 OpenAI 对 Nvidia 的单一依赖和成本压力,二是"通电产能"的稀缺。Jalapeño 解决的是第一个,SB Energy 解决的是第二个。受益的层次会是:第一层是定制 ASIC 的设计和代工链条,Broadcom 作为合作设计方最直接,其后是 TSMC 先进制程与先进封装;第二层是 HBM,每 128 颗芯片 27.5TB HBM4 的配置意味着 SK hynix、Samsung、Micron 的 HBM 需求不会因为"去 Nvidia 化"而减少,反而跟着自研芯片一起扩张,这也呼应了之前 [AI 服务器因内存短缺涨价](2026-11-23-ai-server-oems-hiking-prices-by-45-as-memory-shortage-bites-report.md) 的判断;第三层是能源,SB Energy 这类"光伏+储能+数据中心"一体化开发商,以及德州电网相关的输变电设备。因此利好 AI板块(自研加速器与 HBM 供应链)和能源板块(GW 级园区的电力配套)。不过目前还只是"在谈",一期完工状态也没有官方确认,高利率融资本身就是一个风险信号。值得跟踪的是 Freebird 一期是否正式投运,以及 Jalapeño 首批量产交付的时间点。
