# Cross-CLI Skill Synchronization

Use this reference after any validated change to portable runtime files in `references/cross-cli-portable-manifest.json` or the shared global governance block (`references/shared-global-governance.md`). README, changelog, test, or archived OpenSpec-only changes do not trigger runtime sync.

## Sync Completion Rule

- A portable skill or managed-rule optimization remains **incomplete** until every declared required runtime (`codex`, `pi`) passes synchronization, validation, discovery, parity, and final Review via `scripts/validate_cross_cli_sync.py`.
- `antigravity-cli` (owned independently by `~/.gemini/harness`, zero `CCG` injection) and `grok-cli` (retired from active required targets; local review routes to `agy-readonly-review`) are declared `not-applicable` in `references/cross-cli-portable-manifest.json` with Codex owner, audited `evidence`, `reason`, and `resume_condition`.
- `not-applicable` is valid only for an uninstalled, unsupported, or explicitly excluded non-`codex` target (either declared in the manifest or passed via `--exclude-target` for a scoped plan); failure or staleness is always `BLOCKED`.
- **Forbidden Sensitive Data**: Never sync credentials, **auth**, tokens, sessions, history, logs, caches, model/settings files, hooks, MCP **secrets**, CLI binaries, `.env`, or private keys—all native runtime config outside managed blocks remains **excluded**. Diagnostics report only path and category, never secret values.

## Runtime Surfaces & Canonical Bindings

| Target | Status | Skill Root | Global Rule File (canonical binding) |
|---|---|---|---|
| `codex` | `required` | `${CODEX_HOME:-$HOME/.codex}/skills` | `${CODEX_HOME:-$HOME/.codex}/AGENTS.md` |
| `pi` | `required` | `${PI_CODING_AGENT_DIR:-$HOME/.pi/agent}/skills` | `${PI_CODING_AGENT_DIR:-$HOME/.pi/agent}/APPEND_SYSTEM.md` |
| `antigravity-cli` | `not-applicable` | Owned by `~/.gemini/harness` | `$HOME/.gemini/GEMINI.md` (zero `CCG`) |
| `grok-cli` | `not-applicable` | Retired / archived | `${GROK_HOME:-$HOME/.grok}/AGENTS.md` (archived) |

## Scope-Bound Plan Mode (Schema v2)

`plan` defaults to schema v1 (full manifest + managed rule, automatically honoring manifest `not-applicable` targets). Passing one or more selectors switches to schema v2 (valid for `managed_rules.version` in `{6, 7, 8, 9}`):

```text
--select-file <skill-name>:<portable-relative-path>   # repeatable
--select-managed-rule
--exclude-target <pi|antigravity-cli|grok-cli>        # optional override for active required target; requires --exclude-reason/--exclude-evidence/--exclude-resume
```

Unselected manifest files and unselected managed rules become `assertions` (verified pre-apply without mutation). Only bytes inside the single versioned managed-rule marker block may change; native CLI rules outside it stay byte-identical.

## On-Demand Schema-4/5/6 External Handoff Details

- New governed external Handoffs use **schema 6** to bind Review purpose, product, contract-local instance, role, capability profile, independence requirement, and result authority (`codex-brief-antigravity-review` serves as optional companion for external batches).
- Active schema-4 or schema-5 contracts must drain under their frozen validators (`scripts/legacy_handoff_validator.py`) before deployment; completed historical contracts remain immutable history and never authorize schema-6 transitions.

## Safe Sync & Checklist Sequence

1. **Pre-Sync Gate**: Source repo passes `quick_validate.py`, dual-parser `scripts/validate_core_gates.py`, `scripts/validate_distribution.py`, tests, and Implementation Review `PASS`; audit sources for forbidden secrets/private paths.
2. **Plan & Review**: Generate path/hash-only plan (`scripts/validate_cross_cli_sync.py plan ...`) and inspect plan digest + target pre-states.
3. **Transactional Apply (One Target at a Time)**: Apply each required target (`codex`, `pi`) with mode `0600` backup & durable receipt stored outside every skill discovery root; failure restores that target's verified preimage and stops before later targets.
4. **Post-Sync Verification & Discovery**: Run `scripts/validate_cross_cli_sync.py verify-all`, `quick_validate.py`, and each synced target's `scripts/validate_core_gates.py <target_root>`. Quarantine approved stale files outside discovery roots before `plan`/`apply`.
5. **Final Review & Cleanup**: Complete independent Final Review (`CCG-007`), then clean temporary backups once rollback is no longer needed.
