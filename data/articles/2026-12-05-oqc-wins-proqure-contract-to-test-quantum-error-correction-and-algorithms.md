# OQC Wins ProQure Contract to Test Quantum Error Correction and Algorithms
https://thequantuminsider.com/2026/12/05/oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms/

(说明:原文是 OQC 的公司新闻稿,"全球领先"等表述属于公司自述;文章没有披露合同金额。)

这份合同背后的命题是:英国想把"主权量子计算"拆成几个本土公司各负责一层,再拼成一台完整机器。和今天其他 ProQure 中标者不同,OQC 这一单从一开始就是三家英国公司的联合体:OQC 出超导硬件,Riverlane 出实时纠错,Phasecraft 出算法。如果这个组合能跑通,英国就有了一条从芯片到应用都不依赖外国公司的完整栈——这正是新闻稿反复强调"技术独立"和"国家安全"的原因。

文章指出,OQC 获得了 ProQure 的一份"重要合同",将与 Riverlane 和 Phasecraft 一起,在英国国家量子计算中心(NQCC)建设一个测试平台,把 OQC 自有的超导系统、Riverlane 的实时量子纠错技术和 Phasecraft 的量子算法整合到一起,为英国未来的容错量子计算基础设施打基础。OQC CEO Gerald Mullally 说,在英国设计、建造和运营量子计算机对国家和经济安全至关重要;Riverlane CEO Steve Brierly 认为下一阶段的竞争取决于谁能让量子计算机在规模化时依然可靠;Phasecraft CEO Ashley Montanaro 则表示会在 OQC 硬件上运行材料建模算法,判断量子计算在哪里能真正带来实际优势。前 GCHQ 局长 Jeremy Fleming 也为这份合同站台,把它放在国家安全的框架里。

拆开看,这个测试平台其实对应着从"能跑"到"有用"的三道关:第一道是硬件,超导量子比特本身的质量和规模;第二道是纠错,把出错的物理比特变成可以连续运行的逻辑比特,这需要实时解码能跟上比特的出错速度;第三道是应用,在真实硬件上验证某类问题(这里是材料建模)确实能比经典方法更好。三家各管一道,但只有三道都过,才算一台"商业上有用"的机器。

个人看法:这一单和同一天的 [Rigetti 合同](2026-12-05-rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million.md) 有一个很明显的重合——Riverlane 和 Phasecraft 两家同时出现在两个超导项目里,Riverlane 还出现在 [Diraq 的硅自旋项目](2026-12-05-diraq-expands-into-uk-with-14-million-quantum-computing-contract.md) 里。这印证了 [Riverlane D 轮那篇](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md) 里的判断:纠错层可能是量子计算里"不管哪条硬件路线胜出都需要"的那一层。OQC 自己则在 [Altera、OQC 和 NVIDIA 的 FPGA 控制器参考设计](2026-11-16-altera-oqc-and-nvidia-link-quantum-processor-to-gpu-computing.md) 里已经和 GPU 混合架构绑在一起,这次又补上了纠错和算法两层,产品形态越来越接近"全栈"。

按"先找瓶颈"来看,这篇点出的瓶颈其实在第三道关:应用层的价值还没被证明。[Qubit Pharmaceuticals 关门那篇](2026-12-02-qubit-pharmaceuticals-to-close-after-six-years-in-quantum-drug-discovery.md) 已经说明,只靠"量子 + 药物/材料"的故事撑不起一家公司,必须在真实硬件上拿出可重复的结果。所以受益的层次会是:第一层是纠错公司 Riverlane,同时被多个项目采用,风险最分散;第二层是算法和应用软件公司 Phasecraft,它是少数能在真实硬件上直接回答"有没有用"的一方,但也最依赖硬件进度;第三层才是整机厂商 OQC,它拿到了国家背书,但要承担路线本身的风险。板块上这篇利好量子计算板块,机制是政府采购把"硬件 + 纠错 + 算法"的完整栈放到同一个公开测试平台上,缩短了从演示到可用之间的验证周期。

不过文章没有公布合同金额,也没有给出任何硬件指标,目前只能看作一个方向性信号。值得跟踪的是 Phasecraft 在 OQC 硬件上跑出的第一批材料建模结果,能不能和经典方法做公平对比——那才是这个联合体真正要回答的问题。
