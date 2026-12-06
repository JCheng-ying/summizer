# Attorney General Todd Blanche doesn’t think Nvidia committed any crimes
https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/

这篇报道篇幅很短,但它是 Huang 风波里第一次有行政部门的最高执法官员公开给出方向性判断:司法部目前把 Nvidia 定位成"被骗的一方",而不是"违法的一方"。如果这个定性维持下去,围绕芯片流向中国的法律责任就会从芯片厂商本身,转移到中间的服务器渠道和转运商身上,这对整个 AI 芯片出口链条的风险分布是一个重要变化。

文章指出,美国司法部长 Todd Blanche 周日在多档新闻节目上表示,他没有看到 Nvidia 违反刑法的证据,并在 Meet the Press 上说司法部把 Nvidia 视为"良好的企业公民"。他的表态出现在 Huang 本周先后出席众议院和参议院之后:众议院委员会主席批评 Huang 对自己在国家安全中的角色"故意视而不见",参议员 Elizabeth Warren 则暗示 Huang 对国会撒谎、应当被起诉。文章提到,Blanche 曾担任 Huang 的盟友 Donald Trump 的辩护律师,他说自己是"根据观看听证会"得出 Nvidia 和 Huang 没有违法的判断。同时,他也说司法部正在进行多项调查,要回答的问题是"这些公司是怎么把服务器运到中国的",而在他看来,"要做到这一点,他们必须对 Nvidia 撒谎"。至于 Huang 承认与之有婚外关系的前 Megaspeed 高管 Alice Huang,Blanche 在 Face the Nation 上说,"我甚至不知道她是不是间谍"。

这里有三点需要拆开看。第一,Blanche 说的是"没有刑事违法证据",这是刑事层面的判断,并不覆盖 [SEC 的调查](2026-11-17-sec-reportedly-investigating-nvidia-amid-huang-exit.md)、[加州总检察长的传票](2026-11-20-california-ag-issues-nvidia-with-subpoena-as-part-of-probe-into-chinese-chip-exp.md)、[股东集体诉讼](2026-11-10-nvidia-shareholders-file-class-action-lawsuit-against-chip-giant-and-its-ceo-jen.md),也不覆盖国会的出口管制立法。第二,他的判断依据是"看了听证会",而不是调查结论,文章特意点出他和 Trump 的关系,读者自然会对其独立性打折扣。第三,"他们必须对 Nvidia 撒谎"这句话其实把调查重心放在了渠道:谁在最终用户声明上作假、谁在转运,这和 [Megaspeed 被加入出口黑名单](2026-11-24-us-gov-t-adds-singapore-s-megaspeed-and-subsidiaries-to-export-block-list.md)、[Nvidia 暂停向东南亚四国发货](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md)的方向一致。

个人看法:这条线到现在可以分成三股力量。1. 国会,两党都在施压,诉求已经落到 [年底前通过出口管制立法](2026-12-05-jensen-huang-does-not-recall.md);2. 独立或地方监管,包括 SEC、加州 AG 和股东诉讼,关注的是信息披露和治理;3. 联邦行政部门,Trump 此前就 [公开力挺 Huang](2026-11-09-trump-stands-by-nvidia-boss-jensen-huang-despite-spy-scandal-but-fbi-is-investig.md),现在司法部长又把 Nvidia 定为受害方。三股力量的方向并不一致,这本身就说明政策结果还很难判断。我觉得 Blanche 的表态降低的是"Nvidia 或 Huang 被刑事起诉"这一尾部风险,但没有降低监管成本,甚至可能反过来推动国会走立法路线,因为如果行政部门不追究,国会能用的工具就只剩立法。

投资角度,先找瓶颈。对 **AI板块** 来说,这件事里的瓶颈仍然是政策确定性,而不是需求。第一层是 Nvidia 本身:刑事风险下降,对估值情绪偏正面,但治理折价(参见 [S&P 考虑下调评级](2026-11-25-s-p-considers-nvidia-credit-downgrade-over-governance-and-key-man-risks.md) 和 [Nvidia 在 SEC 文件里承认管理层问题](2026-12-04-in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues.md))不会因为一句表态消失,12 月 9 日前要交的 10-Q 仍然是更硬的信息。第二层是服务器整机、分销商和东南亚 neocloud 渠道,司法部明确把调查对象指向"对 Nvidia 撒谎的公司",这一层的法律风险反而在上升,Supermicro、Dell、HPE 这类整机厂商的渠道审核要求可能会进一步收紧。第三层是解决"芯片去哪了"这个具体问题的公司,也就是做芯片位置证明、集群遥测、出口合规审计的软件和服务,和 [Nvidia 本身新增的追踪要求](2026-11-30-nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements.md) 是同一个方向,但目前仍然只是逻辑推演,还没有看到具体订单。台积电、HBM 和高速互联这一层与此关系不大。

现在只是一次电视采访里的表态,不是调查结论,也不代表其他机构的立场。值得跟踪的是司法部的渠道调查会不会出现第一个具体被起诉的转运商或服务器分销商,以及国会的出口管制法案文本是否会在本月出台。
