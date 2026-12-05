# TSMC to invest $100B more in US chip infrastructure
https://siliconangle.com/2026/12/04/tsmc-to-invest-another-100b-in-us-chip-infrastructure/

这篇文章背后的命题是:AI 芯片供应链的重心在物理上向美国迁移,而且迁移的不只是晶圆制造,还包括先进封装——后者恰恰是过去两年 AI 加速器最卡脖子的环节。(TechCrunch 同日也报道了同一件事,这里合并写。)

文章指出,台积电 CEO 魏哲家在凤凰城附近 2,000 英亩园区的第五座美国晶圆厂动工仪式上宣布,在已承诺的 2,650 亿美元之外再追加 1,000 亿美元美国投资,特朗普、苹果执行董事长 Tim Cook 以及 AMD、Broadcom、Qualcomm 的 CEO 出席。Cook 说该园区 2024 年投产的第二座厂今年生产的苹果芯片将超过 1 亿颗,AMD 的苏姿丰也说已经出货数百万颗亚利桑那制造的处理器。据路透社,园区将容纳 12 座晶圆厂和一个研发中心;据 CNBC,其中至少两座专门做芯片封装组件。文章解释了台积电的几类封装:第一是中介层(interposer),相当于芯片尺寸的网络,让不同裸片互相交换数据;第二是 CoWoS,可以把多颗裸片堆叠在一起;第三是成本更低、手机厂商常用的扇出型封装。台积电新闻稿说园区将支持即将推出的 A14 节点,同时生产 2、3、4 纳米芯片。A14 把晶体管沟道做成垂直堆叠的纳米片,沟道宽度可调,而其特有的 Nanoflex Pro 技术允许在同一颗芯片上放置不同沟道宽度的晶体管,让芯片设计可以更精细地在性能和功耗之间取舍。园区预计带来 4 万个建筑岗位、建成后 1.8 万名员工以及约 2 万个间接就业。

这和 [TSMC files application for proposed 2nm chip fab in Brazos County, Texas](2026-11-24-tsmc-files-application-for-proposed-2nm-chip-fab-in-brazos-county-texas.md) 是同一个方向,也和 [Microsoft becomes first company to use Intel's EMIB packaging technology for Azure](2026-11-20-microsoft-becomes-first-company-to-use-intel-s-emib-packaging-technology-for-azu.md) 里"封装正在成为独立竞争维度"的判断一致。

个人看法:先找瓶颈。AI 加速器这两年真正的瓶颈不是光刻,而是 CoWoS 这类先进封装产能和 HBM 供给——GPU 裸片造出来了,封不上 HBM 就出不了货。所以这次投资里我觉得最重要的一句不是"1,000 亿美元",而是"至少两座厂做封装"。如果美国本土能完成"晶圆 + 封装"闭环,美国客户的 AI 芯片就不再需要把晶圆运回台湾封装,地缘风险折价会下降。和同日 [In new SEC filing, Nvidia faults its own bosses as Huang probe continues](2026-12-04-in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues.md) 对照看,芯片设计公司会出各种意外,但不管谁赢,都要走台积电这条路。

受益的层次会是:第一层是台积电本身,它同时握着先进制程和先进封装两个瓶颈;第二层是建厂的设备和材料商,ASML、Applied Materials、Lam Research、Tokyo Electron 这些晶圆厂设备,以及封装环节的设备和基板供应商;第三层是能源,12 座晶圆厂是极高的持续电力负载,还要叠加凤凰城周边同时在规划的 AI 数据中心,这会让亚利桑那的电网和发电扩容成为真实需求;第四层是美国本土的 AI 芯片客户(Nvidia、AMD、Broadcom、苹果、Qualcomm),它们获得的是供应链安全性而不是成本优势,美国制造的成本大概率更高。所以这条新闻主要挂在 AI板块,通过电力需求次要地挂在能源板块。不过投资规模到实际产能之间隔着多年建设期,也受劳动力和电力限制,值得关注的是两座封装厂的具体时间表,以及 A14 是否真的优先在亚利桑那量产。
