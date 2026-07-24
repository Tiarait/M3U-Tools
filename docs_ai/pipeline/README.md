# M3U pipeline

End-to-end flow of playlist bytes through the app.

```text
Source (URL / file / text / paste)
        ↓
   UrlSafety + fetch/read
        ↓
   M3uParser.parse
        ↓
   Room + playlists/{id}.m3u
        ↓
   Edit (fields / raw / bulk / regex / DRM)
        ↓
   Patch/rebuild file + DB
        ↓
   Export / share / online upload / refresh cycle
```

## Documents

| Doc | Topic |
|-----|--------|
| [IMPORT.md](IMPORT.md) | URL, file, empty, share, online |
| [PARSE_SERIALIZE.md](PARSE_SERIALIZE.md) | Parser, headers, KODIPROP |
| [EXPORT.md](EXPORT.md) | File, share, copy, paste services |

Also related feature docs: [../features/REFRESH.md](../features/REFRESH.md), [../features/MERGE.md](../features/MERGE.md).

## Key types

| Type | Package |
|------|---------|
| `M3uParser` | `data.m3u` |
| `M3uHeaderEditor` / `M3uHeaderLines` | `data.m3u` |
| `ChannelDrm` | `data.m3u` |
| `PlaylistUrlProbe` | `data.network` |
| `PlaylistMergeLogic` | `data.m3u` |
| `PlaylistRefreshDiff` | `data.m3u` |
| `RegexReplaceEngine` | `data.regex` |
