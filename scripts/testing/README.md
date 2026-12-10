# scripts/testing — 本机测试工具

本目录存放管理前端的 Node 测试与可选浏览器 QA 脚本。这些脚本只使用本地 fixture 或进程内虚假上游，不调用真实模型，也不需要真实凭据。代理转发、计费与厂商 Patch 的端到端回归见下文 `make e2e`。

## 管理前端模块行为门禁（admin_ui_test.cjs）

```sh
node scripts/testing/admin_ui_test.cjs
```

仅使用 Node 内置模块，按 `internal/admin/ui/index.html` 中的脚本顺序在 VM 中执行内嵌 JS 模块，检查启动流程、Schema 驱动的控件和跨模块行为。`internal/admin/ui_runtime_test.go` 的 `TestUIRuntimeBehavior` 会调用该脚本，因此 `go test ./internal/admin/` 在本机有 `node` 时一并运行它；没有 `node` 时该用例 SKIP（设置 `LLMS_REQUIRE_NODE_TESTS=1` 则改为失败）。`internal/admin/ui/` 下的 `*.test.cjs` 单元用例基于 `node:test` 并复用本脚本导出的 harness；其中一部分由 `internal/admin` 的 Go 测试调用，CI 还会递归运行 UI 子树中的 Node 单元测试。从项目根目录可运行同一范围：

```sh
(cd internal/admin/ui && node --test)
```

## 表格排序门禁与核心加载器（table-sort-coverage.test.cjs / load_core.cjs）

`internal/admin/ui/table-sort-coverage.test.cjs` 是共享表格排序组件 `core.createTableSort` 的门禁，随上面的 `(cd internal/admin/ui && node --test)` 运行：每个静态或脚本生成的 `<th>` 必须声明 `data-sort="key"` 或 `data-sort-none`，每个 `<table>` 必须有 `<thead>`，每个可排序表头都要绑定到某个 `createTableSort` 实例且其 key 有取值函数。组件本身的循环、空值与稳定性由 `internal/admin/ui/js/table-sort-core.test.cjs` 覆盖，各页面的默认顺序与行操作寻址由 `internal/admin/ui/table-sort-pages.test.cjs` 覆盖。

`load_core.cjs`（`loadCore()`、`loadCoreEnv()`）在一次性 VM 上下文里用桩 DOM 加载真实的 `core/core.js` 并返回其导出；`loadCoreEnv` 另返回桩 document，便于测试操纵 `document.activeElement`。不走完整 `admin_ui_test.cjs` harness、使用自备 fake document 的单元测试（如 `js/overview.test.cjs`、`js/table-sort-core.test.cjs`）用它取得 `createTableSort` 等共享函数，而不是重写。

## 管理后台网页全流程模拟（admin_ui_sim.cjs / admin_ui_sim_flows.cjs）

```sh
make ui-sim
# 或
node scripts/testing/admin_ui_sim.cjs [--keep] [--shots DIR]
```

`admin_ui_sim.cjs` 编译 `cmd/proxy` 与 `cmd/fakellm`，启动两台 fakellm 和一个使用临时配置与 bbolt 的独立代理实例，再通过无头 Chromium 驱动真实管理页面。`admin_ui_sim_flows.cjs` 定义具体流程：所有创建和编辑都经可见表单与保存按钮完成，客户端流量经代理发往虚假上游。覆盖登录、创建部署池/职级/目标/客户端、用量与总览核对、key 屏蔽与解除、目标暂停与恢复、Trace 与额度页面、删除客户端以及浏览器控制台无报错。

- `--keep`：结束后保留临时目录（配置与 bbolt）；`--shots DIR`：为每个流程截图，失败时另存 `fail-*.png`。
- 退出码：全部通过为 0，有失败为 1，启动失败为 2。
- 需要本机已安装的 Chromium（`CHROME_PATH`，或 Playwright 的浏览器缓存）。不进入 CI。

## 浏览器驱动（cdp_browser.cjs）

无第三方依赖的 Chrome DevTools Protocol 驱动，使用 Node 内置的 WebSocket/fetch 与本机已安装的 Chromium（`CHROME_PATH` 或 Playwright 浏览器缓存），不下载任何内容。页面通过执行 JS 驱动，触发与用户点击、输入相同的 DOM 事件。供 `admin_ui_sim.cjs` 使用。

## 可选浏览器 QA（admin_ui_browser_test.cjs、usage_table_browser_test.cjs）

```sh
node scripts/testing/admin_ui_browser_test.cjs
node scripts/testing/usage_table_browser_test.cjs
```

