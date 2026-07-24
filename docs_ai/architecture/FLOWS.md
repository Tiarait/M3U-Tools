# Flows (sequence diagrams)

Mermaid diagrams for the main pipelines. Keep in sync with repository behavior.

## Import from URL

```mermaid
sequenceDiagram
    participant UI as ImportUrlScreen
    participant VM as ImportUrlViewModel
    participant Repo as PlaylistRepository
    participant Probe as PlaylistUrlProbe
    participant Net as OkHttp
    participant DB as Room + m3u file

    UI->>VM: setUrl / debounce
    VM->>Repo: probePlaylistUrl
    Repo->>Probe: probe
    Probe->>Net: HEAD (then GET range if needed)
    Probe-->>VM: PlaylistUrlProbeResult (advisory)
    Note over UI: Warning OK — Import still enabled

    UI->>VM: import
    VM->>Repo: importFromUrl
    Repo->>Net: GET full body
    alt HTTP error
        Net-->>VM: throw → show error
    else OK
        Repo->>Repo: M3uParser.parse
        Repo->>DB: insert playlist + channels + write file
        VM-->>UI: onImported(playlistId)
    end
```

## Edit channel (Fields)

```mermaid
sequenceDiagram
    participant UI as ChannelSheetEdit
    participant VM as PlaylistDetailViewModel
    participant Repo as PlaylistRepository
    participant Parser as M3uParser
    participant DB as Room + file

    UI->>VM: getChannelForEdit(id)
    VM->>Repo: getChannel
    Repo-->>UI: Channel (rawBody + kodiProps)
    UI->>UI: edit fields / DRM / raw sync
    UI->>VM: onSave(channel)
    VM->>Repo: updateChannel
    Repo->>Parser: patch/merge into rawBody
    Repo->>DB: update entity + patch file block
```

## URL check (background)

```mermaid
sequenceDiagram
    participant UI as UrlCheckSetup / Session
    participant Mgr as UrlCheckSessionManager
    participant WM as WorkManager
    participant W as UrlCheckWorker
    participant Repo as PlaylistRepository
    participant Net as UrlProber

    UI->>Mgr: start session + config
    Mgr->>WM: enqueue UrlCheckWorker
    W->>Repo: load probe rows / ids
    loop each channel
        W->>Net: HEAD/GET probe
        Net-->>W: status / http code
        W->>Repo: update status columns
        W->>WM: setProgress
    end
    UI->>UI: observe paged session results
```

## Refresh apply

```mermaid
sequenceDiagram
    participant UI as RefreshPreviewScreen
    participant VM as ViewModel
    participant Repo as PlaylistRepository
    participant Net as OkHttp
    participant Diff as PlaylistRefreshDiff

    UI->>VM: preview
    VM->>Repo: previewRefreshPlaylist
    Repo->>Net: fetch source
    Repo->>Diff: buildPreview(local, remote)
    Diff-->>UI: PlaylistRefreshPreview
    UI->>VM: apply(mode)
    VM->>Repo: applyRefreshPreview
    Repo->>Repo: replace / URLs only / add new…
    Repo->>Repo: sync DB + file
```

## Merge

```mermaid
flowchart TD
    A[Load full entities for target + sources] --> B{Same name+url?}
    B -->|No match| C[COPY incoming]
    B -->|Match| D{Effectively identical incl kodiProps?}
    D -->|Yes| E[SKIP]
    D -->|No| F{Important field conflict?}
    F -->|Yes| C
    F -->|No| G[SUPPLEMENT blanks + missing KODIPROP]
```
