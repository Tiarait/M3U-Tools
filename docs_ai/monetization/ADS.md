# Ads (free flavor)

Package: `ua.tiar.m3ueditor.ad`

| Piece | Role |
|-------|------|
| AdMob rewarded | Unlock playlist-add gate / session ad-free |
| UMP | Consent where required |
| `AdSessionState` | In-memory session grants |

Pro flavor and active Pro entitlement hide Support ads UI.

Do not initialize ads in a way that breaks pro builds — flavor/`IS_PRO` checks should short-circuit.
