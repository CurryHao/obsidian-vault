---
tags: [MOC, devops, outline]
category: 04-DevOps
created: 2026-11-09
updated: 2026-11-09
---

# DevOps 学习大纲

> 定位：后端工程师转型 DevOps/SRE。优势是应用逻辑与 API 理解力；目标是补齐**交付链路、平台化运行、可靠性运营**三层能力。阶段之间是依赖关系，不建议跳阶。难度标注为**入门 / 中级 / 高级**；时长为**净学习时间**，不含复习和返工。

## 阶段总览

| 阶段 | 模块数 | 预计时长 | 难度分布 |
|---|---|---|---|
| 一、入门 | 3 | 5–6 周 | 全部入门 |
| 二、核心 | 6 | 10–11 周 | 中级为主 |
| 三、进阶 | 5 | 11–13 周 | 高级为主 |
| 四、实战 | 8（含 2 个可选） | 14–17 周 | 高级为主，2 个中级 |

核心必修为前六个模块之外的全部必做项（不含服务网格和平台工程两个可选项）：约 **40–44 周**。服务网格和平台工程按需插入实战阶段，各增加 1.5–2.5 周。

## 阶段一：入门（建立"可操作、可排障"的底层直觉）

| 模块 | 难度 | 时长 | 学习目标 | 核心知识点 | 推荐动手实践 | 常见坑 |
|---|---|---|---|---|---|---|
| **Linux 与 Shell** | 入门 | 2.5–3 周 | 在无 GUI Linux 主机上完成进程、权限、日志、服务管理，写出可维护的排障脚本 | 文件系统与权限（`chmod`/`chown`/`umask`）；进程管理（`ps`/`top`/`systemctl`）；`systemd` 服务单元与 `Restart=on-failure`；文本处理（`grep`/`awk`/`sed`/`cut`/`sort`/`uniq`）；Shell 脚本 `set -euo pipefail`；`cron`；`journalctl` 按 unit 和时间窗过滤；SSH 密钥与 `~/.ssh/config` | 写 `healthcheck.sh`：检查端口、HTTP `/health`、失败时输出分层结论并 exit 非零；用 `systemd` 托管一个后端进程 | 用 `kill -9` 代替正常终止；脚本不写 `set -euo pipefail` 导致错误被吞；混淆 `127.0.0.1` 与 `0.0.0.0`；`journalctl` 只看 tail 不按 `-u` 过滤 |
| **网络基础** | 入门 | 1.5–2 周 | 建立 DNS → TCP → TLS → HTTP 逐层排障的证据链思维 | TCP 握手/挥手与 TIME_WAIT；DNS 记录类型与 TTL；HTTP 状态码与头部；TLS 握手、证书链、SNI；CIDR 与子网划分；`ss`/`curl -v`/`dig`/`openssl s_client`/`tcpdump`；反向代理与负载均衡概念 | 对同一服务用 `ss -lntp` 看监听、`curl -v --connect-timeout 3` 看连接、`getent ahosts` 看解析、`openssl s_client` 看 TLS，输出四层证据链 | 把"连不上"等同于"端口没开"；`curl` 只看通不通不看状态码；忽略 DNS 缓存；只查本机防火墙不查安全组/网络 ACL |
| **Git 与分支策略** | 入门 | 1 周 | 根据发布节奏选择分支模型，并让策略与 CI 门禁配套 | `rebase` 与交互式 rebase；`cherry-pick`；Git Hooks；Trunk-based Development、GitHub Flow、GitLab Flow 环境分支模式；保护分支与 CODEOWNERS；Conventional Commits | 实施 GitLab Flow：功能分支 → `main` → `staging` → `production`，保护分支要求流水线通过才能合并 | 长期维护多环境分支却不上游优先合并，分支差异越积越大；功能分支存活数天；保护分支只禁推不要求流水线通过；在 CI 中 `push --force` 污染共享分支 |

## 阶段二：核心（把代码变成可重复、可验证的交付）

