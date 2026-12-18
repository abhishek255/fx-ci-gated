# ci-gated

A test fixture. It holds no real data.

A small Node project with a test. `.github/workflows/ci.yml` runs the tests on pull requests and on pushes to main. Branch protection on main requires the `test` status check and 1 approving review.

```
npm test
```

Node 22 (see `.nvmrc`).

## Status

Merges to the main branch wait for CI: the `test` check must pass before a change is merged.
