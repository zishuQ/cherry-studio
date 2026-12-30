# Ollama sync regression checks for #30823

Tested `5e57f01ebb8d31688561d16428b33f3612891cdf` on Linux x64 with Node 26.15.1 and pnpm 12.6.0. The review baseline was `cdc7e3dd6c2ba322256930d492d53cb774a1d733`. The PR merge base was `001c222ca8641a2378b2b0781a46baaeeed6d40e`.

## Replay

With the locked dependencies and workspace packages built, run the focused tests and type checks.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/renderer/pages/settings/ProviderSettings/ModelList/__tests__/useProviderModelPullReconcile.test.ts src/main/ai/provider/__tests__/listModels.test.ts src/renderer/pages/settings/ProviderSettings/utils/__tests__/modelSync.test.ts src/main/data/services/__tests__/ModelService.test.ts src/main/data/api/handlers/__tests__/models.test.ts src/main/ai/runtime/aiSdk/params/__tests__/nativeFileSupport.test.ts src/main/ai/messages/__tests__/attachmentRouting.test.ts src/renderer/pages/settings/ProviderSettings/ModelList/ModelDrawer/__tests__/EditModelDrawer.test.tsx
pnpm typecheck:node
pnpm typecheck:web
```

All 506 tests in 8 files passed. Both type checks passed. Oxlint with warnings denied and Oxfmt passed for all six changed files.

## Scenarios

- The hook receives saved and discovered tags. It forwards the ID of the saved custom tag that gained vision. It excludes the already capable tag, a preset, an unconfirmed tag and an unsaved tag. Closing the drawer before discovery resolves discards the result. With the new hook tests on the prior head, the ID-based reconcile call was missing and loading stayed active after close.
- The database test creates a custom completion-only tag using ModelService and saves a tool capability before reconciliation. Two calls through the reconcile handler leave a single vision capability alongside tools. Reading the model back through ModelService enables native image support in `resolveNativeFileSupport`.
- The test then saves an explicit empty input list and removes vision as the editor does. Another sync and read leave native image support off. Removing the explicit-input guard made this assertion fail. Replacing the stored capabilities with vision alone failed the tool-preservation assertion. Both faults were reverted before the final run.

The database fixture uses production SQLite migrations. The hook uses mocked discovery and a mocked mutation boundary. The main-process test exercises the actual handler, storage and routing predicate with a stubbed registry. A live Ollama server, Electron restart and image upload were not exercised.
