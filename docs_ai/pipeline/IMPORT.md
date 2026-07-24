# Import pipeline

## Entry points

| Source | UI / API |
|--------|----------|
| HTTP(S) URL | `ImportUrlScreen` → `ImportUrlViewModel.import` → `PlaylistRepository.importFromUrl` |
| Local file / SAF | Add playlist sheet / picker → `importFromUri` |
| Empty playlist | Creates playlist with no channels |
| Share / Open intent | `MainActivity` pending URI → import |
| Online pastes (Pro) | `OnlineImportSheet` → fetch text → `importFromText` |

## Import from URL (important behavior)

1. **Format validation** via `UrlSafety` (http/https, SSRF-ish rejection for local/metadata IPs, etc.)
2. **Advisory probe** (`PlaylistUrlProbe`): HEAD, then ranged GET fallback if HEAD fails (405/520/…)
3. Probe failures are **warnings** — Import stays enabled
4. Actual download is a **GET**; HTTP errors surface only here
5. Parse → insert playlist + channels → write `.m3u` file → remember URL in recent list

See also [../user/USER_GUIDE.md](../user/USER_GUIDE.md) and [../user/CHANGELOG.md](../user/CHANGELOG.md) (1.0.3 import HEAD note).

## Parse issues

`ImportPlaylistResult.parseIssues` may list skipped/invalid blocks; UI can show via `GlobalUiNotifier.showParseIssues`.

## After import

User lands on playlist detail (`playlist/{id}`). Home card shows denormalized `channelsCount`.
