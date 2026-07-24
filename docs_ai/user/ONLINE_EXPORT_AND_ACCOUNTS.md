# Online export & connected accounts

This guide explains **when you need your own API key or token**, and **when the app works without any setup**.

> **Short answer:** For quick public sharing, use **dpaste** or **Pastebin (public)** — no account in the app.  
> Add an account in **Settings → Accounts** (Pro) only when you want uploads **to your** Paste.ee, GitHub, private Pastebin, or Dropbox (when shown).

> **Note:** Developer build keys (`PASTEBIN_DEV_KEY`, etc.) are configured by the app publisher in the release APK — end users do **not** create those. You only add **your** personal tokens in **Settings → Accounts** when a feature asks for them.

---

## Two kinds of keys

| Kind | Who creates it | Stored where | User action |
|------|----------------|--------------|-------------|
| **App developer key** | M3U Tools publisher | Inside the app build | **None** — already included when the feature works |
| **Your personal token** | You, on the service website | Encrypted on your phone only | Add once in **Settings → Accounts** |

Your tokens **never leave your device** except when calling the service API. There is no M3U Tools cloud account for playlists.

---

## Service-by-service

### dpaste — no setup

- **Account in app:** not needed  
- **API key:** not needed  
- **What you get:** public link on dpaste.com (expires after ~30 days)  
- **Pro:** not required for export (anyone can use)

---

### Pastebin — public works without your key

| Mode | Account in app | Your Pastebin key |
|------|----------------|-------------------|
| **Public (anonymous)** | No | No — the app uses a developer API key baked into the build (when configured) |
| **Your account** (unlisted/private) | Yes (Pro) | Yes — sign in with Pastebin username and password in the app |

**If public Pastebin is disabled** in your build (“Pastebin is not configured”), use **dpaste** instead.

#### Optional: Pastebin account (Pro)

1. Create a free account at [pastebin.com](https://pastebin.com/signup) (if you do not have one).  
2. In M3U Tools: **Settings → Accounts → Add → Pastebin** — enter your **username and password**.  
3. The app obtains a user API key via Pastebin’s API login and stores it encrypted on your device.

> **Note:** Pastebin does not show the user key on a website — only via API login.

---

### Paste.ee (pastee.dev) — your API key required

Use [pastee.dev](https://pastee.dev/). Paste.ee does not offer anonymous API uploads.

1. Sign in at [pastee.dev](https://pastee.dev/).  
2. Open [pastee.dev/account/api](https://pastee.dev/account/api).  
3. Create an API key.  
4. **Settings → Accounts → Add → Paste.ee** — paste the key (validated on save).

---

### Dropbox — sign in with OAuth (Pro)

When enabled in the app UI, uploads go to folder **`/M3U Tools/`** in your Dropbox and return a **share link**. Tap **Sign in with Dropbox** in **Settings → Accounts** — you do not create a Dropbox developer app yourself.

> Some builds hide Dropbox in the UI until the Dropbox app listing is approved. If you do not see Dropbox, use GitHub Gist or a paste service instead.

### GitHub Gist — GitHub device flow (Pro)

Creates a gist with your playlist. Choose **public** or **secret** when exporting.

1. **Settings → Accounts → GitHub Gist → Connect GitHub**
2. Enter the code shown in the app at [github.com/login/device](https://github.com/login/device)
3. Approve access (gist scope)
4. Account is saved automatically

Manual Personal Access Token is only a fallback when OAuth is not configured in the build.

---

## Export flow summary

```
Export → Upload online
├── dpaste          → always works, public link
├── Pastebin        → public without account OR your account (Pro)
├── Paste.ee        → needs saved account (Pro)
├── GitHub Gist     → needs saved account (Pro), public or secret
└── Dropbox         → needs saved account (Pro), when shown in UI
```

---

## Security tips

- Use tokens with **minimum permissions** (GitHub: `gist` only).  
- Revoke tokens you no longer use on the provider’s website.  
- Deleting an account in M3U Tools removes the token from your phone only — it does **not** delete files/gists already uploaded.  
- Playlists may contain sensitive stream URLs. Prefer **secret/private** options when available.

---

## For app publishers / developers (build keys)

Only relevant if you build M3U Tools from source:

| Property | Purpose |
|----------|---------|
| `PASTEBIN_DEV_KEY` | Pastebin **developer** API key for anonymous public paste |
| `DROPBOX_APP_KEY` | Dropbox **app key** for OAuth sign-in |
| `GITHUB_OAUTH_CLIENT_ID` | GitHub OAuth app **client ID** for device flow |

See [../build/GRADLE_LOCAL_PROPERTIES.md](../build/GRADLE_LOCAL_PROPERTIES.md) and the repo file `gradle.properties.local.example`. **Do not commit real keys.**

---

## Related

- [USER_GUIDE.md](USER_GUIDE.md) — full app guide  
- [../features/ONLINE_PROVIDERS.md](../features/ONLINE_PROVIDERS.md) — engineering provider matrix  
- [PRIVACY.md](PRIVACY.md) — privacy policy  
