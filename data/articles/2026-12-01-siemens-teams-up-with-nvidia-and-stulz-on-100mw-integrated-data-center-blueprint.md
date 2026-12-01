# Siemens teams up with Nvidia and Stulz on 100MW integrated data center blueprint for hyperscale developers
https://www.datacenterdynamics.com/en/news/siemens-teams-up-with-nvidia-and-stulz-on-100mw-integrated-data-center-blueprint-for-hyperscale-developers/

这篇文章体现的是 AI 数据中心正在从"项目"变成"产品"：当电网、工期和资本都成为约束时，开发商最缺的是把电力、散热、自动化和计算整合成一个可复制的标准模块，缩短每一个新站点的建设时间。需要说明的是，这篇基本是合作方的发布内容，"电力基础设施部署快 50%"这类指标是厂商自述，未经独立验证。

文章指出，Siemens 联合 Nvidia 和冷却公司 Stulz 推出了一个 100MW 的一体化模块化数据中心参考设计，面向超大规模开发商，把电气、热管理、自动化和计算四层整合在一起，让开发商可以跨多个站点复制、加快上线。分工上，第一是 Siemens 提供中低压配电、集成的能源与电源管理系统，以及通过 Integrated Data Center Management Suite 做智能热管理调度；第二是 Stulz 提供风冷与液冷的空液换热单元；第三是 Nvidia 的计算基础设施，设计面向 GB300 NVL72，并可容纳 Vera Rubin NVL72。部署方式是用四个独立的、工厂测试过的 Siemens 模块化电源单元，为最少四个 pod 供电，作为最小可扩展单元；方案面向 IEC 标准市场，也就是欧洲等非北美市场。Siemens 还把它和"欧洲 AI 主权"联系起来。文章提到 Siemens 和 Nvidia 在 6 月还与储能公司 Fluence 一起发布过面向 Vera Rubin NVL72 的电力架构参考设计。

个人看法：这和 [Nscale brings Nvidia Vera Rubin NVL72 rack online](2026-11-19-nscale-brings-nvidia-vera-rubin-nvl72-rack-online.md)、[SpaceX developing custom Nvidia Vera Rubin rack](2026-11-12-spacex-developing-custom-nvidia-vera-rubin-rack-dubbed-kessel-for-its-orbital-da.md) 是同一个趋势：Nvidia 不只卖 GPU，而是在定义"一个机柜/一个园区该长什么样"，再让电气、散热厂商按它的参考架构去对接。先找瓶颈的话，这篇对应的瓶颈不是芯片，而是"从拿到电到 GPU 上线"这段建设周期——同一天 Edged 的评级下调就是工期被拖住的代价。所以受益的层次会是：第一层是 Nvidia，参考架构把它的平台锁定从机柜延伸到整个园区；第二层是电气设备，也就是能源板块里的 Siemens 以及同类的 Schneider、Eaton、ABB、Vertiv，预制化电源模块直接解决的是工期瓶颈；第三层是热管理，Stulz 这类液冷厂商在 GB300/Vera Rubin 这种高密度机柜下几乎是必选项。

但参考设计和实际订单之间还隔着很远，目前没有点名任何客户。值得关注的是后续有没有欧洲开发商公开采用这套 100MW 蓝图，以及"快 50%"在真实项目里能兑现多少。
