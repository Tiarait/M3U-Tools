# Dependency injection (Hilt)

## Entry

- Application: `M3UEditorApp` annotated `@HiltAndroidApp`
- Activity / ViewModels: `@AndroidEntryPoint` / `@HiltViewModel`
- Worker: Hilt WorkerFactory + `@HiltWorker` on `UrlCheckWorker`

## Modules

Primary module: `ua.tiar.m3ueditor.di.AppModule`

Typical bindings (verify in source when changing):

| Provides / binds | Purpose |
|------------------|---------|
| `AppDatabase` + migrations | Room |
| DAOs | Playlist, Channel, RecentUrl, RemoteAccount, … |
| `OkHttpClient` | Shared HTTP + `UrlSafetyInterceptor` |
| `PlaylistRepository` → `PlaylistRepositoryImpl` | Core data API |
| `RemoteAccountRepository` → impl | Online accounts |
| Coroutine scopes (`@ApplicationScope`) | App-wide jobs |

Billing (`ProBillingManager`), ads, settings, and session managers are usually `@Singleton` `@Inject` constructors rather than large manual modules.

## Guidance

- Prefer injecting **repository interfaces** into ViewModels.
- Keep OkHttp timeouts and interceptors centralized.
- When adding a Room migration, register it next to existing `MIGRATION_*` in the database builder.
