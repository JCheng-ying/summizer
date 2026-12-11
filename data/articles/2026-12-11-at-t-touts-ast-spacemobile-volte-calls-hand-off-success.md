# AT&T touts AST SpaceMobile VoLTE calls hand-off success
https://www.datacenterdynamics.com/en/news/att-touts-ast-spacemobile-volte-calls-hand-off-success/

手机直连卫星(D2D)要成为一门大生意,前提不是"能在没信号的地方发条短信",而是让用户感觉不到自己切换到了卫星上。这篇新闻讲的就是这个门槛:一通正在进行的语音电话,在地面网络和卫星之间来回切换而不掉线。如果这件事能规模化,卫星就从一个应急附加功能变成运营商覆盖网络的一部分。需要先说明的是,这条新闻的信息来源是 AT&T 自己的博客文章,属于公司自述,具体测试条件和成功率未经独立验证。

文章指出,AT&T 和 AST SpaceMobile 本周在得州完成了原生 VoLTE 通话测试:AST SpaceMobile 在 Midland 郊外拨出多通电话,接听方是达拉斯市中心的一部 AT&T 智能手机。AT&T 负责网络规划、建设和工程的高级副总裁 Robert Walters 在博客中称,这是首批在卫星网络和地面网络之间无缝切换的原生 VoLTE 通话。通话持续了几分钟,先在地面网络上建立,然后切换到 AST SpaceMobile 的 BlueBird 卫星,再切回 AT&T 地面网络,"通话从未掉线"。这一步建立在上个月两家公司宣布的另一项成果之上,即首次在 D2D 卫星网络和地面蜂窝网络之间完成切换。Walters 的定位说得很清楚:卫星不替代光纤和无线网络,而是延伸它们——光纤是家庭和办公的高容量基础,5G 负责移动中的连接,卫星补上传统覆盖结束的地方。他还提到这对 AT&T 的急救人员网络 FirstNet 有意义,未来推出 FirstNetSatellite 时可以在任何紧急场景下保持连接。

这次测试可以拆成三层意义来看:第一是技术层,"原生 VoLTE"意味着用的是普通手机和运营商原有的语音业务,而不是专门的卫星电话或单独的 App,切换发生在网络侧;第二是体验层,通话不中断、不需要重新连接或切换服务,这才是普通用户会付费的形态;第三是政企层,FirstNet 这类公共安全网络对覆盖连续性的要求最高,也最可能率先为卫星覆盖买单。

个人看法:这篇要和之前三篇 AST 文章放在一起看。[AST SpaceMobile presses case for developing own launch vehicle](2026-11-12-ast-spacemobile-presses-case-for-developing-own-launch-vehicle.md) 和 [AST SpaceMobile to build its own 20-ton "Blacklift" rockets with Firefly Aerospace](2026-11-16-ast-spacemobile-to-build-its-own-20-ton-blacklift-rockets-with-firefly-aerospace.md) 讲的是卫星怎么上天;[Vodafone, AST SpaceMobile switches on Earth-space station in Málaga, Spain](2026-11-24-vodafone-ast-spacemobile-switches-on-earth-space-station-in-m-laga-spain.md) 讲的是欧洲运营商怎么在地面做联合验证;这篇则是美国合作运营商 AT&T 在网络层把"切换"这个最难的环节跑通了。AST 的模式本来就依赖运营商的频谱、客户和核心网,所以运营商愿意公开背书、并把它和 FirstNet 挂钩,对 AST 的商业化意义比单纯多发几颗卫星更大。

按先找瓶颈的方法看,D2D 现阶段卡住的有两个点:一是卫星数量,决定能否连续覆盖,这个问题 AST 正在用自建火箭去解决;二是和地面网络的无缝融合,也就是这次测试的内容。后者解决了,前者就成为唯一瓶颈。受益的层次会是:第一层是 AST SpaceMobile 本身,它在太空经济板块里是 D2D 路线的代表,运营商一旦从测试走向商用,收入分成就能兑现;第二层是发射服务,卫星数量是下一个约束,Firefly 这样的合作发射商以及其他商业发射公司都挂在太空经济板块上;第三层是合作运营商,AT&T 可以用卫星覆盖去争取政企和公共安全合同,但卫星只是它业务的一小部分,对股价影响有限;第四层是终端和基带芯片,原文没有点名,按我的理解 Qualcomm 这类做 NTN 基带的厂商会是长期参与者。

需要克制的地方是:几通持续几分钟的测试电话,离成千上万用户同时在卫星和地面之间切换还有很长距离,卫星容量、时延和频谱干扰都还没有被检验。值得跟踪的信号是 AT&T 何时给出商用时间表,以及 FirstNetSatellite 是否有明确的上线日期。
