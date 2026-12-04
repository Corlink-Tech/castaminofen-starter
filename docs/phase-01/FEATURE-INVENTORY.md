# Feature Inventory

This inventory is evidence-based and uses exactly the requested status values.

## Workstream 0 — Product & Technical Baseline

| Capability | Status | Evidence / gap |
|---|---|---|
| Monorepo architecture | IMPLEMENTED | `pnpm-workspace.yaml`, `apps/*`, `packages/*`, root `package.json` |
| Frontend/backend/documentation ownership | IMPLEMENTED | Feature directories, Nest modules, docs directories |
| Route inventory | PARTIALLY_IMPLEMENTED | App routes exist; dynamic locale routes are incomplete |
| API inventory | IMPLEMENTED | Controllers registered in `AppModule` and route decorators |
| Existing implementation documentation | PARTIALLY_IMPLEMENTED | Extensive reports exist, but many reports claim prior MVP completion and the official roadmap is absent |

## Workstream 1 — Authentication & Account

| Capability | Status | Evidence / gap |
|---|---|---|
| Registration | PARTIALLY_IMPLEMENTED | `AuthController.register`, bcrypt cost 10, duplicate-email check |
| Login | PARTIALLY_IMPLEMENTED | Credential validation and token issuance exist; no brute-force/rate-limit control |
| Logout | PARTIALLY_IMPLEMENTED | Clears refresh hash and refresh cookie; no other-session/device model |
| Access/refresh lifecycle | PARTIALLY_IMPLEMENTED | HttpOnly refresh cookie, bearer access token, refresh rotation implemented as hash replacement |
| Password hashing | IMPLEMENTED | bcrypt for password and refresh token |
| Current user | IMPLEMENTED | `GET /api/v1/users/me` with JWT |
| Profile update | PARTIALLY_IMPLEMENTED | Name-only update |
| Protected API routes | IMPLEMENTED for core protected domains | JWT guard on auth-sensitive controllers |
| Object-level authorization | IMPLEMENTED | Owner/user checks in podcasts, episodes, library, playlists |
| Protected frontend routes | PARTIALLY_IMPLEMENTED | `ProtectedRoute` used by several routes, not playlists/creator/community/admin |
| Rate limiting | NOT_APPLICABLE / missing | No throttler or application rate limit |
| Session revocation | PARTIALLY_IMPLEMENTED | Logout revokes one stored refresh hash |
| Account deletion/export | PLANNED | No API, model, UI or policy |

## Workstream 2 — Catalog, Episodes, Search & RSS

| Capability | Status | Evidence / gap |
|---|---|---|
| Podcast model/service | IMPLEMENTED | Prisma model and PodcastsService CRUD/read |
| Episode model/service | PARTIALLY_IMPLEMENTED | CRUD/audio upload implemented; RSS and manual ownership is mixed |
| FeedSource model | IMPLEMENTED | Prisma model, migration and services |
| RSS fetch | PARTIALLY_IMPLEMENTED | 5-second timeout and retry exist; no private-IP/redirect/size controls |
| RSS parser | PARTIALLY_IMPLEMENTED | Regex parser; supports RSS 2.0 channel/item and common tags |
| Normalization | IMPLEMENTED | Duration/date/text normalization |
| GUID matching | IMPLEMENTED | Matching and persistence services compare GUID before other identities |
| Duplicate prevention | IMPLEMENTED | RSS URL unique and GUID/audio/title-date matching |
| RSS sync state | PARTIALLY_IMPLEMENTED | State, status and batch synchronization exist; no scheduler |
| Search | PARTIALLY_IMPLEMENTED | Podcast title/owner and episode title only |
| Pagination | PARTIALLY_IMPLEMENTED | Podcast API pagination; episode list and library/history are limited/unpaginated |
| Metadata updates | PARTIALLY_IMPLEMENTED | Podcast/episode update payload exists |
| RSS SSRF protection | NOT_APPLICABLE / missing | No private network/DNS/redirect defense |
| XML parser protections | NOT_APPLICABLE / missing | Regex parser avoids XML entities but has no entity-safe parser or DTD policy |
| Fetch size limit | NOT_APPLICABLE / missing | No maximum response bytes |

