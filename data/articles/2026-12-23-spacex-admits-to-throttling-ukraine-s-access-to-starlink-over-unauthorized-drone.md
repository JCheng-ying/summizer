# SpaceX admits to throttling Ukraine’s access to Starlink over unauthorized drone attacks
https://siliconangle.com/2026/12/23/spacex-admits-to-throttling-ukraines-access-to-starlink-over-unauthorized-drone-attacks/

这篇文章背后的命题是:当一张商业卫星网络同时承担战场通信,合同里的一条使用限制就可以直接变成战场上的作战边界。10 月乌克兰 Starlink 受限到底是谁下的手,争了两个月,现在 SpaceX 自己承认是它做的。这件事如果成为先例,各国政府以后采购卫星通信时,买的就不只是带宽和覆盖,还包括"谁有权改参数"。

文章指出,SpaceX 在一篇博客里承认 10 月限制了乌克兰对 Starlink 的使用,理由是怀疑存在"未经授权的无人机使用"。需要先说明的是,下面的经过基本都是 SpaceX 的单方面说法,文章没有给出乌克兰方面对这篇博客的回应。按照它的解释,问题出在两套服务的混淆:第一是商用的 Starlink,乌克兰的合同禁止用它支持进攻性军事打击;第二是面向军事系统的 Starshield,而围绕 Starshield 卫星建设的、归美国政府所有的 Space Data Network 还没有完工。在这个过渡期里,SpaceX 通过一项叫 Starshield Roaming 的服务,允许美国政府在"个别、有限的情况下"把 Starlink 用于军事目的,美国空军为乌克兰签下了约 3,500 条这样的连接,但合同只覆盖陆地和海上,明确排除飞行器。

具体的限制手段值得说清楚。标题里的"throttling"容易让人以为是降低网速,但从文章引用的 80 英里/小时(约 129 公里/小时)、"乌克兰公路最高限速"来看,限制的应该是终端的移动速度:跑在公路上的车辆还能用,飞得更快的无人机就会断线。换句话说,SpaceX 不需要识别每一台终端装在什么东西上,只用一个速度门槛就把大部分飞行用途筛了出去。SpaceX 称,限速之后它才发现未经授权的无人机使用"非常普遍",而且多数用的是零售店买来的 mini 终端,不是合同要求的军用终端。之后它在乌克兰控制区内解除了限制,在俄罗斯控制的乌克兰领土上仍然保留。文章也指出,SpaceX 没有说明何时解除、将来会不会恢复。

真正的矛盾在责任归属上。文章回顾,10 月消息刚出来时,Musk 在 X 上说这不是他的责任,Starshield 的速度和使用限制"最终"由特朗普决定,白宫随即否认下过命令。现在 SpaceX 的版本是:限速由公司执行,美国空军确认这与合同条款一致,并且不影响独立的 Space Data Network。

个人看法:这篇正好补上了前两篇缺的一块。[BT 推迟 Starlink 合作](2026-11-11-bt-delays-starlink-partnership-amid-recent-ukrainian-disruption-report.md) 那篇里,BT 说要等乌克兰断网的"噪音"平息再上线;[美军向参议员说明 Starshield 由谁控制](2026-12-21-us-military-not-spacex-calls-shots-on-starshield-senators-told.md) 那篇里,太空军的提名负责人强调不会把关键通信交给"合同条款的变数"。而 SpaceX 这次的解释,恰恰就是合同条款决定了一切。两边的话其实可以同时成立:政府拥有的 Space Data Network 归军方控制,但在它完工之前借用商用 Starlink 的那部分,开关仍然在 SpaceX 手里。所以风险最大的是中间这一类用户,也就是用着商业服务、却承担军事任务的盟友。

从投资角度先找瓶颈,这里卡住的不是卫星数量,也不是抗干扰能力(文章也承认 Starlink 正是因为难以被俄罗斯干扰才改变了战场),而是可控性:客户无法保证关键时刻服务参数不被单方面修改。那么解决这个瓶颈的受益层次会是:第一层是政府自有或主权可控的星座,美国是 Space Data Network,这一单仍由 SpaceX 建造,欧洲则是 [Eutelsat 正在换代的 OneWeb](2026-12-11-eutelsat-launches-32-next-gen-oneweb-broadband-satellites.md) 和 IRIS²;第二层是为这些星座造卫星的厂商,比如 Airbus Defence and Space、Thales Alenia Space;第三层是多轨道、多网络的终端和地面段,让一台终端可以在不同星座之间切换,不把命门押在一家身上。以上公司除 SpaceX 外原文都没有提到,是我沿产业链的延展。

落到板块上,这对太空经济板块是分化的:对主权卫星通信这条线偏利好,因为它给各国政府多花钱建自己的网络提供了一个具体理由,和 [各国政府投入 718 亿美元太空国防](2026-11-29-governments-invest-71-8b-in-space-defense-as-militarization-of-space-accelerates.md) 里说的"供应商多元化"是同一个方向;对 SpaceX 的海外政府和电信业务则是信任上的小利空,不过短期内没有同等规模的替代品,订单未必会真的流走。现在还只能观望,因为文章里没有任何客户因此取消合同。值得关注的是 BT 会不会在事实澄清后恢复上线,以及后续的政府合同里,是否开始写入"未经客户同意不得更改服务参数"这类条款。
