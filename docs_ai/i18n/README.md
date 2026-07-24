# Internationalization (i18n)

## Shipped locales

Gradle `localeFilters` / `res/values*`:

**en** (default), **ru**, **uk**, **de**, **es**, **fr**, **pt**, **zh-rCN**

## Runtime language

In-app language override via settings (`LocaleManager` + DataStore), independent of system locale when set.

## Adding strings

1. Add English key to `app/src/main/res/values/strings.xml`
2. Translate into locale files (or run `scripts/merge_locale_strings.py` with translation maps)
3. Avoid hard-coded user-facing English in Kotlin except debug logs

## Scripts

| Script | Role |
|--------|------|
| `scripts/merge_locale_strings.py` | Merge missing keys into locale XMLs |
| `scripts/online_strings_v3_translations.py` | Translation payload for online-export strings |

See also [../FOR_AI.md](../FOR_AI.md) and app string resources under `app/src/main/res/values*/`.