| 模块 | 难度 | 时长 | 学习目标 | 核心知识点 | 推荐动手实践 | 常见坑 |
|---|---|---|---|---|---|---|
| **CI/CD 流水线** | 中级 | 2 周 | 设计从提交到部署的流水线，包含质量门禁与失败快停 | 阶段划分（build → test → scan → package → deploy）；GitHub Actions / GitLab CI 的 job、`needs`、缓存、artifact；受保护变量与密钥；矩阵构建；门禁类型（覆盖率、lint、镜像扫描）；并发控制 | 为后端项目写最小可用流水线：lint → 单测 → 构建镜像 → 推送制品 → 部署测试环境，显式设置 `needs` 让失败尽早暴露 | 密钥硬编码进仓库或日志；测试与构建串行等待；不缓存依赖；任意分支可部署生产；把"流水线绿"等同于"功能正确" |
| **制品仓库** | 中级 | 1 周 | 理解"制品是交付的唯一真相"，配置不可变标签、保留策略和机器人账号 | Harbor / Artifactory / Nexus / 云 registry；不可变标签与 digest；保留策略与垃圾回收；项目权限与机器人账号；远程代理与复制；漏洞扫描集成 | 部署 Harbor，配置"保留最近 N 个版本 + 生产 tag 永久保留"，用机器人账号在 CI 中推送并验证按 digest 拉取 | 用可变 tag（`stable`）部署生产；不配保留策略导致仓库被中间镜像撑爆；机器人账号权限过大；只扫描不设门禁 |
| **Docker 与容器** | 中级 | 2 周 | 构建体积小、层缓存友好、非 root 运行的生产级镜像，理解容器隔离本质 | namespace/cgroup；Dockerfile 层缓存与多阶段构建；`.dockerignore`；ENTRYPOINT vs CMD；非 root 用户；bridge/host/overlay 网络；卷；不可变 tag 与 digest | 多阶段构建把编译型服务镜像从"含完整 SDK"缩小到仅含运行时；非 root 运行并验证 `--read-only` 下可工作；用 `docker history` 分析层大小 | `latest` 标签用于生产；root 运行；密钥 `COPY` 进镜像层；`COPY . .` 放在依赖安装之前导致缓存失效 |
| **GitOps（Argo CD / Flux）** | 中级 | 1.5–2 周 | 理解 pull-based 交付、Git 作为单一真相源、持续调和与漂移纠正；能与 push-based CI 划清边界 | OpenGitOps 四原则：声明式、版本化不可变、自动拉取、持续调和；push vs pull 模型；同步策略（自动/手动）与 `selfHeal`；漂移检测与纠正；仓库结构（base/overlays 或环境分支）；多集群管理 | 用 Argo CD 管理一个应用，手动修改集群中的 Deployment，观察 `selfHeal` 漂移纠正；执行一次 `git revert` 回滚，记录从 revert 到同步完成的时间 | 把 GitOps 当 CI/CD 用，仍手工 `kubectl apply`；Argo CD 默认**不会**自动回滚不健康应用，需额外配置或依赖 Git revert；只配同步不配漂移纠正，GitOps 退化为"另一个部署脚本" |
| **数据库 DevOps** | 中级 | 1–1.5 周 | 把 schema 变更纳入版本化、自动化、可重复的交付链路，理解迁移工具的回滚边界 | 迁移工具：Flyway（SQL-first、学习曲线低、回滚依赖付费版或正向修复）vs Liquibase（声明式、数据库无关、原生 rollback 支持）；迁移脚本与业务代码同仓库、同审查；CI 中 Dry Run；init container 迁移 vs 应用内嵌迁移；向前兼容的 schema 设计；expand-contract 模式 | 用 Flyway 或 Liquibase 将一次 schema 变更脚本化，在 CI 中 Dry Run，并在 K8s init container 中执行迁移后再启动应用；设计一个 expand-contract 变更，验证新旧版本可共存 | 手动执行 SQL 绕过迁移工具；迁移脚本无回滚/修复方案；在应用启动时自动迁移但权限过大；schema 变更与代码变更同时"硬切"，没有兼容窗口 |
| **云平台基础（选一深入）** | 中级 | 2 周 | 手工搭建 VPC + 子网 + 安全组 + 计算 + 对象存储，理解 IAM 最小权限 | 区域与可用区；VPC/子网/路由表/安全组；计算选型；对象存储与生命周期；IAM 角色/策略/工作负载身份；标签策略；CLI | 用云 CLI 创建 VPC + 公有/私有一对子网 + 可 SSH 的 VM，部署简单 API；为 CI 创建仅推送制品权限的角色，而非管理员 AK | 根账号 AK 日常使用；安全组对 `0.0.0.0/0` 开放 SSH/数据库；单可用区无备份；资源不打标签，账单无法归因 |

