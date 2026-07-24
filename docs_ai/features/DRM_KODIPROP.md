# DRM / `#KODIPROP`

## Purpose

Kodi InputStream Adaptive and many IPTV clients read DRM parameters from `#KODIPROP:key=value` lines between `#EXTINF` and the stream URL.

## App support

| Layer | Behavior |
|-------|----------|
| Parse | Lines → `Channel.kodiProps` |
| DB | Stored inside `rawBody` (no separate column) |
| Edit UI | `ChannelDrmEditor` — Adaptive, manifest/license type, license key, drm_legacy, cert, mimetype, custom props |
| Save | Props synced into `rawBody` |
| Merge | Supplement missing keys; identity compare includes props |
| Merge load | Must use **full entities**, not list rows |

## Known keys

See `ChannelDrm` (`PROP_LICENSE_KEY`, `PROP_LICENSE_TYPE`, …). Non-managed keys stay in “Other #KODIPROP”.

## Tests

`M3uParserTest` DRM round-trip; `PlaylistMergeLogicTest` kodiProps supplement/skip.
