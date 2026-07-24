# Architecture layers

## UI — `ua.tiar.m3ueditor.ui`

Compose Material 3 screens and reusable components.

| Area | Path (under `ui/`) | Role |
|------|--------------------|------|
| Home | `screens/PlaylistsScreen.kt`, `screens/playlists/` | Playlist cards, add/merge/import entry |
| Import URL | `screens/ImportUrlScreen.kt` | URL field, probe card, import |
| Detail | `screens/detail/main/PlaylistDetailScreen.kt` + `list/`, `topbar/`, `filter/`, `sheets/`, `channel/` | Channel browse/edit |
| Regex | `screens/RegexEditorScreen.kt` | Find/replace |
| Raw | `screens/RawTextScreen.kt` | Full playlist text |
| Refresh | `screens/detail/RefreshPreviewScreen.kt` | Diff before apply |
| Settings | `screens/SettingsScreen.kt`, `screens/settings/` | Theme, Support, Pro |
| Accounts | `screens/AccountsScreen.kt` | Connected paste/OAuth accounts (Pro) |
| Global UI | `global/`, `components/`, `theme/` | Snackbars, icons, theme |
| URL check host | `urlcheck/` | Session sheet + background task host |
| Privacy UI | `privacy/` (and related) | Unlock / mask flows |

UI should observe `StateFlow` / Compose state from ViewModels; side effects (import, delete, export) are ViewModel methods.

---

## ViewModels — `ua.tiar.m3ueditor.ui.viewmodel`

Hilt `@HiltViewModel` classes. Typical responsibilities: collect repository flows, hold sheet flags / selection, call repository suspend APIs, surface errors via `GlobalUiNotifier` or local state.

Notable ViewModels: `PlaylistsViewModel`, `PlaylistDetailViewModel`, `ImportUrlViewModel`, `UrlCheckViewModel`, `SettingsViewModel`, `AccountsViewModel`, `RegexEditorViewModel`, `PasteExportViewModel`, `OnlineImportViewModel`, …

---

## Domain — `ua.tiar.m3ueditor.domain`

| Kind | Examples |
|------|----------|
| Models | `Channel`, `Playlist`, `ChannelStatus`, `PlaylistPrivacyMode`, `ImportPlaylistResult`, `PlaylistUrlProbeResult`, `UrlCheckConfig`, … |
| Repositories (interfaces) | `PlaylistRepository`, `RemoteAccountRepository` |

Domain stays free of Android framework types where practical (Activity is an exception at billing/UI boundaries).

---

## Data — `ua.tiar.m3ueditor.data`

| Subpackage | Responsibility |
|------------|----------------|
| `repository/` | `PlaylistRepositoryImpl` — main orchestration |
| `db/` | Room database, DAOs, entities, migrations |
| `mappers/` | Entity ↔ domain |
| `m3u/` | Parser, header editor, merge/refresh/reorder logic, DRM helpers |
| `network/` | `PlaylistUrlProbe`, `UrlProber`, safety interceptor |
| `urlcheck/` | Session manager, pause controller |
| `regex/` | Replace engine |
| `paste/`, `remote/`, `oauth/` | Online export/import providers |
| `settings/` | DataStore-backed app settings |

---

## App shell

| Class | Role |
|-------|------|
| `M3UEditorApp` | `@HiltAndroidApp`, WorkManager config, Coil SVG loader |
| `MainActivity` | Compose root, billing `start()`, OAuth redirects, share/open M3U intents, hosts for privacy + URL-check overlays |

---

## Persistence split

| Store | What |
|-------|------|
| Room `m3u_editor.db` | Playlists metadata, channels (incl. optional `rawBody`), recent URLs, remote account rows |
| `filesDir/playlists/{id}.m3u` | Full playlist text on disk |
| DataStore | App settings |
| EncryptedSharedPreferences | Account credentials, privacy PINs |

See [../data/README.md](../data/README.md).