## 阶段三：进阶（声明式基础设施、可观测性与可靠性运营）

| 模块 | 难度 | 时长 | 学习目标 | 核心知识点 | 推荐动手实践 | 常见坑 |
|---|---|---|---|---|---|---|
| **Kubernetes** | 高级 | 4 周 | 部署、暴露、伸缩、排障无状态/有状态服务，理解声明式模型与控制器 | Pod/Deployment/StatefulSet/DaemonSet；Service/Ingress；ConfigMap/Secret；liveness/readiness/startup 探针；requests/limits 与 QoS；HPA/PDB/NetworkPolicy；RBAC；PV/PVC/StorageClass；`kubectl` 排障（`describe`/`events`/`exec`/`debug`）；Helm/Kustomize | 用 kind/minikube 部署后端 + 数据库，配置探针、资源和 HPA；故意制造 `Pending` 和 `CrashLoopBackOff`，用 `describe` 和 `events` 定位 | 探针 `initialDelaySeconds` 过短导致反复重启；limits 过低引发 OOMKilled 或过高浪费；只看 Pod 日志不查 Events；敏感信息直接放在 Deployment 中 |
| **IaC：Terraform + Ansible** | 高级 | 2.5–3 周 | 用 Terraform 声明式管理云资源，用 Ansible 做配置收敛，理解幂等性是 IaC 生命线 | HCL、provider、resource、data；state 与远端后端、状态锁定；`plan`/`apply`；模块；`for_each` vs `count` 的索引漂移风险；Ansible inventory/playbook/role、幂等模块、`--check`；provision vs configure 的分工 | 用 Terraform 建 VM + 安全组，再用 Ansible 安装启动服务；写 `count` 与 `for_each` 示例，观察中间增删元素时 `plan` 的资源变更 | `count` 列表中间增删导致后续实例索引偏移、被销毁重建；state 提交 Git 或多人不锁状态 `apply`；Ansible 用 `shell` 执行非幂等命令 |
| **可观测性三大支柱与 OpenTelemetry** | 高级 | 3 周 | 建立"指标 + 日志 + 链路共享上下文"的可观测性架构，以 OTel 统一管道，而非堆工具 | 三大支柱分工：metrics 量化、logs 保留离散上下文、traces 重建请求路径；**trace_id 贯穿**：exemplar 关联指标到 trace，日志写入 `trace_id`/`span_id`；OpenTelemetry API/SDK 自动插桩；W3C Trace Context；**OTel Collector** receiver/processor/exporter pipeline，边缘 agent + 中心 gateway 两级部署；头部采样 vs 尾部采样及成本权衡；Prometheus/PromQL、Grafana、Loki、Tempo | 用 docker compose 起 Prometheus + Grafana + Loki + Tempo，接入 OTel SDK，产出 RED 指标；配置 OTel Collector 统一接收 OTLP 并分流到三个后端；通过 exemplar 从指标尖刺跳到具体 trace，再按 `trace_id` 过滤日志 | 三支柱各自为政，没有共享 `trace_id`，排障仍靠人肉对时间戳；尾部采样内存与延迟成本失控；指标基数爆炸；日志占可观测性成本 60–70% 却不做采样和保留策略 |
| **SRE 度量与告警** | 中级 | 1–1.5 周 | 把告警从"症状"指向"用户影响"，用 SLO/错误预算驱动可靠性决策 | SLI/SLO/SLA；错误预算；多窗口多燃烧率告警；Alertmanager 路由与抑制；告警与 Runbook 绑定 | 为后端服务定义 SLI（可用性/延迟），配置一条基于 SLO 燃烧率的告警规则，并写对应 Runbook | 告警基于裸阈值（CPU > 80%）而非用户可见症状；短窗口高燃烧率在抖动上反复触发；告警疲劳后全员静音 |
| **事件管理与 on-call** | 中级 | 1.5–2 周 | 设计可持续的 on-call 轮值，运行事件响应，产出真正改变系统的无指责复盘 | 五阶段：detect → triage → mitigate → resolve → postmortem；严重等级与响应预期；Incident Commander 角色（协调但不亲自修）；升级矩阵与交接；**无指责 postmortem**；Runbook 编写原则："不能写 Runbook 的告警不应 paging"；on-call 负荷上限（参考 Google SRE 每 12 小时班次最多 2 次 paging）；MTTR 分解为检测/响应/修复/恢复四段 | 为一个服务设计 on-call 轮值和升级路径；写 3 条 Runbook；模拟一次事件，指定 IC 角色走完 detect→mitigate→postmortem，产出一份无指责复盘 | 把 on-call 当"轮流接电话"，没有升级路径和交接；postmortem 写成"某人操作失误"而非系统缺陷；Runbook 过长、过时，事件时没人看；告警没有 Runbook 仍然 paging |