## Workstream 3 — Player Runtime

| Capability | Status | Evidence / gap |
|---|---|---|
| Browser audio runtime | IMPLEMENTED | `AudioEngine`, HTML Audio API events |
| Active media state | IMPLEMENTED | Zustand player store |
| Queue | IMPLEMENTED | Store/controller add, remove, reorder, next/previous |
| Play/pause/seek | IMPLEMENTED | Runtime controls |
| Speed | PLANNED | No playback-rate control was found |
| Repeat/shuffle | IMPLEMENTED | Repeat one/queue/off and shuffle toggle |
| Mini-player | IMPLEMENTED | `PlayerBar` mounted outside landing/auth shell |
| Full player | PARTIALLY_IMPLEMENTED | Immersive UI exists; timeline/discussion/transcript content is mock |
| Audio cleanup | PARTIALLY_IMPLEMENTED | Destroy/unsubscribe exists; route/global lifecycle verification is incomplete |
| Route transition | PARTIALLY_IMPLEMENTED | Shared runtime controller exists |
| Error/buffering states | PARTIALLY_IMPLEMENTED | Loading/paused/error snapshots exist |
| Server progress integration | PARTIALLY_IMPLEMENTED | Only Continue Listening sync path; no universal episode progress hook |
| Media session controls | NOT_APPLICABLE / missing | No Media Session API integration found |

## Workstream 4 — Library, Favorites, History & Playlists

| Capability | Status | Evidence / gap |
|---|---|---|
| Podcast subscriptions | IMPLEMENTED | Unique user/podcast and CRUD |
| Favorite episodes | IMPLEMENTED | Unique user/episode and CRUD |
| Listening history | PARTIALLY_IMPLEMENTED | API persistence and UI exist; completion threshold and conflict policy absent |
| Continue Listening | PARTIALLY_IMPLEMENTED | Backend filters completed=false and frontend sync path |
| Playlist CRUD | IMPLEMENTED | Owner-scoped API and UI |
| Playlist items | IMPLEMENTED | Episode add/remove and unique constraint |
| Reordering | IMPLEMENTED | Backend validates complete set and unique positions |
| Visibility | PLANNED | `isPublic` not used in public API |
| Cross-user isolation | IMPLEMENTED | UserId-scoped service checks |
| Idempotency | PARTIALLY_IMPLEMENTED | Unique database constraints provide conflict protection; mutation endpoints do not expose idempotency keys |

## Workstream 5 — Offline Download & Playback

| Capability | Status | Evidence / gap |
|---|---|---|
| Complete offline pipeline | NOT_APPLICABLE / missing | No implementation |
| Download state/storage | NOT_APPLICABLE / missing | No database or IndexedDB state |
| File transfer | NOT_APPLICABLE / missing | No download API or service worker asset pipeline |
| Interrupted/retry/resume | NOT_APPLICABLE / missing | No implementation |
| Integrity validation | NOT_APPLICABLE / missing | No implementation |
| Storage quota | NOT_APPLICABLE / missing | No implementation |
| Offline playback | MOCK_BACKED | Offline search proxies library subscriptions; no audio asset cache |
| Reconnection sync | NOT_APPLICABLE / missing | No implementation |
| Eligibility/rights | PLANNED | No policy or server entitlement |

## Workstream 6 — Timestamp Discussion

| Capability | Status | Evidence / gap |
|---|---|---|
| Episode comments | MOCK_BACKED | Mock player/community UI only |
| Timestamp storage | NOT_APPLICABLE / missing | No schema/API |
| Replies | MOCK_BACKED | Mock nested arrays only |
| Reactions | MOCK_BACKED | Mock reaction components/data |
| Pagination | NOT_APPLICABLE / missing | No backend |
| Authorization/moderation | NOT_APPLICABLE / missing | No backend |
| Reporting | NOT_APPLICABLE / missing | No backend |
| Player integration | MOCK_BACKED | UI consumes `getPlayerExperienceViewModel(currentPosition)` |

