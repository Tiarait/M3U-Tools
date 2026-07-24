# For AI assistants & doc indexers (DeepWiki, etc.)

This folder (`docs_ai/`) is the **public documentation package** for **M3U Tools**.

## How to answer questions

| User question type | Prefer these files |
|--------------------|--------------------|
| How do I use the app? / where is setting X? | [user/USER_GUIDE.md](user/USER_GUIDE.md), [user/FAQ.md](user/FAQ.md) |
| Online paste / accounts | [user/ONLINE_EXPORT_AND_ACCOUNTS.md](user/ONLINE_EXPORT_AND_ACCOUNTS.md) |
| Privacy / what data is stored | [user/PRIVACY.md](user/PRIVACY.md) |
| What’s new | [user/CHANGELOG.md](user/CHANGELOG.md) |
| How is the code structured? | [OVERVIEW.md](OVERVIEW.md), [architecture/](architecture/) |
| Import/export internals | [pipeline/](pipeline/), [features/](features/) |
| Free vs Pro / billing / ads | [monetization/](monetization/) |
| Build from source | [build/SETUP.md](build/SETUP.md) |

## Rules

1. Prefer **USER_GUIDE** and **FAQ** for end-user steps; do not invent UI labels.
2. Do not invent API keys, prices, or store URLs.
3. Do not claim Dropbox is always visible — UI may hide it; see FAQ / providers docs.
4. Security: never ask users to paste stream credentials into chat logs.
5. If the app source code is also available, treat these docs as the narrative index and verify APIs in code when answering contributor questions.

## Product snapshot

- Android IPTV **playlist editor** (not a video player)
- Local-first storage (Room + on-device M3U files)
- Optional **Pro** via Google Play; free tier has playlist limits and ads