## 阶段四：实战（安全供应链、渐进交付、成本治理与平台化）

| 模块 | 难度 | 时长 | 学习目标 | 核心知识点 | 推荐动手实践 | 常见坑 |
|---|---|---|---|---|---|---|
| **软件供应链安全（SBOM/签名/SLSA）** | 高级 | 2 周 | 产出并签名 SBOM，在部署前验证来源，理解签名与漏洞扫描的边界 | SBOM 格式（CycloneDX/SPDX）与生成（Syft）；漏洞扫描（Grype/Trivy）；**Sigstore/Cosign keyless 签名**与 `cosign verify`；SLSA 成熟度模型与 provenance；**签名证明来源与完整性，不证明无漏洞**；admission enforcement（部署时验证签名） | 用 Syft 生成 SBOM，Cosign keyless 签名，在部署流水线中**实际执行 `cosign verify` 并阻断未验证镜像**；用 `grype` 扫描 SBOM | 签名后从不验证，签名沦为装饰；SBOM 生成一次后永不刷新；只扫描不设门禁；用非标准 attestation URI 破坏互操作 |
| **渐进式交付（金丝雀/蓝绿/特性开关）** | 高级 | 2 周 | 用 rollout controller 自动控制流量切分和指标门禁，在坏版本占有用户流量前中止 | 滚动/蓝绿/金丝雀的适用边界；**Argo Rollouts / Flagger 作为渐进状态唯一所有者**，CI、Argo CD、人工不叠加变更；AnalysisTemplate 指标门禁与自动 promotion/abort；Gateway API / 服务网格流量路由；Feature Flag 与部署解耦；蓝绿的连接/缓存预热问题 | 用 Argo Rollouts 做 10% → 50% → 100% 金丝雀，配置指标门禁（错误率/延迟），故意让一个坏版本触发自动 abort | 把金丝雀当 YAML 模式，没有指标门禁和自动中止；多个控制器同时修改副本数/流量权重；蓝绿切换后数据库迁移不可逆；Feature Flag 缺少清理机制，技术债累积 |
| **FinOps 与成本治理** | 中级 | 1.5 周 | 在 Kubernetes 和云上做 right-sizing、spot 策略和成本分摊，把成本作为容量决策的一等输入 | 成本结构：计算 40–60%、存储/数据库 15–25%、网络出口 5–15%；on-demand vs reserved vs spot（60–90% 折扣，适合批处理和 CI runner，不适合数据库和有状态服务）；K8s right-sizing 与 VPA/Goldilocks/Kubecost；标签分摊与命名空间成本归属；**不要一上来做复杂预测，先打好标签和 right-sizing 基础** | 对一个 K8s 命名空间做 right-sizing：记录实际使用 vs requests，用 VPA 建议调整 requests/limits；设计一个 on-demand 基线 + spot 突发的节点池策略 | 所有工作负载全 on-demand；requests 过大"以防万一"，90% 资源浪费；spot 用于数据库或有状态服务；成本标签缺失，无法归因 |
| **平台工程与 IDP（可选，建议团队规模 ≥5 服务时学习）** | 高级 | 2–2.5 周 | 理解平台工程是 DevOps 在规模化下的延伸，能设计最小可行 IDP 和 Golden Path | IDP 三层架构：基础设施层（K8s/网格/可观测性）、服务抽象层（DBaaS/缓存即服务/消息即服务）、开发者界面层（自助创建/部署/扩缩容）；**Backstage 作为事实标准**；Golden Path 与自助服务；平台即产品（工程师是客户）；平台工程 vs DevOps 是演进而非替代；中小团队从标准化 CI/CD 和容器化入手，不追求完整 IDP | 用 Backstage 搭建一个最小服务目录，接入一个已有服务的文档、CI 流水线和监控看板，定义一个"从模板创建服务"的 Golden Path | 把平台工程当作"再建一个运维团队"；在没有标准化 CI/CD 和容器基础时直接上 Backstage；平台功能由平台团队单方面决定，不把开发者当客户 |
| **服务网格（可选，前置条件：K8s 熟练 + 多语言/大规模/合规刚需）** | 高级 | 1.5–2 周 | 判断何时**不需要**服务网格；在确有需求时选择轻量路径落地 | sidecar 代理（Envoy/Linkerd2-proxy）与控制面；mTLS、重试、超时、熔断、流量切分；**引入条件**：多语言技术栈、服务数 >100 且团队 >5、金丝雀/流量切分是刚需、全局 mTLS 是合规要求；代价：sidecar 资源开销（每 Pod 0.1–0.5 CPU + 100–500MB 内存）、每跳 1–3ms 延迟、排障链路加长；Linkerd 学习曲线低于 Istio；**SDK 与网格共存时必须关闭一侧的熔断/重试**，否则行为不可预测 | 在 kind 集群的一个非核心 namespace 注入 Linkerd，观察资源开销和延迟；对比启用 mTLS 前后的可观测性数据；记录哪些场景**不需要**网格 | 为了简历好看上网格，业务收益为零、Sidecar 吃掉 15% 集群资源；上了网格但不关 SDK 的熔断/重试，重试×2、超时×2；跳过 K8s 基础直接上 Istio |
| **变更管理与发布门禁** | 中级 | 1 周 | 用自动化变更控制替代慢速人工审批，把门禁设计成"防坏变更"而非"防变更" | DORA 四项指标：部署频率、变更前置时间、变更失败率、恢复时间；**CAB 式外部正式审批与低绩效相关（2.6 倍可能性）**，DORA 推荐同行评审 + 持续测试 + 自动化变更控制；门禁类型：代码审查、自动化测试、安全扫描、渐进式发布健康检查；变更追溯与审计证据 | 为一条部署流水线设计三层门禁：MR 同行评审 + 自动化测试/扫描通过 + 金丝雀指标门禁；定义每条门禁的失败行为和豁免流程 | 把门禁理解为"多加一层人工审批"；门禁只拦部署不拦坏变更（测试覆盖不足）；没有豁免与审计记录，门禁成为政治工具而非风险控制 |
| **综合实战项目** | 高级 | 4–5 周 | 将全链路串成可演示、可讲述的端到端案例，覆盖从代码到生产可观测、成本可见、可回滚 | Terraform 建资源 → Ansible 配置 → CI 构建/扫描/签名/SBOM → Harbor 存制品 → Argo CD（GitOps）部署 → Argo Rollouts 金丝雀 → OTel 可观测性 → SLO 告警 → on-call Runbook → 事件复盘 → FinOps 成本视图 → `git revert` 回滚 | 选一个熟悉的后端服务完成上述链路。记录每一步耗时、失败点和回滚验证。**必须包含一次真实回滚和一次事件复盘** | 只做"部署成功"不做"回滚验证"；每个环节工具不同但状态割裂，无法端到端追踪；没有 Runbook 和复盘记录，项目无法讲清决策与取舍 |

