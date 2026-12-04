# Route and API Inventory

## Frontend routes

| Route | Locale prefix | Auth | Data owner / status |
|---|---|---|---|
| `/` | `/fa`, `/en` | Public/session-aware | Welcome/discovery; API-backed and mock discovery sections |
| `/login` | `/fa`, `/en` | Public | API-backed auth |
| `/register` | `/fa`, `/en` | Public | API-backed auth |
| `/library` | `/fa`, `/en` | Protected client route | Library overview API; favorites and history |
| `/search` | `/fa`, `/en` | Public/application | Podcast search API; offline mode is subscriptions proxy |
| `/podcasts` | `/fa`, `/en` | Public/application | Podcast list API |
| `/podcasts/[id]` | Not supported in locale catch-all | Application | Podcast detail API |
| `/podcasts/new` | Not supported in locale catch-all | Protected client route | Podcast create API |
| `/podcasts/[id]/edit` | Not supported in locale catch-all | Protected client route | Podcast update API |
| `/episodes/[id]` | Not supported in locale catch-all | Protected client route | Episode read and owner mutation |
| `/episodes/new` | Not supported in locale catch-all | Protected client route | Episode create API |
| `/playlists` | `/fa`, `/en` | No route guard | Playlist API, owner scoped |
| `/playlists/[id]` | Not supported in locale catch-all | No route guard | Owner-only detail API |
| `/profile` | `/fa`, `/en` | Protected client route | Profile API plus mock stats/content |
| `/settings` | `/fa`, `/en` | Protected client route | localStorage only |
| `/offline-library` | `/fa`, `/en` | Application | Explicit MVP placeholder |
| `/community` | `/fa`, `/en` | No route guard | Mock data |
| `/create` | `/fa`, `/en` | Protected client route | Mock creator studio |
| `/creator` | `/fa`, `/en` | No route guard | Mock creator management |
| `/admin` | `/fa`, `/en` | No route guard | Mock admin dashboard |
| `/debug-locale` | No locale page mapping | Internal/debug | Reads headers not set by middleware |

The locale catch-all at `apps/web/src/app/[locale]/[[...(rest)]]/page.tsx` maps static routes only and explicitly rejects dynamic episode/podcast/playlist IDs. Unsupported locale values return not found.

## API endpoints

All endpoints below are relative to the global prefix `/api/v1`.

| Method | Path | Auth | Ownership/validation | Persistence |
|---|---|---|---|---|
| POST | `/auth/register` | Public | RegisterDto/register whitelist | User |
| POST | `/auth/login` | Public | LoginDto | User refresh hash |
| POST | `/auth/refresh` | Refresh cookie | Signed refresh token + stored hash | User refresh hash |
| POST | `/auth/logout` | JWT | Authenticated user | Clears refresh hash |
| GET | `/auth/refresh-test` | JWT | Authenticated user | None |
| GET | `/users/me` | JWT | Authenticated user | User |
| PUT | `/users/me` | JWT | UpdateProfileDto name | User |
| GET | `/podcasts` | Public | Pagination/search DTO | Podcast |
| POST | `/podcasts` | JWT | CreatePodcastDto, ownerId | Podcast |
| GET | `/podcasts/:id` | Public | ID | Podcast/Episodes |
| GET | `/podcasts/:id/episodes` | Public | ID | Episodes |
| PUT | `/podcasts/:id` | JWT | Owner check, UpdatePodcastDto | Podcast |
| DELETE | `/podcasts/:id` | JWT | Owner check | Podcast |
| GET | `/episodes` | Public | Query DTO | Episode |
| POST | `/episodes` | JWT | Podcast owner check | Episode |
| GET | `/episodes/:id` | Public | ID | Episode |
| PUT | `/episodes/:id` | JWT | Podcast owner check | Episode |
| POST | `/episodes/:id/audio` | JWT | Podcast owner, MIME/100 MB | S3/MinIO Episode.audioUrl |
| DELETE | `/episodes/:id` | JWT | Podcast owner | Episode |
| GET | `/library` | JWT | userId | Library overview |
| GET | `/library/subscriptions` | JWT | userId | UserSubscription |
| POST | `/library/subscriptions/:podcastId` | JWT | userId/podcast exists | UserSubscription |
| DELETE | `/library/subscriptions/:podcastId` | JWT | userId | UserSubscription |
| GET | `/library/continue-listening` | JWT | userId/completed=false | ListeningHistory |
| GET | `/library/history` | JWT | userId | ListeningHistory |
| PATCH | `/library/history/:episodeId` | JWT | position/completed DTO | ListeningHistory |
| GET | `/library/favorites` | JWT | userId | FavoriteEpisode |
| POST | `/library/favorites` | JWT | episode exists | FavoriteEpisode |
| DELETE | `/library/favorites/:episodeId` | JWT | userId/episodeId | FavoriteEpisode |
| GET | `/playlists` | JWT | userId | Playlist |
| POST | `/playlists` | JWT | CreatePlaylistDto | Playlist |
| GET | `/playlists/:id` | JWT | Owner check | Playlist/items |
| PATCH | `/playlists/:id` | JWT | Owner check | Playlist |
| DELETE | `/playlists/:id` | JWT | Owner check | Playlist |
| POST | `/playlists/:id/items` | JWT | Owner + episode existence | PlaylistItem |
| DELETE | `/playlists/:id/items/:episodeId` | JWT | Owner + item exists | PlaylistItem |
| PATCH | `/playlists/:id/items/reorder` | JWT | Complete set, unique positions/episode IDs | PlaylistItem |
| GET/POST/PATCH/DELETE | `/api/v1/internal/rss/feed-sources[/:id]` | **None** | DTO/IDs | FeedSource |
| POST | `/api/v1/internal/rss/sync/:feedSourceId` | **None** | ID | FeedSource/Podcast/Episode |
| POST | `/api/v1/internal/rss/sync` | **None** | None | All FeedSources |
| GET | `/api/v1/internal/rss/status[/:feedSourceId]` | **None** | ID | FeedSource |

Important duplication: the RSS controllers declare `api/v1/internal/rss/...` while `AppModule` bootstrap sets global prefix `api/v1`. This should produce `/api/v1/api/v1/...`; a running route-map test is required before changing it.

## Frontend API consumers

- Auth: `apps/web/src/lib/auth.ts`
- API client: `apps/web/src/shared/lib/api-client.ts`
- Podcasts: `apps/web/src/lib/podcasts.ts`
- Episodes: `apps/web/src/lib/episodes.ts`
- Library: `apps/web/src/lib/library.ts`
- Playlists: `apps/web/src/features/playlists/services/playlists.ts`

## Dead/duplicate/mock candidates

- Legacy `components/ui`, `components/layout`, design-system primitives and feature-local markup coexist.
- Desktop navigation is implemented but not mounted by `AppShell`.
- `offline-library` is a placeholder.
- Community, creator, admin and most profile/immersive player data are mock-backed.
- Debug locale route may not receive expected headers.
- Internal RSS routes are exposed but have no frontend consumer found.

