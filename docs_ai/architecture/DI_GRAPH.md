# Hilt / DI graph (summary)

## Components

```text
SingletonComponent
├── @ApplicationScope CoroutineScope
├── OkHttpClient (+ UrlSafetyInterceptor)
├── AppDatabase + migrations 1→11
├── PlaylistDao / ChannelDao / RecentUrlDao / RemoteAccountDao
├── PlaylistRepository → PlaylistRepositoryImpl
└── RemoteAccountRepository → RemoteAccountRepositoryImpl

ViewModelComponent (Hilt default)
└── @HiltViewModel classes (constructor inject repos, billing, ads, …)

Worker
└── UrlCheckWorker (@HiltWorker) ← PlaylistRepository
```

Many `@Singleton` types (`ProBillingManager`, `AppSettings`, session managers, paste APIs) use constructor `@Inject` without explicit `@Provides`.

## Module file

`ua.tiar.m3ueditor.di.AppModule` — `@InstallIn(SingletonComponent::class)`.

## OkHttp defaults (AppModule)

| Timeout | Value |
|---------|-------|
| connect | 10s |
| read | 20s |
| write | 20s |

URL-check / probe may use tighter timeouts from `UrlCheckConfig` on dedicated calls.

## Adding bindings

1. Prefer `@Inject constructor` on the implementation.
2. Bind interfaces in `AppModule` only when an impl ↔ interface mapping is needed.
3. New Room migrations: register next to existing `.addMigrations(...)`.