两者都依赖本机已安装的 `playwright` 包与浏览器，不进入 CI，CI 基线是上面的 Node VM 门禁和 UI 子树单元测试。

- `admin_ui_browser_test.cjs`：用 Playwright/Chromium 访问本地 mock server 上的真实管理页面，复用 `admin_ui_test.cjs` 的 Schema fixture；不使用凭据，也不调用上游模型。可用 `LLMS_UI_SCREENSHOT_DIR` 指定截图目录。
- `usage_table_browser_test.cjs`：仅加载真实内嵌 HTML/CSS 与消费统计模块的本地 fixture，不启动服务。可用 `LLMS_UI_BROWSER` 选择 `chromium`（默认）或 `webkit`。

## 用量收据、重试身份与最终快照（本机单测）

以下用例在 `go test ./internal/...` 中运行，不调用真实模型：

- `internal/nosql/usage_receipts_test.go`：`TestPrunedBundleRetryDoesNotResurrectOrDoubleCount`、`TestLegacyPrunedDatabaseRejectsUnverifiedIdentity`、`TestJournalReplayAfterPruneDoesNotDoubleCount`、`TestReceiptWatermarkMarksMissingAggregateCell`、`TestReceiptBucketRecreationRequiresNewWatermark`、`TestPruneFailsClosedWithoutReceiptBucket`。
- 同文件的 `TestLegacyDelimiterClientAggregateKeyMigration` 与 `TestAsyncJournalContinuesAfterLegacyDelimiterMigration` 验证旧聚合维度含 `|` 时迁移、重开、异步 journal 写入、回放与清理；保留或已清理 raw 均覆盖，仍按原始键核对计数并保守拒绝无法证明的历史身份。
- `internal/nosql/usage_identity_test.go`：`TestRecordOnceRejectsExplicitIdentityWithoutTimestamp`、`TestRecordOnceRetryIgnoresOnlyDerivedPricingRuleMetadata`、`TestUsageJournalPendingRetryIgnoresDerivedPricingMetadata`。
- `internal/proxy/usage_final_snapshot_test.go`：`TestClaudeConfirmedFinalSnapshotSurvivesUntrustedTail`、`TestClaudeInvalidLaterFinalDoesNotOverwriteConfirmed`；`internal/fakellm/anthropic_final_tail_test.go`：`TestAnthropicFinalSnapshotTailModes`。
- `internal/quota/accounting_identity_test.go`：`TestRecordUsageRejectsExplicitIdentityWithoutTimestampWithoutSideEffects`、`TestRecordUsageRetryIgnoresPricingRuleVersion`。
- `internal/nosql/usage_price_coverage_test.go`：`TestStableAggregateReportsMissingSupplementaryIterationPrice`、`TestStableAggregateIterationPriceScope`、`TestStableAggregatePriceRecoveryDoesNotPersistDerivedIncomplete`、`TestMixedLegacyAndNewCellIsNotAssumedCovered`、`TestStablePriceCoverageSurvivesClearedRawHistory`，以及 Summary、ReadCostUnits、模型组消费者的缺价计数回归。
- `internal/nosql/usage_watermark_v2_test.go`、`internal/nosql/usage_identity_strict_issue72_test.go`：覆盖收据水位 v2 标记、当前与未来小时的不可信边界、无法识别小时的未知范围标记、重启后边界保持，以及生成 ID、显式身份和批量写入的拒绝边界。
- `internal/nosql/usage_unresolved_persistence_issue72_test.go`、`internal/nosql/usage_integrity_issue72_test.go`、`internal/nosql/usage_blocking_issue72_test.go`、`internal/quota/accounting_integrity_issue72_test.go`：验证被拒绝或无效记录在移出 journal 前登记为未解决证据、跨重启保留，并阻断受影响客户端的费用与额度校准；只有已提交且账务完整性得到证明的摘要冲突和 bundle 不阻断，仅身份验证不够。
- `internal/nosql/usage_backfill_evidence_issue72_test.go`、`internal/nosql/usage_backfill_accounting_issue72_test.go`：回填快照保留原始聚合字节，失败回滚，重启后仍可核对。
- `internal/nosql/usage_recheck_issue72_test.go`、`internal/nosql/usage_review_recheck_p1_test.go`、`internal/nosql/usage_review_resolution_p1_test.go`：复核在身份与账务证明同时成立时把单条证据置为已解决并报告 `accounting_verified`/`accounting_restored`，包括仅剩收据与保留聚合时的证明；账务证明不足时只报告身份已验证（`identity_verified_accounting_unresolved`）并保留未解决状态，身份或证据不足时报告 `insufficient_evidence`，重启后会重新检查此前仅凭身份解决的证据，审计写入失败回滚。
- `internal/admin/usage_recheck_denials_issue72_test.go`、`internal/admin/usage_recheck_accounting_p1_test.go`、`internal/quota/usage_recheck_accounting_p1_test.go`：覆盖复核 API 的拒绝与审计、证明不足的复核不恢复账务、额度校准仍被阻断。
- `internal/nosql/usage_journal_window_issue72_test.go`、`internal/nosql/usage_source_activation_issue72_test.go`、`internal/nosql/usage_unresolved_entry_issue72_test.go`：覆盖范围 drain 跳过起点之前的已知外来行、未来或归属/时间未知的行仍使校准失败，以及范围 drain 不证明完整性，以及聚合来源缺失标记跨重启保留并在缺失额度聚合时阻断费用读取。
- `internal/nosql/usage_client_index_v2_stage1_test.go`、`usage_client_index_v2_requirements_test.go`、`usage_client_index_v2_review_test.go`、`usage_client_index_source_loss_test.go`：覆盖 v2 批次进度与 proof 的原子提交和回滚、重启续建、v1 部分进度拒绝、healthy prune 保留 proof、prune 返回此前批次计数、损坏证据阻断精确费用读取、全部锚点缺失不能认证、reindex 不修补缺失 proof 也不重新认证，以及来源丢失重建仍保留阻断标记。
- `internal/nosql/usage_retention_stats_test.go` 与 `internal/admin/usage_retention_metrics_test.go`：覆盖用量保留期快照。首次读取在后台刷新期间返回 `not_ready` 且不阻塞；刷新单飞（并发读取只触发一次，过期读取先返回上一快照）；加载 panic 与数据库失败分别降级为 `internal_error`、`transaction_failed`（`available:false` 且不带明细）；成功快照之后的刷新失败会以失败快照替换它一个周期；`events` 的两个边界秒会被完整扫描，非法键（含偏移时区键）只按定位端点时实际检查的边界键计入 `invalid_boundary_keys`，水位损坏只置无效标记，快照 JSON 不含键或身份。
- `internal/nosql/usage_proof_odd_index_test.go`、`internal/nosql/usage_proof_scan_cache_test.go` 与 `cmd/proxy/usage_index_test.go`：覆盖持久旧行证明索引。`TestProofOddIndexMigrationResumes` 与 `TestProofOddIndexRebuildsLegacyPartialBuilds` 验证跨启动续建和旧式部分构建重建，`TestProofOddIndexStaleRevisionFallsBackAndRebuilds`、`TestProofOddIndexCrossPhaseRevisionBumpRebuilds`、`TestProofOddIndexResumesAfterSupportedWriteBetweenPhases` 验证修订号失配或受支持写入推进后的回退与重建；损坏的索引或 owner 回退全量证明；warm 缓存只访问全局旧行。`TestUsageProofIndexStartupOrder` 以 AST 守卫钉住 `run()` 中 `MigrateUsageProofOddIndex` 先于 `WarmUsageProofScanCache`、两者先于 `usageJournal.Replay` 的启动顺序。`TestUsageProofIndexMetricsReportsReadinessAndCounters` 与 `internal/admin` 的 `TestMetricsUsageProofIndex` 验证 `/admin/metrics` 的 `usage_proof_index` 就绪状态与回退/加载计数，nil 路径不报就绪，且输出不含键或存储内容。
- `internal/nosql/usage_integrity_clientscope_test.go`：覆盖客户端作用域读取。只枚举目标客户端窗口内的索引行，工作量不随其他客户端增长；正常与损坏库上的判定均与全量读取一致；探针无法证明完整性时回退全量，作用域读取报错后丢弃结果并重放全量读取，两种情况都只计一次 `client_scope_fallback` 且结果与全量一致；取消不算回退，v1-only 索引保持作用域，未知客户端完全由索引应答；稳定价（needsExact=false）读取同样进入作用域，scoped 成功时 `client_scope_fallback` 计数为 0，探针拒绝并回退全量时计 1；空客户端、模型过滤与显式 legacy 扫描等不合格形态不计数。

