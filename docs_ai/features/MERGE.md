# Merge playlists

`PlaylistRepository.mergePlaylists` + `PlaylistMergeLogic`:

| Decision | Meaning |
|----------|---------|
| SKIP | Effectively identical (incl. `kodiProps`) |
| SUPPLEMENT | Same identity (name+url), fill blank fields / missing KODIPROP |
| COPY | New channel or important conflict |

**Important:** merge must load **full `ChannelEntity`** rows so `rawBody` / DRM survive. List projections alone are insufficient.

Header lines can be supplemented separately (`supplementHeader`).
