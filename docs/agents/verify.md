# Verification toolbox

Wrappers use `scripts/check.mjs#run`: one result line, full diagnostic output in ignored `.kitchen/logs/` (`.gitignore`). For individual checks, define this helper once in a POSIX-compatible shell (sh, bash or zsh) at the repository root:

```sh
check() (
  name=$1
  shift
  mkdir -p .kitchen/logs || exit
  log=$(mktemp ".kitchen/logs/$name.XXXXXX") || exit
  if "$@" >"$log" 2>&1; then
    printf 'PASS: %s; log: %s\n' "$name" "$log"
  else
    status=$?
    printf 'FAIL: %s (exit %s); log: %s\n' "$name" "$status" "$log"
    exit "$status"
  fi
)
```

The helper saves stdout and stderr, prints one result line, and returns the command's exit status.

| Check                               | Coverage                                                                                                                                                | Runtime / output                    | Use                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------------------------- |
| `npm run check:fast --silent`       | Changed-file Prettier/ESLint, full TypeScript, all retained assertions, all doc references; full-file fallback with no changed set                      | Roughly 5–30 s / one line plus log  | Each commit; full-suite fallback for this small suite |
| `npm run check:full --silent`       | Whole-repository formatting/lint and fast coverage plus package dry run                                                                                 | Roughly 10–60 s / one line plus log | Handoff and Ubuntu CI                                 |
| `check typecheck npm run typecheck` | TypeScript project (`tsconfig.json#compilerOptions`)                                                                                                    | Roughly 2–10 s / one line plus log  | Editing extension code                                |
| `check test npm run test`           | Commands/configuration, escalation, hooks, tool handoffs, same-session continuation, safety and documentation (`tests/documentation.test.mjs#describe`) | Roughly 1–10 s / one line plus log  | Editing protected behavior; both wrappers             |
| `check package npm pack --dry-run`  | Published allowlist (`package.json#files`)                                                                                                              | Roughly 1–5 s / one line plus log   | Release preparation; full wrapper                     |

File selection: `scripts/check.mjs#selected`. Lint rules: `eslint.config.mjs#rules`. References: `scripts/check_refs.py#main`, including README explicitly. CI: `.github/workflows/check.yml#check`; existing publication/CI gates remain intact.

Install with `npm run hooks:install` (`scripts/install-hooks.mjs#marker`). `scripts/kitchen-hook.mjs#snapshot` checks staged bytes in a disposable snapshot, preserves unstaged edits and chains existing hooks. Reconcile partially staged dependency manifests before testing because the installed dependencies belong to the worktree.

## Manual host check and coverage limits

Follow the [manual guide](manual-testing.md#setup) using isolated external configuration. It covers main-agent and explicitly authorised child-agent scenarios, failure/cancellation and later native compaction. Mocks do not prove model obedience, actual child tool exposure or the host lifecycle. Live verification requires an explicitly authorised Pi session.

Limitation: a live Pi host/network journey is manual and is not covered by automated checks. Web/device journeys, database migration, app-login seeding and web-service boot are inapplicable to this in-process extension.

## Runtime ownership

Follow the [runtime ownership decision](../out-of-scope/managed-runtime-state.md#repository-managed-runtime-state) and isolate manual development runs from real user state. Limitation: these checks do not inspect or migrate user credentials or existing output.