## 笔记落库清单

### 基础与工具链

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| Linux与Shell | 文件权限、进程与 systemd、journalctl、grep/awk/sed、Shell 脚本 set -euo pipefail、SSH 与 cron | 入门 | 无 |
| 网络基础 | TCP 握手与 TIME_WAIT、DNS 与 TTL、TLS 证书链与 SNI、CIDR、ss/curl/dig/openssl s_client 分层排障 | 入门 | Linux与Shell（建议） |
| Git与分支策略 | rebase、cherry-pick、Git Hooks、Trunk-based、GitHub Flow、GitLab Flow、保护分支与 CODEOWNERS | 入门 | 无 |
| 云平台基础 | VPC、子网、路由表、安全组、计算选型、对象存储、IAM 最小权限、标签与预算告警 | 中级 | 网络基础、Linux与Shell |

### CI/CD 与制品

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| CI/CD流水线 | build/test/scan/package/deploy 阶段、needs 依赖、缓存与 artifact、受保护变量、矩阵构建、质量门禁 | 中级 | Git与分支策略、Linux与Shell |
| 制品仓库 | Harbor/Artifactory/Nexus、不可变标签与 digest、保留策略、机器人账号、远程代理、漏洞扫描集成 | 中级 | CI/CD流水线、Docker容器 |
| GitOps交付 | OpenGitOps 四原则、push vs pull、Argo CD/Flux、同步策略、selfHeal、漂移纠正、git revert 回滚 | 中级 | Kubernetes、CI/CD流水线、制品仓库 |
| 数据库DevOps | Flyway/Liquibase、迁移脚本同仓库同审查、CI Dry Run、init container 迁移、expand-contract、回滚边界 | 中级 | CI/CD流水线、Git与分支策略、Linux与Shell |
| 软件供应链安全 | SBOM（CycloneDX/SPDX）、Syft/Grype/Trivy、Cosign keyless 签名与 cosign verify、SLSA provenance、部署时准入验证 | 高级 | CI/CD流水线、制品仓库、Docker容器 |
| 渐进式交付 | 滚动/蓝绿/金丝雀、Argo Rollouts/Flagger、AnalysisTemplate 指标门禁、自动 promotion/abort、Feature Flag 解耦 | 高级 | Kubernetes、GitOps交付、可观测性三支柱 |
| 变更管理与发布门禁 | DORA 四指标、CAB 审批与低绩效关系、同行评审加持续测试、自动化变更控制、门禁失败行为与豁免审计 | 中级 | CI/CD流水线、Git与分支策略、渐进式交付（建议） |

