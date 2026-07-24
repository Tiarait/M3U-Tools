# Data layer

## Dual storage model

Each playlist is stored as:

1. **Room row** — metadata (`title`, sources, counts, privacy, `m3uDirty`, …)
2. **Channel rows** — structured fields + optional `rawBody` per channel
3. **File** — `context.filesDir/playlists/{playlistId}.m3u` — full M3U text

Edits update Room and patch/rebuild the file. Export prefers the synced file / generated text depending on dirty state and mode.

```text
PlaylistEntity ──1:N── ChannelEntity
       │
       └── file playlists/{id}.m3u
```

---

## Documents

| Doc | Topic |
|-----|--------|
| [DOMAIN_MODELS.md](DOMAIN_MODELS.md) | `Playlist`, `Channel`, statuses |
| [ROOM.md](ROOM.md) | Database overview, projections, migrations |
| [ROOM_SCHEMA.md](ROOM_SCHEMA.md) | Column-level schema (v11) |
| [PAGING_AND_MEMORY.md](PAGING_AND_MEMORY.md) | Paging 3, `rawBody`, FastScroll |
| [M3U_FILES.md](M3U_FILES.md) | On-disk file lifecycle |
| [FILE_LAYOUT.md](FILE_LAYOUT.md) | `filesDir` / trash / DB paths |
| [APP_SETTINGS.md](APP_SETTINGS.md) | DataStore preference keys |
| [PLAYLIST_REPOSITORY.md](PLAYLIST_REPOSITORY.md) | Repository API map |

---

## Lean projections (performance)

| Type | Use |
|------|-----|
| `ChannelListRow` | List UI / merge identity — **no** `rawBody` |
| `ChannelProbeRow` | URL check — id, url, UA, referrer only |
| Full `ChannelEntity` | Edit, export block, merge when DRM/raw must survive |

Paging: `observeFilteredChannelsPaged` with `enablePlaceholders = true` so FastScroll matches full filtered count.

Details: [PAGING_AND_MEMORY.md](PAGING_AND_MEMORY.md).

---

## Other tables

| Entity | Purpose |
|--------|---------|
| `RecentUrlEntity` | Recent import URLs |
| `RemoteAccountEntity` | Connected account metadata (secrets elsewhere) |
