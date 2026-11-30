# Report sheds light on China ties of some US-based Nvidia partners
https://siliconangle.com/2026/11/26/report-sheds-light-on-china-ties-of-some-us-based-nvidia-partners/

如果说 Megaspeed 的问题还能被解释成"某个海外客户出了问题"，那这篇报道指向的是更难处理的一层：英伟达在美国本土的合作伙伴网络本身。出口管制的执行不只取决于芯片卖给谁，还取决于这些服务器在经过 OEM、经销商、租赁合同之后最终流向哪里。

文章指出，这项调查由华盛顿的非营利机构 C4ADS 应 CBS News 要求完成。第一个对象是加州圣何塞的 RiCloud AI，它是英伟达的 preferred partner，可以采购高端 GPU 并获得软件和技术支持。调查认定 RiCloud AI 是深圳 Yuxing InfoTech Investment Holdings 的子公司，Yuxing 的 CEO 据报道毕业于中国军方开办的大学，董事长曾任职于一家在澳大利亚受到国家安全审查的中国科技公司。RiCloud AI 最近签下一份 1.2 亿美元的合同，把英伟达服务器出租给一家台湾威士忌公司，而这家公司去年利润只有 60.9 万美元。

文章还列出了另外两条链条。第一是 Topmost Corp，据报道与一名最近因涉嫌向中国走私 GPU 被起诉的加州商人有关，其网站称自己是英伟达合作伙伴 2CRSi 的授权经销商，而 2CRSi 上个月披露收到了大陪审团传票，涉及一个"我们自己向当局举报的"客户。第二是加州的 Aivres，自 2024 年以来已向东南亚出口价值 30 亿美元的英伟达服务器，它是被列入美国商务部实体清单的浪潮（Inspur）的子公司。文章同时提到，商务部本月已经关闭了中国企业通过租用海外数据中心 GPU 绕开管制的漏洞；FT 报道英伟达已要求制造伙伴停止向东南亚四国发货；CNBC 报道新规公布后市场上挂牌出售的英伟达 GPU 数量"异常多"，其中包括数千颗 B300。

个人看法：这篇和同日的 [Report links Alice Huang to Chinese firms with smuggled Nvidia chips](2026-11-29-report-links-alice-huang-to-chinese-firms-with-smuggled-nvidia-chips.md) 其实是同一个问题的两面，一个是终端用户端，一个是分销端。把它们和 [Nvidia halts server shipments to Malaysia, Singapore, Thailand and Indonesia](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md) 放在一起看，可以总结出目前绕开管制的三种方式：1. 通过第三国 OEM 或子公司出货，比如 Aivres 到东南亚这条线；2. 通过租赁合同把算力租给与业务规模不匹配的壳公司，比如 1.2 亿美元租给一家年利润 60 万美元的威士忌公司；3. 直接走私整机柜到境内。商务部这次关闭的是"租用海外 GPU"这个漏洞，但前两种方式依然要靠逐个调查来堵。

从投资角度看，先找瓶颈：这里的瓶颈是"可证明的合规"。我觉得有一个比较直接的信号是 CNBC 说的二手 B300 大量挂牌，这说明原本为中国用户准备的那部分需求正在被挤出市场。受益和受损的层次会是：第一层，英伟达短期会损失一部分灰色需求，同时承担合规成本，对 AI 板块的龙头偏利空；第二层，那些能证明客户身份、资产在美国或盟国境内的 neocloud 和云厂商，可能以更低价格拿到这些被抛售的 GPU，这对它们反而是利好；第三层，像 2CRSi 这种服务器 OEM 和中小经销商，合规审查的压力最大，估值也最容易被重估。

现在这些都还是调查报道和指控，RiCloud、Topmost 等公司是否违法要看后续执法结果。值得关注的是东南亚发货暂停是不是临时措施，以及二手 B300 的成交价格，如果价格明显下跌，说明被挤出的需求比市场预期的更大。