- `internal/nosql/usage_integrity_segment_test.go`：覆盖分段完整性分类。游标保存下一个未处理键且不跳项/重复；对象预算与时间预算可在阶段内暂停；段间 epoch 或客户端索引进度变化整轮丢弃；取消不安装部分结果并保留旧分类；连续一致性丢弃触发 `classification_stalled` 后恢复；最终安装使用最后扫描段事务 ID；`segment_max_tx_ms` 与 `writer_lock_max_ms` 覆盖提前退出和最终安装。
以上用例覆盖工作区当前合同，不代表部署或真实上游验收。

`internal/nosql/usage_agg_v2_test.go` 覆盖版本化聚合键、旧／新格式混合读取、receipt 数量核对、回放与 backfill 边界；`internal/admin/overview_usage_count_test.go` 回读管理总览，确保含歧义分隔符的旧 cell 不丢失总请求计数。旧歧义维度不恢复，需要维度的读取明确失败。跨版本用例只核对其列出的数据合同，不能证明旧二进制支持新聚合键或安全降级。

## 全部 target 因上游 429 冷却时的响应状态（本机单测与 e2e）

请求模型的全部候选 target 都因上游 429 冷却时，代理本地选路失败，响应为 429 加 `Retry-After` 和代理生成的 `upstream_rate_limited` 错误体（含 `error.retry_after`），并记一行 INFO 日志；其余阻塞原因保持 503。以下用例不调用真实模型，也没有实测 Claude Code 等客户端对 429 与 503 的重试行为：

