# PlaylistRepository API

Interface: `ua.tiar.m3ueditor.domain.repository.PlaylistRepository`  
Implementation: `ua.tiar.m3ueditor.data.repository.PlaylistRepositoryImpl`

This is the **main data façade** for ViewModels. Prefer calling these methods over touching DAOs from UI.

## Observe (Flow / Paging)

| Method | Purpose |
|--------|---------|
| `observePlaylists` | Home list (metadata only) |
| `observePlaylist(id)` | Single playlist |
| `observeFilteredChannels` / `Paged` / `Count` | Detail browse (+ filters) |
| `observeGroups` | Group chips |
| `observeStatusCounts` | URL-check status tallies |
| `observeUrlCheckSession*` | Session sheet list/count/status |
| `observeRecentUrls` | Import URL history |

## Import / create

| Method | Purpose |
|--------|---------|
| `probePlaylistUrl` | Advisory HEAD/GET pre-check |
| `importFromUrl` / `importFromUri` / `importFromText` | Create playlist from source |
| `createEmptyPlaylist` | Blank list |
| `duplicatePlaylist` | Clone playlist + file |

## Read / write raw

| Method | Purpose |
|--------|---------|
| `readRawM3u` / `readRawHeader` / `writeRawHeader` | File-backed text |
| `getChannel` / `getChannelsByIds` | Full domain channels (incl. raw) |
| `getChannelListForReorder` | Sort mode list |

## Mutate channels / groups

| Method | Purpose |
|--------|---------|
| `addChannel` / `updateChannel` / `deleteChannel(s)` | CRUD |
| `duplicateChannel(s)` / `copyChannelsToPlaylist` / `moveChannelsToPlaylist` | Copy/move |
| `reorderChannels` | Persist order |
| `bulkUpdateChannels` | Selection bulk edit |
| `moveChannelsToGroup` / `renameGroup` / `deleteGroup` | Groups |
| `setChannelsHidden` / `setGroupHidden` | Hide |
| `findDuplicates*` / `deleteDuplicatesKeepFirst` | Duplicates |

## Refresh / merge / regex

| Method | Purpose |
|--------|---------|
| `previewRefreshPlaylist` / `applyRefreshPreview` / `refreshPlaylist` | Remote sync |
| `mergePlaylists` | Combine playlists |
| `buildRegexEditorBaseLines` / `previewRegexReplace` / `applyRegexReplace` | Regex tool |
| `exportChannelBlockLines` | Per-channel raw lines |

## Export / delete / privacy

| Method | Purpose |
|--------|---------|
| `generateM3u` / `exportToUri` / `exportGeneratedToUri` / `writeGeneratedM3uToFile` | Export |
| `estimateGeneratedM3uBytes` | Size estimate (clipboard/UI) |
| `renamePlaylist` / `updatePlaylistPrivacy` | Playlist meta |
| `deletePlaylist` / `capturePlaylistForRestore` / `restorePlaylist` / `discardPlaylistRestore` | Delete + undo |
| `resetAllAppData` | Nuclear reset |
| `checkChannelUrls` / `checkChannelUrl` / `resetUrlCheckStatuses` | URL check |

## Contracts to remember

1. **Browse** → paged / list projections; **edit/merge DRM** → full entities via `getChannel` / entity batches.
2. Many writes also **patch or rebuild** `filesDir/playlists/{id}.m3u`.
3. Progress callbacks exist on generate/regex/URL-check for UI indicators.
4. `DeletedPlaylistSnapshot` is file-backed for undo — do not assume channels stay in RAM.
