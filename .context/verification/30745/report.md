# Regression for #30745

The fixture gives the original Q4 release a runnable fit and three alternatives a recommended fit. IQ4_XS had no priority before and gets priority 1 now. The existing engine fallback still passes.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `b42403aec77258a479ca42e2e3906c3cb3517353`. For the baseline use `b0012547adc31d40b57f3eb116a766b208d46831` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/ai/localModel/capabilities/llm/__tests__/recommendations.test.ts src/main/ai/localModel/__tests__/LocalModelService.test.ts
```

76 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

The Node type check (`pnpm typecheck:node`) also passed. On the updated branch, the previously failing Gateway preset assertion passed in isolation (1 passed, 99 skipped) with the upstream fix from CherryHQ/cherry-studio#30886.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/services/remoteAccess/__tests__/agent.test.ts -t 'classifies Cherry Gateway support across all Local Agent presets'
```

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](./before.png) | ![Candidate test output](./after.png) |

Uses the bundled catalog and controlled fit inputs. I did not run inference on M5 Ultra hardware.
