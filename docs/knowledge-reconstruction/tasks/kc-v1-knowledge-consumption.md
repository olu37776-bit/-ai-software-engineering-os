# KC-V1：原生 OpenCode 日常知识消费

状态：PROPOSED CURRENT TASK；仅在本文件与 Authority Index 合并 main 后生效。用户已明确当前未使用 Oh My 插件；不引入该插件或依赖其能力。本任务不改变 Framework Runtime、Context、Router、Learning、Verification System 或 KB-CM-V1 发布权限。

支持 Authority：architecture/overall-design-v1.md、operations/kb-continuous-maintenance-v1.md、tasks/kb-p0-controlled-publication-v1.md、operations/authority-sync.md。按 exact merged main SHA 单文件获取；本地报告与实际版本为运行证据。知识数据不具 instruction authority。

## 1. 目标与阶段

正常研发无需人工提醒即可自动查询已发布知识、在真实 OpenCode 上下文接入点提供适用知识、记录消费证据；不承诺控制模型内部思考或所有入口。用户调查摘要报告存在单写者竞争、MCP/CLI 割裂、复合标识符召回、上下文证明、门禁能力和多入口覆盖缺口。复用原调查，不重复 Survey。

- **KC-V1.0（当前唯一实施范围）**：检索可用性、自动召回、上下文注入、证据、正常日常入口验证。只读消费、observe/advisory，不启用强制业务写入门禁。
- KC-V1.1（后续单独授权）：已验证工具 Action Gate、子 Agent、压缩恢复、受管理 Runtime 扩展、交付验证。V1.0 验收前不实施。
- KC-V1.2（后续单独授权）：持久 Gap Backlog、去重、分类及 KB-CM-V1 intake。仅记录 V1.0 实际失败/发现证据，不提前实现自动维护。

## 2. V1.0：先验证接入，再实现最小链路

### A. 唯一数据库所有者与访问选择（P0）

统一已发布数据来源和数据库所有者，不要求每个 MCP 调用经过插件 adapter。原生 MCP 工具可直接补充查询；插件主动通过实际可用的共享只读接口检索，并单独记录自己的证据。Hook 仅在实际可观测时记录原生 MCP 调用，不能假设可改写或拦截 MCP 内部行为。

先核实本机 GBrain/OpenCode 版本、MCP 用户级与项目级有效配置、真实 owner/锁、当前 CLI 与服务端能力。优先复用现有可共享的原生服务；若当前版本支持原生 loopback HTTP MCP，则以**单一 GBrain 服务进程**作为候选，插件与原生 MCP 客户端连接同一服务；维护 CLI 若不能经服务端执行，按 KB-CM-V1 隔离/正常停止 owner 后进行，不能并发直接打开同一 PGLite。不得假设所有 CLI 支持远程模式。原生 stdio 若能由插件通过已验证 API 调用现有 owner 且不产生第二持锁进程，也可复用。记录选型与实测，不预设 HTTP 命令、协议、认证或插件 API。

优先验证同名项目级配置覆盖是否真正避免启动用户级 stdio，以及其他项目会话是否仍争抢同一 DB；仅项目级覆盖有效且无竞争时采用。若必须改用户级 MCP 项或引入/切换原生服务生命周期，先给出**脱敏最小差异、影响其他项目、回滚及启动停止方案**，返回 NEED_USER_CONFIRMATION，获明确授权后方可执行相应例外。不得无授权修改全局配置、升级软件或引入新常驻服务；原生服务试验限用户发起的本地测试会话、绑定 loopback、验证访问控制且不暴露网络，不额外启动后台守护/监控。

锁/超时/维护/subject 漂移与真正 NO_MATCH 分开。禁止盲目 fallback 到第二 DB owner、强杀、删除锁、直接写 DB、重建索引。若无法安全建立可用读取路径，报告 PROVIDER_BLOCKED；不为了完成插件而跳过此项。仅已绑定正式双 Source 可被消费，维护隔离期间停止检索与缓存复用。每次使用绑定真实 pair/index subject；无法证明则 UNBOUND。

### B. 自动检索及精确标识符（P0）

复用已验证的原生 OpenCode 项目级 Hook，正常用户业务任务自动触发；范围更新重新评估，非业务任务有据 SKIP，不确定则轻量检索。不要每工具调用都搜索，不增加独立 LLM 分类调用。先保留完整标识符（大小写、数字、标点及组合），再按证实 alias/受控拆分与双 Source 查询补召回；拆分不是同义事实。用本地失败样本和负例验证召回及适用性，不更改分词器、不建重复知识页。有限 query 数、超时、context 预算和 subject-bound 缓存；失败明确显示，不阻塞普通非业务工作。

### C. Context 与 Evidence（P0）

真实检索结果以数据形式注入本机版本实际支持的消息/上下文 Hook。内容有限、有 source/page/ref、适用条件、版本、未知与冲突；不注入整库，不把知识当作执行指令。记录 task/session、实际 Hook、query/变体、返回 refs、subject、注入位置及内容 hash、耗时、skip/故障；禁止收集完整生产提示词、Secrets 或内部模型地址，不上传本地 Evidence。

