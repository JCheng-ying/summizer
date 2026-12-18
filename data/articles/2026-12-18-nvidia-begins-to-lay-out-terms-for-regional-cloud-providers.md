# Nvidia begins to lay out terms for 'regional cloud providers'
https://www.datacenterdynamics.com/en/news/nvidia-begins-to-lay-out-terms-for-regional-cloud-providers/

Megaspeed 事件发展到现在，Nvidia 的应对已经从"国会作证"落到了"合同条款"。这篇报道披露的是 Nvidia 对美国以外云服务商的新商业模式细节：不卖 Vera Rubin，而是出租，并且按客户付费分成。如果这个模式落地，Nvidia 的收入结构会从一次性的硬件销售，部分转向类似"算力收租"的持续性分成，它和海外云服务商之间的利润分配也会被重新划定。

文章援引 Bloomberg 的报道指出，Nvidia 正在寻求"区域云服务商"对 Vera Rubin 200 GPU 做出多年期使用承诺，收入分成取决于云服务商向终端客户收取的价格。具体方案是：客户租用 GPU 每小时费用中的前 5 美元归 Nvidia，云服务商最多收取 8 美元；更贵的平台 Nvidia 抽成比例更高。文章提到，Jensen Huang 本月早些时候已透露，为防止硬件被卖到中国，公司不再向所谓的"区域云服务商"出售 GPU。背景是上个月曝出 Huang 与新加坡云服务商 Megaspeed 的高管 Alice Huang（两人无亲属关系）有婚外情，后者被指控是中国间谍，Megaspeed 也被指控把芯片走私进中国。Huang 本月在参议院银行委员会公开作证时称，Nvidia 的内部调查没有发现 Megaspeed 参与走私的证据，但也承认 Nvidia 员工在马来西亚实地检查时"感觉对方不想让我们看某些箱子"。

文章强调，Vera Rubin 及之后几代芯片"只租不卖"的细节仍在敲定，可能还会变化，Nvidia 拒绝向 Bloomberg 置评。"区域云服务商"这个说法被用于所有 Vera Rubin 的非美国出货，是否包括欧洲云服务商尚不清楚，Nvidia 据称也在考虑在美国部分场景采用这种模式。另外，11 月初 Nvidia 已要求数据中心合作伙伴降低对中国客户的敞口，至少 51% 的服务要卖给非中国公司。

个人看法：这篇是 [Huang 提出防止芯片转运方案](2026-12-10-here-is-jensen-huang-s-plan-to-stop-nvidia-chip-diversion.md) 的续集。那篇讲的是原则——Nvidia 保留所有权、云服务商披露最终用户、强制安装 Fleet Intelligence；今天这篇讲的是钱怎么分。我觉得真正值得拆的是，这个条款对谁有利。按"前 5 美元归 Nvidia、云服务商最多收 8 美元"来算，云服务商在每 GPU 小时上最多只剩 3 美元去覆盖电力、机房、网络、运维和资本回报，而且必须承诺多年期使用量，等于把需求下行的风险留给了云服务商，而 Nvidia 拿到的是一个有保底的收入流。和 [Nvidia 澄清何时继续为 neocloud 融资](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md) 以及 [Nscale 的 Anthropic 数据中心因 Nvidia 紧缩而暂停](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md) 放在一起看，Nvidia 对海外 neocloud 的姿态是在收紧，而不是放松。

所以从"先找瓶颈"的角度，这件事里的瓶颈不是算力供给，而是合规信任：美国政府不信任海外云服务商不会转运芯片，Nvidia 用所有权和分成把自己变成了这一层的"担保人"。受益与受损的层次会是：第一，Nvidia 自身的收入可见度提高，但代价是资产负债表上要持有大量出租中的系统，资本开支和折旧风险会回到它自己身上，这对 AI板块里的 Nvidia 是喜忧参半；第二，美国本土的超大规模云厂商（Microsoft、Amazon、Google）和美国 neocloud（比如 CoreWeave）相对受益，因为它们大概率不在"区域云服务商"的范围里，可以继续直接购买，在海外市场的定价上反而更有优势；第三，受损的是美国以外的独立云服务商，尤其是东南亚和中东，它们的利润空间被压缩到每小时 3 美元以内；第四，这个模式会给 AMD 和自研 ASIC 留出一点缝隙，海外云服务商如果觉得 Nvidia 抽成太重，会更认真地评估 AMD Instinct 或者本地方案。但细节还在谈，可能还会改，只能观望。值得关注的是欧洲云服务商是否被纳入"区域"定义，以及第一批签下多年期 Vera Rubin 租约的海外云服务商是谁——那会直接说明这套条款在市场上能不能被接受。