- `internal/proxy/all_targets_rate_limited_test.go` 的 429 正例：`TestAllTargetsModelCoolingAnswers429`（模型级冷却）、`TestAllTargetsTargetLevel429Answers429`（目标级 429 冷却）、`TestAllTargetsMixedLevel429UsesEarliestRetryAfter`（两级混合时取最早的 `Retry-After`）、`TestAllTargetsSelectionErrorFlagsRateLimited`（选路错误带限流标记）、`TestStickyHeldRateLimitedTargetAnswers429`（粘性会话绑定的 target 冷却）、`TestNativeWebSocketTurnAllTargetsRateLimitedGets429Event`（原生 Responses WebSocket 回合收到 429 错误事件）、`TestAllTargetsRateLimitedIsLoggedAsLocal`（本地生成的 429 有日志，可与转发的上游 429 区分）。
- 同文件保持 503 的反例：`TestAllTargetsMutedBy5xxStays503`、`TestAllTargetsMixedCooldownReasonsStay503`、`TestAllTargetsRateLimitedPlusFullStays503`、`TestAllTargetsAccountRejectionKeepsItsStatus`、`TestAllTargetsNetworkFailureThenRateLimitedStays503`、`TestAllTargetsModelCooldownDoesNotMaskTargetFailure`、`TestAllTargetsProbeInFlightIsNotRateLimited`、`TestStickyTransportFailureWithRateLimitedSubstituteStays503`、`TestExplicitTargetWithRateLimitedModelStays503`；覆盖 5xx 或网络错误冷却、混合冷却原因、候选已满、账户拒绝、半开探针在途、显式 `X-Proxy-Target` 以及本请求内已有 5xx 或传输错误的转发失败。
- 已把断言由 503 同步为 429 的既有用例：`internal/proxy/inproxy_wait_test.go`、`model_cooldown_service_test.go`、`model_key_test.go`、`sticky_retry_test.go`、`sticky_verdict_test.go`、`sticky_websocket_test.go`，以及 e2e 的 `TestModelRateLimitKeepsOtherModelSessionOnTargetE2E` 与 `TestStickyRequestGetsRetryHintThenReturnsToTargetE2E`（[`test/e2e/model_cooldown_test.go`](../../test/e2e/model_cooldown_test.go)）。
- 该行为只改变状态码、错误类型与日志，不改变计费与用量；`/v1/messages` 路径的错误体仍是 OpenAI 形态，未新增指标计数器。

## 管理端模型测试的 Gemini 请求（本机单测）

管理端“模型测试”对 Gemini 目标发最小 `generateContent` 请求。以下用例用 `httptest` 假上游断言请求体与路径，不经过 fakellm，不调用真实模型，也没有对真实上游（含要求显式 `role` 的第三方网关）验收：

