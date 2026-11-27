# Flake Scan — measure a test's real failure rate

Stop guessing whether a test is "flaky". **Flake Scan runs one suspect test N times on a real CI runner and reports its measured failure rate** in the job summary — a number, not an opinion.

Retries hide flakes. Dashboards average them away. The first step of every serious flake fix is a reproduction rate you can defend: "this test failed 7 of 50 runs (14%) on CI hardware, here is the table."

## Usage

Add a workflow like this to the repo that owns the flaky test:

```yaml
name: Flake Scan
on:
  workflow_dispatch:
  schedule:
    - cron: "0 6 * * 1" # weekly, so a creeping flake rate shows up early

permissions:
  contents: read

jobs:
  flake-scan:
    runs-on: ubuntu-latest
    timeout-minutes: 120
    steps:
      - uses: actions/checkout@v4

      # Your project's setup: install dependencies, build, etc.
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci

      - uses: codeopscontact/flake-scan-action@v1
        with:
          command: "npx jest path/to/flaky.test.ts -t 'checkout totals'"
          iterations: "50"
```

Python works the same way:

```yaml
      - uses: codeopscontact/flake-scan-action@v1
        with:
          command: "pytest tests/test_flaky.py::test_checkout -x -q"
          iterations: "30"
```

## Inputs

| Input | Required | Default | What it does |
| --- | --- | --- | --- |
| `command` | yes | — | The test command to repeat. A single test is best. |
| `iterations` | no | `20` | How many times to run it. More runs = a tighter rate estimate. |
| `working-directory` | no | `.` | Directory to run the command in. |

## Outputs

| Output | What it is |
| --- | --- |
| `failure-rate` | Measured failure rate in percent (0–100). |
| `failures` | Number of failed iterations. |

The full per-run table and a short interpretation land in the workflow's job summary.

## What to do with the number

- **0 failures in N runs** — the rate is below 1/N under these conditions. Widen iterations or reproduce under load before closing the issue.
- **Low rate (≤10%)** — usually yields to controlled reproduction: seed control, test isolation, parallel-load control. Not retries.
- **High rate (>10%)** — reproduction is cheap. Bisect recent changes and hunt shared state first.

The full method — measuring, classifying a flake into one of five root-cause classes, fixing per class, and the quarantine policy that keeps flakes from creeping back — is in the **Flaky CI Rescue Kit**:

- Gumroad: https://codeops.gumroad.com/l/flaky-ci-rescue-kit
- Payhip: https://payhip.com/b/k36mN

## Prefer it done for you?

CodeOps runs fixed-price CI repair sprints (flaky tests, CI cost, Actions security) — prepaid or escrow, scoped before work starts: https://payhip.com/CodeOps · https://codeops.gumroad.com

## License

MIT — see [LICENSE](LICENSE).