## Workstream 7 — Listener Profile & Settings

| Capability | Status | Evidence / gap |
|---|---|---|
| Profile | PARTIALLY_IMPLEMENTED | Name read/update and mock-rich profile UI |
| Locale preference | PARTIALLY_IMPLEMENTED | Cookie/middleware plus URL locale support |
| Account settings | PARTIALLY_IMPLEMENTED | Theme/playback/notification preferences in localStorage |
| Session controls | NOT_APPLICABLE / missing | No session list/revoke UI/API |
| Unsupported/mock controls | MOCK_BACKED | Notification, profile stats and admin-style settings may not be server-backed |

## Workstream 8 — UX, Accessibility & Localization

| Capability | Status | Evidence / gap |
|---|---|---|
| Persian RTL | PARTIALLY_IMPLEMENTED | Root dir and locale metadata |
| English LTR | PARTIALLY_IMPLEMENTED | Supported locale; dynamic route gap |
| Responsive behavior | PARTIALLY_IMPLEMENTED | Tailwind/mobile shell exists; complete Playwright checks could not run |
| Direct route loading | PARTIALLY_IMPLEMENTED | Static routes work directly; dynamic locale catch-all explicitly omits IDs |
| Language switching | PARTIALLY_IMPLEMENTED | Middleware/cookie support and tests; no complete route switch audit |
| Loading/empty/error/offline states | PARTIALLY_IMPLEMENTED | Many components exist, offline state is placeholder |
| Dialog/sheet focus | PARTIALLY_IMPLEMENTED | Primitive audit needed; no complete keyboard/focus verification |
| Reduced motion | PLANNED | No confirmed global contract found |
| Contrast/labels | PARTIALLY_IMPLEMENTED | axe tests exist but baseline suite could not run |

## Workstream 9 — Security, Privacy & Data Integrity

| Capability | Status | Evidence / gap |
|---|---|---|
| Authentication/authorization | PARTIALLY_IMPLEMENTED | Core JWT/ownership controls exist; RSS and policy controls missing |
| DTO validation | IMPLEMENTED | Global whitelist pipe and selected DTO validators |
| Rate limits | NOT_APPLICABLE / missing | No implementation |
| Secrets | BROKEN | Development fallbacks and example credentials |
| CORS | PARTIALLY_IMPLEMENTED | Localhost-only allowlist |
| RSS/XML/media safety | BROKEN for RSS infrastructure | No SSRF, size, redirect or entity-safe protections |
| Sensitive logging | PARTIALLY_IMPLEMENTED | RSS logs feed URLs; no centralized redaction |
| Account deletion/export | PLANNED | Missing |
| Backups | PLANNED | Docker volume only; no procedures |

## Workstream 10 — Production Readiness

| Capability | Status | Evidence / gap |
|---|---|---|
| Local environment | IMPLEMENTED | `.env.example`, Docker Compose |
| Environment validation | NOT_APPLICABLE / missing | No startup schema |
| CI | PARTIALLY_IMPLEMENTED | GitHub Actions exists but migration/health/deployment gates are absent |
| Migration deployment | PLANNED | Prisma migrations exist; no deployment procedure |
| Health/readiness | NOT_APPLICABLE / missing | No endpoints |
| Structured logging | NOT_APPLICABLE / missing | Nest Logger only |
| Error tracking | NOT_APPLICABLE / missing | No integration |
| Monitoring | NOT_APPLICABLE / missing | No metrics/traces |
| Backup/restore | PLANNED | Docker volumes but no tested procedures |
| Deployment/rollback | NOT_APPLICABLE / missing | No production manifests/runbook |

