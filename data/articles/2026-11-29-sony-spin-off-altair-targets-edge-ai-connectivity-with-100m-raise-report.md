# Sony spin-off Altair targets Edge AI connectivity with $100m raise - report
https://www.datacenterdynamics.com/en/news/sony-spin-off-altair-targets-edge-ai-connectivity-with-100m-raise-report/

这篇文章提出的是 edge AI 里一个经常被忽略的瓶颈:设备上跑 AI agent,不只需要端侧算力,还需要一条永远在线、功耗极低的连接。如果智能眼镜、可穿戴设备要脱离手机独立运行 AI 应用,蜂窝调制解调器芯片就从配角变成了关键部件。文章转述以色列媒体 Globes 的报道指出,前索尼旗下的无线芯片公司 Altair Semiconductor 完成了 1 亿美元融资,由 Tenstorrent 和 iPronics 的投资方 Maverick Silicon 领投,以色列风投 Pitango 也参与领投——Pitango 在索尼收购之前就投过 Altair,这次是回归。融资数据来自媒体报道,公司尚未在文中直接确认。

文章回顾,索尼 2016 年以 2.12 亿美元收购 Altair,原本是想扩大其蜂窝和调制解调器芯片在可穿戴和物联网设备上的应用,后来大幅裁撤这家子公司,2025 年再把它分拆出来,留下的员工取得"相当大的"股权控制,索尼仍保留未披露比例的股份。现在独立后的 Altair 要转向支持在边缘设备上运行的 AI agent,CTech 的报道进一步说,目标设备是智能眼镜和可穿戴设备,让这些设备的 AI 应用不依赖手机联网。文章提到,其 ALT1550 调制解调器芯片是一个低功耗多标准系统,支持 5G NR eRedCap(增强型低能力终端)以及 Iridium 的非地面网络(NTN)Direct,满足中低带宽连接需求同时保证长续航;Altair 已在和 Ericsson 试验,把 ALT1550 与其无线接入网软件配对。CEO Nohik Semel 说,ALT1550 的需求超出计划,正在和领先设备厂商合作下一代设备。

这里的技术逻辑可以拆成三层。第一,为什么不用普通 5G 调制解调器:手机级 5G 基带功耗和体积对眼镜来说太大,RedCap/eRedCap 是 3GPP 专门为可穿戴和工业物联网裁剪的低能力版本,牺牲峰值速率换功耗;第二,为什么 AI agent 需要蜂窝而不是蓝牙:今天的智能眼镜大多通过蓝牙连手机,再由手机连云端,如果要独立运行就必须自带蜂窝连接;第三,为什么要支持卫星 NTN:在没有地面信号的地方保持基本连接,这和 Iridium 这类卫星运营商的直连设备业务直接相关。

个人看法:先找瓶颈,edge AI 可穿戴设备的瓶颈其实有三个——端侧算力、电池续航和连接。大部分讨论集中在第一个,而 Altair 押注的是第三个,且是与续航绑在一起的那部分。如果"AI 眼镜脱离手机"这个方向成立,受益的层次会是:第一层是低功耗蜂窝基带芯片,Altair 之外还有 Qualcomm、MediaTek、Sequans,其中 Qualcomm 的可穿戴平台是最直接的竞争者;第二层是运营商和网络设备侧,Ericsson、Nokia 需要在网络里支持 eRedCap,运营商也能多出一类按设备收费的连接;第三层是卫星直连,Iridium 的 NTN Direct 被集成进主流可穿戴芯片,会扩大它的潜在终端数;第四层才是 Meta、Apple 这类设备品牌。投资方 Maverick Silicon 同时投了 Tenstorrent,也说明一些半导体基金在押注"非 Nvidia 的 AI 芯片生态"。这利好 edge AI 板块,机制是低功耗连接是独立 AI 可穿戴设备的必要组件;对太空经济板块是一个较弱的利好,通过卫星直连终端扩张传导。但 Altair 被索尼裁撤过、规模不大,所谓需求超预期是 CEO 的说法,值得关注的是有没有知名眼镜或可穿戴品牌公开采用 ALT1550。
