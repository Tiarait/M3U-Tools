# Paging & memory strategy

How large playlists stay responsive (app **1.0.3+**). Related: [MEMORY_BUDGETS.md](../architecture/MEMORY_BUDGETS.md).

## What loads when

| Data | Where | When loaded |
|------|--------|-------------|
| Playlist metadata | Room `playlists` | `observePlaylist(id)` — no channels |
| Channels for browse UI | `ChannelListRow` via **Paging 3** | `observeFilteredChannelsPaged` (pageSize ~50) |
| COUNT for FastScroll / empty | Room | `observeFilteredChannelCount` |
| Sort / reorder | one-shot `getChannelListForReorder()` | Only while sort sheet is open |
| URL check / merge identity | `ChannelProbeRow` / `ChannelListRow` | No `rawBody` in RAM |
| URL-check session sheet | Paging by session ids / status | `observeUrlCheckSessionChannelsPaged` |
| Adaptive limits | `DeviceMemoryBudget` | Clipboard / import / URL parallelism / export batch from heap + availMem |
| `rawBody` per channel | Room column | Only point-read: edit / raw / fields sync |
| Source M3U file | `filesDir/playlists/{id}.m3u` | Export, raw viewer, refresh |

**Win:** browse keeps only visible pages in RAM; heavy ops avoid `rawBody`; limits scale with device (clipboard still capped by Binder ~900 KB).

## `rawBody` rule

- **Never** put `rawBody` in list projections or list RAM.
- List cards use `ChannelListRow` (card fields only).
- Raw edit: `loadRawBodyForChannel(id)` — one row.
- Export: `channelToRaw()` from fields or existing `rawBody`.

Possible future: stop writing `rawBody` on import and read segments from the `.m3u` file (not required for current behavior).

## Browse vs reorder

| Mode | Source | Paging |
|------|--------|--------|
| Browse | `observeFilteredChannelsPaged` | Yes |
| Sort / reorder / set position | in-memory `draggableChannels` | No |
| URL-check sheet | `observeUrlCheckSessionChannelsPaged` | Yes |

Browse always `ORDER BY orderIndex`. Filters (group, search, status, hidden) are SQL `WHERE`.

## FastScroll

`enablePlaceholders = true` so `itemCount` matches full filtered COUNT. `peek` / `scrollToItem` must tolerate unloaded slots (placeholders / clamp).

## Delete undo

Deleted playlist channel payloads may spill to `filesDir/playlist_trash/` so undo does not keep full lists in heap.
