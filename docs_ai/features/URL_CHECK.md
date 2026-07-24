# URL check

## Flow

1. User configures check (scope, try HEAD first, success mode, …) — `UrlCheckSetupSheet`
2. `UrlCheckSessionManager` enqueues `UrlCheckWorker` (WorkManager)
3. Worker probes each channel URL (UA/Referer from channel) via `UrlProber`
4. Updates `Channel.status` / `statusHttpCode` in Room
5. Session sheet shows paged results; user can filter / open / delete failures

## Design constraints

- Probe rows exclude `rawBody`
- Large id lists may be passed via file to avoid WorkManager Data size limits
- Pause/cancel via session manager / pause controller
- Parallelism scaled by `DeviceMemoryBudget`

## UI host

`BackgroundTasksHost` keeps the session reachable while navigating.
