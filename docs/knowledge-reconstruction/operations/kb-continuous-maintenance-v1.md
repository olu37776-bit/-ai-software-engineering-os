# KB-CM-V1：Swap/GBrain 按需持续维护操作规程

状态：`PERMANENT CURRENT / ON-DEMAND OPERATIONS`；Issue #131。
设计基线：`docs/knowledge-reconstruction/architecture/overall-design-v1.md`。
发布安全：`docs/knowledge-reconstruction/tasks/kb-p0-controlled-publication-v1.md`。
上次建设批次：`docs/knowledge-reconstruction/tasks/kb-bn-c4-change-driven-batch-v1.md`（历史；用户已报告 `PUBLISHED + BOUND`）。
Authority 获取：`docs/knowledge-reconstruction/operations/authority-sync.md`。

> 这是**长期稳定的可重复使用规程**，而非新建一轮 C5/C6。只有用户明确触发、或在本地已有工作会话中明确委托具体变化维护时才执行。它不启动 daemon、计划任务、定时扫描或自动监控，也不默认允许自动发布正式知识。

## 1. 两种模式，先激活后日常使用

- `ACTIVATE`：用户尚无新的实际代码/版本/MML 变更，仅确认 C4 已发布知识和原生 GBrain 的状态，检查 C4 `published-baseline.json`、独立发布验收、两个 Git HEAD/Source Path/索引 Subject，配置**可调用**的轻量日常 Runbook 入口（只引用本 Authority 和本地现有工具），做一次**只读**的旧样本影响定位回归；不生成新候选，不写正式知识、不重复同步 GBrain、不伪造新 change event。成功输出 `MAINTENANCE_READY`。
- `CHANGE`：有**真实**新的或明确指定的来源变更/Gap 才执行。输入 `CHANGE_REF`：项目 Git 的 old..new 提交、明确版本/文件对照、真实 MML/设备资料修改、或本地已有的有证据 backlog `GAP_ID`。用户可指定 `MODE=PREPARE`（默认，只到独立候选 Review）或 `MODE=PUBLISH`（明确委托完整发布流程，仍必须满足所有 P0 Gate/独立性/消费者隔离）。没有可证明的变更或 gap 时返回 `NO_ACTIONABLE_CHANGE`，不得以 C4 已发布样本充当新任务。

本规程无需每次生成 GitHub Issue/PR/新 Authority SHA；仅当长期规则本身需要改变时更新远端 Authority。每次 CHANGE 是**本地独立运行**，使用同一个 merged-main Authority SHA 与本次变化的明确事实 Subject。

### 1.1 用户报告硬件规格查不到

`TASK_ID=CHANGE MODE=PREPARE PROFILE=SCC-HW BOARD_REF=<用户输入的型号>`。允许先调查，用户无需预判原因或提供旧 Gap ID。按同一 Authority SHA 读取[微波产品知识设计](../architecture/microwave-product-knowledge-v1.md)第 3.1 至 5 节。沿用第 3 节工作流和第 4 节写入范围。

**先复现，再读答案。** 完成步骤 0 后，在干净会话用日常 Agent 入口提问，保留实际调用、查询词、来源范围、返回片段、最终回答及耗时。优先用用户原话。只有现象或型号时用下面的代表问法并标明「重构」，不冒充原始记录。不要预先给出页面、出处、检索词扩展或预期结论。无法运行日常入口时明确记 `NOT_TESTABLE`。直接查询 MCP、搜索文件、读原文都只算定位证据。

- 只给单板型号，问「这块板能做什么？接口、数量、速率和限制有哪些？」再用业务说法改问一次。
- 不指定板名，问「设备规格按什么分类？这款设备有哪些主控和数据单板？各自的规格在哪里？」再从数据单板列表点到具体型号。
- 从 SCC 问「这个设备在该版本能选哪些主控？」再从主控反查设备。给齐条件后问具体单板能否安装以及可用槽位。
- 换成相似后缀、未核实的版本或去掉关键条件，检查是否串用规格。已知的板级能力仍应回答。收集实测所需的型号或版本时只提供问题条件。

**逐层找断点。** 步骤 A 把同一问题的下列结果并排记录，允许同时存在多个问题。回查此前验收是否测过这个问法、型号和条件，区分未覆盖、当时就未通过、曾通过后退化和历史未知。不能从一次失败推断整库缺失。

