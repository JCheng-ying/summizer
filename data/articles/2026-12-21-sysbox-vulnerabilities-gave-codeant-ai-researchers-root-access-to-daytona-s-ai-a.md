# Sysbox vulnerabilities gave CodeAnt AI researchers root access to Daytona’s AI agent cloud
https://siliconangle.com/2026/12/21/sysbox-vulnerabilities-gave-codeant-ai-researchers-root-access-to-daytonas-ai-agent-cloud/

这篇文章的信息来源是安全公司 CodeAnt AI 自己发布的研究报告,CodeAnt 本身卖 AI 代码安全和 AI 渗透测试产品,存在一定利益相关,下面的攻击范围描述以其报告为准、未经独立验证。但它触及的问题比一次漏洞披露更大:AI Agent 要真正干活,就必须有一个能"以 root 身份随便跑代码"的沙箱,而这一层隔离如果不牢,Agent 基础设施就变成了把所有客户的密钥集中放在一起的保险柜。

文章指出,Daytona 是一个专门给 AI Agent 运行代码的云平台,每天在被称为 runner 的共享主机上调度数十万个隔离沙箱,10 月估值达到 10 亿美元,文档里承诺沙箱里的代码"以 root 运行而不影响 runner"。CodeAnt 从一个普通付费账号出发,把开源容器运行时 Sysbox 的两个漏洞串成一条名为 SyncJack 的攻击链,最终拿到了两个区域七台 CPU runner 的 root 权限,以及一台装有八块 Nvidia H100 的 GPU 节点。单台 runner 上就承载了 100 多个客户组织。

真正严重的是拿到 runner 之后能打开什么。文章提出了三个层面:第一,runner 的令牌可以读取整个区域的任务队列,里面以明文保存了大约七周的客户环境变量,也就是客户交给 Agent 的 API 密钥、令牌和密码,以及客户邮箱和组织名;第二,所有 runner 共用同一个镜像仓库凭证,拥有对每个客户快照和备份的拉取、推送、删除权限,意味着可以给快照植入后门;第三,GPU 沙箱本应在停止后销毁,但攻击者利用第二个漏洞拿到的 GPU runner 令牌创建了能"存活"的 GPU 沙箱,从而在 H100 节点上重复第一个攻击。CodeAnt 表示只通过密钥名称和权限范围确认影响面,没有读取任何客户密钥的值。

技术上,两个漏洞都在 sysbox-mgr 里——这是每台主机上以 root 运行的守护进程,负责用 rsync 把容器内的 Docker 存储目录同步进出主机,而它从不检查这些路径是否还在容器内部。CVE-2026-138002 允许容器内的 root 把存储目录替换成指向主机目录的符号链接,沙箱停止时 sysbox-mgr 会顺着链接写入主机;同时它调用 rsync 时没有写完整路径,于是在合适目录里放一个伪造的 rsync 就会被主机以 root 执行。GHSA-29f3-v999-h2q5 则是利用容器镜像 Docker 配置里的 data-root 设置,在创建沙箱时把主机目录复制进沙箱,不需要任何容器逃逸。Sysbox 由 Docker 旗下的 Nestybox 维护,设计目的恰恰是让容器在不需要特权的情况下运行自己的 Docker 引擎。

处置过程本身反应不慢:CodeAnt 于 10 月 2 日正式报告,Daytona 的 CISO 27 分钟内回应,三天后上线热修复;Docker 在 11 月 23 日发布的 Sysbox 社区版 0.7.2、企业版 0.7.10 和 Docker Desktop 4.101.0 中修复了两个漏洞。文章还提到,9 月 26 日已经出现过一次 Sysbox 同步把五台欧洲 runner 的系统目录清空的事故,其中两台被追溯到 CodeAnt 研究员账号下的沙箱。CodeAnt 建议 Daytona 客户把 10 月 5 日之前传给沙箱的所有密钥视为可能已泄露并轮换。

个人看法:这件事最值得记住的不是某个 CVE,而是 Agent 基础设施的结构性风险。目前来看 Agent 沙箱的隔离有三种做法:1. 容器级隔离(Docker/Sysbox 这类),启动快、密度高、成本低,但内核共享,一旦守护进程有路径校验漏洞就能直接打到宿主机;2. 轻量虚拟机(Firecracker、gVisor 这类),隔离边界更硬,代价是启动延迟和密度;3. 每个客户独占主机,安全但贵。Daytona 选了第一种,换来的是一台 runner 挂 100 多个组织的经济性,而这次暴露的正是这个经济性的另一面。和 [A new kind of cyberattack is targeting coding agents](2026-12-15-a-new-kind-of-cyberattack-is-targeting-coding-agents.md)、[Perplexity caught an autonomous AI hacker trying to steal tokens](2026-12-02-perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens.md) 联系起来看,攻击面正在从"骗 Agent 做坏事"扩展到"直接打穿 Agent 跑代码的那一层基础设施",而 Agent 手里握着的恰恰是用户交出去的各种密钥。

投资角度,先找瓶颈:AI 板块里 Agent 商业化当下卡住的不是模型能力,而是企业敢不敢把生产环境的密钥和数据交给一个共享沙箱。解决这个瓶颈的层次会是:第一层是更硬的隔离技术,也就是微虚拟机、机密计算(Nvidia H100 本身支持机密计算模式,AMD SEV、Intel TDX 也在这一层),它们会从"可选项"变成 Agent 云的默认配置;第二层是 Agent 身份与密钥管理,也就是不再把明文环境变量塞进沙箱,而是用短期凭证、最小权限,和 [Formal raises $35M to enforce least-privilege security for AI agents at the network](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md)、[Cyera, a cybersecurity startup focused on agent safety, raises $1B](2026-12-16-cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b.md) 是同一条线,CrowdStrike、Palo Alto Networks、CyberArk 这类大厂也会往这里延伸;第三层才是 Daytona、E2B 这类沙箱平台本身,短期反而承压,因为隔离加强意味着单机密度下降、成本上升。这算是对 AI 板块中 Agent 基础设施和安全子方向的利好,对单纯靠高密度共享来压价的沙箱平台是一个提醒。现在还看不出客户会不会因此大规模迁移,值得关注的是 Daytona 之后是否会公开改用微虚拟机隔离,以及其他 Agent 云会不会跟进披露自己的隔离架构。
