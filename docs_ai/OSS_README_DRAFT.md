# OSS README draft (for open-sourcing the **app**)

> Use this only when you open-source the **code repository**.  
> The public **documentation package** is already this folder — publish `docs_ai/` without promoting this draft.

> Links inside the fenced block below assume this text lives at the **repository root** (as `README.md`), not inside `docs_ai/`.  
> Secrets and private backlog stay out of any public README.

---

```markdown
# M3U Tools

Android editor for IPTV playlists (M3U / M3U8).

Import from URL or file, edit channels (fields + raw), preserve `#KODIPROP` and unknown tags, check stream URLs, refresh from source, merge lists, and export locally or to paste services.

**Privacy:** playlist data stays on the device. Optional Pro unlocks unlimited playlists, privacy PIN, regex templates, and connected accounts.

## Status

- Platform: Android (minSdk 26)
- UI: Jetpack Compose
- License: _TBD before publish_
- Issues / contributions: _TBD_

## Build

1. Open the project in Android Studio.
2. Copy `gradle.properties.local.example` → `gradle.properties.local` and fill optional keys.
3. Assemble:

```bash
./gradlew :app:assembleFreeDebug
./gradlew :app:assembleProDebug
```

Flavors: `free` (`ua.tiar.m3utools`), `pro` (`ua.tiar.m3utools.pro`).

Optional BuildConfig keys (never commit real values): `PASTEBIN_DEV_KEY`, `DROPBOX_APP_KEY`, `GITHUB_OAUTH_CLIENT_ID`.

## Documentation

| Doc | Audience |
|-----|----------|
| [docs_ai/user/USER_GUIDE.md](docs_ai/user/USER_GUIDE.md) | End users |
| [docs_ai/user/FAQ.md](docs_ai/user/FAQ.md) | FAQ |
| [docs_ai/user/CHANGELOG.md](docs_ai/user/CHANGELOG.md) | Changelog |
| [docs_ai/](docs_ai/) | Architecture & contributor map |
| [docs_ai/user/PRIVACY.md](docs_ai/user/PRIVACY.md) | Privacy policy |

## Architecture (one liner)

Compose UI → Hilt ViewModels → `PlaylistRepository` → Room + `filesDir/playlists/{id}.m3u` + OkHttp; URL checks via WorkManager.

See [docs_ai/OVERVIEW.md](docs_ai/OVERVIEW.md).

## Contributing

_TBD — link CONTRIBUTING.md when ready. Until then, architecture lives under `docs_ai/`._

## Disclaimer

Not affiliated with playlist providers. Use only with content you have rights to access.
```

---

## Checklist before making this real

- [ ] Choose LICENSE
- [ ] Scrub git history of any leaked keys
- [ ] `gradle.properties.local.example` keeps empty placeholders only
- [ ] Confirm Dropbox UI policy (hidden vs documented) — already noted in `docs_ai/user/`
- [ ] Public issue tracker / Code of Conduct if desired
- [ ] Promote this draft → root `README.md` (replace TBD sections)
