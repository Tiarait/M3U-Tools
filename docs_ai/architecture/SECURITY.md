# Security & safety notes

Not a full threat model — practical rules encoded in the app today.

## URL validation — `UrlSafety`

| API | Used for | Private/LAN hosts |
|-----|----------|-------------------|
| `validateRemoteFetch` | Import URL, refresh fetch, playlist probe, remote logos/CDN | **Blocked** (SSRF-style) |
| `validateStreamUrl` | Channel stream open / URL check | **Allowed** (LAN IPTV OK) |

Also: http(s) only; empty/invalid URI rejected. OkHttp uses `UrlSafetyInterceptor` for outbound calls that should honor remote-fetch rules.

## Data on device

| Data | Storage |
|------|---------|
| Playlists / channels | Room + private `filesDir` |
| Account credentials / PINs | EncryptedSharedPreferences |
| Settings | DataStore |

No mandatory cloud account. Export/share **leaves** the sandbox — offer URL masking when privacy matters.

## Network / paste

- Prefer HTTPS providers
- Warn before **public anonymous** uploads
- Do not log API tokens or full stream URLs
- BuildConfig keys come from local `gradle.properties.local` — never commit real values

## Billing / ads

- Entitlements from Play Billing; pro flavor forces `IS_PRO`
- Ads only on free; respect UMP consent where shown

## Clipboard

Large M3U copy is capped (`DeviceMemoryBudget` / Binder limits) to avoid crashes — not a confidentiality control, but a stability/safety measure.

## Follow-ups (later docs pass)

- Formal threat model (export leakage, backup extraction, WebView if any)
- Pinning / certificate discussion (currently system trust store)
