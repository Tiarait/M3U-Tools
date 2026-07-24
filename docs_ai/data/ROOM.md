# Room database

- Name: typically `m3u_editor.db`
- Class: `ua.tiar.m3ueditor.data.db.AppDatabase`
- Version: **11** (see [ROOM_SCHEMA.md](ROOM_SCHEMA.md) for columns)

For a full column list, use [ROOM_SCHEMA.md](ROOM_SCHEMA.md). This page stays high-level.

## Core entities

### `PlaylistEntity` → `playlists`

Metadata: title, source URL/URI, timestamps, channel count, privacy fields, `m3uDirty`, …

### `ChannelEntity` → `channels`

Per-channel structured columns + `rawBody` (may be blank in future phases). Indexed by `playlistId`, `orderIndex`, group, status for filters and paging.

### Supporting

- Recent import URLs
- Remote accounts (non-secret fields)

## DAOs

`ChannelDao` is central: list batches, paging sources, probe queries, bulk field updates, reorder, hidden flags, blank-`rawBody` counts, entity batches for merge (`getEntitiesByPlaylist`).

`PlaylistDao` — observe all, update counts, dirty flags.

## Migrations

All migrations are registered in Hilt/`AppModule` database builder. When changing schema:

1. Bump version
2. Add `Migration`
3. Update entities
4. Note in release docs if user-visible

## Mapping

`data.mappers.Mappers.kt`:

- `ChannelEntity.toDomain()` extracts `kodiProps` via `M3uParser.extractKodiProps(rawBody)`
- `ChannelListRow.toDomain()` leaves `rawBody` empty and `kodiProps` default empty — **do not merge/copy from list rows when DRM/raw must be preserved**
