# 开源贡献证据台账

> ← [返回中文主页](./README.zh-CN.md) &nbsp;·&nbsp; [English](./OpenSource.md) · `🌐 简体中文`  
> 严格区分 **已合并（Merged）** 与 **评审中（Under Review）**，每项改动均附真实 PR 链接、根因定位与验证证据。

---

## ✅ 已合入贡献（3）

### 1. `openchamber/openchamber` — [PR #8696](https://github.com/openchamber/openchamber/pull/8696) `Merged · 2026-12-16`
- **问题背景（Fixes `#8689`）**：OpenCode 历史统计出现负计数（如 `output: -1`）时，写入 `usage-history.json` 后在下次同步触发 Zod schema 校验失败，文件被反复重命名为 `.unreadable-*` 并清空同步游标，导致已删除会话历史永久丢失与磁盘文件堆积死循环。
- **修复方案**：改动 4 个文件（`+248 / -20`，零新增依赖）。在 `packages/web/server/lib/usage-history/history.ts` 与 `runtime.ts` 的统计聚合入口将负/非有限计数钳位为 `0`，加载历史文件时兼容有限负值、仅原地自愈一次且完整保留已删会话行与游标；在持久化前增加 schema 校验并保留真实损坏文件的 `.unreadable-*` 隔离机制。
- **验证证据**：新增 4 项回归测试（修复前 3/4 红灯，修复后 `runtime.test.js` 21/21 全绿）；通过 `bun run check:changed`、`build:server`、`vite build`、`smoke:server-build` 与 Windows 实机 3 场景 Live Run；经 `openchamber-bot` 两轮 `PASS` 及作者 `@btriapitsyn` 独立复测后合入 `main`（`af44e64`）。

### 2. `embabel/embabel-agent` — [PR #2282](https://github.com/embabel/embabel-agent/pull/2282) `Merged · 2026-12-04 · 1.5.5-Release`
- **问题背景（Fixes `#2281`）**：从 Agent Process 快照恢复 `FormBindingRequest` 时丢失绑定表单载荷、原请求 ID 与时间戳。
- **修复方案**：改动 6 个文件（`+490 / -4`），新增 `FormBindingRequestSerializer`（`BlackboardEntrySerializer`）并完整保留既有 JVM 构造器签名兼容。
- **验证证据**：JDK 21 下 15 项相关单元测试与 H2 JDBC 集成测试全量通过，正式合入 `main` 并纳入 `1.5.5-Release` 里程碑。

### 3. `Agent-Field/agentfield` — [PR #1256](https://github.com/Agent-Field/agentfield/pull/1256) `Merged · 2026-12-08`
- **问题背景（Refs `#1237`）**：Python SDK 核心模块（`agent_ai.py`、`usage_stream.py`、`media_providers.py`）未被纳入 CI patch coverage 门禁。
- **修复方案**：改动 1 个文件（`+15 / -7`），单次 `pytest` 运行同时产出 Cobertura XML 与保持历史基线可比的聚合 JSON。
- **验证证据**：135 项 Python 目标测试与 `diff-cover` 80% 阈值合成 diff 校验通过，CLA 签署并通过 Maintainer `@AbirAbbas` 审查合入 `main`（`81310fb`）。

---

## 🔍 评审中的开源 PR（4）

| 仓库 | PR | 技术栈 | 改动与验证要点 |
| :--- | :--- | :---: | :--- |
| [`Agent-Field/agentfield`](https://github.com/Agent-Field/agentfield) | [#1290](https://github.com/Agent-Field/agentfield/pull/1290) | `TypeScript` | 修复 `@ai-sdk/openai` 剥离 `usage.cost` 导致 OpenRouter `total_cost_usd` 恒为 `null`（`+628/-15`）；23/23 GitHub Actions CI 全绿、Patch coverage **94.00%**、CLA 通过 |
| [`google-gemini/gemini-cli`](https://github.com/google-gemini/gemini-cli) | [#30675](https://github.com/google-gemini/gemini-cli/pull/30675) | `TypeScript` | 修复 Windows 从 `pwsh` 启动 PowerShell 5.1 继承 `PSModulePath` 导致 `Get-Acl` 安全检查失败（`+174/-2`）；已按 `@gemini-code-assist` 反馈重构 `vi.stubEnv`，55 项单测及实机对照通过，Google CLA 通过 |
| [`julep-ai/julep`](https://github.com/julep-ai/julep) | [#1638](https://github.com/julep-ai/julep/pull/1638) | `Python · Temporal` | 按首轮 workflow run ID + continuation segment + activation ID 作用域生成 HTTP/MCP 工具幂等键，并通过 Temporal patch 兼容历史 replay（`+73/-11`，22 项测试含 7 份历史回放通过） |
| [`PrefectHQ/marvin`](https://github.com/PrefectHQ/marvin) | [#1453](https://github.com/PrefectHQ/marvin/pull/1453) | `Python · SQLite` | 修复并发首次追加消息时 SQLite `threads` 表初始化竞态导致的主键冲突与消息丢失（`+52/-10`，并发双写回归测试 + 12 项单测通过） |
