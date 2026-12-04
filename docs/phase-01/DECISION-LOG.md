# Phase 01 Decision Log

No product decision is assumed by this audit. Items marked approval required affect implementation contracts.

| Question | Recommended default | Technical impact | Product impact | Approval |
|---|---|---|---|---|
| Is guest browsing allowed? | Anonymous read-only catalog/search; mutations require JWT | Protected route and cache behavior | Broadens discovery; no personalization | Required |
| Are playlists private or public? | Private-first with explicit public opt-in | Add public read endpoints and access policy | Prevents accidental exposure | Required |
| Can a duplicate episode exist in a playlist? | Reject duplicates | Preserve unique `(playlistId, episodeId)` and conflict response | Clearer ordering; no duplicate items | Required |
| What history completion threshold applies? | Complete at duration - 2 seconds, or product-defined percent | Centralize in backend to avoid client drift | Continue Listening and history accuracy | Required |
| How should progress conflicts resolve? | Server timestamp wins, with monotonic position guard | Add updatedAt/version and conflict test | Avoid overwriting later position | Required |
| Who can download episodes offline? | Entitled/authenticated owners/subscribers only; respect public RSS eligibility | Add entitlement and signed URL/download metadata | Prevents rights abuse | Required |
| What is the offline storage limit? | Per-device 2 GB default, configurable by account/plan | Quota API/UI and cache eviction | Storage expectations | Required |
| What timestamp canonical unit is used? | Integer milliseconds internally, seconds in API/UI | Numeric contract and range validation | Consistent seek/report behavior | Required |
| What reply depth is allowed? | One reply level initially | Simple parentId/reply limit | Easier moderation and UI | Required |
| What reaction semantics apply? | One reaction per user per comment, toggleable | Unique `(userId,targetId,type)` | Clear count semantics | Required |
| How are comments deleted? | Soft tombstone with author/moderator rules | DeletedAt/status and reply preservation | Context and moderation safety | Required |
| What reporting workflow exists? | User report + moderator queue + resolved/dismissed status | Report model/admin API | Trust and safety operations | Required |
| Which locales are supported? | `fa` and `en` | Complete dynamic locale routing | Avoids unsupported route fragments | Required |
| Does account deletion/export exist? | Export within a documented window; deletion anonymizes or soft-deletes | Privacy jobs and cascades | Legal/privacy UX | Required |
| May refresh tokens span devices? | Single-session first, then explicit session list | Keep existing one-token model or add Session table | Logout behavior and UX | Required |
| Is RSS public or admin-only? | Admin-only authenticated internal control plane | Add role guard and audit logs | Prevents infrastructure misuse | Required |
| What is RSS scheduling frequency? | Product-defined; recommended hourly | Queue/scheduler and backoff | Predictable catalog freshness | Required |
| What happens to stale listening history? | Retain until account policy or product-defined retention | Add retention jobs | Privacy/storage cost | Required |

