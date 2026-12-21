# Anthropic releases new Sonnet and Opus models with enhanced 3D skills
https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/

这篇新闻表面上是一次例行的版本更新,背后更大的命题是通用模型正在从"生成文字和代码"走向"生成可以编辑、可以制造的实体设计"。如果这一步走得通,被重新定价的就不只是写代码的工具,还有 CAD 这类门槛很高、长期靠订阅收费的专业软件。

文章指出,Anthropic 周一把 Sonnet 和 Opus 更新到 5.6 版本,距离 9 月的 5.5 版本大约三个月。这次更新可以拆成三部分来看。第一是能力,两个模型侧重编程、法律等商业技能,文章称相关任务的基准分数明显高于上一代,但没有列出任何具体分数;第二是限制,在网络安全、生物、密码学研究和大语言模型预训练相关的任务上加强了防护措施;第三是价格,两个模型都维持不变。

新增的重点是一种叫"3D Build"的 artifact。和已有的表格、幻灯片类 artifact 类似,它让 Claude 生成一个物体的 3D 模型,用户可以编辑、分享,或者导出到独立的 CAD 软件。文章的判断比较克制,认为这严格来说不算全新的能力,而是给以前容易出问题的请求建立了一个正式的框架。早期测试方面,游戏引擎公司 Unity Technologies 用预发布版 Opus 5.6 搭建了自己蒙特利尔办公室的实时模型,Anthropic 称模型会交叉比对多个数据源并反复迭代,直到结果符合目标。这个评价来自 Anthropic 自己,未经独立验证。Anthropic 给出的示例请求则是设计一只推动时会走路、扇翅膀的独角兽,要露出齿轮、不用电机,并且能在家用 3D 打印机上打印。文章认为这对 Autodesk 这类 CAD 公司可能是一个警报,但也说明它和专业软件相比到底如何,还有待实际检验。

个人看法:我觉得"可以导出到 CAD 软件"这个细节比独角兽更重要,因为它说明至少在现阶段,3D Build 更像是 CAD 的前端入口,而不是替代品。目前来看 AI 进入 3D 有三种方式:1.生成场景,比如之前写过的 [World Labs 的 Atlas](2026-11-21-world-labs-x27-atlas-gives-developers-3d-video-and-graphics-generation-for-games.md),输出的是高斯泼溅和网格,服务游戏和仿真;2.生成零件和物体,也就是这次的 3D Build,面向 3D 打印和施工规划;3.在专业软件内部嵌入 AI,由 CAD 厂商自己来做。第二种的要求其实比第一种更苛刻,场景看起来对就可以用,而一个带齿轮的物体必须尺寸、公差、装配关系都对,打印出来才能动。

所以按照先找瓶颈的思路,这里卡住的不是"能不能生成一个 3D 形状",而是几何精度、可制造性验证和出错之后由谁负责。家用打印的玩具错了可以重来,机械零件和建筑构件错了就是返工甚至安全事故。从这个角度看,受益的层次会是:第一层仍然是推理算力,3D 设计需要反复生成、检查、修改,单个任务消耗的计算量预计会高于普通问答,NVIDIA、AMD 和云厂商是比较确定的受益方;第二层是模型平台,Anthropic 继续把 artifact 从文档扩展到应用再扩展到实物设计,和 [Install as App](2026-11-24-anthropic-is-trying-to-kill-traditional-desktop-apps-with-claude-generated-deskt.md) 是同一条路线,都是想让用户留在自己的平台里完成工作;第三层是掌握仿真验证和工程数据的软件公司,比如 Autodesk、Dassault Systèmes、PTC,它们的轻量级建模功能会受到压力,但验证和行业标准这部分反而可能变得更值钱。因此我不认同直接把这条新闻读成 CAD 软件被淘汰,更准确的说法是低端入口受冲击、高端验证暂时安全。

另一条线索是防护措施。[12 月 19 日那篇](2026-12-19-is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors.md)提到 Anthropic 预告下一版 Opus 会屏蔽预训练研究,当时还没有发布,这次 5.6 在预训练任务上加强防护,和那个预告对得上;密码学这一项也延续了[此前禁止用 Claude 研究加密漏洞](2026-12-08-anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encrypti.md)的做法。也就是说,同一次发布里商业能力在往上走,而几个敏感领域在收紧,能力边界变成了产品定义的一部分。至于加强之后的误伤率如何,文章没有提供数据。

落到板块上,这篇主要对应 AI板块,整体是温和利好:能力提升而价格不变,等于单位价格买到的能力变多,有利于用量增长,进而支撑算力需求;但价格不变也意味着模型公司暂时没有把能力提升转成更高的单价,[规模不经济](2026-11-01-the-hidden-threat-in-anthropic-s-prospectus-diseconomies-of-scale.md)的问题并没有因此解决。对应用软件这一层则是分化,偏利空的是功能简单的建模工具。

现在还早,既没有第三方评测,也没有和专业 CAD 软件的正面对比,只能先观望。但值得关注的是两个信号:一是有没有工程或制造企业把 3D Build 用进正式的设计流程,而不只是做展示;二是 Autodesk 这类公司后续财报里,入门级订阅的续费率会不会出现变化。
