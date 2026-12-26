# Repository-managed runtime state

Decider: Daniel.

Runtime logins, keys, configuration and generated output belong to the user. Repository-managed Phase linkage and product-storage migration do not apply to that user-owned state: this in-process extension uses user-owned configuration rather than owning a hosted application's credentials or storage (`src/config.ts#resolveSmartBoundaryConfigPath`).

The checked-in developer/CI tooling requires no Daniel-owned secrets. Publishing uses npm OIDC trusted publishing without a stored npm token (`.github/workflows/publish.yml#publish`, `.github/workflows/publish.yml#permissions`), so it needs no Phase linkage.

For isolated development, follow [development](../agents/development.md#development).
