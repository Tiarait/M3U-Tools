# Room schema (v11)

Source of truth: `AppDatabase` (`version = 11`) and entity classes under `data.db.entities`.

## `playlists`

| Column | Type (logical) | Notes |
|--------|----------------|-------|
| `id` | Long PK auto | |
| `title` | String | |
| `sourceUrl` | String? | Remote origin |
| `sourceUri` | String? | Local/content URI |
| `importedAt` | Long | Epoch ms |
| `channelsCount` | Int | Denormalized for home |
| `m3uDirty` | Boolean | File vs DB sync; default true |
| `privacyMode` | String | `PlaylistPrivacyMode.name` |
| `lockScope` | String | `PlaylistLockScope.name` |
| `maskUrls` | Boolean | **Deprecated** — use `privacyMode` |

## `channels`

| Column | Type (logical) | Notes |
|--------|----------------|-------|
| `id` | Long PK auto | |
| `playlistId` | Long | Indexed |
| `name` | String | |
| `url` | String | |
| `groupTitle` | String? | Indexed with playlistId |
| `tvgId` / `tvgName` / `tvgLogo` / `tvgCountry` / `tvgLanguage` | String? | |
| `userAgent` / `referrer` | String? | |
| `isRadio` | Boolean | |
| `orderIndex` | Int | Indexed with playlistId |
| `status` | String | `ChannelStatus.name`, default `UNCHECKED` |
| `statusHttpCode` | Int? | |
| `rawBody` | String | Channel M3U block; may be large |
| `isHidden` | Boolean | |

**Indices:** `playlistId`; `(playlistId, orderIndex)`; `(playlistId, groupTitle)`; `(playlistId, status)`.

**Not a column:** `kodiProps` — derived from `rawBody` at map-to-domain time.

## Other tables

- Recent import URLs (`RecentUrlEntity`)
- Remote accounts metadata (`RemoteAccountEntity`) — credentials **not** in Room

## Projections (not tables)

| Class | Omits |
|-------|--------|
| `ChannelListRow` | `rawBody` (+ used for list/paging) |
| `ChannelProbeRow` | Everything except id/url/UA/referrer |

## Migrations

Sequential `MIGRATION_1_2` … `MIGRATION_10_11` in `AppDatabase` companion. When documenting schema changes, bump this file’s version heading to match code.
