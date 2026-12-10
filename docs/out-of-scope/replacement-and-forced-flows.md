# Replacement sessions and forced compaction

Recorded by agent: gpt-6.1-sol, high, Codex, during adoption from the original PRD boundaries. Historical approval is not inferred.

Replacement sessions would break parent/run identity; forced compaction would discard the agent's choice of a safe atomic stopping point (`tests/subagent-safety.test.mjs#describe`, `extensions/smart-compact.ts#monitorContextUsage`). Replacing native compaction, scraping a handoff file, a separate summarizer pipeline, project/per-agent overrides and a graphical settings UI remain outside this adoption because they add lifecycle or configuration responsibility beyond the existing tool/global-config seam (`extensions/smart-compact.ts#executeSmartCompact`, `src/config.ts#resolveSmartBoundaryConfigPath`). Agent obedience cannot be guaranteed by prompting alone.
