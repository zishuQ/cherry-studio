# Regression for #30744

For a 64K preset with a 32K CPU plan the rendered badge read 64K before and 32K after. The uninstall case still switches to the available 64K release.

### Reproduce

Linux x64, Node 26.15.1, pnpm 12.6.0. Use the repository dependencies and built workspace packages. Run the command below on `c37bcea21bf2814686361c86b0380e7da82910d3`. For the baseline use `001c222ca8641a2378b2b0781a46baaeeed6d40e` with just the test changes from this PR, then repeat the command.

```sh
pnpm exec vitest run --maxWorkers=3 --reporter=verbose src/renderer/pages/settings/DependenciesSettings/__tests__/LocalModelsSection.test.tsx
```

66 tests passed on the candidate. Oxlint with warnings denied and Oxfmt checks passed on the changed source and test files.

### Vitest output excerpts

| Before | After |
| --- | --- |
| ![Baseline test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30744/before.png) | ![Candidate test output](https://raw.githubusercontent.com/zishuQ/cherry-studio/47c9891fb407dd134b1aa3b111e9a7feed296400/.context/verification/30744/after.png) |

The component test renders the model card with a mocked catalog response. No physical M5 Ultra was used.
