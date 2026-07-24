# Testing

## Unit tests

Path: `app/src/test/java/ua/tiar/m3ueditor/`

Focus areas with real coverage:

| Area | Examples |
|------|----------|
| M3U parse/export | `M3uParserTest`, `M3uParserExportTest`, header/file editor tests |
| Merge / refresh / reorder | `PlaylistMergeLogicTest`, `PlaylistRefreshDiffTest`, `ChannelReorderLogicTest` |
| Network probe | `UrlProberTest` |
| Utils | `UrlSafetyTest`, clipboard limits, source display |

Run:

```bash
./gradlew :app:testFreeDebugUnitTest
# or a class:
./gradlew :app:testFreeDebugUnitTest --tests "ua.tiar.m3ueditor.data.m3u.M3uParserTest"
```

## Instrumented

`androidTest` is minimal (smoke). Prefer unit tests for parser/business logic.

## Guidance for new features

- Parser/serialize changes → unit tests mandatory
- UI-only → manual / future Compose tests
- Do not add network-flaky tests without MockWebServer (not currently a dependency)
