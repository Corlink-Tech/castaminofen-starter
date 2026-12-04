# Castaminofen — Phase 01 Full Repository Audit

**Audit date:** 2026-12-04
**Repository:** Corlink-Tech/castaminofen-starter
**Branch:** `main`
**Commit:** `9900d2fb59e35371efe94468bce8a2cf13a4d6fb`
**Audit mode:** read-only
**Roadmap input:** The requested `roadmap-Phase-1.md` was not present in the repository. This audit therefore uses the Phase 01 scope and acceptance requirements supplied in the audit prompt, plus existing product documentation.

## 1. Executive summary

Castaminofen is a pnpm monorepo with a Next.js 14 / React 18 listener web app, a NestJS 10 / Prisma 5 API, and shared TypeScript types. PostgreSQL 16 is the application database, with Redis and MinIO present in local Compose configuration. The repository contains substantial implementation for authentication, catalog CRUD, RSS ingestion, subscriptions, favorites, history, playlists, and a client-side player.

The implementation is **not yet a complete Listener Platform V1.0**. The primary gaps are:

- No authenticated or role guard on the internal RSS feed-source and synchronization controllers.
- RSS fetching has timeout/retry support but no SSRF/IP-range protection, redirect policy, maximum response size, or robust XML parser hardening.
- Listener discussion is only mock UI; there is no EpisodeComment, Reply, Reaction, timestamp, report, or moderation persistence/API.
- Offline behavior is mock/placeholder: no downloaded-file state, transfer/retry, integrity, quota, or local offline playback.
- Listener settings are browser-local only; there is no account-preference backend or account deletion/export policy.
- Creator, community, and admin surfaces are mock-backed and must not be counted as Phase 01 listener implementation.
- The official roadmap file is missing, and several existing phase reports describe prior work rather than current executable behavior.
- The local workspace has incomplete dependency links: workspace package tests/builds cannot run although shared-types compilation and API lint do run.

## 2. Repository baseline

| Area | Observed implementation |
|---|---|
| Repository | pnpm monorepo with `apps/*` and `packages/*` |
| Applications | `apps/web` Next.js; `apps/api` NestJS |
| Shared package | `packages/shared-types` |
| Frontend | Next.js 14.2.15, React 18.3.1, TypeScript 5.7.2 |
| Backend | NestJS 10.4.8, TypeScript 5.7.2 |
| Database | PostgreSQL 16 through Prisma 5.10.1 |
| Cache/queue | Redis is in Docker Compose only; no application Redis client or queue/scheduler implementation is evident |
| Storage | AWS S3 SDK pointed at MinIO; 100 MB multer upload limit |
| Auth | JWT access bearer + HTTP-only refresh cookie, bcrypt, Passport JWT |
| State | Zustand player/auth state; TanStack React Query server state |
| Styling | Tailwind 3.4.17 plus token CSS and design-system components |
| Validation | class-validator/class-transformer on API; Zod/RHF on selected frontend forms |
| Testing | Vitest, Node test runner, Playwright, axe-core |
| CI | GitHub Actions lint, unit tests, build, Playwright |
| Deployment | Docker Compose for local PostgreSQL/Redis/MinIO; no production deployment manifests or rollback runbook |

Runtime versions observed at audit time:

- Node.js `v24.22.2`
- pnpm `10.32.1`
- npm `11.19.1`
- Python `3.14.2`
- Java `25.0.5.0.2`
- Docker `29.9.2`

The repository declared package manager is pnpm 10.32.1. Root scripts are `dev:web`, `dev:api`, `build`, `test`, `test:web`, `test:e2e`, `test:e2e:ui`, `lint`, `lint:web`, `lint:api`, and `lint:fix` in `package.json`.

Working tree was clean before validation and clean after generated Playwright report changes were restored.

## 3. Actual architecture

### Feature ownership

