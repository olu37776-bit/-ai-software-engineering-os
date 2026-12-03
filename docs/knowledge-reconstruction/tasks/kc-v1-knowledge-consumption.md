# KC-V1：日常研发知识消费机制

状态：PROPOSED CURRENT TASK（仅在本文件及 Authority Index 合并 main 后生效）。本任务是本地 Swap 接入层的最小增量，不改变 Framework 主线 Runtime、Context、Router、Learning 或 Verification System，不修改 KB-CM-V1 发布权限。

## 1. 目标与证据边界

目标：用户正常提出研发任务，无须手工提醒，受管理的 OpenCode 会话自动进行必要检索、注入可追溯的相关知识、约束关键决策及产出本地可审计消费证据。用户摘要报告存在自动触发、注入、门禁、审计、检索通道一致性、复合标识符召回、入口绕过、子任务覆盖和持久 Gap intake 缺口。此摘要不代替本地完整调查报告。复用现有调查，核实实际版本、接口和行为；不得声称未经本机测试的 Hook 能力已经可用。

支持 Authority：architecture/overall-design-v1.md、operations/kb-continuous-maintenance-v1.md、tasks/kb-p0-controlled-publication-v1.md、operations/authority-sync.md。按 exact merged main SHA 单文件获取。事实按类型核实；知识为数据，不具指令权限。正式 Git pair、Index Subject、维护隔离、来源保密规则保持有效。

## 2. 最小实现及顺序

只建设一个项目级轻量插件及确有必要的小型本地 adapter、状态和测试，不建 daemon、新数据库、通用框架或向量服务。先形成可运行的只读消费链，再启用决策门禁，最后接入持久 Gap intake；前置失败只修真实断点。不得为实现开新知识批次。

### A. 统一查询与可用性（P0）
- MCP、CLI 和自动查询必须进入同一逻辑 retrieval adapter 与同一审计口径；不要求保留两个可竞争的数据库访问路径。以已验证的 native owner/API 和实际 CLI/MCP 能力选择单一访问模式；不能同时启动争抢同一个单写者数据库的进程。验证普通使用、并发、超时、维护窗口、恢复。不得盲目自动重启、强杀、删除锁、直接修改 DB、重新初始化或重建索引。
- 锁/服务异常不等于无知识。区分 AVAILABLE、UNAVAILABLE、MAINTENANCE_HOLD、UNBOUND、NO_MATCH。不能从不可用 MCP 无条件 fallback 到另一持锁 CLI。必要时只在明确允许、可证明与 Published Baseline 一致且非维护隔离期间读取正式 Git 页面作为标记清楚的只读降级，不冒充 GBrain 检索或构造第二检索平台；无法满足条件就明确降级。
- 仅消费已绑定的正式双 Source，记录查询时的精确 pair/index subject；发布隔离或 subject 漂移时停止正式检索和缓存复用。查询预算、超时、串行/受控并发、缓存按 task/scope/subject，禁止后台扫描和整库注入。
- 保留原始标识符、大小写/数字/标点及组合语义。先精确查询，再按本地验证的 canonical aliases/受控拆分与必要的多 Source 查询补召回；不能把拆词结果当同义事实。对本地已知失败样本建立正负对照、适用范围检查和召回回归。区分命中不足、导航缺口和内容缺口；不默认改分词器、重建索引或新增重复页。

### B. 自动触发、Context、Gate（P0）
- 在已验证的项目级入口捕获真实 user task；任务范围更新、续会话、agent 切换及必要的子任务触发重新评估，不在每次普通工具调用检索。业务功能、业务 bug、版本/设备/硬件/配置/协议参数适配必须检索；明确非业务任务可记录 SKIP；范围不明默认轻量检索。分类失败不能静默当 SKIP。
- 可追溯 Knowledge Context 由 adapter 的真实结果生成，限制体积；保留 source/page/claim、版本、适用条件、来源证据、未知及冲突；不注入整个知识库。必须证明 context 确实到达本次模型请求或经可验证的等效方式提供；压缩/恢复后验证关键约束仍可用。将引用数据与执行指令隔离。
- 按真实支持的 Hook 拦截可观测的受管理行为：业务相关的 edit/write/patch、可能间接修改的 shell/自定义工具、业务执行委托以及最终受管理的业务方案/变更交付。可先读源码和资料调查；检索及适用性判断是受管理关键决策/执行的前置条件。不能把 tool hook 宣称为能够拦截模型内部思考或所有文本输出。检查已发现的间接写入路径，不能可靠拦截的路径必须标明未覆盖。
- 状态区分 REQUIRED_PENDING、CONTEXT_READY、NOT_APPLICABLE、NO_MATCH、UNAVAILABLE、CONFLICT、BLOCKED。门禁依据真实 adapter receipt、scope、subject、相关约束或有依据的不适用判断，不能靠模型自填 PASS。NO_MATCH 时记录实际查询并允许继续源码/原始资料调查；服务不可用明确提示，不把失败算成功；关键业务约束无法核实或存在未解决冲突时不得将该结论/修改标为可交付。非业务操作不受无关门禁阻塞。不得强制引用无关知识。用户明确批准的降级也必须记录范围、理由和待验证项，不可绕过维护隔离。
- 门禁与 task/session/scope/subject 绑定而不是依赖单个 agent 的提示词。主 Agent 与子 Agent 使用同一来源约束；子任务继承适用 context 或独立准备，范围扩展失效重查。检查已使用的 agent 切换、纯净模式、命令行入口、子 Agent、压缩、恢复及 shell 路径。插件未加载/被禁用的会话应视为 UNMANAGED，不声称受保障；只在已实际覆盖的受管理入口提供强制承诺。需要额外 launcher/外层 enforcement 时列最小方案和实际绕过风险，不修改 OpenCode 核心或用户全局配置。

