# Security Findings

## Summary

Static inspection identified one Critical RSS control-plane exposure and multiple high/medium hardening gaps. No production system or destructive test was accessed.

## Critical

### 1. Unauthenticated internal RSS CRUD and synchronization

**Severity:** Critical

**Evidence:**
- `apps/api/src/rss/controllers/feed-source.controller.ts`: no `JwtAuthGuard`
- `apps/api/src/rss/controllers/rss-sync.controller.ts`: no `JwtAuthGuard`
- Controllers create, update, delete and synchronize feed sources
- `apps/api/src/main.ts` applies no global authentication

**Impact:** An unauthenticated network caller can alter RSS sources and trigger server-side fetches or expensive batch synchronization.

**Remediation direction:** Add JWT and administrative role guards, remove public exposure, restrict internal network access, add audit logging/rate limits.

## High

### 2. SSRF via RSS fetcher

**Severity:** High

**Evidence:** `apps/api/src/rss/fetcher/fetcher.service.ts` uses Node http/https GETs based solely on URL scheme.

**Missing controls:** DNS resolution validation, private/loopback/link-local/metadata IP blocking, redirect handling, IPv4/IPv6 normalization, response size cap.

**Impact:** Server-side access to internal services or cloud metadata endpoints, where network policy permits.

### 3. Default/fallback JWT secrets

**Severity:** High

**Evidence:**
- `apps/api/src/auth/auth.service.ts`
- `apps/api/src/auth/auth.module.ts`
- `apps/api/src/auth/strategies/jwt.strategy.ts`
- `.env.example` and `apps/api/.env.example` contain development/change-me values

**Impact:** Misconfiguration could allow predictable token signing in deployed environments.

**Remediation direction:** Require JWT secrets, minimum entropy and separate access/refresh secrets; startup fails closed.

### 4. No authentication throttling

**Severity:** High

**Evidence:** No Nest throttler package/config or custom login/refresh limiter found. Login refresh endpoints accept unauthenticated requests.

**Impact:** Credential brute force and refresh-token abuse.

### 5. Coarse refresh-token/session lifecycle

**Severity:** High

**Evidence:** `User.hashedRefreshToken` stores one hash. Logout clears it. Refresh replaces it.

**Impact:** No per-device sessions, session list/revoke-all, reuse detection, family invalidation or audit trail.

## Medium

### 6. RSS response/parser safety

**Severity:** Medium

**Evidence:** `parser.service.ts` uses regex-based extraction and `fetcher.service.ts` concatenates an unbounded response.

**Impact:** Memory exhaustion and inconsistent parsing. The current parser is not a confirmed entity-expansion vulnerability, but it lacks modern XML parser entity/DTD controls.

### 7. Media upload validation

**Severity:** Medium

**Evidence:** `episodes.controller.ts` allows known MIME strings and 100 MB memory upload. `episodes.service.ts` and `storage.service.ts` upload to MinIO.

**Impact:** MIME spoofing, memory pressure and untracked orphaned uploads; no virus scan, checksum or media metadata validation.

### 8. CORS/deployment configuration

**Severity:** Medium

**Evidence:** `apps/api/src/main.ts` allows only `localhost:3000` and `127.0.0.1:3000`.

**Impact:** Production deployments require code/config change unless the same origin is used. Broadening must be controlled.

### 9. Security headers/CSRF

**Severity:** Medium

**Evidence:** No helmet or CSRF middleware found. Refresh cookie is `sameSite=lax`, HTTP-only and secure in production.

**Impact:** Missing browser security headers and incomplete explicit CSRF posture.

### 10. Sensitive configuration in local defaults

**Severity:** Medium

**Evidence:** Docker Compose uses known postgres/minio credentials; `.env.example` contains development JWT/minio values.

**Impact:** Acceptable only for isolated local use; insecure if copied unchanged to production.

## Low/Informational

- No account deletion/export API or privacy retention policy.
- RSS and authentication logs should be reviewed for URL/token redaction.
- Public and internal endpoint route prefix duplication requires route-map validation.
- Local player/settings state is browser-only and is not encrypted; only user preferences should be persisted locally.
- No Content Security Policy, permission policy or frame policy found.

## Cross-user access review

Core library, favorites, history and playlist operations derive userId from JWT and query owner scope. Playlists, subscriptions and history appear protected from cross-user access. Podcast and episode mutations compare ownerId to authenticated userId.

The unauthenticated RSS infrastructure is the strongest server-wide access control defect. Public podcast/episode reads are intentionally public.

