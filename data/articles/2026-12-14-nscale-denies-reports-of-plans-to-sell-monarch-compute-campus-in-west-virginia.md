# Nscale denies reports of plans to sell Monarch Compute Campus in West Virginia
https://www.datacenterdynamics.com/en/news/nscale-denies-reports-of-plans-to-sell-monarch-compute-campus-in-west-virginia/

这是 [Nscale Monarch 停工那篇](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md) 的后续。命题没有变：一家 neocloud 能不能在没有最大信用增级方兜底的情况下，独立为一个 GW 级、绑定头部模型公司的园区拿到项目融资。这次多出来的信息是，市场开始传出"出售"的说法，而公司选择公开否认，同时把融资时间表和合同风险讲得更清楚了。

文章指出，上周《金融时报》报道 Nscale 在施工因资金不足暂停后，正在考虑出售 West Virginia 的 Monarch 计算园区。Nscale 在 LinkedIn 上否认了出售意图，称已经在 Monarch 和 Mason 县投入超过 25 亿美元，并"致力于继续投资完成项目"；公司承认已"暂时放缓部分工作流"，等待完成全部项目融资，目标是在 2027 年第一季度完成，之后恢复并加速施工。Nscale 还给出了一个反向论证：大规模连续算力集群越来越稀缺，这反而强化了拥有和控制土地、电力和基础设施的战略价值，Monarch 的需求因此"实质性增加"。

文章补充了项目和合同的几处细节。第一是规模：园区 2250 英亩，今年 3 月收购，最高规划 8GW，第一期 2GW，预计 2028 年上半年上线，电力由 Caterpillar 的 G3520 K 快速响应燃气发电机组提供。第二是客户：第一期 460MW 已签约给 Anthropic。第三是融资风险的原文表述：Nscale 在 11 月的 IPO 招股书里写到，将通过"外部融资和经营现金流"为 Anthropic 的部署出资，并称已经和市场参与者测试过融资深度、有获取数据中心和 GPU 融资的记录，相信能在要求期限内拿到合格融资——但文章强调，当时它并没有任何已签署的融资协议。第四是合同条款：如果 Nscale 未能按时间表向 Anthropic 提供 GPU 基础设施，包括供应链延迟的情况，Anthropic 可能有权无责终止对应的那一批（tranche）。

个人看法：这篇最有信息量的不是"否认出售"，而是"按批次无责终止"这条合同条款。它说明在模型公司和 neocloud 之间，交付风险几乎完全由 neocloud 承担：Anthropic 的需求是真的，但它的承诺是有条件的，一旦延期就可以把某一批容量转给别人。这和 [Microsoft 放弃与 Nscale 扩大德州合同的选择权那篇](2026-11-05-microsoft-declined-option-for-expanded-compute-contract-in-texas-with-nscale.md) 是同一个结构——大客户手里握着期权，neocloud 手里握着债务。

先找瓶颈：瓶颈依然是融资，而且是"在客户承诺有条件的情况下融资"。银行和信贷方看的不只是 Anthropic 的名字，而是合同能不能被终止；可终止条款越宽，项目融资就越难做，这形成一个循环——融资慢导致施工慢，施工慢又提高了合同被终止的概率。在这个链条上，受益和受损的层次会是：第一层，高杠杆 neocloud 继续承压，Nscale 用"需求实质性增加"来对冲市场担忧，但在融资真正落地之前，这只是公司表态，对 AI 板块情绪偏利空；第二层，已经建成、已经通电的容量更值钱，Nscale 自己说的"连续算力集群稀缺"其实也在为这一层背书，利好有现成容量的超大规模云和运营商；第三层是能源板块里的现场发电设备，Monarch 用 Caterpillar 燃气机组供电，施工放缓意味着这部分设备交付节奏可能顺延，但只要 Nscale 坚持不卖、Q1 融资落地，订单本身并没有消失——和上周判断一样，能源这一层是在被筛选，不是被抛弃。

"否认出售"能说明公司目前还想自己做完这个项目，但说明不了钱从哪里来。现在只能观望，值得跟踪的信号很具体：Q1 能否宣布签署项目融资协议、融资方是谁（是否仍有 Nvidia 或其他芯片厂的信用支持），以及 Anthropic 是否在这段时间里把第一期 460MW 的部分批次转移到其他供应商，比如同一天开工在即的 [EverWind Point Tupper 项目](2026-12-14-everwind-taps-hypertec-to-build-phase-one-of-point-tupper-data-center-in-nova-sc.md)。
