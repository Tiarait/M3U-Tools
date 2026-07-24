# Playlists (home)

## What users see

- Cards with title, channel count, source label (URL vs device)
- Filter: All / URL / Device
- Actions: open, duplicate, delete (confirm + undo), merge, privacy (Pro), add playlist

## Implementation notes

- Home observes **playlist metadata only** — no channel preload
- Delete undo uses **file-backed** snapshots where possible (avoid holding all `rawBody` in RAM)
- Busy overlays for long merge/duplicate/delete/restore
- Playlist add gated by free-tier limits (`PlaylistAddGateEvaluator`)

## Add playlist menu

URL import, file import, empty playlist, online import (Pro).
