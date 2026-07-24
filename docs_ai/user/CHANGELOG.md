# Changelog (user-facing)

Public “what’s new” summary for **M3U Tools**. Detailed engineering notes may live elsewhere in this docs package.

---

## 1.0.3

- **Memory** — large playlists stay smooth: channel list pages as you scroll; URL check and merge avoid loading full stream bodies into RAM.
- **Home** — leaner playlist cards; delete/undo without holding all channel data in memory.
- **DRM / Kodi** — edit `#KODIPROP` (Widevine, ClearKey, Adaptive license key, and more) in channel Fields; kept in sync with Raw and merge.
- **Import from URL** — a failed HEAD pre-check (e.g. HTTP 520) is only a warning; you can still Import and download the playlist.
- **Play Billing Library 8.3** — meets Google Play requirements (app minSdk remains 26).

---

## 1.0.2

- **Find & replace** — regex search with live preview; Pro: template library.
- **Playlist privacy (Pro)** — PIN lock; hide stream URLs until unlock.
- **Online export** — dpaste, Pastebin, pastee.dev, GitHub Gist (Pro account where required).
- **Online import (Pro)** — browse your pastes/gists and import.
- **Connected accounts (Pro)** — save service credentials in Settings.
- **Export** — clearer sheet; optional masked URLs.
- **Channel logos** — SVG support; tap to preview.
- **M3U comments** — `#` comment lines kept on import/edit/export.

---

Older versions: see in-app **Settings → About** or the app store listing.
