# Development

Use the Node release selected by `.github/workflows/check.yml#check` and Python 3 for `scripts/check_refs.py#main`.

```sh
npm ci
npm run hooks:install
npm run check:fast
```

In a disposable Pi profile, load this checkout explicitly rather than an installed copy. Use `pi -e .` and inspect the manifest (`package.json#pi`); the entry point is `extensions/smart-compact.ts#smartCompactExtension`. No database or application-login seeding applies to this in-process extension. Keep runtime stores outside the checkout and local evidence under ignored `.kitchen/` (`.gitignore`).

See the [runtime ownership decision](../out-of-scope/managed-runtime-state.md#repository-managed-runtime-state) before handling user state.

Configuration names are `PI_SMART_COMPACT_CONFIG_PATH` and `XDG_CONFIG_HOME` (`src/config.ts#resolveSmartBoundaryConfigPath`). Use a disposable external config file in manual runs and restore the original environment; do not reset a user's global preference.