- `internal/proxy/test_model_test.go` 的 `TestTestModelGeminiMappedPathAndSavedSettings`：映射命中后的上游路径、`x-goog-api-key` 认证、目标保存的自定义头、请求体含 `generationConfig`（该用例的目标在 `custom_body` 中保存了 `generationConfig`，这里只断言字段存在；保存值整体覆盖由下方 `TestTestModelGeminiSavedGenerationConfigWins` 断言），并断言 `contents[0].role` 为 `user`（Google 官方 API 允许省略 `role`，但部分网关以 400 拒绝缺失 `role` 的请求）。
- `TestTestModelGeminiBodyLimitsOutput`：请求体带 `generationConfig.maxOutputTokens` 小上限，避免 thinking 模型每次测试多耗 token。
- `TestTestModelGeminiSavedGenerationConfigWins`：目标保存了 `generationConfig` 时由 `custom_body` 顶层整体覆盖，测试不往里追加字段；这是防回归守护，修复前也通过，不是缺陷复现。
- `TestTestModelGeminiEscapesModelInPath`：模型名中的 `?`、`#`、`%` 按路径段转义，上游路径正确且查询串为空。
- `TestTestModelGeminiRejectsUnroutableModelName`：含 `/` 或 `:`（含 `models/` 前缀写法）的模型名直接报错且不发请求。

未验证范围：`maxOutputTokens` 的取值是否被所有 Gemini 模型与转换型网关接受，以及模型名中的 `;`、`,` 不转义（与正常转发的 URL 拼装一致），都需要真实上游确认。该行为只影响管理端测试请求，不改变正常转发、计费与用量解析。

## 虚假上游端到端（make e2e）

```sh
make e2e   # go test -tags=e2e -count=1 -v ./test/e2e/
```

套件编译真实代理二进制，在进程内启动确定性虚假上游 `internal/fakellm`，经管理 API 创建 target、池、客户端与职级后以客户端身份发请求，核对上游实际收到的内容（路径、认证、模型名大小写）、客户端响应和 usage 事件的计费回读。覆盖原厂与 Patch 厂商矩阵（含 `standard` 反例）、Responses WebSocket、key 池限流轮换与耗尽、失败切换与取消不重试，以及 JSON/SSE 响应压缩。已知兼容缺口以带 `KNOWN GAP` 标记的 SKIP 登记（目前仅出现在需要真实模型的 `live` 用例中），`make e2e` 的 `-v` 输出不再含常设缺口清单。

当前新增的最终快照合同用例为 `TestClaudeConfirmedFinalSnapshotE2E`（[`test/e2e/claude_final_snapshot_test.go`](../../test/e2e/claude_final_snapshot_test.go)），子用例 `advisor_tail_nonfinal`、`advisor_tail_empty_stop`、`advisor_tail_error_empty_stop`、`advisor_refusal_free_tail_nonfinal`、`replace_empty_iterations`、`fallback_output_tail_nonfinal`。它核对 root/附属记录、模型、token、诊断、失败状态和聚合费用；尾部帧是合成反例，不是官方 Claude 序列。

同一表还覆盖 `advisor_tail_invalid_iteration_retry`、`advisor_tail_omitted_iterations_retry`、`advisor_tail_message_mismatch_retry`、`advisor_tail_error_retry_final`、`advisor_tail_retry_final` 和 `advisor_tail_cost_incomplete_retry`。这些合成指令验证非法或无法证明的 iteration 候选不能丢弃已确认组件，合法替换仍更新费用，error 诊断跨替换保留，并核对费用不完整计数；不表示真实上游曾返回这些序列。

同文件的 `TestClaudeInvalidFinalTailRecoveryE2E` 验证无效终态不能污染后续合法终态；[`TestChatFinalSnapshotTailE2E`](../../test/e2e/chat_final_snapshot_test.go) 验证无 usage 的 Chat 尾帧不能改写已确认档位和费用。对应合成指令为 `iterations=advisor_tail_invalid_final_retry` 和 `chat_tail=reprice_nonfinal`，不是原厂正常输出合同。

fakellm 的回复与 token 用量由请求字节确定性推导，行为可通过请求内 `[[fake k=v ...]]` 指令、`X-Fake-Scenario` 头或 `POST /_control` 控制；preset 只代表按官方文档建模的合同，不能替代真实厂商验收。独立进程入口为 `cmd/fakellm`（`go run ./cmd/fakellm -h` 查看参数），镜像为 `Dockerfile.fakellm`。

`test/e2e/live_codex_test.go` 需要额外的 `live` 构建标签和操作者自行注入的环境变量，会调用真实模型，不属于 `make e2e`，也不进入 CI。

## 发布门禁检查（release_gate_check.py）

发布（tag、Release、部署授权）之前须通过发布门禁，由独立于实现者的核查者按下列规则核查，只有裁决为 PASS 才可发布：

