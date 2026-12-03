# Munters acquires chiller optimization software provider Exergenics
https://www.datacenterdynamics.com/en/news/munters-acquires-chiller-optimization-software-provider-exergenics/

这笔收购金额不大,但方向值得记下来:数据中心散热厂商开始把"软件和控制"当成下一阶段的竞争力。过去几个月看到的散热领域并购和投资大多是硬件——风扇、液冷、冷却介质——而这笔是一家散热设备商去买一家只做优化算法的小公司,说明散热这一层的价值正在从"设备卖多少台"延伸到"设备跑得多省电"。

文章指出,工业集团 Munters 宣布收购澳大利亚公司 Exergenics,后者开发用 AI 优化工业、商业设施和数据中心冷冻水机房的软件。交易条款未披露,预计年底完成交割,Exergenics 并入 Munters 的数据中心技术(DCT)部门。Exergenics 成立于 2019 年,总部在墨尔本,在美国也有业务,由 Iain 和 Tim Stewart 兄弟创立,目前有十名员工,年收入约 150 万澳元(约 99 万美元)。它的软件会为每个冷冻水机房建立一个站点级模型,模拟在可能的运行条件下的表现,再用这个模型比较不同策略,决定冷水机何时以及如何运行;不需要额外硬件,可以接入现有楼宇管理系统,也可以离网部署在本地以满足安全要求。DCT 总裁 Frank Pellegrino 表示,这次收购用历史数据和机器学习为产品增加了一层"智能",长期来看软件和控制是 Munters 成为应用型 HVAC 市场全球散热领导者的关键能力;Exergenics CEO Iain Stewart 则表示公司目前服务超过 100 个站点。

需要说明的是,以上关于效率提升的说法来自收购双方的公开表态,文章没有给出具体的节能数据,按未经独立验证处理。

个人看法:这和今天上午那篇[三菱化学投资两相液冷公司 ZutaCore](2026-12-03-mitsubishi-chemical-invests-in-data-center-cooling-firm-zutacore.md),以及前几周的 [ABB 拟以 26.5 亿美元收购风扇公司 Ziehl-Abegg](2026-11-24-abb-to-acquire-cooling-fan-company-ziehl-abegg-for-2-65bn.md)、[三星洽购 Modine](2026-11-13-samsung-in-talks-to-acquire-data-center-cooling-company-modine-manufacturing-rep.md) 放在一起看,散热这一层的整合大概可以分成三类:1. 设备整合,买风扇、换热器、冷水机这类硬件产能(ABB、三星);2. 介质和材料,押注两相冷却和新冷却液(三菱化学、此前的 Chemours);3. 软件和控制,也就是这次 Munters 的方向,不新增硬件,而是让已有的冷水机少耗电。

先找瓶颈:数据中心的头号约束是电力,而冷却是除计算设备之外最大的能耗来源。在电网接入容量固定的情况下,冷却每省下一部分功耗,就等于多出一部分可以给 GPU 用的电。所以软件优化这一层解决的其实是"存量站点的有效算力容量"问题,而且它不需要改造硬件,对已经建成的数据中心最容易落地。投资角度,受益的层次会是:第一层是能源板块里的散热设备商,例如 Munters、Vertiv、Schneider、Trane、Carrier,它们正在通过收购软件把一次性设备销售变成持续的数字化售后服务收入,这对估值逻辑是加分项;第二层是 AI 板块的数据中心运营商,它们是能效优化的直接受益方;第三层是楼宇自动化和工业软件,如果"AI 优化冷水机房"被证明有效,这个能力会从数据中心扩散到所有大型商业建筑。

不过,一家十人、年收入百万美元级别的公司,对 Munters 的财务影响几乎可以忽略,现在更多是战略信号。值得关注的是 Munters 后续会不会披露这套软件在数据中心客户上的实际节能比例,以及其他散热大厂是否会跟进类似的软件收购。
