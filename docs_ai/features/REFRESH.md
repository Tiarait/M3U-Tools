# Refresh from source

For playlists imported from a **URL** (or otherwise refreshable source):

1. Fetch remote M3U text
2. Diff against local channels (`PlaylistRefreshDiff`)
3. Show `RefreshPreviewScreen` (added / removed / changed)
4. Apply with a mode, e.g. full replace, URLs only, add new only, URLs + add (exact enum in domain)

Parse issues and invalid remote files (missing `#EXTM3U`) fail before apply.

Use when a provider updates stream links without wanting a blind full overwrite — preview is the safety net.
