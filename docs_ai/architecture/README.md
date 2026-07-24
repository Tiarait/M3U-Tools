# Architecture

## Layer diagram

```text
┌─────────────────────────────────────────────────────────┐
│  UI (Compose screens, sheets, components)               │
│  ua.tiar.m3ueditor.ui.*                                 │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│  ViewModels (Hilt)                                      │
│  ua.tiar.m3ueditor.ui.viewmodel.*                       │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│  Domain                                                 │
│  models + repository interfaces                         │
│  ua.tiar.m3ueditor.domain.*                             │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│  Data                                                   │
│  PlaylistRepositoryImpl, Room, M3U files, OkHttp,       │
│  paste/oauth/remote, regex, urlcheck, settings          │
│  ua.tiar.m3ueditor.data.*                               │
└─────────────────────────────────────────────────────────┘
         │                │                 │
         ▼                ▼                 ▼
      Room DB      filesDir/playlists   WorkManager
```

Cross-cutting:

| Concern | Package |
|---------|---------|
| Billing | `ua.tiar.m3ueditor.billing` |
| Ads / consent | `ua.tiar.m3ueditor.ad` |
| Playlist privacy | `ua.tiar.m3ueditor.privacy`, `ui.privacy` |
| DI | `ua.tiar.m3ueditor.di` |
| Workers | `ua.tiar.m3ueditor.worker` |

---

## Documents in this folder

| Doc | Topic |
|-----|--------|
| [LAYERS.md](LAYERS.md) | Responsibilities per layer + key types |
| [NAVIGATION.md](NAVIGATION.md) | Routes and screen graph |
| [DEPENDENCY_INJECTION.md](DEPENDENCY_INJECTION.md) | Hilt modules and bindings |
| [FLOWS.md](FLOWS.md) | Sequence / flowchart diagrams |
| [SECURITY.md](SECURITY.md) | UrlSafety, storage, export caveats |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Assets, adversaries, mitigations, residual risk |
| [BACKUP_AND_TLS.md](BACKUP_AND_TLS.md) | Cloud backup excludes, device transfer, no pinning |
| [DI_GRAPH.md](DI_GRAPH.md) | Hilt singleton / worker graph |
| [URL_CHECK_WORKER.md](URL_CHECK_WORKER.md) | WorkManager input/progress contract |
| [MEMORY_BUDGETS.md](MEMORY_BUDGETS.md) | `DeviceMemoryBudget` caps |

---

## Rules of thumb

1. **UI does not talk to Room or files directly** — go through ViewModel → repository.
2. **Domain models** (`Channel`, `Playlist`, …) are what UI and ViewModels use; Room entities stay in `data.db`.
3. **Canonical M3U text** for a playlist is the file under `filesDir/playlists/{id}.m3u`, kept in sync with Room (`m3uDirty` flag when out of sync).
4. **List browse** uses Paging + lean projections; **edit one channel** loads full entity (`rawBody`) on demand.
5. Prefer **patching** existing M3U channel blocks (`M3uParser.patchChannelIntoRaw`) over full rebuild when `rawBody` exists.

---

## Related

- [MEMORY_BUDGETS.md](MEMORY_BUDGETS.md) — adaptive heap limits
- [../data/PAGING_AND_MEMORY.md](../data/PAGING_AND_MEMORY.md) — paging / `rawBody` strategy
- [../FOR_AI.md](../FOR_AI.md) — how assistants should index these docs
