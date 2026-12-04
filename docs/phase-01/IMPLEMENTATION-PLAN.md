# Five-Stage Phase 01 Implementation Plan

## Dependency-adjustment recommendation

Preserve the requested stage split. Stage 1 should include RSS and catalog hardening before player/library integration. Stage 2 should establish server progress as a player dependency. Stage 3 should add offline after a stable content identity and transfer contract exists. Stage 4 closes security and UX before release. Stage 5 certifies operations.

No P0 requirement should be silently deferred.

## Stage 1 — Authentication, Account Foundation, Catalog, RSS, Library, Favorites, History, Playlists

### Scope
- JWT environment validation, refresh/session hardening and rate limits.
- Account profile foundation and protected-route consistency.
- Podcast/episode catalog, search/pagination and owner checks.
- RSS SSRF protections, response limits, parser safety, internal authorization and route prefix correction.
- Library subscriptions/favorites/history and playlist CRUD/reorder.
- Basic listener profile settings boundary.

### Readiness gates
- Registration/login/logout/refresh tests pass.
- Cross-user library/playlist/profile access tests pass.
- RSS internal endpoints require auth/admin.
- Private IP and redirect tests are safe and non-destructive.
- Catalog and episode pagination contracts are stable.
- Migration can run cleanly.

### Likely files
- `apps/api/src/auth/**`, `apps/api/src/users/**`, `apps/api/src/common/**`
- `apps/api/src/rss/**`, `apps/api/src/podcasts/**`, `apps/api/src/episodes/**`
- `apps/api/src/library/**`, `apps/api/src/playlists/**`
- `apps/api/prisma/schema.prisma` and migrations
- `apps/web/src/lib/auth.ts`, `auth-token.ts`, `stores/authStore.ts`
- `apps/web/src/features/auth/**`, `podcasts/**`, `episodes/**`, `library/**`, `playlists/**`, `profile/**`

## Stage 2 — Player Runtime, Queue, Lifecycle, Continuity

### Scope
- Browser media lifecycle and route cleanup.
- Queue, repeat/shuffle, buffering/error states and next/previous.
- Mini/full player consistency.
- Listening progress server contract and conflict resolution.
- Continue Listening and completion threshold.
- Media Session and route-transition behavior where supported.

### Readiness gates
- Play, pause, seek, next, previous and queue tests pass.
- Audio cleanup passes route-transition tests.
- Progress updates are scoped to authenticated user and episode.
- Reconnection/reload conflict policy is approved.

### Likely files
- `apps/web/src/features/player/**`
- `apps/web/src/features/library/components/ContinueListeningSection.tsx`
- `apps/web/src/features/library/hooks/**`
- `apps/api/src/library/**`
- `apps/api/prisma/schema.prisma`

## Stage 3 — Offline and Timestamp Episode Discussion

### Scope
- Offline download state, transfer, retry/resume, checksum/quota and eligibility.
- Service worker and browser storage/cache strategy.
- Offline playback and reconciliation.
- Episode comments at timestamp, replies, reactions and reporting.
- Moderation/tombstone semantics and pagination.

### Readiness gates
- Interrupted download and integrity tests pass.
- Offline playback works with connectivity removed.
- Discussion authorization, timestamp bounds and cross-user isolation pass.
- Reply depth and report workflow are product-approved.

### Likely files
- New offline API/storage modules and PWA assets
- `apps/web/src/app/offline-library/page.tsx`
- `apps/web/src/features/player/components/DiscussionThreadPanel.tsx`
- `apps/web/src/features/player/components/TranscriptPanel.tsx`
- `apps/web/src/features/community/**`
- `apps/api/prisma/schema.prisma` and new migrations
- New `apps/api/src/comments/**`, `reactions/**`, `reports/**`

## Stage 4 — UX, Localization, Accessibility, Security & Privacy

### Scope
- RTL/LTR route consistency and dynamic locale routes.
- Responsive and direct-load verification.
- Dialog/sheet focus, keyboard and screen-reader contracts.
- Contrast, reduced motion, loading/empty/error/offline/success states.
- Security headers, privacy policy, account deletion/export and retention.
- Remove or clearly label mock surfaces.

### Readiness gates
- Playwright responsive/locale suite passes.
- Axe checks pass on Phase 01 routes.
- Keyboard-only and focus tests pass.
- User can export/delete an account according to approved policy.
- No mock content is presented as live where it is not.

### Likely files
- `apps/web/src/app/[locale]/[[...(rest)]]/**`
- `apps/web/src/middleware.ts`
- `apps/web/src/components/layout/**`
- `apps/web/src/components/design-system/**`
- `apps/api/src/main.ts`
- account/privacy/user modules

## Stage 5 — Production Readiness, CI/CD, Operations & Certification

### Scope
- Environment validation and production configuration.
- CI build/test/database/migration/Playwright gates.
- Health/readiness, structured logs, metrics/error tracking.
- PostgreSQL and object-storage backup/restore tests.
- Deployment/rollback runbooks and release certification.

### Readiness gates
- Clean dependency install and full build.
- CI database migrations apply to clean and upgraded databases.
- Health readiness fails closed.
- Backup restore is measured and documented.
- E2E critical journeys pass against a deployed staging environment.

### Likely files
- `.github/workflows/ci.yml`
- `.env*` and environment modules
- Docker/Compose/deployment manifests
- `apps/api/prisma/**`
- `docs/operations/**`, `docs/phase-01/**`

