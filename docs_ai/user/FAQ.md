# FAQ — M3U Tools

Short answers for end users and AI assistants. Details: [USER_GUIDE.md](USER_GUIDE.md).

## General

**What is M3U Tools?**  
An Android editor for IPTV playlists (M3U/M3U8). It does not play video itself (you can open a stream URL in an external player).

**Do I need an account?**  
No. Playlists stay on your device. Optional Google Play purchase unlocks Pro. Optional paste/cloud accounts are only for online upload/import features.

**Is my playlist uploaded to M3U Tools servers?**  
No. There is no M3U Tools playlist cloud. Network is used only for features you start (import URL, refresh, URL check, logos, ads, billing, paste services you choose).

## Import

**Import shows a warning (HTTP 520 / HEAD failed). Can I still import?**  
Yes. The pre-check is advisory. Tap **Import**; real errors appear only if the download fails.

**Some channels were skipped on import.**  
A dialog may list parse issues. Valid channels are still saved.

## Editing

**Where do I set Widevine / ClearKey / license URL?**  
Channel edit → **DRM / Kodi** (`#KODIPROP`), or Raw tab.

**Will editing Fields wipe unknown M3U tags?**  
The app tries to preserve unknown `#EXTINF` attributes and non-managed middle lines. Prefer Raw for unusual provider lines.

## URL check

**Why don’t I get a notification when URL check finishes?**  
Checks run in-app. Use the URL check button/FAB to open the session panel.

**LAN / local IPTV URLs?**  
Stream URL check allows private hosts. Importing a *playlist file* from a private URL is blocked for safety (SSRF protection).

## Pro / free

**How many playlists on free?**  
Up to 6. Playlists 4–6 may ask for a short rewarded ad. Unlimited on Pro.

**Forgot privacy PIN?**  
No recovery. Delete the playlist and import again.

## Export / online

**Do I need Pro for dpaste?**  
No for anonymous public upload.

**Pastebin public upload fails (“not configured”).**  
That build has no Pastebin developer key. Use dpaste or a Pro account path.

**Is Dropbox missing?**  
Some builds hide Dropbox until the provider listing is approved. Use Gist or paste services.

## Privacy / backup

**Are playlists in Google cloud backup?**  
By default the app excludes the playlist database and `playlists/` files from cloud backup. Device-to-device transfer can still move your data. See [PRIVACY.md](PRIVACY.md).

## Support

**Contact:** Settings → About → Contact (`tiar.develop@gmail.com`).
