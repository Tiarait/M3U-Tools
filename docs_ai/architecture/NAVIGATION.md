# Navigation

Defined in `ua.tiar.m3ueditor.ui.navigation.AppNavGraph` with route constants (e.g. `Routes`).

## Primary routes

| Route pattern | Screen | Notes |
|---------------|--------|--------|
| `playlists` | Playlists home | Start destination |
| `import_url` | Import from URL | |
| `playlist/{playlistId}` | Playlist detail | Main editing surface |
| `playlist/{playlistId}/raw` | Raw M3U text | Full file / generated modes |
| `playlist/{playlistId}/regex` | Regex editor | |
| `settings` | Settings | |
| `settings/accounts` | Accounts | Pro-gated in practice |

Refresh preview and many editors are **sheets / overlays** hosted from detail or global hosts, not always separate nav destinations.

## Intent entry

`MainActivity` handles:

- Open / share M3U → pending URI → import flow into a new or existing playlist path
- OAuth redirects for connected accounts (GitHub device flow; Dropbox OAuth exists in code but Dropbox is **hidden in UI** for now)

## Privacy gate

Some destinations/actions are wrapped with privacy unlock (`PrivacyProtectedAction`) when a playlist is PIN-locked (Pro). Unlock UI sits above the nav graph via a host composable.

## URL check host

`BackgroundTasksHost` / session sheet can appear over the current screen while WorkManager runs checks — not a nav route.
