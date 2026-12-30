# Design: Four Hard Anchors — `retire-grok-and-streamline-ccg`

> 草案状态：`proposal-only`。未获 `已批准 retire-grok-and-streamline-ccg` 前禁止编辑以下任何实现文件。

## 1. Allowed & Forbidden File Scope

- **Allowed（获批后可编辑）**：
  - `SKILL.md`（仅 `SKILL.md:29-30` 路由表与 `SKILL.md:46` `required runtime` 文案）
  - `references/cross-cli-portable-manifest.json`
  - `references/cross-cli-sync.md`
  - `references/shared-global-governance.md`（升级为精简常驻最小集 + `CCG v9` 标记）
  - `docs/iteration/BACKLOG.md`（记录 Major Self-Evolution 强制 `Multi-Model Joint Forward Evaluation Gate`：`sim-multi-model-eval` 双 YAML，`references/self-evolution-rule.md:53,68-73`）
  - `skills/openspec-change-gate/SKILL.md` 与 `distribution/codex-plugin/skills/openspec-change-gate/**`（重新生成受管分发副本）
  - `scripts/validate_core_gates.py`（仅 `CCG` 校验入口与预算/枚举联动）
  - `scripts/validate_cross_cli_sync.py`（`version in (6, 7, 8, 9)` 语义校验 + 默认尊重 manifest `not-applicable` 声明）
  - `tests/test_workflow_rules.py` 与受影响的同步/分发测试
  - `~/.codex/scripts/sync_user_global.py`、`~/.codex/scripts/test_sync_user_global.py`
  - 获批执行事务同步时的运行时受管块：`~/.codex/AGENTS.md`、`~/.codex-account-a/AGENTS.md`（普通文件）、`~/.pi/agent/APPEND_SYSTEM.md`（同步核对 `~/.codex-account-{b,sky,skyNew,wb}/AGENTS.md` 软链指向主源）
- **Forbidden（硬性非目标）**：
  - 严禁修改 `~/.gemini/GEMINI.md` 或让 `sync_user_global.py` / `validate_cross_cli_sync.py` 覆盖 AGY 目录（AGY 始终为 `not-applicable`，由 `~/.gemini/harness/scripts/check_harness.py` 独立守卫）。
  - 严禁删减或弱化 `NON_RETIRABLE_INVARIANTS`、`CCG-001` 跨 CLI 归属边界、Git/生产红线或 `scripts/legacy_handoff_validator.py`（保持历史 schema-4/5/6 只读兼容）。
  - 严禁以纯指针一行字替换常驻 `CCG` 授权/独立审查/完成红线。
  - 严禁改动 `ai_app` 等任何业务仓库。

## 2. Target Interfaces & Code Facts (`path:line` Anchors)

| 锚点 | 当前行为 | 拟变更为 |
| --- | --- | --- |
| `references/cross-cli-portable-manifest.json:58-61` | `targets` 固定四端全部 `selection: "required"`（含 `grok-cli` 与 `antigravity-cli`） | `codex`、`pi` 为 `required`；`antigravity-cli` 与 `grok-cli` 统一声明 `selection: "not-applicable"`, `result: "not-applicable"`, `reason` 含 `"excluded"`（满足 `scripts/validate_cross_cli_sync.py:586-591`） |
| `references/cross-cli-portable-manifest.json:36-48` | `codex-brief-antigravity-review` 绑定全部四端 `required` | 标为外部移交批次可选 companion（不再绑定 `antigravity-cli` / `grok-cli`） |
| `SKILL.md:29-30,46` | 第 29 行为 `CCG v8 parity`、第 30 行为 `codex-brief-antigravity-review` 路由；第 46 行写死 4 个 required runtime | 第 29-30 行更新为 `CCG v9` 与 `agy-readonly-review` 本地主路由（`codex-brief-antigravity-review` 仅外部批次可选）；第 46 行与 manifest 对齐 |
| `scripts/validate_cross_cli_sync.py:28-35,586-591` | `TARGET_ORDER` 固定四端且 `version=8` 上限；`not-applicable` 强校验 `result` 与 `reason` 关键字 | 保留四端 `TARGET_ORDER` 以维持历史回放兼容；支持 `version in (6, 7, 8, 9)` 并 fail-closed 拒绝 `version >= 10`；`plan` 默认直接尊重 manifest 已声明的 `not-applicable` 目标（不再要求重复手工传 `--exclude-target` 矛盾标志） |
| `scripts/validate_cross_cli_sync.py:6808-6823` | `plan` CLI 固定四端参数与排除项 | 保持兼容旧参数；仅对临时排除的 `required` 目标才需 `--exclude-target` + reason/evidence/resume |
| `scripts/validate_core_gates.py:726-775` | `validate_invariant_anchors` + `validate_ccg_v8_governance` 强校验 `version=8` 与 16 条全文 | 升级支持 `version=9` 精简常驻最小集校验（保留全部 16 条核心不变量语义 ID 与关键红线词元，允许操作详则下沉 `references/cross-cli-sync.md`） |
| `~/.codex/scripts/sync_user_global.py` | 校验 `codex_a` / `grok` 的 `CCG v8` SHA-256 与主 `~/.codex/AGENTS.md` 一致 | 同步 `CCG_BEGIN/END` 为 `version=9` 并联动更新 `codex_a`（保持普通文件）与核对 `codex-account-{b,sky,skyNew,wb}/AGENTS.md` 软链；明确 `grok` 归档/退出同步目标 |

