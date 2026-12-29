# Regression for #30767

With the first IPC request held open, two clicks made two calls on the baseline and one after the fix. Rejecting that call permits a fresh retry.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `8de84d2e28efef31e0d9fcdc4f0e8016f3237cdc`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/renderer/pages/home/hooks/__tests__/useChatWriteActions.test.tsx
```

67 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30767/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30767/after.png) |

Hook tests use a controlled IPC promise. No live provider or interactive desktop session was used.
