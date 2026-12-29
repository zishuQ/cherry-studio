# Regression for #30821

Four cases failed on the baseline. Tag-like code now survives in unclosed backtick and tilde fences, including inside a blockquote. The CRLF case checks that HTML stripping resumes outside the quote.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `6825c5654d245487198c45863f7362f0484158c7`. For the baseline use `b0012547adc31d40b57f3eb116a766b208d46831` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/utils/__tests__/searchSnippet.test.ts src/main/data/services/utils/__tests__/ftsSearch.test.ts
```

46 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

The Node type check (`pnpm typecheck:node`) also passed. On the updated branch, the previously failing Gateway preset assertion passed in isolation (1 passed, 99 skipped) with the upstream fix from CherryHQ/cherry-studio#30886.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/services/remoteAccess/__tests__/agent.test.ts -t 'classifies Cherry Gateway support across all Local Agent presets'
```

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](./before.png) | ![Candidate test output](./after.png) |

The tests exercise snippet generation and mocked search queries, without a live search database or desktop session.
