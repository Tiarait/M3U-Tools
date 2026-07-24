# Pro feature gates

Summary of shipped gates (in-app **View Pro benefits** is the product source of truth for marketing copy):

| Capability | Free | Pro |
|------------|------|-----|
| Playlists | Max 6; 4–6 may require rewarded ad | Unlimited |
| Ads | Yes (unless session unlock) | No |
| Playlist privacy (PIN / mask) | Upsell | Yes |
| Regex templates | No | Yes |
| Connected accounts | Upsell | Yes |
| Online import of own pastes | Upsell | Yes |
| Anonymous public paste export | Often allowed | Allowed |

## Code hooks

- `FreeTierLimits`, `PlaylistAddGate`, `PlaylistAddGateEvaluator`
- UI: `ProGated*` components, `ProFeatureUpsellDialog`, Settings Support section
- `AdSessionState` for temporary unlock after rewarded ad

When adding a Pro-only feature: gate UI + ViewModel, update this page and [../user/USER_GUIDE.md](../user/USER_GUIDE.md) / [../user/CHANGELOG.md](../user/CHANGELOG.md).
