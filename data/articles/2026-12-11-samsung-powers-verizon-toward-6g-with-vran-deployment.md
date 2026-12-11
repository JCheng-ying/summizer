# Samsung powers Verizon toward 6G with vRAN deployment
https://www.datacenterdynamics.com/en/news/samsung-powers-verizon-toward-6g-with-vran-deployment/

这条新闻表面上是电信设备部署,背后的命题是:基站正在变成一台通用服务器,而一旦基站是通用服务器,它就天然成为 edge AI 的一个部署位置。从专用硬件到软件定义网络,再到在同一台服务器上跑 AI 推理,这是 AI-RAN 这条路线的商业化起点。

需要先说明,文中的性能数据来自三星自己的宣称,属于厂商数据,未经独立验证。

文章指出,Verizon 已经上线使用三星虚拟化无线接入网(vRAN)的商用基站。这套技术栈由四部分组成:第一是芯片,Intel Xeon 6 SoC(Granite Rapids,最多 72 核);第二是服务器,HPE ProLiant Gen12;第三是云软件,Wind River;第四是三星的 vRAN 软件本身。三星宣称,这套组合相比传统方案带来 2.5 倍的小区容量,一台服务器可以同时支持 FDD 和 9 个 massive MIMO TDD 射频单元,让 Verizon 从双服务器架构减少到单服务器架构,腾出的算力可以用于 AI-RAN 功能和第三方应用多租户,比如 Verizon 同时部署的虚拟化基站路由器(vCSR)。在 AI 负载方面,平台支持根据实时信道条件调整传输的 AI 上下行信道分类器,以及预测传输结果、减少重传和节省功耗的 AI 链路自适应,三星称每瓦效率提高 1.75 倍。三星网络业务副总裁 Alok Shah 表示,预计 vRAN 和 AI-RAN 会随下一代标准推进而放量,三星希望把 Verizon 的 4G/5G 网络升级到 6G,带来通感一体化(ISAC)等新场景,双方已经做过试验。Verizon 预计会从新建站点开始部署,不会替换已部署的服务器。

个人看法:这篇可以和 [VodafoneThree 与 Nokia、Nvidia 在英国试验 AI-RAN](2026-11-18-vodafonethree-pairs-with-nokia-nvidia-to-trial-ai-ran-in-uk.md) 对照着看。目前来看 AI-RAN 有两条技术路线:1. 以 CPU 为核心的 vRAN,像三星和 Intel 这次的组合,AI 功能主要是信道分类、链路自适应这类轻量模型,优点是功耗和成本可控、可以沿用现有服务器生态;2. 以 GPU 加速为核心,Nvidia 一直在推的方向,目标是让基站同时承担更重的 AI 推理负载,把基站变成分布式的边缘算力节点。Shah 那句"大家走的是不同路线但目标相同"其实就是在讲这个分歧。我认为短期内运营商更在意的是 TCO——两台服务器变一台、每瓦效率提升——而不是在基站上跑大模型,所以第一条路线更容易先落地。

投资角度,先找瓶颈:运营商的瓶颈是 5G 投资回报不理想,6G 之前没有太大动力大规模换设备,所以任何能降低 TCO 的方案才有机会。受益的层次会是:第一层是基站服务器芯片,这次是 Intel Xeon 6,对 Intel 数据中心之外的出货是一个正面的落地案例;第二层是服务器和云软件平台,HPE 和 Wind River 这一层随站点数量线性增长;第三层是 RAN 软件厂商,三星借此在美国头部运营商那里卡位,对 Ericsson、Nokia 构成竞争;第四层才是基站上的第三方 AI 应用,目前还很早期。这对 edge AI板块是一个实际的商用信号——AI 推理开始以"网络功能"的形式部署在基站侧。但部署从新建站点开始,替换节奏会很慢,目前只能观望。值得跟踪的是 Verizon 是否公布 vRAN 站点规模,以及 ISAC 有没有从试验走向商用。
