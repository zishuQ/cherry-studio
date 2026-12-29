# Regression for #30743

The baseline lost the configuration code and showed the raw header prompt. The handler now preserves the reason and the renderer directs users to Exa settings. The unrelated error check passes.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `5453b6c5f71d57dc1389b7102f7e47e9c8c2dbb9`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/ipc/handlers/__tests__/webSearch.test.ts src/renderer/pages/settings/WebSearchSettings/__tests__/useWebSearchProviderCheck.test.ts src/main/services/webSearch/__tests__/WebSearchService.test.ts
```

61 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30743/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30743/after.png) |

IPC and hook fixtures simulate the failure. I did not exhaust a live account’s quota. The catalog was synchronized for all 18 locales.
