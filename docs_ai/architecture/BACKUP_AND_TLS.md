# Backup & certificate pinning

## Android backup / cloud restore

Manifest (`AndroidManifest.xml`):

- `android:allowBackup="true"`
- `android:fullBackupContent="@xml/backup_rules"`
- `android:dataExtractionRules="@xml/data_extraction_rules"`

### What is excluded (cloud backup)

From `backup_rules.xml` / `data_extraction_rules` `<cloud-backup>`:

- Room DB: `m3u_editor.db` (+ `-shm` / `-wal`)
- On-disk playlists: `file` domain path `playlists/`

### Device-to-device transfer

`data_extraction_rules` `<device-transfer>` **includes** the DB and `playlists/` so the user can move their own data to a new phone. That is intentional and different from cloud backup.

### What else may still be cloud-backed

- DataStore preferences (theme, settings) — allowed
- Encrypted prefs / other files — re-check XML when adding sensitive paths
- Trash undo files under app storage — confirm location if hardening further

Privacy copy in Settings states playlist data is excluded from **cloud** backup by default — keep strings and XML aligned.

### Delete-undo “backup”

Separate from Android Backup: `DeletedPlaylistSnapshot` copies the playlist `.m3u` into  
`filesDir/playlist_trash/{playlistId}_{timestamp}.m3u` for in-app undo. Deleted on discard/restore.

See [../data/FILE_LAYOUT.md](../data/FILE_LAYOUT.md).

## TLS / certificate pinning

| Topic | Current state |
|-------|----------------|
| HTTPS | System trust store via OkHttp |
| Certificate pinning | **Not implemented** |
| Custom trusts | None |

**Rationale today:** IPTV hosts and paste CDNs use many certificates; pinning would break often. Residual MITM risk is accepted for a client that already sends stream URLs to user-chosen servers.

If pinning is added later: pin only first-party / known paste API hosts, never arbitrary stream URLs; document pin set rotation.

## Recommendations for OSS / hardening

1. Re-read `backup_rules` / `data_extraction_rules` whenever new sensitive files are added under `filesDir`.
2. Consider excluding `filesDir/playlists/` and trash explicitly if not already covered.
3. Do not log tokens or full M3U bodies.
4. Pinning optional and host-scoped only.
