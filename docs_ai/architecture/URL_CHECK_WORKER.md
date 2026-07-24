# UrlCheckWorker contract

Class: `ua.tiar.m3ueditor.worker.UrlCheckWorker`  
Type: Hilt `@HiltWorker` + `CoroutineWorker`

Enqueued by `UrlCheckSessionManager` (not called directly from UI).

## Input Data keys

| Key | Type | Meaning |
|-----|------|---------|
| `session_id` | String | Correlates progress / UI session |
| `playlist_id` | Long | Required (`< 0` → failure) |
| `playlist_title` | String | Display / result payload |
| `channel_ids` | LongArray | Optional subset; omit/empty = config default scope |
| `channel_ids_file` | String | Path to file listing ids when array is too large for WorkManager Data |
| `success_mode` | String | `UrlCheckSuccessMode` name (default `STRICT_2XX`) |
| `timeout_sec` | Int | 3…60 (default 10) |
| `try_head` | Boolean | HEAD first (default true) |
| `fallback_get` | Boolean | GET fallback (default true) |

If `channel_ids_file` is set, worker reads ids via `UrlCheckSessionManager.readChannelIdsFile` and **deletes the file** in `finally`.

## Progress / output

Progress `workDataOf`: `session_id`, `checked_count`, `total_count`.

Success output: `session_id`, `playlist_id`, `playlist_title`.

Failure: `Result.failure()` on bad playlist id or thrown exception from `checkChannelUrls`.

## Work body

Delegates to `PlaylistRepository.checkChannelUrls(...)` with parsed `UrlCheckConfig`. Parallelism inside repository/prober uses `DeviceMemoryBudget.urlCheckParallelism`.

## Related UI

- Setup: `UrlCheckSetupSheet`
- Live session: `UrlCheckSessionSheet` + `BackgroundTasksHost`
- VM: `UrlCheckViewModel`