### 失效反例预演（Failure-Path Pre-Mortem）

1. **只改 `manifest` 不改 `sync_user_global.py` 导致互锁崩溃**：`~/.codex/scripts/sync_user_global.py:133-168,176-234` 硬校验 `codex_a`、`grok`、`pi_append` 的 `CCG` 块 SHA-256 与主 `codex/AGENTS.md` 完全一致；若分步漏改任意一处，会立刻导致 `sync_user_global.py --check` 报 `CCG SHA-256 mismatch`。
2. **用 `validate_cross_cli_sync.py` 误覆盖 AGY `GEMINI.md`**：若未在 manifest 正确固化 `antigravity-cli` 的 `not-applicable` 声明（`result: "not-applicable"`, `reason` 含 `"excluded"`）并验证 `plan` 尊重该声明，事务计划可能把 `CCG` 写回 `~/.gemini/GEMINI.md`，直接击穿 `~/.gemini/harness/scripts/check_harness.py:66-71,82-90,112-139,317-354` 的 3,500 B 预算与零 CCG 隔离门禁。
3. **误删历史 `external-grok-control-plane` 兼容逻辑**：历史已完成/审计中的 schema-6 归档合同若曾绑定 `grok-cli` rebind pin，直接删除校验分支会破坏历史回放；因此只将 `grok-cli` 移出当前 `required` 默认同步目标，保留只读历史校验路径。

## 3. Cohesive Execution Batch & Rollback Plan

- **默认拆分策略**：获批后按 `Single Cohesive Batch`（仓库真源 + 校验器 + 测试 + 同步计划）推进；实施前创建独立备份（置于全部 Skill 发现目录之外）。
- **精确执行顺序**：
  1. 修改仓库真源、`manifest`、`CCG v9`、校验器、测试与 `sync_user_global.py`，重新生成 `skills/openspec-change-gate/SKILL.md` 与 `distribution/codex-plugin/skills/openspec-change-gate/**`；
  2. 在 `docs/iteration/BACKLOG.md` 完成 Major Self-Evolution 强制的 **`Multi-Model Joint Forward Evaluation Gate`（`sim-multi-model-eval` 双 YAML，`references/self-evolution-rule.md:53,68-73`）**，跑全量仓库校验并获取 `Implementation Review PASS`；
  3. 敏感内容审计，按获批范围隔离 stale 文件；
  4. 调用 `validate_cross_cli_sync.py plan` 生成仅覆盖活跃 required 目标（`codex`、`pi`）的事务计划（`antigravity-cli` 与 `grok-cli` 由 manifest `not-applicable` 契约排除）；
  5. `verify-prestate --plan "$PLAN" --target all` → 逐目标事务应用、验证、发现与收据核对（单目标失败立即恢复当前目标并停止后续目标）；
  6. `verify-all --plan "$PLAN" --transaction-root "$TX_ROOT"`，复跑 `sync_user_global.py --check` 与 `check_harness.py`；
  7. 独立 `Final Review PASS` 后方可归档。
- **回滚路径**：仓库改动通过备份或授权回退；运行时事务依赖 `validate_cross_cli_sync.py` 的单目标 pre-state 备份自动恢复。

## 4. Exact Verification Commands

```bash
cd /Users/elvis/file/develop/opensource/openspec-change-gate
"${PYTHON_BIN:-/opt/anaconda3/bin/python3}" "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" .
"${PYTHON_BIN:-/opt/anaconda3/bin/python3}" scripts/validate_core_gates.py .
PYTHONDONTWRITEBYTECODE=1 python3 scripts/validate_core_gates.py .
PYTHONDONTWRITEBYTECODE=1 python3 scripts/validate_distribution.py .
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v
openspec validate retire-grok-and-streamline-ccg --strict
PYTHONDONTWRITEBYTECODE=1 python3 "$HOME/.codex/scripts/sync_user_global.py" --check
PYTHONDONTWRITEBYTECODE=1 python3 "$HOME/.gemini/harness/scripts/check_harness.py"
```
