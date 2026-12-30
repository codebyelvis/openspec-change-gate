# Tasks: `retire-grok-and-streamline-ccg`

> 当前状态：**已完成实施、跨端事务同步与独立 Final Review（PASS），已获用户授权执行任务 7 归档**。

- [x] 1. 完成独立异构只读 Proposal Review 并获得用户明确批准（`已批准 retire-grok-and-streamline-ccg`）
- [x] 2. 在全部 Skill 发现目录之外创建可逆备份（不含凭据、Token 或会话历史）
- [x] 3. 更新仓库真源（`SKILL.md`、`references/cross-cli-portable-manifest.json`、`references/cross-cli-sync.md`、`references/shared-global-governance.md` `CCG v9`）、校验器（`validate_core_gates.py`、`validate_cross_cli_sync.py`）、`sync_user_global.py` / `test_sync_user_global.py` 与对应测试，并重新生成 `skills/openspec-change-gate/SKILL.md` 与 `distribution/codex-plugin/skills/openspec-change-gate/**`
- [x] 4. 在 `docs/iteration/BACKLOG.md` 记录 Major Self-Evolution 强制的 `sim-multi-model-eval` 双 YAML（`references/self-evolution-rule.md:53,68-73`），运行双解析器仓库校验（`quick_validate.py`、`validate_core_gates.py`、`validate_distribution.py`、`unittest discover -s tests`）并获取独立只读 `Implementation Review PASS`
- [x] 5. 生成基于 manifest `not-applicable`（`antigravity-cli`、`grok-cli`）的跨端事务计划，对活跃 required 目标（`codex`、`pi`）执行 `verify-prestate --plan "$PLAN" --target all`、逐目标应用与收据核对、以及 `verify-all`
- [x] 6. 同步复核 `~/.codex-account-a/AGENTS.md`（普通文件 + `CCG v9` 哈希一致）、`~/.codex-account-{b,sky,skyNew,wb}/AGENTS.md` 软链指向主源、`sync_user_global.py --check`（`rc=0`）与 `~/.gemini/harness/scripts/check_harness.py`（`PASS`；唯一 expected warning 为 `openspec-change-gate` 待授权提交的脏工作区）
- [x] 7. 获取独立只读 `Final Review PASS` 并经用户授权后执行 `openspec archive retire-grok-and-streamline-ccg` 与 `openspec validate --specs --strict`
