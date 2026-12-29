# Regression for #30745

The fixture gives the original Q4 release a runnable fit and three alternatives a recommended fit. IQ4_XS had no priority before and gets priority 1 now. The existing engine fallback still passes.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `c30eeb9ff49ecd499fb49bafd8821e10179a2339`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/ai/localModel/capabilities/llm/__tests__/recommendations.test.ts src/main/ai/localModel/__tests__/LocalModelService.test.ts
```

76 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30745/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30745/after.png) |

Uses the bundled catalog and controlled fit inputs. I did not run inference on M5 Ultra hardware.
