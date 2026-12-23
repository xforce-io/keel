# 名词表

| 规范名 | 一句话定义 | 禁止别称 |
|---|---|---|
| Command | 用户发起操作的入口，收集参数并传递目标和约束。 | — |
| Playbook | 一类任务的可复用流程模板，定义阶段、依赖、分支、检查点与完成标准。 | — |
| Skill | 可复用的专业能力，定义方法、输入输出、工具依赖与质量标准；本文中的 skill 同义。 | — |
| Subskill | 相对于较大能力范围更窄的 Skill，仍按独立能力判断，不是新的嵌套层级或执行主体。 | — |
| Subagent | 具有独立上下文、模型或权限的执行主体，可复用一个或多个 Skill。 | — |
| Orchestrator | 根据目标和中间结果选择下一步、调度执行者并调整路径的决策主体。 | — |
| Runtime | 提供持久状态、审批、审计和可靠重试等执行保障的软件系统。 | — |
| Eval | 用输入、预期结果和过程证据判断能力、流程或最终任务质量的评测。 | — |
| keel | 路由 skill。进入流程前读何时问人、何时写设计合同，按流程选择下一合法环节，完整读取对应环节 skill 再执行。 | 我的 pstack、rd-mode、xupeng-mode、delivery 2、统一入口 skill |
| keel-issue | 环节 skill。定位仓库、Issue、验收与已完成阶段。 | issue.md、intake |
| keel-how | 环节 skill。在设计或实现前，带出处说明将改现有子系统怎么工作。 | pstack how、架构故事、keel-verify |
| keel-design | 环节 skill。写出所需设计并交回路由。 | 自批设计、design.md |
| keel-dev | 环节 skill。实现已定位范围并填写 `S1…Sn` 验收表。 | 写完就算、development.md |
| keel-verify | 环节 skill。按当前应用仓库 `.agents/skills/verify-*` 的驾驶手册与功能地图，在真路径上证明本 Issue 的 S1…Sn 及适用 L1.8 验收。 | .cursor 验证、旧 .grok/skills/verify-* 手册、pstack verify、合入后健康检查 |
| 功能地图 | 应用仓库 `.agents/skills/verify-*/features/` 下按功能拆分的驾驶条目与 README 索引。用户可见 Story 必须对上其中一行。 | 证据文件、截图工厂、额外 E2E 层、pytest 验收表 |
| keel-verify-maintain | 配套 skill。对照源码用户面保养功能地图，只改 `verify-*` 目录。不是交付环节。 | maintain-verification-skill、pstack 维护循环、keel-verify |
| keel-review | 环节 skill。对最新精确目标做独立审查。 | 自己审自己、reviewers.md |
| 团队审查角色 | 当前会话或团队中明确承担独立审查职责、可由调用方交付审查任务的角色。 | — |
| reviewer | Grok 审查 agent 类型。由 `keel install` 挂到 `~/.grok/agents/reviewer.md`，`permission_mode: plan`；模型 slug 留在本机（`~/.config/keel/reviewer` 或宿主配置），不写进 keel skill。 | setup-pstack 模型表、general-purpose 自审 |
| 非阻塞性 P2 | 审查发现，条目标记为 [P2][non-blocking] 并写一句理由：不使本次任一验收（S 或 L1.8）失败，不破坏本次交付路径的正确性或安全性，且范围有限或可以不改先交付；只剩它和 P3 时结论为 PASS，这些发现仍列出。 | 建议、nit |
| 阻塞性 P2 | 审查发现，条目标记为 [P2][blocking]，或未标记的 P2；它使审查结论为 CHANGES_REQUESTED。 | — |
| keel-release | 环节 skill。CI、PR/MR、合入；有 runbook 则部署与核对。 | 本地跑起来、release.md |
| keel-reflect | 任务后复盘 skill。三透镜后给出 Accepted / Rejected / Backlog，人批再改 skill、AGENTS 或建 Issue。不是交付环节。 | reflection 2、自学习、pstack reflect 自动 apply |
| keel-ticket | 建票配套 skill。从对话创建 GitHub / GitLab Issue，并切到 `feat/{issue}-*` 或 `bugfix/{issue}-*`。不是交付环节。 | create-github-issue、create-gitlab-issue、intake、keel-issue |
| keel-start | 进仓配套 skill。只读待办、分支与已合入残留枝；人点头后才清残留。不是交付环节。 | monastery、巡检、治理、keel-issue |
| cat-mode | 风格 skill。引用共用何时问人、何时写设计合同与会话覆盖。不是交付环节，不是流程。 | poteto-mode、style.md |
| keel-sync | 配套 skill。把 Grok Bot 共享电脑上已登记的 keel 技能更新到 `/workspace/keel` 当前 HEAD。不是交付环节。 | box-update、云端 keel install |
| route | keel 流程：查看当前状态并只推进一步合法阶段。 | 随便处理一下 |
| design | keel 流程：`keel-how` 后写设计并停在人工批准。 | — |
| dev | keel 流程：写设计（若需）后实现到 review，停在可发布、不合入。 | — |
| end-to-end | keel 流程：从下一合法环节执行到 `keel-release`。 | 本地跑起来、重启服务 |
| 交付证据索引 | 按 Issue 关联当前候选版本与原始证据的机器可读文件，不是独立的批准来源。 | — |
| L1 产品设计 | 定义用户目标、完整交互、产品规则及可执行验收的产品事实源。 | L1 概要设计 |
| L2 技术设计 | 引用产品基线并定义架构、数据、接口、运行保障与验证机制的技术契约。 | L2 详细设计 |
| L1.8 验收合同 | L1 第 8 节以稳定 ID 定义的逐项产品验收标准，执行结果另存。 | 测试运行报告 |
| 产品基线 | 本次采用的产品范围、行为及验收标准的确定版本，记录适用的真实确认来源。 | — |
| 复验计划 | 声明当前候选需重跑的验证、保留历史依据的适用性、前置检查及运行预算的只读输入。 | — |
| 运行记录 | 同一任务按发生顺序保留的候选、调用类型、审查结果及可得成本事实，续跑只能追加。 | — |
| 预检 | 送审前的只读核对：调用方给出的必需验收编号、分支或阶段收尾、入口，对照当前候选的证据声明与文件摘要。结构通过不是交付批准。 | keel check、复验、发布门禁 |
| 优化探索 | 在资源预算与质量约束下，只读评估改善空间并给出验证方案的方法。 | — |
