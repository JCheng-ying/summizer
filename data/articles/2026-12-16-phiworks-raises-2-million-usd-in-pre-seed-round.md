# PhiWorks Raises $2 Million USD in Pre-Seed Round
https://thequantuminsider.com/2026/12/17/phiworks-raises-2-million-usd-in-pre-seed-round/

(说明:这篇是 PhiWorks 自己发布的新闻稿,公司对自身技术领先性的描述属于利益相关表述,未经独立验证。)

这篇新闻稿本身只是一笔 200 万美元的种子前融资,金额很小,但它背后的命题值得记一笔:当量子计算从几十、几百个含噪声比特的实验机,走向需要成千上万甚至上百万物理比特的容错系统时,硬件之上需要一层什么样的软件?今天的量子软件大多是"线路设计 + 针对某台机器做优化",而容错时代真正缺的,是类似经典计算机操作系统内核那一层——负责编译、编排、调度和运行时管理,并且不绑定某一种物理比特路线。

文章指出,PhiWorks 是悉尼科技大学(UTS)量子软件与信息中心的衍生公司,由该中心主任 Simon Devitt 教授(任 CEO)和 Gregg Rowley 博士(任 COO)创立,本轮由 Ground State Ventures 领投,这也是这家基金的第一笔澳大利亚投资。公司的产品叫 Rottnest Quantum Kernel,建立在创始团队此前开发的容错编译平台 Rottnest 之上,目标是提供大规模容错机所需的编译、编排、调度和运行时软件层,而且宣称与底层物理比特类型无关。Devitt 的说法是要做"量子计算的 Linux",并认为其他类似项目主要停留在性能分析和基准测试层面,而他们已经有一个足以在大规模量子计算机上使用的完整编译系统。文章还提到,这个 25 人的研究团队此前已为 DARPA、澳大利亚国防部以及多家全栈量子计算公司交付过软件和服务合同。新资金将用于扩充团队、加速产品开发,并让内核支持所有类型的量子硬件。

个人看法:把这篇和最近几篇放在一起看,"容错软件栈"已经明显变成一条独立赛道。[Q-CTRL expands Fire Opal into fault-tolerant quantum computing](2026-12-01-q-ctrl-expands-fire-opal-into-fault-tolerant-quantum-computing.md)、[Xanadu releases PennyLane 2.0 for fault-tolerant quantum computing](2026-12-16-xanadu-releases-pennylane-2-0-for-fault-tolerant-quantum-computing.md)、[Quantum Art develops compiler to reduce Clifford operations](2026-12-14-quantum-art-develops-compiler-to-reduce-clifford-operations-to-four-gates-or-few.md),再加上做纠错解码的 [Riverlane](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md),大家都在抢同一个位置:硬件路线还没分出胜负,但不管最后是超导、离子阱、中性原子还是光子胜出,上面都需要一层把逻辑线路翻译成大规模纠错操作并调度起来的软件。目前来看这层大概有三种玩法:1. 硬件厂商自己做全栈软件,绑定自家机器;2. 做开发框架和编译器的平台公司(Xanadu、Classiq、Q-CTRL)往容错方向延伸;3. 像 PhiWorks 这样从学术编译器出发,直接押注"跨硬件内核"这个位置。第三种的上限最高(真做成了就是 Linux 那样的标准层),但风险也最大,因为全栈厂商未必愿意把运行时这一层交给第三方。

投资角度先找瓶颈:量子计算板块当下卡住的不是软件,而是物理比特的规模、保真度和纠错开销,所以资金和估值仍会主要流向能把逻辑比特做出来的硬件公司;软件内核这一层要等到真正有成规模的容错机器需要"操作系统"时才会兑现价值。因此对量子计算板块只能算一个弱的结构性信号:说明资本开始为容错时代的软件栈提前布局,受益的层次是第一层仍然是硬件路线的领跑者,第二层是纠错解码和控制系统(Riverlane、Q-CTRL 这类),第三层才是编译/调度内核。200 万美元的种子前轮对整个板块几乎没有影响,也没有公开市场标的可以直接对应。值得跟踪的信号是 PhiWorks 后续是否能和某家全栈硬件厂商签下运行时层面的合作,这比任何融资额都更能说明"跨硬件内核"这条路走不走得通。和 [QphoX](2026-12-16-qphox-announces-25-million-series-a-to-connect-and-scale-quantum-computers.md) 一样,Ground State Ventures 这类专注量子的基金在做的事情,是在硬件之外的"连接层"和"软件层"提前铺点,这个方向值得持续看。
