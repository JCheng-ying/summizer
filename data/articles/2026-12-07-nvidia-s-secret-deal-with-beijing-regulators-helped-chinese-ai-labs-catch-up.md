# Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up
https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/

这篇文章其实把美国芯片出口管制里一个长期被忽视的漏洞摆到了台面上：管制的对象一直是 GPU 本身，但大模型训练真正的能力来自"GPU + 互联"这个整体系统，如果只卡住单卡算力和片间带宽，而把集群级的网络技术留在外面，管制的效果就会被系统工程大幅抵消。这件事的意义不只是英伟达又多了一桩合规麻烦，而是说明出口管制的"单位"可能需要从芯片升级到整个数据中心系统。

文章指出，2019 年英伟达以 69 亿美元收购以色列公司 Mellanox，后者做的是基于 InfiniBand 标准、用来连接 GPU 服务器的高速网络设备。当时中国反垄断监管机构要求英伟达接受若干不公开的附加条款才批准交易，目的是保证中国公司仍能获得这些技术，其中一条是 Mellanox 的关键技术不会转移到美国——因为一旦转到美国，美国监管就可能限制这些网络技术出口。英伟达 CEO 黄仁勋上周在国会被质询时，把这份协议形容为"不是秘密，而是非公开协议"，现在它因为可能涉及出口管制违规而受到新的审视。

文章把这条线索和 DeepSeek 联系了起来。DeepSeek V3 以不到 600 万美元的训练成本做出了接近前沿水平的开源权重模型，当时用的是 H800——H100 的出口合规版本，片间通信链路被降速，而且 2023 年起连 H800 也被禁止对华出口。文章引用 DeepSeek 的技术报告：为了弥补 H800 GPU 之间带宽的不足，每个节点配置了八块 400G InfiniBand CX7 网卡，用增强横向扩展（scale-out）能力来缓解带宽缺口。换句话说，美国限制的是单节点内 GPU 与 GPU 之间的 scale-up 带宽（NVLink），而不受限的 Mellanox 网络让 DeepSeek 可以在节点之间把带宽补回来，再配合软件层面的通信优化，绕过了芯片降规的大部分影响。文章说明这一联系最早由 CBS News 报道，英伟达未回应 TechCrunch 的置评请求。

文章同时承认，美国出口管制体系里还有其他可能更大的漏洞：第一是远程访问，直到上个月，中国实验室还能通过东南亚（尤其是马来西亚）的数据中心远程使用最先进的美国芯片；第二是转运，有报道称先进 GPU 可能从看似合法的买家手中被转移进中国的数据中心；第三，上个月发表的一项分析发现，多数前沿中国开源权重模型都带有至少部分在 GB200 上训练过的特征。

个人看法：这篇和之前几篇其实是同一条线索的不同切面。[Export-banned Nvidia chips are behind China's most powerful AI models](2026-11-13-export-banned-nvidia-chips-are-behind-china-s-most-powerful-ai-models-uh-oh-jens.md) 讲的是芯片本身流入的问题，[Megaspeed 被列入出口黑名单](2026-11-24-us-gov-t-adds-singapore-s-megaspeed-and-subsidiaries-to-export-block-list.md) 和 [英伟达暂停对马来西亚、新加坡等地出货](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md) 对应的是转运与远程访问，而 [黄仁勋在参议院的听证](2026-12-03-nvidia-ceo-jensen-huang-s-credibility-takes-a-beating-in-the-senate.md) 正是这句"非公开协议"的出处。这一篇补上的是第四个口子：网络互联。把这几篇放在一起看，目前来看出口管制被绕过的方式大致有三种：1.硬件本身走私或转运；2.算力远程租用；3.用不受限的周边系统（这里是 InfiniBand 网络）补足被降规芯片的短板。第三种最隐蔽，也最能说明问题——AI 训练的瓶颈从来不只是单卡 FLOPs，而是集群通信效率，这和 [GTC DC 上英伟达讲"芯片之外的瓶颈"](2026-12-01-at-gtc-dc-nvidia-takes-aim-at-ai-s-bottlenecks-beyond-the-chip.md) 是同一个道理。

从投资角度先找瓶颈：对英伟达来说，现在真正的瓶颈不是需求，而是监管与治理风险——国会、SEC、加州总检察长的多条调查线叠加，这篇文章又把 Mellanox 这桩七年前的收购拉进来，意味着网络业务（英伟达数据中心收入里增长很快的一块）也可能被纳入管制讨论。如果后续美国把 InfiniBand、高速网卡、乃至交换机纳入更严格的出口管制，受影响的层次会是：第一层是英伟达自身的网络业务在中国市场的收入，以及合规成本上升；第二层反而可能是受益方——Broadcom、Marvell、Arista 这类以太网与互联芯片厂商，在管制倒逼下全球"非 InfiniBand"路线（如超以太网联盟 UEC）的份额可能继续扩大；第三层是中国本土的互联替代，比如华为在昇腾集群里自研的高速互联方案，管制收紧会加速国产替代的确定性。对 AI 板块整体而言，这是一个偏利空的监管信号，但它冲击的是英伟达个股的估值和中国业务，不改变全球算力基础设施需求本身，算力这一层仍是确定性受益方。

不过需要说明，文章本身并没有证实英伟达违反了出口管制，只是指出协议条款与 DeepSeek 用法之间的联系；而 [司法部长 Blanche 此前表示不认为英伟达有犯罪行为](2026-12-06-attorney-general-todd-blanche-doesn-t-think-nvidia-committed-any-crimes.md)。现在还处于信息逐步披露的阶段，只能观望。值得跟踪的信号是：美国商务部是否会把高速网络设备单独列入出口管制清单，以及这份非公开协议的完整条款会不会在后续听证或 SEC 文件中被披露。