| 核对项 | 证据与处理 |
| --- | --- |
| 日常 Agent 与直接查 GBrain 的结果有何差别 | 核对有没有触发、实际查询和跨库过滤、返回顺序、上下文是否截断、是否拿到却答错。记录首次失败位置 |
| 正式索引与已发布正文是否一致 | 核对绑定的仓库版本、目标页和实际可查片段。精确查能找到、自然问法漏掉，继续查词形与排序。绑定未知时不猜索引缺页 |
| 正文与原始资料是否一致 | 对照正文、表格、别名、链接与产品原表。整页有型号但没有可回答的值、条件或证据，仍属内容缺口。事实完整却缺入口或关系时查导航 |
| 原始资料是否可核实 | 优先查已有资料索引，再定向读硬件说明、单板一览、规格和适配表。核对原名、版本声明、合并表头、单位和脚注。区分未收录、解析漏行、原文未定位及原文冲突 |

**先交付现状，再补建。** 在任何候选修改前，用现有 `build-report.md` 展示两部分。先按当前真实目录、主页面、标题、类型字段、别名和双向链接还原实际结构，再列下面的对照表。查看整个已发布硬件入口与可定位的分类，随后选定范围深查。区分现状与建议，禁止把设计里的分类当作已经存在。未查范围不推断。

| 用户找什么 | 当前库实际叫法与入口 | 型号举例及直达位置 | 有无独立规格或能力表 | 从日常入口能否查到 | 缺口及依据 |
| --- | --- | --- | --- | --- | --- |
| 设备、主控、数据单板、其他原有板类分别一行 | 主页面、节、字段、仅正文提及、未找到或未核实 | 来自正式库的实际例子 | 分开核对规格与适配 | 实测结果和回答出处 | 与产品目录对照 |

逐类说明是已独立组织、仅散落于正文、未找到还是未核实。若分类已有但用户找不到，给出当前可走的路径和断点。把结构和查询结果先展示给本机用户，再继续有证据的修补，无需等待回复。

**用原表检查漏项。** 选一份有明确设备、版本范围的资料，以实际设备、主控、数据单板和包含目标板的原厂板类清单为准逐项对照，不能只从已建页面抽题。若两类证据不在同一范围，分开列出。每类报告清单出处、去重型号总数、正文可答、部分可答、缺失、未判定数量，后四项之和等于总数。另列日常查询实测通过数、实测数和未测数。分母不明就写未知。另选一款未参与修补的板做盲测，保存为后续回归题，不能把清单对账当成逐项检索通过。

**按原因处理。** 复用有证据的 backlog ID。若首次证实缺口，在本次 `findings.json` 用运行号和条目号唯一标识，绑定问题、实测、来源指纹与定位、基线及缺失事实，作为本次真实 `GAP_ID` 和 `CHANGE_REF`。在 `source-diff.json` 标明缺口依据，无版本变化时不虚构 before/after、不推进变更水位。未证实的报告不算缺口。

- `CONTENT_GAP` 或 `NAVIGATION_GAP` 才进入 B、C。优先修原页，按证据补齐设备规格总览、设备和主控独立入口、数据单板等分类、单板能力表和适配表。先做目标板，并覆盖同表中证据清楚且在范围内的其他型号。可在同页分节，超过第 3 节预算的项目保留明细。对照真实 SCC 选择和校验位置补引用。没有组合证据时保留独立规格，不强连。
- `RETRIEVAL_ONLY` 仅做只读对照，在同一范围一次只改变查询词或过滤条件，记录哪项能恢复结果及待修位置。Agent 未触发或误用时单列消费问题。上述情况不得复制页面、私改正式索引或宣称已修复。`SOURCE_UNKNOWN` 列出具体缺证位置。无缺口则按原流程处理。

**本机展示实际答案。** 将上述对照写入现有 `query-cases.json`、`build-report.md` 和 `receipt.md`。先给用户看原问题的回答、哪一步丢了、同类漏了多少，再给出有出处的实际规格与适配行，证据不足处单列。明确区分正式检索、原文核查、候选预览。PREPARE 到 C 停止，不能关闭正式查询问题。只在另获授权的发布或对应检索修复后，按第 5 节重测才判定解决。

## 2. 固定资产、输入水位线与保密边界

