# 0001 · Cooperative same-session compaction

Extracted during adoption by agent: gpt-6.1-sol, high, Codex, from the original PRD and completed implementation plan. Historical author/approval is not inferred.

Steer the active agent rather than forcing a context cutoff so it can finish an atomic task and author a useful handoff (`extensions/smart-compact.ts#monitorContextUsage`, `src/prompts.ts#buildEscalationPrompt`). This depends on agent compliance; native compaction remains the independent fallback.

Preserve session identity rather than creating replacements so a parent can keep tracking a child run (`tests/subagent-safety.test.mjs#describe`). Pass the handoff explicitly through the tool instead of scraping a temporary file (`extensions/smart-compact.ts#executeSmartCompact`). Override a summary only for pending smart compaction, then clear it and continue once (`extensions/smart-compact.ts#prepareSmartCompactionSummary`, `extensions/smart-compact.ts#continueAfterSmartCompaction`). The cost is coordination with the host's compaction event lifecycle; mocks do not prove every live-host ordering.

Use a global configuration path to keep the boundary consistent across agents (`src/config.ts#resolveSmartBoundaryConfigPath`). Keep freeform handoffs with a soft template rather than a rigid schema: flexibility avoids making the tool cumbersome (`src/prompts.ts#SMART_COMPACT_HANDOFF_TEMPLATE`). The template and unavailable-tool fallback incorporate the useful conclusions of the retired historical usage analysis; raw session evidence is not durable product documentation.

The historical 2026-06-21 usage analysis observed handoffs around 100k–115k tokens, no escalation-band usage, and no strong evidence that the 100k warning came too early. Keep the 100k default to leave room to finish a small unit and hand off safely (`src/constants.ts#DEFAULT_SMART_BOUNDARY_TOKENS`). This is dated observational rationale, not a new benchmark or guarantee; the original analysis is retained in [git history](https://github.com/dasomji/pi-smart-compact/blob/f075dfac52fcacba2f89351e7c0af917c02bd35d/docs/2026-06-21-smart-compact-usage-analysis.md).