- Frontend routes import feature modules; major modules include auth, podcasts, episodes, search, library, playlists, player, profile, settings, community, creator, admin, and discovery.
- Backend modules exist for auth, users, podcasts, episodes, library, playlists, RSS, and storage.
- The player is frontend-owned with Zustand, a browser AudioEngine, and localStorage snapshots.
- Server state is owned by React Query hooks in feature modules and `apps/web/src/lib/*` API wrappers.
- PostgreSQL and Prisma own all implemented persistent listener data.
- Redis, MinIO, and file storage are infrastructure dependencies, but Redis is not wired into application code and MinIO is only used for episode audio uploads.

### Route and data boundaries

- Public catalog and episode reads are unauthenticated.
- Podcast/episode mutation and library/playlist/profile operations require JWT at the API boundary.
- Library and playlist services scope queries to `GetUser('id')`.
- Podcast and episode mutations validate ownerId against the authenticated user.
- Several frontend routes have client-only `ProtectedRoute` guards; direct backend calls remain the authoritative security boundary.
- Internal RSS controllers have no `JwtAuthGuard` and are therefore public under the global prefix.

## 4. Feature status matrix

| Capability | Status | Evidence |
|---|---|---|
| User registration/login/logout | PARTIALLY_IMPLEMENTED | Auth API and frontend exist; no registration/login/rate-limit tests or complete session-policy controls |
| Refresh token lifecycle | PARTIALLY_IMPLEMENTED | HTTP-only refresh cookie and hashed refresh-token storage exist; no reuse detection, device/session list, or multi-session revocation |
| Protected routes / object authorization | IMPLEMENTED for core catalog/library/playlist mutations | JWT guards and owner/userId checks exist |
| Account profile name | PARTIALLY_IMPLEMENTED | `/users/me` read/update exists; no deletion/export/avatar/preferences |
| Podcast catalog CRUD/read | PARTIALLY_IMPLEMENTED | Backend and frontend create/edit/delete exist; public RSS/created-podcast ownership edge cases require review |
| Episode CRUD/audio upload | PARTIALLY_IMPLEMENTED | Owner checks, upload filter/limit exist; upload file type validation is MIME-only and storage may lack retention policies |
| RSS FeedSource | PARTIALLY_IMPLEMENTED | Prisma model, CRUD, sync, status exist; internal endpoints are unguarded |
| RSS parser/normalizer/matching | PARTIALLY_IMPLEMENTED | GUID/audio/title-date matching and duplicate prevention exist; parser is regex-based and fetch safety is incomplete |
| RSS synchronization | PARTIALLY_IMPLEMENTED | Transactions, batching, status and tests exist; no scheduler/cron and no retry queue |
| Search | PARTIALLY_IMPLEMENTED | Podcast title/owner and episode title search exist; pagination only established for podcasts |
| Player runtime | IMPLEMENTED for core browser playback | Zustand store, browser engine, queue, repeat/shuffle, persistence |
| Listening progress | PARTIALLY_IMPLEMENTED | Backend history and one frontend sync path exist, but sync coverage/conflict resolution/completion semantics are incomplete |
| Subscriptions | IMPLEMENTED | Unique constraint, API, frontend hooks and UI |
| Favorites | IMPLEMENTED | Unique constraint and full CRUD API/UI |
| Listening history | PARTIALLY_IMPLEMENTED | API and UI exist; no backend completion threshold contract or conflict policy |
| Playlists | IMPLEMENTED for basic private ownership CRUD | Backend/frontend CRUD, unique items, reorder ownership checks |
| Public playlist visibility | PLANNED | `isPublic` exists in schema but API does not expose public browsing and frontend route is owner-only |
| Offline downloads/playback | MOCK_BACKED | Offline route is explicitly MVP placeholder and proxy search only |
| Timestamp episode discussion | MOCK_BACKED | Player/community components use mock discussion and reactions; no backend schema/API |
| Replies/reactions/reporting | NOT_APPLICABLE in backend; MOCK_BACKED in UI | No persistent domain |
| Listener settings | PARTIALLY_IMPLEMENTED | Theme/autoplay/volume/resume/notifications persist in localStorage only |
| Persian RTL / English LTR | PARTIALLY_IMPLEMENTED | Locale support and middleware exist; dynamic routes and some copy/contracts remain incomplete |
| Accessibility | PARTIALLY_IMPLEMENTED | Some tests, labels and reduced-state components exist; no complete route/keyboard/dialog audit |
| Security hardening | BROKEN for RSS internal endpoints | Critical unauthenticated SSRF-capable infrastructure endpoints; broader controls missing |
| Production operations | PLANNED | CI and Docker Compose exist; no migration deployment, observability, backups, restore or runbook |

