# Memory budgets

Class: `ua.tiar.m3ueditor.util.DeviceMemoryBudget`

Adaptive caps so low-RAM devices stay stable while higher-end devices get more headroom. Prefer these helpers over hard-coded magic numbers in new code.

## Constants / helpers

| API | Role |
|-----|------|
| `BINDER_SAFE_BYTES` | ~900 KiB — stay under Binder transaction ceiling |
| `memoryClassMb` | `ActivityManager.memoryClass` |
| `maxHeapBytes` / `freeHeapBytes` / `availSystemMemBytes` | Runtime + system avail |
| `clipboardMaxBytes` | Soft clipboard size (floor 64 KiB, cap Binder-safe) |
| `importMaxBytes` | Import/parse body cap (min 16 MiB, max 200 MiB, heap/class scaled) |
| `urlCheckParallelism` | 4…32 concurrent probes by memory class |
| `channelListBatchSize` | 100…400 for Room list loads |
| `exportBatchSize` | 64…256 for export iteration |

## Where used (typical)

- Clipboard copy of M3U
- Import from URL/file size guards
- URL check worker concurrency
- DAO/repository batch loops / export

Also see [../data/PAGING_AND_MEMORY.md](../data/PAGING_AND_MEMORY.md) for paging / `rawBody` strategy (orthogonal but related to RAM).
