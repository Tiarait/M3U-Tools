# Product overview — M3U Tools

**M3U Tools** is an Android application for importing, editing, organizing, and exporting IPTV playlists in **M3U / M3U8** format.

Play listing style name: *M3U Tools: IPTV Playlist Editor*.

---

## Problem it solves

IPTV providers and community playlists ship large `.m3u` files that are awkward to edit in a text editor: thousands of channels, inconsistent naming, DRM/`#KODIPROP` blocks, catchup tags, and remote URLs that change. M3U Tools gives a structured editor that still **preserves source formatting** where possible (patch existing blocks instead of blindly rewriting).

---

## Design principles

1. **Source fidelity** — Unknown `#EXTINF` attributes, middle lines (`#KODIPROP`, `#EXTVLCOPT`, comments), and header extras are kept when editing via Fields.
2. **Fields + Raw** — Structured forms for common fields; Raw tab / raw screen when full control is needed.
3. **Large playlists** — Browse with **Paging 3** and lean DB projections (no `rawBody` in list RAM). Sort/reorder loads a full list only while that mode is open.
4. **On-device data** — Playlists live in Room + files under the app private directory. No mandatory account.
5. **Optional Pro** — Free tier with playlist limits and ads; Pro unlocks unlimited lists, privacy, regex templates, connected accounts, etc.

---

## Main user journeys

```text
Add playlist (URL / file / empty / share intent)
        ↓
Playlist detail (paged channel list)
        ↓
Edit channel / header / bulk / regex / DRM
        ↓
Export (file / share / copy / online paste) or Refresh from source
```

Supporting journeys: URL check (background WorkManager), merge playlists, find duplicates, privacy lock (Pro), online import of own pastes (Pro).

---

## Tech stack (high level)

| Area | Choice |
|------|--------|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| DI | Hilt |
| DB | Room (KSP) |
| Lists | Paging 3 |
| Background | WorkManager (`UrlCheckWorker`) |
| Network | OkHttp (+ safety interceptor) |
| Images | Coil (+ SVG) |
| Settings | DataStore |
| Secrets (accounts) | EncryptedSharedPreferences |
| Monetization | Play Billing Library 8.x, AdMob + UMP (free) |

---

## Package root

All application code lives under:

`ua.tiar.m3ueditor`

Important entry points:

| Entry | Class |
|-------|--------|
| Application | `M3UEditorApp` |
| Activity | `MainActivity` |
| Navigation | `ui.navigation.AppNavGraph` |
| Playlist hub | `domain.repository.PlaylistRepository` → `data.repository.PlaylistRepositoryImpl` |

---

## Flavors

| Flavor | `applicationId` | `BuildConfig.IS_PRO` |
|--------|-----------------|----------------------|
| `free` | `ua.tiar.m3utools` | `false` |
| `pro` | `ua.tiar.m3utools.pro` | `true` |

Debug builds append `.debug`. The **pro** flavor always has Pro access; the **free** flavor unlocks Pro via Play Billing entitlement.

Details: [build/FLAVORS.md](build/FLAVORS.md), [monetization/README.md](monetization/README.md).

---

## Versioning

Version name/code are defined in `app/build.gradle.kts` (`versionMajor` / `versionMinor` / `versionPatch`). User-facing changelog: [user/CHANGELOG.md](user/CHANGELOG.md).
