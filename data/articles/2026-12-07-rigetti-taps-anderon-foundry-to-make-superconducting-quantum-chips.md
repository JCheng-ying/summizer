# Rigetti Taps Anderon Foundry to Make Superconducting Quantum Chips
https://thequantuminsider.com/2026/12/07/rigetti-taps-anderon-foundry-to-make-superconducting-quantum-chips/

(说明:原文是 Anderon 发布的新闻稿,"快速从设计走到流片""加速商业化"等表述属于公司自述,未经独立验证;合同金额和产能条款原文都没有披露。)

这篇新闻稿篇幅很短,但它背后的命题比单个合同大得多:量子计算会不会像经典半导体一样,走出"设计和制造分离"的代工模式。经典芯片行业在上世纪八九十年代经历过一次同样的分化——TSMC 出现之后,大多数芯片公司不再自己建晶圆厂,而是专注设计,把制造交给专业代工厂,这才有了后来 NVIDIA、AMD、Apple 这批 fabless 公司的爆发。如果超导量子芯片也开始外包制造,那么量子公司的竞争重点就会从"谁能自己把芯片做出来"转向"谁的架构设计和系统集成更好",资本开支结构也会随之改变。

文章指出,IBM 旗下的纯量子代工厂 Anderon 和 Rigetti Computing 签署了制造协议,Rigetti 可以使用 Anderon 的量子晶圆制造平台,包括工艺技术、制造能力和供应链资源。合作开始后的头几个月,Rigetti 就用 Anderon 的超导量子工艺设计套件(PDK)完成了第一款量子处理器的流片(tape out)。这里的 PDK 和经典芯片里的概念是一样的:代工厂把自己的工艺规则、标准器件和设计约束打包成一套工具,设计方只要按这套规则画版图,做出来的芯片就能在这条产线上制造。Rigetti CEO Subodh Kulkarni 在稿子里说,Anderon 量产级的 300 毫米产线很适合 Rigetti 自有的 chiplet(芯粒)架构 QPU。Anderon CEO Mukesh Khare 则强调,从设计到流片再到规模化制造的速度,是量子计算商业化的关键。

把这件事拆开看,有三层含义。第一是工艺尺寸,300 毫米晶圆是今天先进经典芯片的主流尺寸,而很多量子芯片仍然在大学或公司自有的小尺寸产线上做,换到 300 毫米产线意味着单片晶圆能切出更多芯片,工艺一致性也更好,这对超导比特的频率均一性和良率都有影响。第二是 chiplet 架构和代工的匹配,Rigetti 的路线是把多个较小的量子芯片拼接成一个大处理器,而不是做一块巨大的单片芯片,这种路线本身就更依赖"大批量、高一致性地生产相同的小芯片",天然适合交给代工厂。第三是竞合关系,Anderon 属于 IBM,而 IBM 本身就是超导量子路线的头号玩家,Rigetti 等于是让一个直接竞争对手旗下的工厂替自己造芯片——这和 Apple 当年让三星代工处理器的结构很像。

个人看法:之前写过[商务部的量子奖励机制](2026-11-21-how-the-department-of-commerce-s-quantum-awards-work-and-what-companies-give-in-.md),Anderon 拿到最高 10 亿美元的 CHIPS 激励,商务部还取得了少数股权,当时就能看出美国政府想扶持的是"量子制造底座"而不是某一家整机公司。这次 Rigetti 成为公开披露的外部客户,算是这个模式第一次有了实际订单。目前来看量子整机公司的制造策略大致有三种:1. 完全自建产线,好处是工艺可控、迭代快,坏处是资本开支重,而且小规模产线很难做到高良率;2. 交给专门的量子代工厂,也就是这次 Rigetti 的选择,好处是借用成熟的 300 毫米工艺和供应链,坏处是工艺节奏和产能排期受制于人,而且代工方的母公司还是竞争对手;3. 借用经典半导体厂的现成 CMOS 工艺,这是硅自旋路线(比如今天写的 [Quantum Motion](2026-12-07-quantum-motion-wins-14-million-uk-contract-for-silicon-quantum-computer.md))的思路。Rigetti 的选择说明,至少在超导路线里,"制造良率和规模化"已经被公司自己认定为瓶颈,而不是物理原理。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,超导量子计算当下卡住的是比特质量的一致性和规模化制造能力。受益的层次会是:第一层是掌握量产工艺的代工方,也就是 Anderon 以及它背后的 IBM,一旦有更多量子公司变成它的客户,IBM 就同时吃到整机和代工两份收入,这对 IBM 是一个不太被市场注意的增量;第二层是半导体设备和材料,超导量子芯片需要高纯度超导薄膜沉积、约瑟夫森结制造和低温测试,Applied Materials、Lam Research 这类沉积刻蚀设备商以及 Bluefors、Oxford Instruments 这类低温测试设备商都在这条链上;第三层才是 Rigetti 这样的整机公司,它省下了产线资本开支,但需要证明交给外部代工之后,芯片保真度至少不退步。结合 [Rigetti 第三季度财报](2026-11-11-rigetti-reports-q3-2026-results-and-updates-quantum-computing-roadmap.md)和[英国 ProQure 合同](2026-12-05-rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million.md)来看,Rigetti 正在同时推进政府订单和制造外包,板块上这篇利好量子计算板块,机制是"量子代工模式"有了第一个公开的外部客户,产业分工开始成形。

现在还很早,稿子里没有任何金额、产能或者良率数据,"流片成功"也不等于"芯片性能达标"。值得关注的是 Rigetti 后续会不会公布用 Anderon 产线做出来的芯片的两比特门保真度,以及除了 Rigetti 之外还有没有其他超导公司(尤其是非美国公司)签约 Anderon——如果客户名单变长,量子代工这一层才算真正立起来。
