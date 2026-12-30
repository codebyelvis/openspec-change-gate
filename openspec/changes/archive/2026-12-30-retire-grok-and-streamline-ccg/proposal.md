# Proposal: Retire `grok-cli` Required Target and Streamline Resident `CCG`

## Change Metadata

- **Change ID**: `retire-grok-and-streamline-ccg`
- **Track**: Track 3 · Major Self-Evolution (Governance / Cross-CLI Routing / Managed Rules)
- **Author**: elvis
- **Approval Status**: `PENDING — 未获用户明确回复「已批准 retire-grok-and-streamline-ccg」前严禁实施`
- **Validation**: `openspec validate retire-grok-and-streamline-ccg --strict`

## Why

2026 年末多端 Harness Rot 审计与 Codex 独立只读二审证实：

1. `grok-cli` 已无活跃独立审查通路（本机主审查统一走 `/Users/elvis/.gemini/antigravity-cli/bin/agy-readonly-review`），但 `references/cross-cli-portable-manifest.json:58-61` 与 `scripts/validate_cross_cli_sync.py:28-35` 仍将 `grok-cli` 设为 `required` runtime，迫使每次可移植变更维持无意义的四端事务与发现检查。
2. `codex-brief-antigravity-review` 已从 AGY 隔离摘除，但仍在 `SKILL.md:29-30` 与 `manifest:36-48` 中绑定四端 `required` 同步，造成“跨端治理语义与实际主战路径漂移”。
3. `CROSS_CLI_GOVERNANCE`（`CCG v8`，约 5.2 KB）在 `Codex`、`Pi`、`Grok` 每轮常驻注入，其中大量 schema-4/5/6 跨 CLI 外部 Handoff 细节仅在极低频跨端移交时触发；保留极简常驻红线并将操作细节下沉按需加载，可明显降低日常编码上下文噪音而不削弱审批与独立性边界。

## What Changes

1. **目标矩阵收敛**：在 `references/cross-cli-portable-manifest.json` 中将 `antigravity-cli`（AGY，`check_harness.py:66-71,82-90,112-139,317-354` 独立维护）与 `grok-cli` 统一固化为 `selection: "not-applicable"`, `result: "not-applicable"`, `reason` 含 `"excluded"`（对齐 `validate_cross_cli_sync.py:586-591`），活跃 `required` 目标收敛为 `codex` 与 `pi`。
2. **`codex-brief-antigravity-review` 后继路由**：在 `SKILL.md` 路由表与同步清单中将 `codex-brief-antigravity-review` 降为显式外部批次可选 companion（不再绑定 AGY 发现），本地单会话评审统一路由至 `agy-readonly-review`。
3. **`CCG` 常驻最小集与详则按需加载（拟升 `CCG v9`）**：保留所有不可撤销授权、Git/生产红线、独立审查与 `CCG-001` 边界的极简常驻版本（禁止纯指针替换），将 schema-4/5/6 跨 CLI 外部 Handoff 字段与转换细则下沉至 `references/cross-cli-sync.md` 按需加载。
4. **账号 A、分发副本、多模型评估与跨端校验器联动迁移**：同步更新 `~/.codex-account-a/AGENTS.md`（保持普通文件与主源 CCG 哈希一致）、其余 `~/.codex-account-{b,sky,skyNew,wb}/AGENTS.md` 软链核对、`~/.codex/scripts/sync_user_global.py`、`distribution/codex-plugin/skills/openspec-change-gate/**`、`skills/openspec-change-gate/SKILL.md`、`docs/iteration/BACKLOG.md`（Major Self-Evolution 强制 `sim-multi-model-eval` 双 YAML）、`scripts/validate_core_gates.py`、`scripts/validate_cross_cli_sync.py` 与对应单测。

## Impact

- **受影响能力**：`skill-workflow-governance-v2`、`external-grok-control-plane`。
- **风险与非目标**：本提案仅**起草契约**，不修改任何现有实现文件；不削弱 `NON_RETIRABLE_INVARIANTS`、`CCG-001` 跨 CLI 归属、Git/生产授权红线或 `legacy_handoff_validator.py` 对历史 schema-4/5/6 的只读兼容。
- **用户审批检查清单**：
  - [ ] 确认 `grok-cli` 退出 `required` 目标矩阵
  - [ ] 确认 `codex-brief-antigravity-review` 降级为外部批次可选 companion
  - [ ] 确认 `CCG v9` 精简常驻最小集（保留核心红线，仅下沉 schema 细节）
  - [ ] 回复 `已批准 retire-grok-and-streamline-ccg` 后方可进入 Batch 6 实施
