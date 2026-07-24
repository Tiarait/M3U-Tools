# Threat model (draft)

Scope: **M3U Tools** Android client as shipped. Not a formal audit — a living map of assets, attackers, and mitigations already in code or still open.

## Assets

| Asset | Sensitivity | Where it lives |
|-------|-------------|----------------|
| Playlist metadata | Low–medium | Room |
| Stream URLs / credentials in M3U | **High** | Room `channels.url` / `rawBody`, on-disk `.m3u` |
| `#KODIPROP` license keys | **High** | Inside `rawBody` / file |
| Account API tokens / OAuth refresh | **High** | EncryptedSharedPreferences |
| Privacy PIN | High | EncryptedSharedPreferences |
| Developer BuildConfig keys | Medium | APK (extractable) |
| Purchase entitlement | Medium | Play Billing / flavor |

## Trust boundaries

```text
┌──────────── Device (user) ────────────┐
│  UI → Repository → Room / filesDir     │
│  Encrypted prefs (tokens, PIN)         │
└───────────┬────────────────────────────┘
            │ HTTPS
┌───────────▼────────────────────────────┐
│  Paste / Dropbox / GitHub / IPTV hosts │
│  Google Play Billing / AdMob           │
└────────────────────────────────────────┘
```

There is **no** M3U Tools backend that stores user playlists.

## Adversaries (simplified)

| Adversary | Goal | Notes |
|-----------|------|--------|
| Curious local user / malware on device | Read playlists, tokens | Full disk access beats app sandbox; encryption helps casual extraction |
| Network attacker (MITM) | Intercept tokens / streams | Rely on TLS + system CA store (no pinning today) |
| Malicious playlist URL / SSRF | Hit localhost / cloud metadata via import/refresh | Mitigated by `UrlSafety.validateRemoteFetch` |
| Accidental public paste | Leak stream URLs | UI warnings; prefer secret/private upload modes |
| Modified APK | Fake Pro / steal keys | Play integrity not documented here; BuildConfig keys are public-ish by nature |

## Mitigations in place

| Risk | Mitigation |
|------|------------|
| SSRF via import/refresh/probe | `UrlSafety.validateRemoteFetch` — no private/link-local hosts |
| LAN IPTV streams | `validateStreamUrl` **allows** private hosts (intentional) |
| Token theft from plaintext prefs | `RemoteAccountCredentialStore` + EncryptedSharedPreferences |
| PIN for privacy | Encrypted storage; UI gates (`PrivacyProtectedAction`) |
| Public upload accidents | Warning dialogs before anonymous public paste |
| Huge clipboard crash | Size budgets (`DeviceMemoryBudget`) |
| Binder / CursorWindow OOM | Paging, lean projections, batched queries |

## Residual risks / open

| Item | Status |
|------|--------|
| Certificate pinning | Not implemented |
| Backup extraction (ADB backup / cloud backup of app data) | Depends on backup rules / device; see [BACKUP_AND_TLS.md](BACKUP_AND_TLS.md) |
| Stream URLs in logcat | Avoid logging; verify when adding features |
| Exported file left on shared storage | User responsibility; offer mask URLs |
| Dropbox UI currently disabled | `RemoteAccountType.DROPBOX.isEnabledInUi == false` — code path exists, UI hidden |
| Developer keys in APK | Expected for Pastebin anonymous / OAuth client id; rotate if abused |

## Secure development rules

1. Never commit `gradle.properties.local` or real tokens into git / `docs_ai`.
2. New remote fetch paths must call `UrlSafety` (correct variant).
3. New secrets → encrypted store, not Room text columns.
4. Export/share paths should consider mask-URLs for privacy mode playlists.

Related: [SECURITY.md](SECURITY.md), [../user/ONLINE_EXPORT_AND_ACCOUNTS.md](../user/ONLINE_EXPORT_AND_ACCOUNTS.md).
