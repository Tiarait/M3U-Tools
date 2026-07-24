# Channel browsing & editing

## Browse (playlist detail)

- **Paging 3** LazyColumn + placeholders for FastScroll
- Search, group filter, status filter (URL check)
- Selection mode → bulk edit, delete, move/copy, hide
- Sort/reorder mode loads full lightweight list (not paging)
- Swipe actions / tap action configurable in Settings
- Logos via Coil (SVG supported); tap for preview

## Edit channel sheet

Tabs/sections typically include:

- Basic: name, URL, group
- Catchup / timeshift extras on `#EXTINF`
- TVG metadata + logo
- Advanced: UA, Referrer, radio
- **DRM / Kodi** (`#KODIPROP`)
- Custom `#EXTINF` tags
- Raw tab with Fields ↔ Raw sync

Unsaved changes: discard confirmation (Settings → safety).

## Header edit

Separate sheet for `#EXTM3U` / `#PLAYLIST` / EPG / catchup defaults / custom header tags / Raw.

## Bulk edit

Applies group, logo, UA, referrer, and selected EXTINF extras across selected ids — preserves `kodiProps` when rebuilding via full entity load.
