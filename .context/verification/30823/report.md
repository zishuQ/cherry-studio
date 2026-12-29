# Regression for #30823

The saved tag produced no update before. The hook now submits one patch containing both the existing tool capability and image recognition. The already capable tag needs no patch.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `cdc7e3dd6c2ba322256930d492d53cb774a1d733`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/renderer/pages/settings/ProviderSettings/ModelList/__tests__/useProviderModelPullReconcile.test.ts src/main/ai/provider/__tests__/listModels.test.ts src/renderer/pages/settings/ProviderSettings/utils/__tests__/modelSync.test.ts
```

202 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30823/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30823/after.png) |

The hook test exercises the mutation boundary with mocked discovery. Provider listing and DTO tests also ran. No live Ollama or image upload was used.
