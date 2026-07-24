# App private file layout

Under `Context.filesDir` (and related):

| Path | Purpose |
|------|---------|
| `playlists/{playlistId}.m3u` | Canonical playlist text |
| `playlist_trash/{id}_{timestamp}.m3u` | Delete-undo snapshot until restore/discard |
| (DataStore) `app_settings` | Preferences — not under filesDir tree, but app data |
| EncryptedSharedPreferences | Account tokens, privacy PINs (AndroidX security) |

Room DB file name: `m3u_editor.db` (plus WAL/SHM) in the database domain.

## Cloud backup vs device transfer

| Path | Cloud backup | Device-to-device transfer |
|------|--------------|---------------------------|
| `m3u_editor.db*` | Excluded | Included |
| `playlists/` | Excluded | Included |
| DataStore settings | Included (default) | Typical include |

See [../architecture/BACKUP_AND_TLS.md](../architecture/BACKUP_AND_TLS.md).

## Temp files

URL-check large id lists may write a short-lived file whose path is passed as WorkManager `channel_ids_file`; the worker deletes it when finished.
