<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
A claim counts here when something checks it on every pull request. This page says what checks what.

## What a change must pass

- `main` requires a pull request, permits squash only, and has no bypass list. <!-- src: docs/engineering-practices.md:219-220 -->
- `main` takes a merge only when the eleven required checks have passed and CodeQL reports no error and no security alert rated high or critical. <!-- src: README.md:149-150 -->
- Changes go through pull requests gated by CI tests and CodeQL, with AI review, and I merge each one myself. <!-- src: README.md:206-208 -->

## The jobs

The README lists them. <!-- src: README.md:152-163 -->

| Job | What it checks |
|---|---|
| Backend build + tests | Formatting, a Release build with warnings as errors, a migration for every model change, the API's and the BFF's test suites <!-- src: README.md:154 --> |
| Backend concurrency proofs | Idempotency, balances and the audit chain under concurrent requests on a real SQL Server <!-- src: README.md:155 --> |
| Frontend build | Lint, formatting, the generated types against the committed contract, the unit tests, the contract suite against the mock <!-- src: README.md:156 --> |
| Frontend tests (two checks, one per time zone) | The unit tests again under two time zones that disagree about "today" <!-- src: README.md:157 --> |
| Real-stack layers | The contract suite, the data layer and Playwright with axe, against the real BFF, API and SQL Server <!-- src: README.md:158 --> |
| Runtime conformance | Schemathesis against the running API <!-- src: README.md:159 --> |
| Contract tests (the check is named Bruno collection) | The Bruno collection against the running API <!-- src: README.md:160 --> |
| Infrastructure | The deployment templates compile and lint clean, the tests of the deployment script and of the PowerShell scripts, a lint of the workflows <!-- src: README.md:161 --> |
| Demo suite | The demo's browser suite on the stack a deployment runs, with the two restarts of containers it makes <!-- src: README.md:162 --> |
| Commit messages | The pull request's commit messages, checked against the project's rules <!-- src: README.md:163 --> |

- CodeQL analyses the C#, the TypeScript and the workflows on every pull request. <!-- src: README.md:165 -->
- Three more jobs run on every pull request and are not among the checks a merge requires: the documentation site, built with every link checked, a count of how much of the hand-written code the tests run, which fails under a floor, and a reading of the prose for American spellings. <!-- src: README.md:167-169 -->
- The browser tests run in Chromium only. <!-- src: docs/adr/0032-real-stack-layers-in-ci.md:65 -->
- No test count is written here, on purpose: a number in prose goes stale within days. The runs are the source: [CI runs](https://github.com/Gurgant/azurebank-v2/actions/workflows/ci.yml). <!-- src: docs/architecture/overview.md:249-250 -->

## Why the real backend is in CI

The frontend tests once checked everything against a mock of the API, and the mock was written by reading the server's code. When a test and the mock agree with each other and neither agrees with the server, the tests are green and wrong. <!-- src: docs/adr/0029-contract-conformance-gate.md:8-11 -->

- So one suite of assertions runs twice: against the mock, and against the real API and BFF. <!-- src: docs/adr/0029-contract-conformance-gate.md:18-21 -->
- And one CI job creates its own SQL Server, API and BFF, and runs the real-backend suites against them. <!-- src: docs/adr/0032-real-stack-layers-in-ci.md:18-21 -->

## Rules I work by

- A gate on findings compares with `main`: "no new alert", never "zero alerts". <!-- src: docs/engineering-practices.md:182-183 -->
- Never dismiss a finding to make a number look good. <!-- src: docs/engineering-practices.md:184-185 -->
- Never apply an automated fix without checking it. <!-- src: docs/engineering-practices.md:186-188 -->
- No green without runnable proof. <!-- src: docs/engineering-practices.md:189-190 -->
- A contract change ships as two pull requests: the backend with the regenerated contract, then the UI. <!-- src: docs/engineering-practices.md:230-231 -->
- A test that holds a decision must stay: deleting it reverses the decision. <!-- src: docs/engineering-practices.md:311-313 -->

## Read next

- The rules in full: [Engineering practices](https://github.com/Gurgant/azurebank-v2/blob/main/docs/engineering-practices.md#quality-gates).
- Things that fail silently or ship green, with what goes wrong, why nothing reports it, and what to do: [Engineering traps](https://github.com/Gurgant/azurebank-v2/blob/main/docs/engineering-traps.md). <!-- src: docs/engineering-traps.md:3-5 -->
- The accessibility checks that run in CI: [Accessibility](https://github.com/Gurgant/azurebank-v2/blob/main/frontend/README.md#accessibility).
- Next page: [On Azure](https://github.com/Gurgant/azurebank-v2/wiki/On-Azure).
