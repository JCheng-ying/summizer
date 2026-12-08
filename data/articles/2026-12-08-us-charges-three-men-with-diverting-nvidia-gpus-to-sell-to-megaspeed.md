# US charges three men with diverting Nvidia GPUs to sell to Megaspeed
https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/

Megaspeed 事件持续了一个多月,这是第一次有人因为它被正式提起刑事指控。背后的命题是:AI 芯片出口管制的执法重心,正在从"卖方有没有尽职调查"转向"中间商链条能不能被追到"。这对 Nvidia 是一把双刃剑——起诉书没有指控 Nvidia,但它坐实了芯片确实大规模绕过了管制。

文章指出,纽约联邦检察官公布了一份新的起诉书,指控 Shuwei "Sam" Shao、Yih-Shyan "Wally" Liaw 和 Ruei-Tsang "Steven" Chang 三人购买了约 25 亿美元的服务器设备,包括 B200 和 H200 GPU,意图转售给 Megaspeed 供其在中国使用,违反美国出口管制。起诉书称,这个计划始于 2025 年 2 月 Nvidia 对 Megaspeed 实施供货暂停之后,并持续了一整年;罪名包括违反《出口管制改革法》、合谋走私和合谋诈骗美国政府。文章还提到一个细节:2025 年 10 月《纽约时报》发表关于 Megaspeed 及其供应商的调查时,这个计划仍在进行,Jensen Huang 和总法律顾问 Tim Teter 都说正是那篇报道让他们意识到问题的严重性;起诉书显示 Liaw 把报道发给了 Shao,Shao 回了一个哭泣表情。FBI 反情报与间谍部门助理主任 Roman Rozhavsky 称这是"数十亿美元的合谋"。文章同时强调,起诉书没有指控两家公司的任何人参与,罪名只落在中间人身上,但它可能加剧外界对 Huang 与 Megaspeed 高管 Alice Huang 婚外情的审视;Huang 本周四将接受众议院情报委员会的机密简报。

需要说明一个时间线上的出入:这篇起诉书报道说 Nvidia 在 2025 年 2 月对 Megaspeed 实施"供货暂停",而[此前 Huang 在参议院听证会上的说法](2026-12-03-huang-explains-why-nvidia-banned-megaspeed-in-june-2025.md)是 2025 年 6 月停止供货。两者不一定矛盾(可能先暂停、后正式列入禁止发货名单),这里按各自原文转述,不做判断。

个人看法:把这条和之前几篇放在一起看——[Megaspeed 被列入实体清单](2026-11-24-us-gov-t-adds-singapore-s-megaspeed-and-subsidiaries-to-export-block-list.md)、[报道把 Alice Huang 和走私芯片的中国公司联系起来](2026-11-29-report-links-alice-huang-to-chinese-firms-with-smuggled-nvidia-chips.md)、[Nvidia 收紧芯片管控并要求追踪](2026-11-30-nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements.md)、以及[司法部长认为 Nvidia 没有犯罪](2026-12-06-attorney-general-todd-blanche-doesn-t-think-nvidia-committed-any-crimes.md)——这份起诉书的结构和司法部长的表态是一致的:追中间人,不追 Nvidia。对 Nvidia 的直接法律风险因此偏低,但 25 亿美元这个数字说明走私规模远比想象中大,接下来的压力会转到"出口合规基础设施"上。先找瓶颈:现在卡住的不是需求,而是监管对芯片最终去向的可追溯性。解决这个瓶颈的那一层,第一是服务器整机厂和分销商的合规体系(这次的设备是以服务器形式采购的,Supermicro、Dell、HPE 这类整机渠道会被要求更严格的最终用户审查);第二是芯片级的位置验证和遥测,这是 Nvidia 自己在推的方向。对 AI 板块来说,短期仍是治理和情绪层面的利空:更严的渠道审查会拖慢东南亚等地区的出货,和[Nvidia 暂停向马来西亚、新加坡等地发货](2026-11-26-nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-in-wa.md)那篇的影响叠加;但长期看,只要美国本土和合规地区的需求还在,对算力基础设施这一层的基本面影响有限。

现在还只是起诉,三人是否认罪、案件会不会继续向上牵出别的公司都不确定。值得跟踪的是周四众议院情报委员会简报之后有没有新的信息披露,以及起诉书提到的"Megaspeed 和中国其他客户"会不会让更多中间商被点名。
