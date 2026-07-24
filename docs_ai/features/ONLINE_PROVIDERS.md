# Online providers matrix

Engineering view of paste/cloud integrations. User-facing setup: [../user/ONLINE_EXPORT_AND_ACCOUNTS.md](../user/ONLINE_EXPORT_AND_ACCOUNTS.md).

## Account types

Enum: `ua.tiar.m3ueditor.domain.model.RemoteAccountType`

| Type | UI enabled | Auth | Export | Import own items | Pro for saved account |
|------|------------|------|--------|------------------|------------------------|
| `DPASTE` | Yes | None (anon) or token+user id | Public paste | List with account | Account optional |
| `PASTEBIN` | Yes | Anon via **dev key**; or user login → user key | Public anon / private with account | With account | Account = Pro |
| `PASTE_EE` | Yes | Application API key | With account | With account | Yes |
| `GITHUB_GIST` | Yes | Device OAuth (or PAT fallback) | Public/secret gist | List gists | Yes |
| `DROPBOX` | **No** (`isEnabledInUi=false`) | OAuth PKCE | `/M3U Tools/` + share link | — | Yes (when re-enabled) |

`uiEntries` filters out disabled types — keep this doc in sync if Dropbox returns to UI.

## Code map

| Layer | Location |
|-------|----------|
| Paste HTTP | `data/paste/DpasteApi`, `PastebinApi`, `PasteEeApi`, `PasteExportRawUrl` |
| Remote HTTP | `data/remote/DropboxApi`, `GitHubGistApi` |
| OAuth | `data/oauth/DropboxOAuthClient`, `GitHubDeviceOAuthClient`, `RemoteOAuthCoordinator`, `OAuthPkce` |
| Credentials | `data/remote/RemoteAccountCredentialStore` |
| Repository | `RemoteAccountRepository` / `RemoteAccountRepositoryImpl` |
| Export VM | `PasteExportViewModel` |
| Import VM | `OnlineImportViewModel` |
| Accounts UI | `AccountsScreen`, `AddRemoteAccountSheet` |

## BuildConfig / local properties

| Property | BuildConfig field | Purpose |
|----------|-------------------|---------|
| `PASTEBIN_DEV_KEY` | same | Anonymous Pastebin |
| `DROPBOX_APP_KEY` | same | Dropbox OAuth app key |
| `GITHUB_OAUTH_CLIENT_ID` | same | GitHub device flow |

Empty values → feature shows “not configured” / OAuth unavailable. **Never** put real values in docs or git.

## Auth details (short)

| Provider | How credentials are obtained |
|----------|------------------------------|
| Pastebin account | Username + password → API login → store **user key** (not password long-term) |
| dpaste account | API token + numeric user id (for listing) |
| pastee.dev | Application key from site |
| GitHub | Device flow → access token (`gist` scope); manual PAT fallback if client id missing |
| Dropbox | Browser OAuth → access/refresh in encrypted store; redirect `m3utools://oauth/dropbox` |

## Export decision tree

```text
Upload online
├── dpaste ……………… anon OK (free)
├── Pastebin public ……… anon if PASTEBIN_DEV_KEY set
├── Pastebin private …… Pro account
├── Paste.ee …………… Pro account
├── GitHub Gist ………… Pro account (public or secret)
└── Dropbox …………… Pro account (UI currently hidden)
```

## Security reminders

- Tokens stay on device except HTTPS calls to that provider.
- Deleting an account in-app does **not** delete remote pastes/gists/files.
- Prefer secret/private when playlists contain paid stream URLs.
- Minimum scopes (GitHub: `gist` only).