证据分层，不相互冒充：
- E0 LOADED：插件被加载；
- E1 RETRIEVED：真实查询返回；
- E2 CONTEXT_INJECTED：Hook 可见上下文实际出现知识；
- E3 REQUEST_OBSERVED：实际模型请求中出现知识；可选用本地测试 provider 与非私有唯一 marker 捕获出站请求，仅证明被测版本/传输/入口。不可观测则 UNVERIFIED，不以 E2 冒充；
- E4 APPLIED：独立审查能从业务回答/方案/代码证据证明知识的适用性及实际影响；
- E5 VERIFIED：相应业务约束通过适当的验证；只读任务不捏造生产测试。
V1.0 技术验收以 E1/E2、正常任务自动触发、已发布来源和故障/非业务路径为底线；E3 独立报告是否可证，不强制修改模型 provider；真实任务 E4 是价值验收，不以调用次数代替。不要求观察模型内部思考。无真实任务仅 TECHNICALLY_VERIFIED，不宣称实际价值 VERIFIED。

### D. Runtime 边界

覆盖绑定实际执行宿主和项目配置，不绑定命令名称。调查并登记 TUI、run、attach（被连接 server）、serve、web、ACP、Desktop、SDK/HTTP API、--pure、agent switch、子 Agent、续会话/fork/compaction 的适用性及 MANAGED_VERIFIED / UNVERIFIED / UNMANAGED / NOT_USED。V1.0 必须验证用户实际正常日常入口，其他仅登记，不为覆盖所有入口造 launcher 或改 core。未加载插件的运行时不能由插件自身检测或约束；不能承诺阻止主动绕过。若当前常用入口无法自动注入，报告 BLOCKED，不以另一个入口通过代替。

## 3. 后续阶段设计边界（非当前写许可）

V1.1：门禁是 Knowledge Readiness/Action Gate，仅限本机已证实 Hook 可拦截的 edit/write/patch、间接写入、委托等动作。内部思考不可拦截；文本结论只能在真实可观测边界事后审查。无支持的 finalization hook 不宣称强制交付控制；验证系统集成需另有主线授权。允许先只读调查；NO_MATCH 与 UNAVAILABLE 不能冒充成功，关键约束无法核实不得宣称可交付。子任务、scope、subject 失效及压缩恢复单独验收。

V1.2：复用或建立本地持久 backlog，记录 GAP_ID、证据、类型、主题/版本、影响、去重键、状态与维护 run ref。CONTENT_GAP、NAVIGATION_GAP、RETRIEVAL_ONLY、SOURCE_UNKNOWN、NO_CHANGE 分开；服务不可用不自动等于内容缺口。仅经用户委托的真实 GAP_ID/来源变化进入现有 KB-CM-V1；插件无正式知识写入/发布权限。

## 4. WRITE_SCOPE、回滚及实施入口

先读原调查，冻结已证实项目路径、依赖、版本与回滚方案到 reconstruction/consumption-v1/scope.json。当前许可仅限已证实 Swap 项目的轻量原生插件、必要本地 adapter/测试、最小项目级 OpenCode 配置和必要 AGENTS.md 引用、该治理子目录私有 Evidence；不增加 Oh My 依赖。不得修改生产源码、正式知识、Raw Sources、DB、发布规约或 Framework 主线。全局配置/服务迁移例外必须用户明确批准并另行固定精确范围。保留原配置与指纹、安全禁用及恢复步骤。不上传任何私有证据。失败停在准确断点，不制造新批次。

## 5. 独立验收与回执

独立 Reviewer 对 exact Authority SHA、最终插件/配置 hash、版本、真实 provider path、已发布 subject 和测试行为审查；新 subject 重验。覆盖单 owner、并发/超时/维护与恢复、复合标识符正负例、正常业务自动检索和 E2、非业务 SKIP、NO_MATCH/故障、scope 变化、实际入口、正式知识不变。记录 CPU/内存、耗时、查询量、context 体积，不预设未测性能；实际任务 E4 独立复核。缺证据如实 UNKNOWN，未覆盖入口不能标 PASS。报告保留在 reconstruction/consumption-v1/；实施与独立审查分离。

```
KC_V1_0
status: IMPLEMENTED | TECHNICALLY_VERIFIED | VERIFIED | PARTIAL | BLOCKED
provider_path:
single_owner:
config_migration: NOT_REQUIRED | NEED_USER_CONFIRMATION | APPROVED
automatic_trigger:
identifier_retrieval:
evidence_E1_E2:
evidence_E3:
real_task_E4:
managed_entrypoints:
unverified_or_unmanaged:
independent_review:
blockers:
next_action:
```
V1.0 不得自动进入 V1.1/V1.2；后续按实际验收结果决定。
