# Trust log

## 2026-12-10 · Kitchen contract v5 migration

- Case: bring pi-smart-compact to kitchen contract v5 (agent docs, verification toolbox, trust log); no deployment.
- Proposal: the agent's migration gap list and the verification toolbox listed in the PR.
- Decision: Daniel, "Alle aktiven jetzt" (migrate all active repos now), "Pauschal, Abweichungen im PR" (accept each proposed toolbox, objections in the PR) and "Du, nach CI + Review" (the orchestrating agent merges after green CI and a clean cross-family review); T3 thread of 2026-12-10.
- Scope: this migration PR; merged by the orchestrating agent after green CI on the head, a clean cross-family review with nothing weakened, and the deploy check afterwards.
- Rule: none.
- Link: https://github.com/dasomji/pi-smart-compact/pull/5

## 2026-12-10 · User-owned runtime configuration and output (decisions 10+11)

- Case: whether S1 and D2 require Phase linkage or relocating users' runtime configuration and output for this package.
- Proposal: agent; apply decisions 10+11 to this Pi package and retain user-owned runtime setup and storage.
- Decision: Daniel, "Nutzer-Sache, n.a."; decisions 10+11 in the T3 thread of the KITCHEN-77 redesign, 2026-12-10.
- Scope: this migration PR; users' runtime logins, keys, configuration and output. Phase applies only to Daniel's developer/CI secrets, if any.
- Rule: none.
- Link: https://github.com/dasomji/pi-smart-compact/pull/5

## 2026-12-14 · Merge #6 (weekly dependency update) under R1

- Case: weekly dependency PR #6 changes only version entries in `package.json` and the matching `package-lock.json` entries: devDependencies only: eslint 10.16.0 → 10.17.0, prettier 3.10.2 → 3.10.3, typebox ^1.4.9, typescript ^5.9.3, vitest 3.2.6 → 3.2.7 (patch/minor). Git installs from main run with dev dependencies omitted, so there is no runtime effect. Cross-family consequence check (Claude Opus): agree.
- Proposal: audit run 2026-12-14; merge once CI is green on the exact head carrying this entry.
- Decision: rule R1 (dependency PRs, level 3) in the installed register, kitchen release 9d0f05a2ae.
- Scope: this PR only; squash merge after green CI on the head; an exact revert is covered on failure.
- Rule: R1.
- Link: https://github.com/dasomji/pi-smart-compact/pull/6

## 2026-12-21 · Merge #7 (weekly dependency update) under R1

- Case: weekly dependency PR #7 changes only dev dependencies in `package.json` and `package-lock.json`: `@typescript-eslint/parser` 8.75.0 → 8.76.0 and `typebox` 1.4.9 → 1.4.10 (a peer for users, who keep their host's copy). Undone by an exact revert; nothing deploys on merge.
- Proposal: audit run 2026-12-21; cross-family consequence check (Claude Opus): agree, covered.
- Decision: rule R1 (dependency PRs, level 3) in the installed register, kitchen release 9d0f05a2ae.
- Scope: this PR only; squash merge after green CI on the exact head carrying this entry; an exact revert is covered on failure.
- Rule: R1.
- Link: https://github.com/dasomji/pi-smart-compact/pull/7
