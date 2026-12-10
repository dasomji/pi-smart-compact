# Glossary

- **Smart boundary:** Configured token threshold (`src/config.ts#readSmartBoundaryConfig`).
- **Escalation band:** Discrete warning step above the boundary (`src/escalation.ts#calculateEscalationBand`).
- **Pending handoff:** Agent-authored summary held for a matching smart-compaction flow (`src/smart-compact-state.ts#beginPendingSmartCompaction`).
- **Same-session compaction:** Handoff-based continuation without replacing run identity (`tests/subagent-safety.test.mjs#describe`).
- **Continuation:** Follow-up sent after matching successful compaction (`extensions/smart-compact.ts#continueAfterSmartCompaction`).
