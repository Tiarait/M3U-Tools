# Parse & serialize

## Parser — `M3uParser`

Responsibilities:

- Parse full playlist text → channels + header-related data
- Parse single channel block (Raw tab validation)
- Extract `#KODIPROP` → `Channel.kodiProps`
- Sync structured fields into existing `rawBody` (`patchChannelIntoRaw` / `mergeChannelIntoRaw`)
- Preserve unknown `#EXTINF` attributes and non-managed middle lines
- Export helpers (`exportRawBlock`, `channelToRaw`, `withExtinfExtras`)

### Channel block shape

```text
#EXTINF:-1 tvg-id="..." group-title="...",Channel Name
#EXTVLCOPT:http-user-agent=...
#KODIPROP:inputstream.adaptive.license_type=...
http://example/stream.m3u8
```

Managed middle lines: UA/Referer VLCOPT, KODIPROP map, EXTGRP. Others remain as “preserved middle lines”.

### DRM

`ChannelDrm` lists known Adaptive keys; UI: `ChannelDrmEditor`. Clearing `kodiProps` removes `#KODIPROP` lines on save.

## Headers — `M3uHeaderEditor`

Edits `#EXTM3U` attributes, `#PLAYLIST`, EPG URLs, catchup defaults, custom extras, comment lines.

## Comments

Non-tag `#` comment lines are preserved in header/channel contexts where the editor supports them (see Help / parser tests).

## Tests

Unit coverage under `app/src/test/.../data/m3u/` — treat as executable specs when changing parser behavior.
