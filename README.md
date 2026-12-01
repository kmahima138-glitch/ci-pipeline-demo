# CI Pipeline Demo

A sample Python repository demonstrating an enforced GitHub Actions CI gate:
1. **Owner Permission Check** — Only Mahima (`kmahima138-glitch`) can submit/merge changes.
2. **Build** — Compiles all Python source and test files.
3. **Unit Tests** — Runs the `unittest` suite.
4. **Lint Check** — Enforces formatting and lint rules with `ruff`.
5. **Merge Gate** — Blocks PR merge unless all checks pass.
