# AutoInference outlines plan to turn Canada into the world’s AI token factory, starting with TokCAN
https://siliconangle.com/2026/12/22/autoinference-outlines-ambition-to-turn-canada-into-the-worlds-ai-token-factory-starting-with-tokcan/

这篇文章真正想讨论的是:一个在大模型训练竞赛里已经落后的国家,能不能靠推理重新进入 AI 产业链。如果 token 本质上是被转换过的电力,那么决定竞争力的就不只是谁有最强的模型,还包括谁有便宜稳定的电、足够的土地,以及让客户放心的法律环境。需要先说明,文中关于加拿大优势和产品能力的说法基本来自公司 CEO 本人,没有第三方数据,应该按愿景来读。

文章指出,多伦多初创公司 AutoInference 宣布获得 800 万加元融资,由 Staircase Ventures 领投,Congruent Ventures、Radical Ventures、Encoded Ventures、Octave Fund、Propagator Ventures 和 Gandhi AI Fund 参投,同时推出名为 TokCAN 的加拿大主权 token 工厂。公司从多伦多的非营利机构 Vector Institute 分拆出来。它的核心产品是一个自动化推理平台:客户给出工作负载、预算和性能要求,平台自动设计并搭建推理系统,之后随着负载变化持续调整,公司称适用于任何模型、硬件和推理引擎,既可以跑在客户自己的设施上,也可以用公司数据中心里的专用集群。

TokCAN 建在这个平台之上,给出三个承诺:第一是由加拿大公司运营;第二是 GPU 位于加拿大境内;第三是零数据留存,用户的输入和输出不存储,也不用于训练。客户可以按 token 付费,也可以预留容量。它瞄准的是一个具体的合规难题,文章指出多数 AI 服务位于加拿大境外,本地企业要么把敏感数据送到国外,要么自建私有环境,两种都不理想。CEO Deval Pandya 把推理称为加拿大的第二次机会,理由是加拿大有清洁、可靠、价格合理的电网,也有土地和水。

个人看法:这家公司其实在同时讲两个故事,需要拆开来看。第一个是推理优化软件,[Inco AI 那篇](2026-12-08-inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents.md) 里就把 AutoInference 列为竞争对手,当时的判断是这一层风险最大,因为底层研究大多开源,云厂商可以直接复制功能,自己又不掌握算力。第二个是主权算力,TokCAN 可以看作它对这个弱点的回应:软件容易被复制,但本地运营和本地管辖不容易被美国云厂商复制。[主权云采购指南](2026-11-13-sovereign-or-not-the-2026-hyperscaler-buyer-s-guide.md) 那篇里我把主权拆成数据驻留、运维控制权和法律管辖三层,美国厂商最难解决的是第三层,而由加拿大公司运营正好对着这一层。这条路和 [阿联酋 du 的主权 AI 平台](2026-11-23-uae-telco-du-launches-sovereign-ai-platform.md) 类似,区别是 du 手里已经有数据中心和政企客户,AutoInference 是从软件往下走。

从投资角度先找瓶颈。加拿大做推理卡住的不是电力资源本身,而是把电力变成在线算力的资本和落地速度。800 万加元放在 GPU 集群的成本面前非常小,足够验证产品,远远不够建成世界级的 token 工厂。而且有电有地也不等于能顺利建起来,[Telus 放弃温哥华 AI 数据中心](2026-11-16-telus-abandons-its-vancouver-ai-data-center-development-plans.md) 就遭遇过当地的大规模抗议。所以受益的层次会是:第一层是已经在加拿大握有电力和站点的算力方,比如 [Iren](2026-12-18-iren-launches-cloud-service-in-canada.md) 和 [Sato](2026-11-25-cryptominer-sato-technologies-secures-neocloud-datum-as-customer-for-canadian-da.md) 这类矿企转型公司,TokCAN 这样的服务要扩张,很可能需要向它们租容量;第二层仍然是 Nvidia 等 GPU 供应商,主权推理会让算力采购变得更分散,但总需求不会减少;第三层才是 AutoInference 这类推理软件和运营商,它的价值取决于自动优化能不能真正压低每个 token 的成本。

落到板块上,对 AI板块是小幅利好,它说明推理需求正在按国家和合规边界拆分,给本地运营商留出了空间,但这笔融资的体量不足以改变行业格局。能源的部分目前只是愿景,文章没有给出任何用电规模,我就不单独挂能源板块了。

现在还很早,文章没有披露 GPU 数量、可用的模型清单、价格和首批客户。后续值得关注的是 TokCAN 的 token 价格和美国服务商相比差多少,以及有没有加拿大的银行、医疗或政府机构签约。如果客户愿意为主权支付溢价,这个模式才算真正成立。