## 5. Database findings

Prisma contains User, FeedSource, Podcast, Episode, Playlist, PlaylistItem, UserSubscription, ListeningHistory, and FavoriteEpisode. There are no offline, comment, reply, reaction, report, session, or account-export/deletion models.

Key constraints:

- Unique User.email, FeedSource.url, Podcast.rssUrl, Podcast.feedSourceId.
- Unique Podcast owner, user subscriptions, favorite episode, listening history, playlist item episode, and playlist position.
- Episode is restricted from podcast deletion; library/playlist relations cascade appropriately; podcast owner deletion sets owner null.
- Playlist.soft deletion uses `deletedAt` but remove() performs physical delete and never uses the tombstone field.
- Playlist public flag has no public read API.
- ListeningHistory stores nullable position and boolean completed with a single row per user/episode.
- Episode.guid is not globally unique and only indexed per podcast matching logic in application code.

The migration history includes compatibility/repair SQL and multiple index renames. Migration 20260726062642 conditionally drops/recreates foreign keys and renames indexes, so validation against a clean database is required before production use.

See `DATABASE-AUDIT.md` for model-level detail.

## 6. API and route findings

The API has global prefix `api/v1` and whitelist/transform `ValidationPipe`, but no environment validation, global authentication, throttling, helmet, CSRF middleware, or health endpoints. Core endpoint and frontend inventory is in `ROUTE-AND-API-INVENTORY.md`.

Defects:

- Internal RSS controllers include `/api/v1/api/v1/internal/rss/...` in source controller text plus global prefix behavior must be tested carefully. Nest global prefix turns controller path `api/v1/internal/rss/...` into `/api/v1/api/v1/internal/rss/...`, potentially causing documentation/consumer inconsistency.
- RSS feed-source and sync controllers have no authentication or authorization.
- Playlist routes have no public visibility branch despite `isPublic`.
- Protected frontend playlists routes are not wrapped in `ProtectedRoute`.
- Locale catch-all supports `/fa` and `/en` for selected static routes only; dynamic routes are explicitly unsupported by locale prefix.
- Debug locale route reads `x-locale`/`x-pathname` headers that middleware does not set.

## 7. Security findings

Critical:

1. **Unauthenticated RSS infrastructure access / SSRF:** internal FeedSource and sync controllers are public and can be used to add or sync arbitrary URLs. `FetcherService` accepts HTTP/HTTPS and follows no explicit private-range/IP, DNS rebinding, or redirect policy. Evidence: `rss/controllers/*.ts`, `fetcher/fetcher.service.ts`.

High:

2. JWT fallback secrets exist in auth module/service/strategy. Secrets must be required in environment validation rather than fallback in production.
3. No rate limiting or login brute-force protection.
4. No security headers (helmet), CSRF policy, or session/device controls.
5. Refresh and access tokens do not support reuse detection or a session identifier; logout only nulls the single stored refresh hash.

Medium:

6. RSS response size is unbounded and XML is parsed with regex rather than an entity-safe parser.
7. Episode upload validates MIME but not file magic, and Multer stores the complete file in memory before S3 upload.
8. CORS is pinned to localhost and will require environment-specific configuration.
9. Local settings and player state are stored in localStorage and include no cross-device/account synchronization.

