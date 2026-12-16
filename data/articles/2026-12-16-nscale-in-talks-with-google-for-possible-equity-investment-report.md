# Nscale in talks with Google for possible equity investment - report
https://www.datacenterdynamics.com/en/news/nscale-in-talks-with-google-for-possible-equity-investment-report/

这条消息值得关注的地方，不在于 Nscale 又找到了一个可能的出资方，而在于出资的交换条件：用股权投资换取对方采购自家芯片。如果这种"芯片厂商入股 neocloud、neocloud 回头买它的加速器"的结构成为常态，那么 neocloud 的资金缺口就会变成芯片巨头争夺算力生态份额的入口，GPU 之外的加速器路线也会借此获得规模化部署的机会。

文章援引路透社消息称，Google 和 Broadcom 都曾主动接触 Nscale，探讨潜在的业务关系。其中 Google 讨论的是一笔可能的股权投资，条件是 Nscale 采购 Google 的 TPU，这一讨论最近一次发生在几周前；与 Broadcom 谈了什么没有披露。文章还提到，Nscale 曾被传考虑与 Ionic Digital 合并，但 Nscale 称那"只是银行家带来的一个想法"，没有直接谈判。

文章把这件事放在 Nscale 最近几个月的困境里来写：第一，IPO 推迟到明年，同时还在寻求更多资金来支撑数据中心扩建；第二，放弃了收购 Anyscale 的计划；第三，不得不否认出售西弗吉尼亚旗舰项目的报道，而该项目在资金到位前处于暂停状态。Nscale 的主要客户包括 Microsoft，西弗吉尼亚园区原定租给 Anthropic。COO Justin Osofsky 在本月早些时候表示，公司已经在支出上加强纪律，"每一美元都要证明自己的价值"。

需要强调，这仍然是基于单一匿名信源的报道，Nscale 尚未回应，Google 是否会真的出资、金额多大、TPU 采购规模多少都没有任何数字。

个人看法：这条和之前几篇关于 Nscale 的文章可以串成一条完整的线索：先是 [Nscale 的 Anthropic 数据中心因 NVIDIA 收紧开支而搁置](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md)，然后是 [否认出售西弗吉尼亚 Monarch 园区](2026-12-14-nscale-denies-reports-of-plans-to-sell-monarch-compute-campus-in-west-virginia.md)，再到 [与 Ionic Digital 短暂探讨合并](2026-12-15-nscale-and-ionic-digital-briefly-explored-merger.md)，现在是 Google 以 TPU 换股权。这条线的核心瓶颈非常清楚：不是需求，因为 Microsoft 和 Anthropic 这样的客户都在；而是资本，neocloud 需要在拿到租金之前先垫付巨额的 GPU 和建设资金，一旦上游（比如 NVIDIA 这类原本扶持 neocloud 的芯片厂）收紧支持，资金链就会立刻承压，这也呼应了 [Bloomberg Intelligence 下调 neocloud 支出预测 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md) 的判断。

谁在解决这个资本瓶颈，谁就是这一轮的受益者。目前来看有三种方式：1. 芯片厂商以"股权换采购"的方式补位，Google 用 TPU 做的正是 NVIDIA 过去对 CoreWeave 这类公司做的事情，这对 Google 的 TPU 外销战略是一个很好的切入口（参考之前 [Google 扩展 TPU 家族](2026-11-09-google-advances-agentic-ai-custom-silicon-expanding-tpu-family-with-8tx-and-8i-m.md) 的文章），而 Broadcom 作为 TPU 的设计合作方，也会随 TPU 出货量受益（参考 [Broadcom AI 芯片收入大增](2026-12-09-it-s-business-as-usual-for-broadcom-as-ai-chip-sales-surge-245-driving-another-e.md)）；2. 下游大客户直接出资或补贴，比如今天早些时候写过的 [Anthropic 为 TeraWulf 贷款补贴利息](2026-12-16-anthropic-to-subsidize-interest-on-5-25bn-terawulf-loan-for-kentucky-ai-campus.md)；3. 并购整合，小 neocloud 被并入有资产或现金流的公司。对 AI 板块来说，这件事的含义是分化的：算力需求本身没有消失，AI 基础设施层（尤其是能拿到 TPU、ASIC 订单的 Google、Broadcom）仍然是确定性更高的一层；但单纯靠融资扩张、没有芯片厂或大客户背书的 neocloud 风险在上升。现在还只是"谈过"，值得跟踪的是 Nscale 最终的融资结构里是否真的出现 TPU 采购条款——如果出现，说明 GPU 之外的加速器开始通过资本手段打进第三方云，这比任何 benchmark 都更能说明 TPU 外销的进展。