### 容器与编排

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| Docker容器 | namespace/cgroup、Dockerfile 层缓存、多阶段构建、非 root、ENTRYPOINT vs CMD、bridge/host/overlay、不可变 tag | 中级 | Linux与Shell、网络基础、Git与分支策略 |
| Kubernetes | Pod/Deployment/StatefulSet、Service/Ingress、ConfigMap/Secret、三类探针、requests/limits 与 QoS、HPA/PDB/NetworkPolicy、RBAC、Helm/Kustomize | 高级 | Docker容器、网络基础、Linux与Shell |
| Terraform与Ansible | HCL、provider/resource/data、远端 state 与锁、plan/apply、模块、count 与 for_each 索引漂移、Ansible role 与幂等、check 模式 | 高级 | 云平台基础、Linux与Shell、Git与分支策略 |
| 服务网格 | sidecar 与控制面、mTLS、重试/超时/熔断、流量切分、引入条件与资源开销、Linkerd vs Istio、SDK 与网格重试冲突 | 高级（可选） | Kubernetes、网络基础、可观测性三支柱（建议） |
| 平台工程与IDP | IDP 三层架构、Backstage 服务目录、Golden Path、平台即产品、自助服务、平台工程与 DevOps 的关系、最小可行平台 | 高级（可选） | Kubernetes、CI/CD流水线、GitOps交付、Terraform与Ansible（建议） |

