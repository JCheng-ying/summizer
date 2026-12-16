# Rocket Lab secures $591m Viasat contract to build satellites for Equatys
https://www.datacenterdynamics.com/en/news/rocket-lab-secures-591m-viasat-contract-to-build-satellites-for-equatys/

这篇文章背后的命题是:手机直连卫星(direct-to-device,D2D)正在从"少数几家运营商各自造星座"走向"中立铁塔公司"模式。如果这个模式成立,卫星通信的价值链就会像地面通信一样分层——频谱和基础设施由一家共享平台持有,运营商按需租用,而卫星本身变成一种需要大批量、低成本生产的标准化硬件。谁能把大功率、大天线的卫星做成流水线产品,谁就站在了这条新价值链的制造层上。

文章指出,Rocket Lab 从 Viasat 拿到一份 5.91 亿美元合同,为 Equatys 设计和建造 160 个卫星平台(satellite bus)。Equatys 是 Viasat 与阿联酋 Space42 成立的合资公司,上周刚在爱尔兰都柏林正式注册,定位是一家中立的"太空铁塔"公司,提供成本最低、可供持牌运营商共享的太空与地面基础设施,用来支撑 D2D 和先进移动卫星服务(MSS),使用的是 100MHz 以上全球协调的 MSS 频谱,目标是帮移动运营商补上地面网络覆盖不到的区域。合资公司 12 月 9 日成立后,Viasat 被授予最高 26 亿美元的总技术承包合同,然后把其中的卫星平台部分转包给了 Rocket Lab;Rocket Lab 还提到 Viasat 可以追加订购更多平台,潜在增量价值约 10 亿美元。

分工上可以拆成三块看。第一是卫星平台,由 Rocket Lab 提供,基于它去年 2 月推出的可堆叠高功率平台 Flatellite,同时附带 InterMission 地面软件;第二是载荷,由 Viasat 制造,并负责航天器的总装、集成与测试(AIT);第三是地面系统,同样由 Viasat 提供一体化方案。文章引用 Rocket Lab 的说法:Flatellite 宽而扁的甲板可以容纳与手机直连所需的大型相控阵天线,可堆叠结构则让每次发射能装下更多卫星,降低部署整个星座的成本和时间。这也是 Flatellite 的第一个商业星座订单——此前它的大单来自美国太空军(见 [8 月那篇 Rocket Lab 多线进展](2026-08-14-rocket-lab-advances-via-series-of-announcements.md) 里的 3.97 亿美元导弹跟踪星座合同)。文章最后还提到,Rocket Lab 8 月同意以 80 亿美元收购老牌卫星运营商 Iridium,拿到物联网、D2D、PNT 等产品线和 L 波段频谱。

个人看法:先找瓶颈。D2D 的物理约束是手机天线很小、发射功率很低,卫星这一端必须用很大的相控阵天线和很高的功率去补链路预算,所以这类卫星的瓶颈不是重量而是"能展开多大的面积、能供多少电"。这和 [8 月那篇"发射便宜之后航天器瓶颈从质量变成表面积"](2026-08-14-cheaper-launch-has-moved-the-spacecraft-bottleneck-mass-is-out-surface-area-is-in.md) 的判断完全吻合——Flatellite 的扁平可堆叠设计本质上就是在一枚火箭的整流罩里尽量塞进更多"可展开面积"。第二个瓶颈是产能:160 颗大型卫星要在可控成本下按星座节奏交付,行业里能做到的厂商并不多,Peter Beck 强调的"垂直整合供应链"正是在回答这个问题。

所以从**太空经济板块**看,受益的层次会是:第一层是卫星平台的批量制造商,也就是 Rocket Lab 这种把平台做成标准化产品的公司,这份合同加上潜在 10 亿美元追加,让 Flatellite 从国防单一客户走向商业星座,收入结构更分散;第二层是载荷和相控阵天线、射频前端的供应商,Viasat 承担这一层,上游还会带动相控阵芯片、波束成形和功率放大器厂商;第三层是频谱持有者和发射服务,Equatys 依赖全球协调的 MSS 频谱,而 Rocket Lab 收购 Iridium 拿到 L 波段频谱,说明它也在为自己从"造星卖星"走向"持有频谱和服务"做准备;发射层面,这批卫星具体用谁的火箭文章没有提,不能直接算到 Neutron 头上。

和 [Vodafone/AST SpaceMobile 地面站](2026-11-24-vodafone-ast-spacemobile-switches-on-earth-space-station-in-m-laga-spain.md)、[AT&T 的 AST VoLTE 切换](2026-12-11-at-t-touts-ast-spacemobile-volte-calls-hand-off-success.md) 那两篇放在一起看,D2D 现在已经出现了两种组织方式:AST 是自建星座、和运营商绑定;Equatys 则是中立共享平台,运营商只租不建。两者都会拉动大面积卫星的制造需求,但商业模式的风险不同——中立铁塔模式需要足够多的运营商愿意签约,目前文章没有披露任何已签约的运营商。另外值得留意的是,Rocket Lab 收购 Iridium 之后自己也有 D2D 业务,同时又给 Equatys 造平台,未来"供应商"和"潜在竞争对手"的身份怎么平衡,还要观察。

现在还早,160 颗只是首批,交付节奏和 Equatys 能签下多少运营商才是这个模式能否跑通的关键。值得跟踪的信号是:Viasat 会不会行使那约 10 亿美元的追加订购选项,以及 Equatys 首批运营商客户的公布时间。
