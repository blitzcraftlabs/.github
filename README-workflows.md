# Reusable workflows

## `full-check.yml`: Fast-first "Full check"

Local development runs only scoped checks. This workflow is the one full verification, run on
PRs to `staging` and `main` (and in the merge queue). Steps: install, Atlas doctor (if the repo
is Atlas-based), then lint, typecheck, unit tests and build (each only if the script exists),
then Playwright E2E (if there is a `playwright.config.*` at the root).

```yaml
# .github/workflows/ci.yml in a blitzcraftlabs repo
name: CI
on:
  pull_request:
    branches: [staging, main]
  merge_group:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  full-check:
    uses: blitzcraftlabs/.github/.github/workflows/full-check.yml@main
    # with:
    #   run-e2e: false
    #   pre-command: pnpm --filter @blitzcraftlabs/atlas build
```

Inputs: `node-version` (default `22`), `run-e2e` (default `true`), `pre-command` (default empty).
The required status check is named **`Full check`**.
