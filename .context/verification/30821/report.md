# Regression for #30821

Four assertions lost the literal on the baseline. Quoted code and both types of open fence retain it now, and the following HTML is still stripped.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `0881ea16ef1615f0450fa65d9775ab078422ee9b`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/main/utils/__tests__/searchSnippet.test.ts
```

35 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30821/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30821/after.png) |

The tests exercise snippet generation, without a live search database or desktop session.
