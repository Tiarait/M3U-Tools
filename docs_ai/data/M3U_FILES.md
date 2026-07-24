# On-disk M3U files

## Location

```text
{app filesDir}/playlists/{playlistId}.m3u
```

Created/updated by `PlaylistRepositoryImpl` during import, edit, refresh, merge, rebuild.

## Why keep a file?

1. Export and raw viewer can stream/read without re-serializing every channel from fields alone
2. Preserves header comments and layout better when using incremental patch APIs
3. Undo/delete snapshots and some large ops can be file-backed to reduce RAM

## Sync flag

Playlist entity field `m3uDirty` (name may vary — check entity) indicates Room and file may differ; repository rebuilds or patches until clean.

## Incremental patch vs full rebuild

| Situation | Approach |
|-----------|----------|
| Single channel edit, file layout known | Patch channel block in place |
| Reorder / large structural change / desync | Rebuild full M3U from channels (+ header) |
| Export | Prefer synced file body or `exportRawBlock` / generate |

Helpers live under `data.m3u` (`M3uFileEditor`, `M3uPlaylistBuilder`, parser export helpers).

## Security note

Files are in app-private storage. Exported/shared files leave the sandbox — optional URL masking exists for privacy.
