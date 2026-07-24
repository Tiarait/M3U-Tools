# Domain models

Package: `ua.tiar.m3ueditor.domain.model`

## Playlist

Logical playlist card / container.

Typical fields:

- `id`, `title`
- `sourceUrl` / `sourceUri` — origin for refresh / display
- `importedAt`, `channelsCount` (denormalized for home screen)
- `privacyMode`, `lockScope` — Pro privacy

Home screen observes playlists **without** loading channels.

## Channel

One stream entry after `#EXTINF` (+ middle lines + URL).

Important fields:

| Field | Notes |
|-------|--------|
| `name`, `url` | Required display / playback |
| `groupTitle`, `tvg*` | EPG / logo / grouping |
| `userAgent`, `referrer` | Often mirrored as `#EXTVLCOPT` |
| `isRadio`, `isHidden` | Flags |
| `orderIndex` | Sort order |
| `status`, `statusHttpCode` | URL check results |
| `rawBody` | Original/synced M3U block for this channel |
| `kodiProps` | Map of `#KODIPROP` keys; **not** a DB column — derived from / synced into `rawBody` |

## ChannelStatus

Enum used by URL check filters: `UNCHECKED`, `CHECKING`, `OK`, `ERROR`, `UNKNOWN`, …

## Other notable types

| Type | Role |
|------|------|
| `ImportPlaylistResult` | New playlist id + parse issues |
| `PlaylistUrlProbeResult` | Advisory pre-check for import URL |
| `PlaylistRefreshPreview` / apply modes | Refresh diff |
| `UrlCheckConfig` | Timeouts, HEAD-first, success mode |
| `PlaylistPrivacyMode` | None / URLs / Full |
