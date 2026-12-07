# Axelera AI and SiPearl co-develop first European-designed AI server
https://www.datacenterdynamics.com/en/news/axelera-ai-and-sipearl-co-develop-first-european-designed-ai-server/

这条消息的背后是欧洲"主权 AI"从口号走向硬件的第一步:过去欧洲讲 AI 主权,讲的大多是数据中心选址、云服务商归属和监管,但真正的计算硬件——CPU 和加速器——几乎全部依赖美国厂商。这次是欧洲第一次拿出一台 CPU 和 AI 加速器都由欧洲公司设计的服务器。

文章指出,欧洲芯片公司 Axelera AI 和 SiPearl 在巴黎 Tech Creators Summit 上联合发布了欧洲第一台专用 AI 服务器,组合是 SiPearl 的第一代 CPU Rhea1 加上 Axelera AI 的加速器 Europa。首批交付在本周进行,2027 年继续向欧洲和国际客户出货。两家公司把它定位成给欧洲政府、科研中心、云服务商和企业处理"敏感 AI 工作负载"的可信选择,并称这是完整欧洲 AI 技术栈的基础。背景上,SiPearl 是 2020 年在欧洲处理器计划(European Processor Initiative)框架下成立的法国公司,Rhea1 是基于 Arm 架构、面向超级计算机的 CPU;Axelera AI 是 2021 年成立的荷兰公司,做的是让 AI 软件在网络边缘而不是数据中心内运行的 AI 处理单元(AIPU)。Axelera CEO 的表态很有意思:"选择的自由才是衡量主权的真正标准",所以他们的加速器会适配多家 CPU 厂商。

这里要拆开看"欧洲设计"的含义。第一,两家都是 fabless 公司,芯片设计在欧洲,但制造大概率仍然依赖台积电;第二,Rhea1 基于 Arm 指令集,而 Arm 的授权方 Arm Holdings 是英国公司、大股东是软银;第三,Axelera 的产品起点是边缘推理,而不是像 NVIDIA 那样做大规模训练。所以这台服务器的定位更接近"主权场景下的推理服务器",而不是去跟 H100/B200 级别的训练集群竞争。

个人看法:这篇和之前那篇[主权与否:2026 年超大规模云买家指南](2026-11-13-sovereign-or-not-the-2026-hyperscaler-buyer-s-guide.md)、[HPE 扩展主权与 AI 云基础设施](2026-12-02-hpe-expands-sovereign-and-ai-cloud-infrastructure-with-emphasis-on-control-and-c.md)可以串起来看——欧洲的"主权"正在从软件、云层下沉到硬件层。而另一篇[欧洲的 AI 雄心正遇到电力瓶颈](2026-11-01-europe-s-ai-ambitions-are-hitting-a-power-bottleneck.md)恰好解释了为什么欧洲先选推理和边缘场景:电力受限的地方,低功耗推理芯片比大功耗训练芯片更现实。之前在[推理服务器缩小以适配企业已有的风冷机架](2026-11-19-ai-inference-servers-shrink-to-fit-the-air-cooled-racks-enterprises-already-run.md)里也提到过 Axelera,当时的逻辑就是推理正在从液冷大机房向普通机架、边缘节点下沉。

先找瓶颈:欧洲主权 AI 卡住的不是资金,而是"有没有不依赖美国的可用硬件"和"有没有足够电力"。所以受益的层次会是:第一层是这类主权推理硬件本身,Axelera、SiPearl 这类公司(都未上市)以及它们的 IP 授权方 Arm;第二层是欧洲本土的系统集成和主权云运营商,比如 OVHcloud、Atos/Eviden 这一层,它们是这类服务器的天然渠道;第三层是代工,无论设计在哪里,最终都要回到台积电这类晶圆厂。这条消息利好 AI 板块里的"主权推理"细分,也利好 edge AI 板块,因为 Axelera 的核心能力本来就是边缘低功耗推理,这次进入服务器形态说明同一套 AIPU 架构可以从边缘延伸到机房。但目前没有任何性能、功耗或价格数据,和 NVIDIA 生态的软件差距也没有提及,只能观望。值得关注的是 2027 年的出货量和第一批公开的政府或科研机构客户名单。
