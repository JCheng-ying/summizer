# Tyvak International Completes LIDE Mission Following Successful 5G Demonstrations in Orbit
https://spacenews.com/tyvak-international-completes-lide-mission-following-successful-5g-demonstrations-in-orbit/

(说明:这是一篇公司新闻稿,发布方 Tyvak International 是任务主承包商、也是后续任务的中标方,属于利益相关方;文中的测试结果没有给出具体吞吐量数字,按"未经独立验证"处理。)

这篇新闻稿背后的命题其实是:卫星通信正在从"各家自建一套私有协议的封闭系统"转向"直接复用地面 5G 的开放标准"。如果这条路走通,卫星就不再是一个独立的通信行业,而是变成地面移动网络的一个延伸节点——手机厂商、基站软件厂商、运营商都可以按同一套 3GPP 标准接入,太空通信的竞争格局会从"谁的星座私有协议更好"变成"谁能以更低成本把标准化的 5G 信号送进轨道"。

文章指出,Tyvak International 完成了 LIDE(LIve DEmonstration)任务,用一颗 12U CubeSat 在近地轨道上实现了地面终端之间经由卫星的双向 5G 通信。任务由欧洲航天局 ESA 出资,项目得到意大利航天局 ASI 支持,2025 年 7 月发射,通信载荷由 Picosats 制造,测试在 ESA 位于荷兰 Noordwijk 的 ESTEC 5G/6G 实验室进行。文章提出,测试确认了整个过境期间、包括低仰角时都能保持稳定的双向连接,团队测量了吞吐量和信号质量,但新闻稿没有公布具体数值。更关键的一点是互操作性:Celeste Technologies 用自家的 SmartgNB 基站软件,通过卫星和一台第三方地面终端建立了符合 3GPP Release 17 的端到端连接。ESA 的负责人称这是全球最早一批通过 LEO 卫星实现 3GPP 5G NTN(非地面网络)链路的演示之一。

这次演示的技术含义可以拆成三层来看。第一是标准层,3GPP Release 17 是第一个正式把 NTN 写进 5G 标准的版本,它要处理的核心问题是地面 5G 原本假设基站不动、时延很短,而 LEO 卫星以每秒约 7 公里的速度移动,带来巨大的多普勒频移和随过境不断变化的传输时延,协议必须对时间和频率做补偿。第二是互操作层,不同供应商的基站软件和终端能否在真实轨道条件下互通,这决定了 NTN 能不能形成一个多供应商的开放生态,而不是被某一家锁定。第三是平台层,用的是 12U 立方星而不是大型通信卫星,说明标准化载荷的验证门槛已经降到纳卫星级别。

文章还提到,基于这些结果,ESA 选定 Tyvak International 牵头新任务 TIDE,合作方仍是 Picosats 和 Celeste Technologies,定义阶段在 2026 年底结束,2027 年开始实施。TIDE 要测试的是时分双工(TDD)——在同一个频率上分时交替收发——能否在 LEO 卫星 5G 链路上高效运行。这一点并不简单:TDD 要求收发时隙严格对齐,而卫星链路的往返时延远大于地面基站,保护间隔如何设置、时隙如何调度都要改协议,文章也说合作方需要自行开发对 5G 协议的适配。如果验证成功,意义在于频谱使用更灵活,卫星可以进入更多原本只适合 TDD 的频段。ASI 的负责人则强调,开放标准有助于调动意大利和欧洲的产业参与、支持竞争。

个人看法:这篇新闻稿本身的信息量不算大——一颗立方星、一次演示、一个尚在定义阶段的后续任务,没有合同金额,也没有性能数据。它真正值得记下的是方向:直连手机/标准化 NTN 这条线上,目前大致有三种路线,1. AST SpaceMobile 这类自建大型相控阵星座、和运营商合作直连普通手机,之前写过的 [Vodafone 与 AST SpaceMobile 在马拉加启用地面站](2026-11-24-vodafone-ast-spacemobile-switches-on-earth-space-station-in-m-laga-spain.md)、[AST SpaceMobile 要自己造火箭](2026-11-16-ast-spacemobile-to-build-its-own-20-ton-blacklift-rockets-with-firefly-aerospace.md)都属于这条重资产路线;2. SpaceX Starlink 依靠自有星座和发射能力做垂直整合;3. 欧洲这种以航天机构出资、用 3GPP 开放标准去组织多家中小供应商互通的路线,LIDE/TIDE 就是第三种。第三种路线的优势是不被单一巨头锁定,劣势是缺乏规模化的星座和资本。

如果按"先找瓶颈,再找解决瓶颈的那一层"来看,当下 NTN 的瓶颈并不是"能不能连通"——LIDE 已经证明可以——而是两件事:第一是频谱,卫星可用的频段有限且协调困难,TIDE 测 TDD 恰恰是在打这个瓶颈;第二是链路预算,小卫星天线口径有限,要连上手机这种低增益终端就需要大天线或高功率,这也是 AST SpaceMobile 选择巨型相控阵的原因。因此太空经济板块里,受益的层次会是:第一层是拥有频谱和星座规模的运营方,比如 AST SpaceMobile、Starlink,以及和它们合作的地面运营商;第二层是做 NTN 基带和协议栈的芯片与软件公司,比如 Qualcomm、MediaTek 的 NTN 基带,以及 Celeste Technologies 这种做 gNB 软件的厂商,标准一旦开放,这一层会成为所有星座的共同供应商;第三层才是卫星平台和载荷制造商,比如 Tyvak 背后的 Terran Orbital(Lockheed Martin 旗下)——和今天写的 [Lockheed Martin Ventures 投资 Proteus Space](2026-12-01-lockheed-martin-ventures-invests-in-proteus-space-to-advance-ai-enabled-autonomo.md) 放在一起看,Lockheed 在小卫星这一块是通过子公司和风投两条线同时布局的。另外也可以和 [Telia、Nokia 在 5G 网络里演示量子加密](2026-11-17-telia-nokia-and-qmill-demonstrate-quantum-powered-encryption-in-a-5g-network.md) 联系起来看:地面 5G 的协议演进(安全、TDD、调度)正在一层层被搬进太空,这对 Nokia、Ericsson 这类地面设备商来说是一个潜在的新市场,但它们是否会真正下场还要看。

现在还早,LIDE 只是技术验证,TIDE 要到 2027 年才实施,短期内对任何上市公司的业绩都没有实质影响。但值得关注的是 TIDE 的定义阶段在今年年底结束后,ESA 是否会给出更大的预算,以及欧洲运营商有没有借这套开放标准去和 Starlink、AST SpaceMobile 的直连业务正面竞争——如果出现运营商级别的采购订单,才说明这条开放路线真正有了商业化动力。
