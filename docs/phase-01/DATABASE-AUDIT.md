# Database Audit

## Database and migration baseline

- PostgreSQL 16 is the local Compose database.
- Prisma 5.10.1 schema provider is PostgreSQL.
- Eight migration directories exist from 2026-07-16 through 2026-07-29.
- Migration validation against a clean database was not run because database tooling/dependencies were not complete in the audited workspace and no database was confirmed available.

## Model inventory

### User

- Fields: id, unique email, nullable name, password, nullable hashedRefreshToken, timestamps.
- Relations: Podcast owner, Playlist, UserSubscription, ListeningHistory, FavoriteEpisode.
- Deletion: cascades owned library/playlist relations; podcast owner is SetNull.
- Risks: refresh hash is one per user, enabling only a coarse session model; no locale, account status, deletion state, or export metadata.

### FeedSource

- Fields: id, type enum RSS, unique url, sync status enum, timestamps/error.
- Relations: one optional Podcast.
- Unique: url.
- Indexes: syncStatus, lastSyncedAt.
- Risk: no scheduler, lease/locking record, etag/last-modified, retry count, or ownership.

### Podcast

- Fields: id, title, unique rssUrl, description, website, artworkUrl, ownerId, feedSourceId, timestamps.
- Relations: optional owner, optional feed source, episodes/subscriptions.
- Unique: rssUrl, feedSourceId.
- Indexes: ownerId, feedSourceId.
- Cascades: feed source SetNull.
- Risks: imported podcasts receive synthetic local owners with known deterministic passwords in RSS persistence; owner-less or synthetic-owner semantics are unclear.

### Episode

- Fields: id, podcastId, title, description, guid, audioUrl, duration, publishedAt, timestamps.
- Relations: podcast, listening histories, playlist items, favorites.
- Indexes: podcastId, guid, audioUrl, podcast/publishedAt.
- Delete: restricted on podcast relation; library/playlist/favorite relations cascade on episode delete.
- Risks: guid is not podcast-scoped unique; no content hash, media size/type, processing state, or transcript.

### Playlist

- Fields: id, userId, title, description, imageUrl, isPublic, timestamps, deletedAt.
- Relation: user cascade, items cascade.
- Indexes: userId+updatedAt, isPublic+updatedAt.
- Risks: deletedAt is never used by remove(); public visibility has no public API.

### PlaylistItem

- Fields: id, playlistId, episodeId, position, timestamps.
- Unique: playlistId+episodeId, playlistId+position.
- Indexes: playlistId+position, episodeId.
- Cascades: both parent relations.
- Risk: position starts at 1 in UI/API but no service-level global invariant beyond payload checks.

### UserSubscription

- Unique user/podcast pair.
- Cascades user/podcast deletion.
- Indexes both sides.

### ListeningHistory

- Unique user/episode pair.
- Nullable positionSeconds, completed false default, lastPlayedAt.
- Cascades user/episode deletion.
- Index userId+lastPlayedAt.
- Risks: no progress update version, last writer wins, completion threshold not defined, no offline conflict record.

### FavoriteEpisode

- Unique user/episode pair.
- Cascades user/episode deletion.
- Index userId+savedAt.

## Missing models for Phase 01

- OfflineDownload / OfflineAsset with episodeId, userId, status, URI, bytes, checksum, MIME, expiresAt, retry state.
- EpisodeComment / EpisodeDiscussion with episodeId, userId, timestampSeconds, body, parentId, status, timestamps.
- Reply representation can use parentId or separate Reply model.
- Reaction with episode/comment, user, type, unique pair and moderation-safe semantics.
- Report with reporter, target, reason, status and resolution.
- ListenerPreference account-level.
- Session/revocation records if multi-session support is required.
- AccountDeletionRequest / AccountExportJob and privacy audit metadata.

## Migration risks

1. Migration 20260726062642 conditionally drops old foreign keys and renames legacy indexes. It should be tested from the exact historical database shape.
2. Migration 20260726090000 creates library tables, followed by compatibility migration 20260726062642.
3. Migration 20260727131752 drops and recreates subscription/history foreign keys and renames indexes.
4. `Episode.podcastId` was added required in migration 20260716204733; existing data requires a pre-migration backfill.
5. No rollback migrations or migration release procedure.

## Data integrity gaps

- No unique Episode GUID per podcast.
- No global episode identity beyond GUID/audio/title-date.
- No constraint for positionSeconds >= 0.
- No constraint completed consistency with duration.
- No tombstone policy for comments/deletion.
- No privacy retention fields or account deletion cascade documentation.

