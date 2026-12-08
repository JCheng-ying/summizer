# Quobly Raises Additional €25 Million, Expands Series A to €140 Million ($152 Million)
https://thequantuminsider.com/2026/12/08/quobly-raises-additional-e25-million-expands-series-a-to-e140-million-152-million/

这是一份公司新闻稿,文中的路线图、订单和产品进度都来自 Quobly 自己,未经独立验证。但它背后的命题值得认真看:量子计算能不能像芯片一样被"生产"出来,而不是在实验室里一台一台手工搭。如果硅基自旋比特这条路成立,那么量子计算最大的瓶颈就会从"物理上能不能做出更多比特"转移到"半导体产线能不能稳定、重复地造出合格的量子芯片",而这恰好是欧洲本来就有的产业资产。

文章指出,法国硅基量子公司 Quobly 把 A 轮再扩大 2500 万欧元,总额达到 1.4 亿欧元(约 1.52 亿美元)。新进来的投资方是 ISALT、泛亚私募 ALC Capital 和法国国防创新基金(FID);ISALT 与 Bpifrance、SEALSQ、STMicroelectronics 并列为整轮的联合领投方,此前参与的还有 EIC Fund、Blast、Air Liquide 旗下的 ALIAD 和 Innovacom,老股东包括 CEA、CNRS、Quantonation 和 Supernova Invest。这份股东名单本身就说明了很多问题:第一是国家资本(Bpifrance 通过 France 2030 的 Deep Tech 2030 基金、国防创新基金),第二是产业资本(STMicroelectronics 是代工方,SEALSQ 做后量子密码芯片,Air Liquide 是工业气体和低温相关的老牌公司),第三是长期财务资本(ISALT 这次是它 Horizon Dual 策略的第一笔投资,背后有法国建筑业养老保险机构 PRO BTP)。

技术路线上,文章提出的路线图是 2027 年 100 个物理比特、2029 年 100 个逻辑比特、2032 年 1000 个逻辑比特,同时服务于法国投资总秘书处(SGPI)和法国武器装备总署(DGA)牵头的 PROQCIMA 计划。支撑这个路线图的是 2026 年 9 月公布的结果:Quobly 在 STMicroelectronics 位于 Crolles 的 300mm 商用产线上生产的一颗 QSOI 芯片上,完成了比特读出、单比特门和双比特门这三项关键操作。这件事的意义在于,硅自旋比特本质上是把单个电子囚禁在类似晶体管的结构里、用它的自旋做比特,结构上和现有 CMOS 工艺非常接近,所以理论上可以直接复用已经花了几十年、上千亿美元建好的半导体制造体系。但"在产线上做出一颗能跑通三项操作的芯片"和"在产线上以可接受良率做出上千个一致性足够好的比特"之间还有很长距离,后者才是真正的瓶颈。

商业化方面,文章指出第一台商用机 Alloy Pioneer 计划 2026 年 12 月底进入 OVHcloud 量子平台测试,2027 年一季度公开可用,之后再进入其他云平台和 HPC/数据中心环境;公司已有一台机器的确定订单和若干在谈方案,首批工业客户合同主要是用例开发。软件开发环境 Alloy Forge 已经上线 OVHcloud、Scaleway、qBraid 和 Calcul Québec。团队目前 140 多人,分布在格勒诺布尔、巴黎、新加坡和加拿大舍布鲁克,计划 2028 年底到 300 人;新加坡子公司和 A*STAR 的国家量子联合代工厂(NQFF)合作,纠错方面的战略伙伴是 Entropica Labs。

个人看法:把这条新闻放进最近这一组文章里看,会更清楚。在 [16 家欧洲初创入选 EuroHPC 量子大挑战](2026-12-01-16-european-startups-selected-for-quantum-grand-challenge-to-advance-european-qu.md) 那篇里,我当时说如果硅基路线(Equal1、Quobly、Groove)比例变高,说明欧洲在主动把量子计算和自己的半导体产线绑定;而这几周的信息基本都在往这个方向走——[Diraq 把硅自旋量子计算机放进商用数据中心](2026-11-09-diraq-deploys-silicon-spin-quantum-computer-inside-a-commercial-data-center.md)、[Quantum Motion 拿到英国硅基量子计算机合同](2026-12-07-quantum-motion-wins-14-million-uk-contract-for-silicon-quantum-computer.md),现在又是 Quobly 用 ST 的产线背书扩大融资。目前来看,硅基阵营的竞争逻辑可以分成三种:1. 依托大代工厂的现成产线(Quobly 绑 ST 的 300mm 线),赌的是制造规模;2. 把控制电子和比特集成在同一颗芯片上(比如今天同样有新闻的 Equal1),赌的是机柜级部署和低温系统简化;3. 先占住云平台和软件入口,让开发者先在模拟真实硬件约束的环境里写程序,赌的是生态。Quobly 这三件事都在做,但每一件都还处在"第一台"的阶段。

投资角度,先找瓶颈:硅自旋路线当下最卡的不是资金(1.4 亿欧元对一家 140 人的公司是充足的),而是两件事,第一是大规模制造下比特的一致性和良率,第二是从物理比特到逻辑比特所需的纠错和控制。谁在解决这两个瓶颈,谁就是真正受益的那一层。第一层是半导体代工和设备:STMicroelectronics 既是股东也是产线提供方,同类还有 GlobalFoundries 这样的代工厂、imec 这样的研究型产线,以及做低温晶圆探针测试的设备商;第二层是低温与控制电子,硅自旋路线普遍主打能在比超导稍高的温度下工作,但依然需要稀释制冷机和低温 CMOS 控制,Bluefors、Oxford Instruments 这类制冷厂商以及做低温控制芯片的公司会长期受益;第三层是纠错软件和编译,Entropica Labs、Riverlane、Q-CTRL 这类公司解决的是"物理比特怎么变成可用逻辑比特";第四层才是云平台入口,OVHcloud、Scaleway 这类欧洲云在争夺量子即服务的分发位置,但对它们的营收影响很小。所以这条新闻主要利好量子计算板块,机制是硅基路线获得了国家、国防和产业资本的长期背书;对 AI 板块几乎没有直接影响。另外值得留意的是 SEALSQ 同时押注后量子密码和量子硬件,它在 [收购 QuintessenceLabs](2026-11-18-sealsq-signs-letter-of-intent-to-acquire-quintessencelabs.md) 上的动作说明它在搭一个"量子安全 + 量子硬件"的组合,这对它自己的估值叙事比对 Quobly 更重要。

现在还早,路线图里的每一个节点都还没兑现。真正值得跟踪的信号是 2027 年一季度 Alloy Pioneer 在 OVHcloud 上公开可用时披露的比特数和门保真度,以及 2027 年 100 个物理比特能不能按时、而且是用 ST 产线批量芯片做出来的——如果能,硅基路线"像造芯片一样造量子计算机"的说法才算第一次被验证。