### 可观测性与 SRE

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 可观测性三支柱 | metrics/logs/traces 分工、trace_id 贯穿、exemplar 关联、Prometheus/PromQL、Grafana、Loki、Tempo、成本与采样 | 高级 | Linux与Shell、网络基础、Docker容器（建议） |
| OpenTelemetry管道 | OTel API/SDK 自动插桩、W3C Trace Context、Collector receiver/processor/exporter、边缘 agent 加中心 gateway、头部与尾部采样 | 高级 | 可观测性三支柱、Docker容器、Kubernetes（建议） |
| SRE度量与告警 | SLI/SLO/SLA、错误预算、多窗口多燃烧率告警、Alertmanager 路由与抑制、告警与 Runbook 绑定 | 中级 | 可观测性三支柱、OpenTelemetry管道 |
| 事件管理与on-call | detect/triage/mitigate/resolve/postmortem、严重等级、Incident Commander、升级矩阵、无指责复盘、on-call 负荷上限、MTTR 分解 | 中级 | SRE度量与告警、CI/CD流水线（建议） |
| FinOps成本治理 | 计算/存储/网络成本结构、on-demand/reserved/spot、K8s right-sizing、VPA/Goldilocks/Kubecost、标签分摊、先基础后预测 | 中级 | Kubernetes、云平台基础、可观测性三支柱 |
| 综合实战项目 | Terraform 建资源、Ansible 配置、CI 扫描签名、Harbor 存制品、Argo CD 部署、Argo Rollouts 金丝雀、OTel 观测、SLO 告警、Runbook 与复盘、git revert 回滚 | 高级 | 基础与工具链、CI/CD与制品、容器与编排全部核心笔记 |

## 学习路径建议

### 后端转型 SRE

1. Linux与Shell → 网络基础 → Git与分支策略 → 云平台基础
2. CI/CD流水线 → 制品仓库 → Docker容器 → Kubernetes
3. 可观测性三支柱 → OpenTelemetry管道 → SRE度量与告警 → 事件管理与on-call
4. GitOps交付 → 软件供应链安全 → 渐进式交付 → FinOps成本治理 → 综合实战项目

### 平台工程

1. Linux与Shell → 网络基础 → Git与分支策略 → 云平台基础
2. CI/CD流水线 → 制品仓库 → Docker容器 → Kubernetes → Terraform与Ansible
3. GitOps交付 → 软件供应链安全 → 平台工程与IDP
4. 可观测性三支柱 → OpenTelemetry管道 → 渐进式交付 → 服务网格（按需） → 综合实战项目

### 应用运维

1. Linux与Shell → 网络基础 → Git与分支策略 → 云平台基础
2. CI/CD流水线 → 制品仓库 → Docker容器 → Kubernetes → 数据库DevOps
3. 可观测性三支柱 → OpenTelemetry管道 → SRE度量与告警 → 事件管理与on-call
4. 变更管理与发布门禁 → 渐进式交付 → FinOps成本治理（建议） → 综合实战项目

## 验收标准

- 能在不看笔记的情况下从零复现动手实践，并解释每个"常见坑"为什么发生、如何在流水线或流程中提前发现。
- 能说清楚"什么情况下不引入"——不引入服务网格的条件、不做完整 IDP 的条件、不做复杂 FinOps 预测的条件，与"会做"同等重要。

## 🔗 关联笔记

- [[HOME|🏠 知识库首页]]
