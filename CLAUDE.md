# conduit-tests

**Purpose:** Playwright + TypeScript suite (UI + API) for the Conduit app, plus data builders, DB checks and axe accessibility checks.
**Owner:** QA agent. Strategy lives in `lab-team/strategy/test-strategy.md`; results in `lab-team/results/`.

## How to run
Not set up yet. Once it is: `npm ci`, `npx playwright test`. Needs the app and Postgres running (one stack at a time). Keep local parallel browsers to 2-3.

## Rules
- Branch `qa/<issue#>-<name>`, PR links its issue.
- Don't fix app code; file a `role:dev` issue.
- Don't write Docker/pipeline files; file a `steve-writes` issue.
- Stuck after two attempts on the same fix: stop and report.
- Update README.md and affected docs in the same PR.

## Don't read
node_modules, playwright-report, test-results, traces, lock files. Send long output to a file; read the failing part (`tail -50`, `grep`).