- 改动点覆盖 100%：自上一次发布 tag 以来新增或修改的每一条 Go 非测试语句都必须被测试命中；只被 e2e 或 integration 命中的行，须逐行指明具体测试并核对断言；管理前端等非 Go 改动逐项映射到对应脚本测试。
- 回归文档同次更新：非测试源码有改动时本文件必须同次更新，新增测试文件须在此登记。
- fakellm 缺陷台账：DEV、TEST、回归任一阶段发现的 fakellm 缺陷都要补进 fakellm 与回归用例，并记入 [`internal/fakellm/DEFECTS.md`](../../internal/fakellm/DEFECTS.md)；发布时不得留有 `open` 条目。
- 过程真实执行：DEV、TEST、回归三阶段均有执行记录；CI 必需检查对候选提交全部通过；不得为放行而重跑抖动或跳过必需检查；不得未经同意调用真实模型。
- 取证不足一律视为不通过；豁免只能来自用户对具体条目的明确指令；放宽门禁须用户同意。

`scripts/testing/release_gate_check.py` 是其中可机械判定部分的确定性检查。三个子命令都以上一次发布 tag 作为 `--base`，对 `base...HEAD` 判定：

```sh
BASE=$(git describe --tags --abbrev=0)   # 上一次发布的 tag
go test -count=1 -coverpkg=./internal/...,./cmd/... -coverprofile=cover.out ./...
python3 scripts/testing/release_gate_check.py diff-coverage --base "$BASE" --profile cover.out
python3 scripts/testing/release_gate_check.py docs --base "$BASE"
python3 scripts/testing/release_gate_check.py ledger --release
```

- `diff-coverage`：新增或修改的每一条 Go 非测试语句都必须落在命中次数大于 0 的覆盖块内；不在任何语句块内的行（注释、签名、花括号）不计入，多行块在末行只到达行首 `}`（如 `} else if y {`）时该行不算它的语句；`internal/` 与 `cmd/` 下的改动文件整体不在 profile 中输出 `NOT_IN_PROFILE`，按未覆盖处理。管理前端等非 Go 代码以及这两个目录之外的 Go 文件输出 `MANUAL`，无自动覆盖数据，须人工映射到测试。只被 e2e、integration 命中的行不会进入单元 profile，需逐行指明具体测试。
- `docs`：`R1` 非测试源码（`internal/`、`cmd/`、`scripts/` 与管理前端）有改动而本文件未更新；`R2` 新增测试文件未在本文件登记（路径或文件名出现即可）；`F1` fakellm 非测试文件有改动而 [`internal/fakellm/DEFECTS.md`](../../internal/fakellm/DEFECTS.md) 未更新；另以 `HINT` 列出新增但本文件未提及的 Test 函数名，不影响退出码。
- `ledger`：校验 fakellm 缺陷台账格式（编号唯一、阶段与状态取值、`fixed` 须有补充与用例，用例至少含一个 Test 函数名且该函数真实存在、`accepted` 须有接受理由）；加 `--release` 时还要求没有 `open` 条目。

退出码 0 通过，1 未满足门禁项，2 参数、git、profile 或文件错误。单测为 `scripts/testing/test_release_gate_check.py`（`python3 -m unittest scripts.testing.test_release_gate_check`），在 CI 的 `scripts` job 中运行。该脚本只做机械判定，不替代对断言质量、TDD 证据与 fakellm 缺陷信号的人工核查。

## bundle 账本跨版本合同（make integration）

`make integration` 包含 [`test/integration/usage_bundle_rollback_test.go`](../../test/integration/usage_bundle_rollback_test.go)，使用 [`test/integration/testdata/usage_bundle_probe/main.go`](../../test/integration/testdata/usage_bundle_probe/main.go) 分别链接当前工作区和两个固定历史提交的真实存储、journal 与计价实现，在临时目录核对 DB 已落库、仅 journal、已落库但日志未压缩、免费 root 混合旧记录，以及重复重放和继续写入。检查稳定价、精确价、条件价、记录/请求/token 计数、非计费子集和日志状态，并保留 v1.0.1 的不兼容反例。

需要 `git`、`tar` 和含测试常量所固定两个提交对象的完整 Git 历史；缺少对象会使门禁失败，不得 SKIP。CI 的 `integration` checkout 使用 `fetch-depth: 0`。固定提交仅用于数据合同验证，不是生产安全回退制品；操作限制见 [README 的账本兼容说明](../../README.zh-CN.md#未发布-bundle-账本兼容与回退限制)。这些测试不调用真实模型，也不代表生产部署验收。