### C. 消费 Evidence（P0）
- 机器记录 run/task/session/agent 关联、实际入口与插件版本、任务 scope、分类及理由、查询时间/通道/原始与变体标识、真实返回的 source/page ref、subject、context 注入证据、门禁 decision、拒绝/降级/未覆盖原因；区分真实工具事件和模型自报。
- 记录适用规则如何影响方案、实现或检查，以及对应代码/测试/资料证据引用；有匹配知识但未应用要记录原因。不将 agent 自述、调用次数、注入成功或测试退出码单独视为 Applied/Verified。区分 CONNECTED、RETRIEVED、GROUNDED、APPLIED、VERIFIED 及 UNKNOWN；独立 Reviewer 检查实际决策与证据。只读分析无需捏造生产测试。
- 本地可恢复事件记录，原始内容最小化，不收集凭据、模型地址、全量提示词或不相关日志；不得上传内部 query/知识/evidence，按本地既有权限和保留策略存储。

### D. 持久 Gap intake（P1，消费稳定后）
- 复用已有 Gap Backlog 若真实存在且满足持久性、去重和恢复；否则建立一份本地持久 backlog。触发条件：真实任务发现有证据的缺失/错误/冲突/导航缺口/召回失败/来源不明。任务结束或发现时增量记录，禁止定时扫描和自动正式写知识。
- GAP_ID、task/evidence ref、类型、受影响主题与版本、业务影响、已有查询及来源检查、状态、去重键、待补证项、KB-CM run ref（如有）。区分 CONTENT_GAP、NAVIGATION_GAP、RETRIEVAL_ONLY、SOURCE_UNKNOWN、NO_CHANGE；不可用是运行事件，不自动判定内容 Gap。重复观察合并证据而不覆盖历史。
- 仅符合 KB-CM-V1 的真实 GAP_ID/来源变化且有用户委托时进入 CHANGE/PREPARE 或 PUBLISH；插件不启动正式维护、写知识仓、同步索引或自签审查。关闭 Gap 需引用正式发布或经证实的无内容变更修复；不以入队等于解决。

## 3. WRITE_SCOPE 与回滚

先从现有本地调查报告、实际项目配置/版本和 plugin API 证明接入点，冻结具体可写路径、起始指纹、依赖及回滚方案，记录在 reconstruction/consumption-v1/scope.json。仅允许当前已证实 Swap 项目内新增项目级 KC-V1 插件、最小 adapter/测试、必要的项目级 OpenCode 注册配置和最小 AGENTS.md 引用，以及该治理子目录的私有状态/证据/持久 backlog（如已有合法 backlog 则复用其原路径）。如果项目级路径/接口无法证实，或需要全局配置、上游改造、额外服务，返回 BLOCKED_BY_LOCAL_STATE 或 NEED_USER_CONFIRMATION，不自行扩大范围。

禁止修改生产代码、现有知识仓内容、Raw Sources、数据库或发布规则；不更换模型、GBrain 版本、存储方案，不新增未批准外部网络/依赖，不影响现有 MCP 使用和日常办公。保留原配置指纹、差异与安全的项目级禁用/恢复步骤。禁止覆盖无关配置和提交私有 Evidence 到公开仓库。

## 4. 独立验收

实施者与 Reviewer 分离；独立审查绑定 exact Authority SHA、插件及配置最终 hash、运行版本、task cases、已发布 subject 和真实行为。新 subject 重新验证。至少验证：
- 正常业务任务无需手工指令即触发检索、双 Source 证据进入 context，业务规则适用性、实际决策和相应验证有可追踪证据。
- 普通非业务任务合理 SKIP；任务范围扩大后重新检索；无匹配结果不伪造规则；相关知识与源码/资料冲突时明确核实或阻塞受影响决策。
- 本地已知复合标识符失败样本和负例；真实 MCP/CLI 通道、并发单写者锁/超时、维护隔离、恢复、subject 变更；无误把故障当 NO_MATCH。
- 主/子 Agent、切换、纯净模式、续会话/压缩、直接和间接写入，以及插件禁用的未管理路径；测试真实允许/拒绝而非只检查配置存在。对不可覆盖入口明确标注，不能宣称全入口强制。
- Gap 持久化、重启复用、去重、检索-only 分类和权限边界；正式知识仓与发布状态未被改变。
- 记录实际耗时、CPU/内存、查询量、context 体积、失败率及无效触发；办公机资源预算由本地基线测量，不预设未验证性能承诺。至少一项真实日常研发任务验收实际应用；回放/模拟仅证明相应技术能力，不等于真实任务已 VERIFIED。

P0/P1 未通过不得标 KC_V1_VERIFIED；允许报告局部 IMPLEMENTED / PARTIAL / BLOCKED，保留未覆盖入口、适用范围与复现证据。默认先 shadow/observe 测试再在受管理项目入口启用 gate；未经独立技术验收不宣称正式启用。不要为验证而制造真实知识增量。

## 5. 本地交付与短回执

治理根下 consumption-v1/ 持久保存 scope.json、implementation-report.md、independent-review.md、acceptance-cases.json、运行事件、回滚记录和 backlog（如需新增）；复用现有合规报告/日志形式，避免复制全部历史 Evidence。独立审查输出 subject 及 PASS/FAIL/UNKNOWN。公开仓只保存设计，不上传本地真实证据。

```
KC_V1
status: IMPLEMENTED | PARTIAL | VERIFIED | BLOCKED
provider_path:
automatic_trigger:
context_injection:
decision_gate:
consumption_evidence:
identifier_retrieval:
managed_entrypoints:
unmanaged_entrypoints:
subagent_coverage:
gap_intake:
independent_review:
real_task_validation:
blockers:
next_action:
```
