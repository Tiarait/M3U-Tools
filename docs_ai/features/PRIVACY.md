# Playlist privacy (Pro)

## Modes

Per-playlist privacy (see `PlaylistPrivacyMode` / lock scope):

- Lock opening the playlist behind a PIN
- Allow browse but **mask stream URLs** until unlock
- Re-lock on leave / background (settings)

## Storage

PINs and related secrets use **EncryptedSharedPreferences**. Playlist entity stores mode/scope flags only.

## UI

Privacy sheet from playlist menu; unlock overlays for protected actions (`PrivacyProtectedAction`: edit header, export, etc.).

Free users see the menu entry as an upsell to Pro.