See `SECURITY-FINDINGS.md`.

## 8. Test/build baseline

Executed 2026-12-04:

- `pnpm lint`: API lint passed; web lint failed because `next` is not linked/resolvable in `apps/web/node_modules`.
- `pnpm --filter @castaminofen/web test`: failed because `vitest` is not found.
- `pnpm --filter @castaminofen/api test`: failed because `ts-node/register/transpile-only` is not found.
- `pnpm build`: shared-types build passed; web build stopped because `next` is not found.
- `pnpm exec playwright test`: Playwright launcher stopped because the web Next server command could not find `next`.

This is an environment/dependency-link baseline, not a source test failure. The repository contains many unit tests and E2E specs, but they could not be executed due to the incomplete workspace dependency installation. No migration validation or database-backed integration tests could be confirmed.

## 9. Existing defects and risks

- **RSS internal route protection missing**
- **RSS SSRF and unbounded response risk**
- **Missing scheduler/queue for reliable feed ingestion**
- **Mock discussion and offline surfaces can be mistaken for complete features**
- **Locale dynamic-route gap**
- **No complete account settings backend**
- **No account deletion/export or retention policy**
- **No backup/restore/runbook evidence**
- **No structured observability/error tracker**
- **No environment variable validation**
- **No health/readiness endpoints**
- **No migration validation in CI**
- **Incomplete package workspace installation prevents baseline verification**
- **Existing UI status claims conflict with source: many reports are stronger than executable behavior**

## 10. Five-stage implementation plan

The stages should preserve P0 requirements and address dependencies before UI expansion.

- **Stage 1:** Auth foundation, catalog/search/RSS hardening, library/favorites/history/playlists, profile/account foundation.
- **Stage 2:** Player runtime, queue/lifecycle, persistence, server listening progress synchronization.
- **Stage 3:** Offline pipeline and timestamp discussion, replies, reactions, moderation/reporting.
- **Stage 4:** UX/localization/accessibility and security/privacy closure.
- **Stage 5:** Production readiness, observability, CI/CD, migration/backup/restore/runbooks and release certification.

See `IMPLEMENTATION-PLAN.md`.

## 11. Files likely to be modified

Stage 1:
- `apps/api/src/auth/**`
- `apps/api/src/users/**`
- `apps/api/src/rss/**`
- `apps/api/src/podcasts/**`
- `apps/api/src/episodes/**`
- `apps/api/src/library/**`
- `apps/api/src/playlists/**`
- `apps/api/prisma/schema.prisma`
- corresponding `apps/web/src/features/*` and `lib/*`

Stage 2:
- `apps/web/src/features/player/**`
- `apps/web/src/features/library/components/ContinueListeningSection.tsx`
- `apps/api/src/library/**`

Stage 3:
- New offline service/storage modules and PWA service worker
- `apps/api/prisma/schema.prisma`
- New discussion/reaction/report API modules
- Player immersive/discussion components

Stage 4:
- locale shell/middleware/routes
- app-shell/navigation
- design-system/state/overlay components
- security middleware/configuration and privacy/account screens

Stage 5:
- `.github/workflows/ci.yml`
- Docker/deployment files
- environment config/modules
- migrations, health, logging, backup/restore docs

## 12. Behaviors and contracts that must not change

- Global API prefix `/api/v1`
- Existing JSON response envelopes for catalog pagination and library/playlist results
- Existing bearer access-token + refresh-cookie authentication
- Public catalog and episode reads
- Core owner checks for podcast/episode mutations
- Library and playlist operations scoped by authenticated user
- Playlist item uniqueness per episode and per position
- ListeningHistory one row per user/episode
- FavoriteEpisode one row per user/episode
- Existing player queue/repeat/shuffle state names
- Supported locales `fa` and `en`
- Existing route slugs and App Router paths

No source contract is changed by this audit.

