# Bank of England Urges Firms to Move Faster on Quantum Security
https://thequantuminsider.com/2026/11/27/bank-of-england-urges-firms-to-move-faster-on-quantum-security/

这篇文章反映的是后量子密码迁移的性质变化:它不再只是 IT 部门的技术升级,而被央行当作金融稳定问题来处理。文章指出,英格兰银行金融政策委员会在 11 月的《金融稳定报告》中把有序迁移到后量子密码列为"当务之急",并要求那些一旦出问题对整个金融体系影响最大的系统重要性机构,走在英国国家网络安全中心(NCSC)时间表的前面。NCSC 路线图要求机构先盘点密码使用情况,2028 年底前制定迁移计划,2031 年底前完成最高优先级升级,2035 年底前完成全部迁移;委员会要求系统重要性机构更早行动,但没有给出新的具体日期。

文章提到,能破解常用公钥密码的量子计算机尚未造出,但一旦出现,就可能伪造数字签名或证书,让金融合同的真实性和需要长期可信的记录受到质疑;另外,一些机密信息已经暴露在"现在收集、以后解密"的攻击之下,信息需要保密的时间越长,越需要尽早保护。

但这篇报告真正有新意的地方,是它指出迁移本身也是风险源。文章认为至少有三种情况:第一是顺序错位,一笔交易要经过多家机构和多个系统,其中一个环节升级了而下一个环节没准备好,整个交易就可能中断;第二是集中依赖,如果一个共享的技术供应商延误,可能同时影响多家机构;第三是资源争夺,专家、合适的软件和硬件供给有限,可能让多家机构同时放慢。为此监管指引要求盘点覆盖从证书、备份到供应商运营的系统,测试升级后的系统能否与现有服务安全互通、失败的升级能否安全回滚,无法支持新密码的老旧系统可能需要替换或退役。跨境方面,文章提到澳大利亚目标是 2030 年底完成迁移,印度要求 2028 年底前升级关键信息基础设施,英格兰银行正与 G7 网络专家组协调。报告还强调"密码敏捷性"(crypto-agility),因为标准可能继续变化,难以更新的系统在首次迁移后仍会暴露在新漏洞下。

个人看法:这和同批的 [Ethereum plans shift to hash-based signatures for post-quantum security](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md)、以及之前 [NEC and IBM Japan demonstrate integrated QKD and PQC communications](2026-11-17-nec-and-ibm-japan-demonstrate-integrated-qkd-and-pqc-communications.md)、[Securities regulators warn that slow progress on quantum security is a mistake](2026-11-19-securities-regulators-warn-that-slow-progress-on-quantum-security-is-a-mistake.md) 是一条线索:监管压力正在从"建议规划"变成"要求提前"。先找瓶颈,这篇文章自己就把瓶颈说出来了——不是算法,而是密码资产盘点、供应商依赖和专业人才。那么真正解决瓶颈的层次是:第一层是密码资产发现和管理工具,能自动扫描一家银行到底在哪些系统、证书和供应商接口里用了 RSA/ECC 的公司;第二层是 PQC 实现和硬件安全模块厂商,比如 PQShield、Thales、Entrust;第三层是做迁移集成的大型 IT 服务商,IBM、Accenture 这一类,因为银行缺的正是能做完整迁移项目的人。这利好量子计算板块中"量子安全"这一支,机制是监管把迁移变成了有截止日期的合规支出;但它和量子计算机硬件的商业化关系不大。现在仍是规划阶段,值得关注的是系统重要性机构是否会被要求披露迁移进度,一旦变成披露义务,支出就会真正落地。
