# Sponsored: Huawei honours over 70,000 internal and partner employees as HarmonyOS crosses 100 million device milestone
https://www.datacenterdynamics.com/en/product-news/huawei-honours-over-70000-internal-and-partner-employees-as-harmonyos-crosses-100-million-device-milestone/

(说明:这是 DataCenterDynamics 上标注为 Sponsored 的华为赞助稿,形式是一场内部颁奖典礼的新闻稿,利益相关;文中的设备数、开发者数、投入金额、AI 助手调用量等数据全部来自华为自己,未经独立验证。)

这篇稿子表面是华为给鸿蒙研发人员发集体奖,但它背后的命题是:一个非 Android、非 iOS 的操作系统,能不能靠"手机 + IoT 统一内核"在终端侧形成第三个独立生态,并且把端侧 AI 的入口握在自己手里。如果这件事成立,中美在 AI 上的分叉就不只发生在芯片和数据中心,也会一路延伸到每一台终端设备的操作系统层。

文章指出,华为这次表彰了 61,987 名内部员工和 9,356 名外包研发人员,鸿蒙已经覆盖华为全线设备、运行在超过 1 亿台设备上,华为称其为全球第三大移动互联网生态。文章给出的时间线是:2016 年上海交通大学的陈海波教授加入华为、组建 OS 内核实验室;2019 年鸿蒙正式发布;2024 年 10 月发布 HarmonyOS NEXT,也就是彻底脱离 Android 代码的版本。华为称累计投入超过 1000 亿元人民币,截至 2026 年 12 月 2 日注册开发者超过 1200 万,AppGallery 上的应用和元服务超过 46 万个,其中 1.7 万多个面向海外。

和端侧 AI 最相关的是两组数字。第一是语音助手 Celia:文章称它已经接入 200 多项系统级数据、可以调用 2100 多项系统能力,日均唤醒 30 亿次。这里的关键不是"有个语音助手",而是助手被做进了操作系统架构里,可以直接调度多个 App 完成复杂任务——这和 Apple Intelligence、Google 把 Gemini 塞进 Android 系统层是同一条路线,即 Agent 的真正入口在 OS 而不在单个 App。第二是 IoT:文章称鸿蒙生态里的 IoT 设备已经超过 14.8 亿台;2020 年华为把基础能力代码捐给开放原子开源基金会(OpenAtom Foundation),形成 OpenHarmony,目前有 1.4 万多名贡献者、超过 1.5 亿行代码,并衍生出电力、交通、燃气、水务、矿山等行业发行版。文章举了两个例子:南方电网基于 OpenHarmony 做了电力物联网操作系统 PowerHarmony,用于提升电力设施运维效率;国家能源集团做了 MineHarmony,让井下不同厂商、不同类别的采煤设备能跨协议通信和协同作业。稿子还顺带提到了华为的 Tau Scaling Law、新计算架构和"业界首个 NPO 供电的 SuperPoD",但没有展开任何细节,这部分只能当宣传口径看。

个人看法:这篇稿子的信息量主要在端侧和工业 IoT,不在数据中心。按"先找瓶颈"的思路拆,鸿蒙要回答的瓶颈其实有三个:第一是应用生态,1 亿台设备对比 Android 的数十亿台仍然是小基数,46 万个应用里绝大多数在国内,海外只有 1.7 万,说明它短期内仍是一个以中国市场为主的生态;第二是端侧 AI 算力,Celia 要调度 2100 多项系统能力,端侧 NPU 和本地模型的能力决定了它能有多少任务在本地完成,而这一层又受制于先进制程——这和之前那篇 [Huawei Ascend 芯片数据中心在中国上线](2026-11-19-data-center-powered-by-huawei-ascend-chips-launches-in-china.md) 讨论的是同一个约束,只是从云端换到了终端;第三是工业场景的碎片化协议,PowerHarmony 和 MineHarmony 真正解决的是"不同厂商设备说不同语言"的问题,这是工业物联网长期的痛点。

因此受益的层次会是:第一层是 edge AI 板块里做端侧 NPU/SoC 和终端设备的环节,但在鸿蒙体系里主要是华为自己(麒麟芯片)和国内供应链,美股层面几乎没有直接的标的,反而要注意它对 Qualcomm、Google Android 在中国市场份额的长期挤压;第二层是能源板块里的电网与能源数字化,南方电网和国家能源集团把开源 OS 用到电力和煤矿设备上,说明国内电网运维的智能化在推进,但这一层的受益者主要是国内电力自动化厂商,海外投资者能参与的有限。至于稿子里提到的 SuperPoD,和 [华为数字能源那篇赞助稿](2026-11-13-sponsored-huawei-digital-power-launches-four-innovative-solutions-in-dubai-to-po.md) 一样都是华为在推"软硬件芯片一体"的叙事,但这次没有任何可核实的参数,不足以改变对 AI 板块的判断。

另外需要放在一起看的是 [华为在美被判制裁违规和窃取商业秘密](2026-11-25-huawei-found-guilty-of-sanctions-violations-and-stealing-us-trade-secrets.md) 那篇:法律层面封锁越确定,华为越有动力把终端 OS、端侧 AI、算力集群全部自建,鸿蒙的 1 亿台本身就是这种分叉的结果。对用户关注的板块来说,这更像是一个"两套生态平行发展"的背景信号,而不是直接的交易机会。现在还很难判断鸿蒙在海外能走多远,值得跟踪的具体信号是海外应用数量(目前 1.7 万)能否明显增长,以及 Celia 的复杂任务有多少在端侧本地完成,而不是回传云端。
