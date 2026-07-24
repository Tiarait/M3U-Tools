# Export pipeline

## Local export options

From playlist export sheet (UI):

| Action | Behavior |
|--------|----------|
| Save to file | Write M3U via SAF / target URI |
| Share | System share sheet |
| Copy as text | Clipboard (size limited by `DeviceMemoryBudget` / Binder caps) |
| Mask URLs | Optional privacy-friendly export |

Generation uses repository methods such as `generateM3u`, `exportToUri`, `exportGeneratedToUri` (exact names — check `PlaylistRepository`).

## Online export

Providers under `data/paste` + `data/remote` (dpaste, Pastebin, pastee.dev, GitHub Gist, …).

| Mode | Account |
|------|---------|
| Anonymous / public | Often allowed without Pro account |
| User’s private pastes with saved credentials | Pro + Accounts |

OAuth / API keys: see [../user/ONLINE_EXPORT_AND_ACCOUNTS.md](../user/ONLINE_EXPORT_AND_ACCOUNTS.md).

## Safety

- Warn before public anonymous uploads
- Never log stream URLs or API secrets
- Clipboard soft limits to avoid TransactionTooLarge / OOM
