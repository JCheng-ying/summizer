# Solidigm cancels planned $45bn memory chip fab in Marcy, New York
https://www.datacenterdynamics.com/en/news/solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york/

这篇新闻表面上是一个工厂项目取消,背后其实暴露了美国"芯片回流"叙事里一个很少被正面讨论的矛盾:出口管制和本土建厂补贴是两套相互掣肘的政策,而存储芯片又恰好是 AI 基础设施里当前最紧的瓶颈之一。

文章指出,SK Hynix 旗下的美国子公司 Solidigm 放弃了在纽约州 Marcy 建设存储芯片工厂的计划。原计划是投资至少 450 亿美元,建一个包含两座 NAND 晶圆厂的园区,土地期权租赁协议现已终止。根据路透社的报道,直接原因是美国政府没有批准 SK Hynix 向其中国大连工厂运送设备的出口许可,而 SK Hynix 原本希望先扩大大连的产能,再启动美国项目;CNBC 援引知情人士称,Solidigm 原计划用大连工厂的销售收入来为美国项目融资。纽约州州长 Hochul 公开表示失望,并把责任指向联邦政府"未能为这项投资扫清道路"。Solidigm 表示正在全球范围寻找其他建设 NAND 工厂的地点,但目前没有确定计划。文章还提到,上个月 SK Hynix 已经以资本市场环境和股价走势为由搁置了 Solidigm 的 IPO。

把这几件事串起来看,逻辑链条其实很清楚:第一,美国工厂的资金来源依赖中国工厂的现金流;第二,中国工厂的扩产依赖美国批准设备出口;第三,美国不批出口许可,中国工厂扩不了产,美国工厂也就没钱建;第四,IPO 这条替代融资渠道又因为市场环境暂停。这是一个典型的政策互锁,而不是单纯的商业决策失误。

这和之前几篇关于存储短缺的文章形成了直接呼应。[AI 服务器 OEM 因存储短缺涨价 45% 那篇](2026-11-23-ai-server-oems-hiking-prices-by-45-as-memory-shortage-bites-report.md)讲的是需求端已经被存储卡住,而 [Micron 因劳资纠纷暂停 45 亿美元存储工厂建设那篇](2026-11-08-ongoing-labor-dispute-sees-micron-pause-construction-at-its-4-5bn-memory-fab-in-.md)讲的是供给端在美国本土扩产的阻力。现在 Solidigm 的取消意味着供给端又少了一个本土新增来源,存储短缺的缓解时间可能比市场预期更晚。

个人看法:这里的瓶颈有两层,第一层是 NAND 和 DRAM 的物理产能,第二层是"在哪里扩产"的地缘政治约束。按"谁在解决瓶颈"的逻辑,受益的层次会是:第一层是已经拥有在产产能、并且不受这次出口管制直接影响的存储厂商,比如 Samsung、Micron、Kioxia 和 Western Digital/SanDisk,短缺延长意味着它们的定价权延长;第二层是半导体设备商,包括 Applied Materials、Lam Research、Tokyo Electron,虽然少了一个美国项目订单,但 Solidigm 说要在全球另找地点,存储资本开支总量未必下降,只是地点在变;第三层是 AI 服务器和数据中心运营方,它们处在承担成本的一端,存储涨价会压缩其利润率,这对 AI 板块整体是一个成本面的利空信号。对 edge AI 板块来说,端侧设备同样依赖 NAND 存储,如果短缺延续到消费级产品,端侧 AI 设备的成本也会被抬高。

目前还只是一个项目取消,还不能说明整个美国存储回流计划失败。值得跟踪的是 Solidigm 最终选择的新地点,如果落在日本、韩国或东南亚,说明出口管制正在把本应回流美国的产能推到第三地。
