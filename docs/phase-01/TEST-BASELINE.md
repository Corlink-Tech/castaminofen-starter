# Test Baseline

**Execution date:** 2026-12-04

## Package scripts

Root scripts:
- `build`
- `test`
- `test:web`
- `test:e2e`
- `test:e2e:ui`
- `lint`
- `lint:web`
- `lint:api`
- `lint:fix`

Web scripts: `dev`, `build`, `start`, `lint`, `test`.

API scripts: `start`, `start:dev`, `build`, `test`, `lint`, `seed`.

No dedicated Prisma migrate/test commands are declared in package manifests.

## Executed commands

| Command | Environment | Result |
|---|---|---|
| `pnpm lint` | Node 24.22.2, pnpm 10.32.1 | API lint passed. Web lint failed: `next: not found` under `apps/web/node_modules`. |
| `pnpm --filter @castaminofen/web test` | same | Failed: `vitest: not found`. |
| `pnpm --filter @castaminofen/api test` | same | Failed: `ts-node/register/transpile-only` not found. |
| `pnpm build` | same | Shared-types build passed. Web build failed: `next: not found`. |
| `pnpm exec playwright test` | same | Playwright web server failed to start because `next` was not found. |

These failures indicate incomplete workspace dependency linking, not executed application assertion failures.

## Existing test assets

### Web

Vitest specs cover auth presentation, library, favorites, history presentation, player runtime/store/persistence, playlists, podcast/episode presentation, search, settings, social infrastructure, RTL contract, locale, PWA, and E2E specs for critical journeys, locale coverage and smoke.

No executed result is claimed because dependencies were unavailable.

### API

Node test specs cover RSS fetch/parser/matching/persistence/synchronization/orchestration/controllers/feed services, library controller/service and podcast service. Database-backed RSS/podcast/episode tests explicitly skip without `DATABASE_URL`.

No API integration result is claimed because `ts-node` was unavailable.

## CI baseline

`.github/workflows/ci.yml`:
- pnpm 10.32.1
- Node 24
- frozen lockfile install
- lint
- web/API unit tests
- shared/web/API build
- Playwright browser install and E2E

CI also does not contain migration apply/validate, database service setup, health checks, production build environment validation, or security scanning.

## Not executed

- Dependency installation was not performed because the audit explicitly forbids dependency changes/upgrades.
- Migration validation with PostgreSQL.
- Database-backed API integration tests.
- RSS E2E.
- Playwright E2E.
- Runtime/manual route smoke tests.
- Security dynamic tests against a running service.

## Existing failures/environment separations

- `next`, `vitest`, and `ts-node` not found are workspace dependency/environment failures.
- Playwright web server failure is a consequence of missing `next`.
- No current source assertion failure was established.
- Existing stale Playwright report/test result files were restored after the failed run; the working tree is clean.

