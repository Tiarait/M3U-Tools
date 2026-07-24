# Online accounts & cloud pastes

## Accounts (Pro)

`AccountsScreen` + `AccountsViewModel` + `RemoteAccountRepository`.

Supported service types: see **[ONLINE_PROVIDERS.md](ONLINE_PROVIDERS.md)** (Pastebin, pastee.dev, dpaste, GitHub Gist; Dropbox implemented but **hidden in UI** for now).

Credentials stored encrypted; account rows in Room.

## Online import

Browse own pastes/gists → import text as new playlist.

## Online export

Export sheet → upload to provider. Anonymous paths may work without a saved account; authenticated uploads need Pro + connected account.

## Configuration

API / OAuth keys via `gradle.properties.local` → BuildConfig. Documented for operators in [../user/ONLINE_EXPORT_AND_ACCOUNTS.md](../user/ONLINE_EXPORT_AND_ACCOUNTS.md).
