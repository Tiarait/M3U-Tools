# M3U Tools — documentation

Public documentation for **M3U Tools**, an Android IPTV playlist editor (M3U / M3U8).

This package is meant to be published on its own (GitHub Pages, wiki, DeepWiki, or a `docs/` site). It covers **end users**, **contributors**, and **AI assistants**.

> **Note:** Publishing this folder does **not** by itself open-source the app. App source, license, and store listing are separate decisions.

---

## Start here

| Audience | Start here |
|----------|------------|
| **End users** | [user/USER_GUIDE.md](user/USER_GUIDE.md) · [user/FAQ.md](user/FAQ.md) |
| **What’s new** | [user/CHANGELOG.md](user/CHANGELOG.md) |
| **Privacy** | [user/PRIVACY.md](user/PRIVACY.md) |
| **Online paste / accounts** | [user/ONLINE_EXPORT_AND_ACCOUNTS.md](user/ONLINE_EXPORT_AND_ACCOUNTS.md) |
| **AI / wiki indexers** | [FOR_AI.md](FOR_AI.md) |
| **Engineers** | [OVERVIEW.md](OVERVIEW.md) · [architecture/README.md](architecture/README.md) |
| **Build from source** | [build/SETUP.md](build/SETUP.md) |
| **Doc status** | [STATUS.md](STATUS.md) |

---

## Folder map

```
docs_ai/
├── README.md                 ← you are here
├── FOR_AI.md                 indexing rules for assistants
├── OVERVIEW.md               product + tech snapshot
├── STATUS.md                 completeness / gaps
├── user/                     end-user guide, FAQ, privacy, changelog
├── architecture/             layers, flows, security, memory
├── build/                    setup, flavors, local secrets
├── data/                     Room, files, settings
├── pipeline/                 import, parse, export
├── features/                 feature engineering notes
├── monetization/             Pro, billing, ads
├── i18n/                     locales
├── testing/                  tests
├── contributing/             how to extend these docs
├── assets/screenshots/       screenshot checklist (+ optional PNGs)
└── OSS_README_DRAFT.md       draft for a future app-repo README
```

---

## Project snapshot

| | |
|--|--|
| **Product** | M3U Tools |
| **Platform** | Android (Jetpack Compose, Material 3) |
| **Namespace** | `ua.tiar.m3ueditor` |
| **minSdk / targetSdk** | 26 / 36 |
| **Flavors** | `free`, `pro` |
| **applicationId** | `ua.tiar.m3utools` / `ua.tiar.m3utools.pro` |
| **Data** | On-device (Room + files); no mandatory account |

---

## Publishing this folder

You can copy or host **`docs_ai/`** as a standalone documentation site. Prefer keeping relative links inside the package.

**Do not upload:** macOS `.DS_Store`, local editor junk, or any file with real API keys.

Optional later (not required to publish docs):

- Real PNGs under `assets/screenshots/`
- Open-sourcing the app + root `README.md` / `LICENSE` (see `OSS_README_DRAFT.md`)
