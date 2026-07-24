# App settings (DataStore)

Class: `ua.tiar.m3ueditor.data.settings.AppSettings`  
Store name: DataStore preferences `app_settings`

## Keys

| Preference key | Type | Default (logical) | UI area |
|----------------|------|-------------------|---------|
| `theme_mode` | enum `ThemeMode` | SYSTEM | Appearance |
| `app_locale` | enum `AppLocale` | SYSTEM | Language |
| `channel_sort_order` | enum `ChannelSortOrder` | ORIGINAL | Sort (detail) |
| `confirm_actions` | Boolean | true (legacy `confirm_delete`) | Safety |
| `show_hidden_channels` | Boolean | true | List |
| `show_channel_logo` | Boolean | true | List |
| `channel_tap_action` | enum `ChannelTapAction` | CHANNEL_ACTIONS | Gestures |
| `haptic_feedback` | Boolean | false | Gestures |
| `swipe_actions` | Boolean | true | Gestures |
| `url_check_timeout_sec` | Int 3…60 | 10 | URL check |
| `url_check_success_mode` | `UrlCheckSuccessMode` | STRICT_2XX | URL check |
| `url_check_try_head` | Boolean | true | URL check |
| `url_check_fallback_get` | Boolean | true | URL check |
| `beta_notice_seen` | Boolean | false | One-shot notice |
| `in_app_review_requested` | Boolean | false | Review prompt |

`UrlCheckConfig` is read/written as a bundle of the url_check_* keys.

## Enums (quick)

- **ThemeMode:** SYSTEM, LIGHT, DARK  
- **AppLocale:** SYSTEM + en/es/de/zh/fr/pt/ru/uk  
- **ChannelTapAction:** SELECT, OPEN_IN_PLAYER, EDIT, CHANNEL_ACTIONS  
- **ChannelSortOrder:** ORIGINAL, NAME_*, NAME_IN_GROUP_*, GROUP_*

Settings are **included** in cloud backup (unlike DB / playlists). Do not store secrets here.
