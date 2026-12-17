# Open Source Contributions

> ← [Back to Profile](https://github.com/k65010825-ship-it) &nbsp;·&nbsp; `🌐 English` · [简体中文](./OpenSource.zh-CN.md)  
> Strictly distinguishes **Merged** PRs from **Active Under-Review** PRs, backed by root causes, diff metrics, and verification evidence.

---

## ✅ Merged Pull Requests (3)

### 1. `openchamber/openchamber` — [PR #8696](https://github.com/openchamber/openchamber/pull/8696) `Merged · 2026-12-16`
- **Problem (Fixes `#8689`)**: When OpenCode historical usage contained negative counts (e.g., `output: -1`), persisting `usage-history.json` caused Zod schema validation failures on the next sync, repeatedly quarantining the file as `.unreadable-*`, resetting the sync cursor, and permanently losing deleted-session history.
- **Fix**: 4 files (`+248 / -20`, zero new dependencies). Clamped negative/non-finite counts to `0` at aggregation boundaries in `packages/web/server/lib/usage-history/history.ts` and `runtime.ts`; added one-time in-place self-healing on load while preserving deleted-session rows and sync cursors, pre-write schema validation, and `.unreadable-*` quarantine for genuinely corrupted files.
- **Verification**: Added 4 regression tests (3/4 failed pre-fix; `runtime.test.js` 21/21 passing post-fix); passed `bun run check:changed`, `build:server`, `vite build`, `smoke:server-build`, and a 3-scenario Windows live run; passed two rounds of `openchamber-bot` review and author `@btriapitsyn`'s independent restart verification before merge (`af44e64`).

### 2. `embabel/embabel-agent` — [PR #2282](https://github.com/embabel/embabel-agent/pull/2282) `Merged · 2026-12-04 · 1.5.5-Release`
- **Problem (Fixes `#2281`)**: Restoring `FormBindingRequest` from Agent Process snapshots dropped the bound form payload, original request ID, and timestamp.
- **Fix**: 6 files (`+490 / -4`). Implemented `FormBindingRequestSerializer` (`BlackboardEntrySerializer`) while preserving existing JVM constructor signatures.
- **Verification**: 15 targeted unit tests and H2 JDBC integration tests passing under JDK 21; merged into `main` for the `1.5.5-Release` milestone.

### 3. `Agent-Field/agentfield` — [PR #1256](https://github.com/Agent-Field/agentfield/pull/1256) `Merged · 2026-12-08`
- **Problem (Refs `#1237`)**: Core Python SDK modules (`agent_ai.py`, `usage_stream.py`, `media_providers.py`) were excluded from the CI patch-coverage gate.
- **Fix**: 1 file (`+15 / -7`). Emitted both Cobertura XML and baseline-comparable aggregated JSON from a single `pytest` run.
- **Verification**: 135 targeted Python tests and synthetic `diff-cover` 80% threshold checks passed; CLA signed and merged by `@AbirAbbas` (`81310fb`).

---

## 🔍 Active Pull Requests Under Review (4)

| Repository | PR | Stack | Scope &amp; Verification Highlights |
| :--- | :--- | :---: | :--- |
| [`Agent-Field/agentfield`](https://github.com/Agent-Field/agentfield) | [#1290](https://github.com/Agent-Field/agentfield/pull/1290) | `TypeScript` | Restores OpenRouter `total_cost_usd` via raw-body fallback when `@ai-sdk/openai` strips `usage.cost` (`+628/-15`); 23/23 CI checks green, **94.00%** patch coverage, CLA signed |
| [`google-gemini/gemini-cli`](https://github.com/google-gemini/gemini-cli) | [#30675](https://github.com/google-gemini/gemini-cli/pull/30675) | `TypeScript` | Strips inherited `PSModulePath` when launching PowerShell 5.1 from `pwsh` on Windows to fix `Get-Acl` failures (`+174/-2`); refactored tests to `vi.stubEnv`, 55 unit tests + live Windows verification passing, Google CLA signed |
| [`julep-ai/julep`](https://github.com/julep-ai/julep) | [#1638](https://github.com/julep-ai/julep/pull/1638) | `Python · Temporal` | Scopes HTTP/MCP tool idempotency keys by initial workflow run ID + continuation segment + activation ID with Temporal patch replay compatibility (`+73/-11`, 22 tests incl. 7 replay tests passing) |
| [`PrefectHQ/marvin`](https://github.com/PrefectHQ/marvin) | [#1453](https://github.com/PrefectHQ/marvin/pull/1453) | `Python · SQLite` | Fixes concurrent first-write primary-key collision during SQLite `threads` table initialization (`+52/-10`, concurrent write regression + 12 unit tests passing) |