正式知识仓：`D:\gbrain-knowledge\swap-kb\`、`D:\gbrain-knowledge\microwave-kb\`。
设备 Raw Sources：`D:\swap-knowledge-sources\`（只读）。
本地治理根：`<SwapRepo>\.ai-local\knowledge\reconstruction\`；`<SwapRepo>` 必须从当前已打开、身份可证明的 Swap 工程获取，不搜索全盘猜路径。
正式 GBrain Source IDs 以本机验证的 `swap-kb`、`microwave-kb` 为准，验证其真实绝对路径、同步 index subject、版本/配置；`tracked_branch` 不等于受证实 Git Index Commit。

从 C4 真正独立发布的 `baselines\kb-bn-c4\<C4_AUTHORITY_SHA>\published-baseline.json`、`publishing\kb-bn-c4\...\independent-publish-review.md` 确认**双知识仓 commit pair 和精确 GBrain Index Subject**。C4 常用 Authority SHA 是 `080e61af6963c077cc3034ecfb6226bc58f7a1b8`；若本机受签实的 C4 运行 Manifest 使用另一 SHA，以其完整 Evidence 证明真实位置，不能按 mtime 猜。后续每次 CHANGE 使用上次真正 Published Baseline 作为 `BASE_PAIR`，本地记录已处理到哪一个已证明的 source diff/commit，不能将相同 diff 二次发布。

只有明确历史对照的源代码/配置 Git diff 或原始资料旧新 Hash/版本，才可声称 source change；缺失 before 时为 `NEW_OR_UNDATED_SOURCE`。当前代码是实现事实，不自动代表官方设备规则；官方 MML/设备文档证实产品约束。旧 Wiki 仅 clue。私有源码、知识内容、日志、DB、完整 Evidence 不得推送 GitHub Framework。

## 3. CHANGE 单轮工作流（有证据的变更或缺口）

**0 / Baseline preflight（只读）**：核对已签实 Baseline、正式双仓 clean/HEAD、已完成 Index Subject、已处理 change watermark。来源变更核对 Git/Hash before/after。缺口调查核对当前来源身份，无需旧版对照。Mismatch→`BLOCKED_BY_BASELINE`；不盲目 resync、不改变正式内容。

**A / Source Delta → Impact（可并行只读取证）**：用本地已有 Git diff、文件比较、源码搜索及两正式知识仓的 canonical name/aliases/引用，定位受影响的场景、`SwapParam`、Module、设备版本/板卡/端口、MML GET→SET、`cfg.ini`、Java/C++/JNI 责任和跨库 Primary Home。记录 source evidence、精确受影响候选页、实际错答/缺失与影响置信；给每个影响链至少一个正例、一个不适用/正确拒答或明确 Unknown。将 `CONTENT_GAP`、`NAVIGATION_GAP`、`RETRIEVAL_ONLY`、`SOURCE_UNKNOWN` 和 `NO_CHANGE` 分开，检索-only 不用虚构 Markdown 来伪修。

**B / Minimal Candidate（仅 PREPARE / PUBLISH）**：每个知识仓只有**一个 writer、一个独立 worktree、一个最终 candidate HEAD**，从真实 BASE_PAIR 创建。先冻结允许写入的页面、原始文件 Hash、证据、范围与有限受影响路径；只修改确实需要维护且有证据的 Markdown/导航，保持中文知识、英文代码/MML/型号原名与版本适用范围。默认单次最多修改 8 个、新建 2 个 Markdown（两仓合计）；超过必须明确拆成另一个来源变更任务，不能扩大为全量 Survey。候选不得是 live GBrain Source 的子目录；不修改 Swap 生产源码、XML、cfg.ini、设备 Raw Sources。

**C / Independent Review（不可由实施者自签）**：Reviewer 核对精确 subject（BASE_PAIR、SOURCE_REF、CANDIDATE_PAIR、Hash、diff）、所有新增 Claim 的实际代码/官方设备/MML 证据、错误/负例、版本兼容、跨仓 Primary Home、影响链及原有问题是否退化。P0/P1/未合法豁免的 P2 不通过即 HOLD，Reviewer 不改 Candidate。新 HEAD 必须独立重验。输出 `APPROVED_EXACT_SUBJECT` 或 `REMEDIATION_REQUIRED`。PREPARE 在这里停止，标记 `APPROVED_NOT_PUBLISHED`（不改变 live Source/index）。

**D / Explicitly Authorized Controlled Publish（只在 MODE=PUBLISH）**：必须当前规程的 Authority SHA 已合并 main，C 对同一 subject PASS，用户确已委托本轮发布，并重新满足 P0 的正式知识 repo clean、Git `ff-only` 可达、真实 GBrain Source path/index subject、已验证消费者隔离和恢复方案，才受控将两个仓提升到 exact reviewed candidate commit 并定向增量同步 GBrain。禁止强制/重置/rebase/cherry-pick、全局 Git trust/ACL 变更、GBrain reinit/全量重建或把临时 Candidate 直接指向正式 Source；部分发布失败必须保持消费隔离并进入 `PARTIAL_PUBLICATION_HOLD`。

**E / Independent Published Gate**：另一独立 Reviewer 检查正式双仓 Commit Pair、GBrain 已完成 index 的**确切 subject**、新旧 Query 的正反例、受影响/未受影响知识、运行回归；全部 PASS 才新建 Published Baseline、更新来源 diff watermark 并恢复正式消费者。仅 sync exit code 0 不是 PUBLISHED。未受证实则 `PUBLISH_HOLD`；没有内容改动时须 Reviewer 独立认可 `NO_CHANGE`，不创建假 Git Commit/新 Baseline。

A→E 可在用户明确 `MODE=PUBLISH` 的一次会话中连续执行；安全 Gate 与不同 actor 的独立 Reviewer 不得为了提速绕过。运行状态不满足则停在已通过阶段，后续按 exact Subject 恢复，无需重新做旧任务。

## 4. WRITE_SCOPE：固定一次运行的私有目录，不新建公共 PR

一次运行的本地 `RUN_ID` 为唯一、非私人秘密、无路径穿越的标识（如 `20261112-change-001`）；目录 `<SwapRepo>\.ai-local\knowledge\reconstruction\maintenance\runs\<RUN_ID>\`。只允许新建下列产物：

```text
run-manifest.json
baseline-and-watermark.json
source-diff.json
impact-map.json
query-cases.json
candidate-scope.json
candidate-manifest.json
build-report.md
independent-review.md
findings.json
preflight.json
publish-report.md
independent-publish-review.md
recovery-plan.md
published-baseline.json
receipt.md
```

最后两个文件中 `published-baseline.json` 仅 E Gate PASS 可创建；已发布/NO_CHANGE 水位线记录在运行 manifest 与正式下个 run 的 Base 选择中，不重写旧 Baseline。若用户显式批准第一次 PUBLISH，从此前 PREPARE 状态恢复，必须核对完整 candidate head/hash/源 diff 与旧 reviewer decision 完全相同。

知识 Candidate worktree 只允许在：
```text
<SwapRepo>\.ai-local\knowledge\reconstruction\maintenance\candidates\<RUN_ID>\swap-kb\
<SwapRepo>\.ai-local\knowledge\reconstruction\maintenance\candidates\<RUN_ID>\microwave-kb\
```

只允许 `candidate-scope.json` 冻结的 Markdown 路径；现有历史 Evidence、正式 Raw Sources、生产代码及 Framework Runtime/Learning/Verification 线永不改动。正式双仓与 GBrain 仅 MODE=PUBLISH 且 D/E Gate 授权时可按 P0 精确写入。不要把知识或私有 Evidence 上传公开 GitHub。

## 5. 质量度量与运行回执

**真实查询回归**　凡因查不到或答错而启动的维护，把失败问法、独立改写、边界反例和未改动的同类对照留在现有查询用例中。用权威资料固定预期答案、限制与出处。按日常入口在新会话逐题对照修复前后，回答正确、证据可回查、条件完整、反例不误用且对照无退化才可关闭问题。只命中标题、手动指定页面才找到或靠临时读原文补答，均不能记作正式知识命中。候选验收与正式复测分列，未实测保持未验证。

日常维护优先看**真实研发问题是否被正确回答**，而不是每天新增多少 Markdown：

- `source_changes`：有明确 before/after 的变更数量与真正新处理的 watermark；
- `impact_precision`：证实命中页、误报和至少一个有来源的潜在漏检样本（缺证据记 UNKNOWN，不能宣称零漏检）；
- `queries`：与该变更相关的检索正确/正确拒答/错误/不可测；
- `review` 与 `publication`：独立审查及 Git pair/index 是否确实形成 Published Baseline；
- `backlog`：检索-only、证据缺失、未实现能力的优先次序，不把未知写成支持。

```text
KB_CM_RUN_COMPLETE
mode: ACTIVATE | PREPARE | PUBLISH
run_id: <id>
baseline: BOUND | UNBOUND
source_ref: <repo diff/hash or GAP_ID or NONE>
impact: confirmed_pages=<n> fp=<n|UNKNOWN> miss=<n|UNKNOWN>
queries: pass=<n> partial=<n> wrong=<n> not_testable=<n>
candidate: BUILT | REUSED | NO_CHANGES_NEEDED | NOT_APPLICABLE | BLOCKED
independent_review: PASS | FAIL | NOT_RUN
publication: PUBLISHED | NO_CHANGE | APPROVED_NOT_PUBLISHED | NOT_APPLICABLE | PUBLISH_HOLD | PARTIAL_PUBLICATION_HOLD | BLOCKED
index_subject: BOUND | UNBOUND | UNKNOWN
backlog: <n>
next_action: MAINTENANCE_READY | READY_TO_PUBLISH | REMEDIATE | RECOVER_PUBLICATION | NEED_SOURCE_CHANGE | BLOCKED_BY_LOCAL_STATE
```

`ACTIVATE` 成功必须 `publication=NOT_APPLICABLE` / `candidate=NOT_APPLICABLE` / `next_action=MAINTENANCE_READY`。这只证明**按需维护入口与已发布 C4 基线可用**，不等于 daemon/watchers/自动定时任务已落地。没有真实变更或待核实缺口时常态应保持 `MAINTENANCE_READY`，不应持续制造新批次任务。
