# Documentation conventions

## Sources of truth

| Question | Prefer |
|----------|--------|
| Current behavior | Kotlin source (when available) |
| User-facing wording | `docs_ai/user/USER_GUIDE.md`, app `strings.xml` |
| Public changelog | `docs_ai/user/CHANGELOG.md` |
| Architecture narrative | `docs_ai/` |
| Performance decisions | `docs_ai/data/PAGING_AND_MEMORY.md` + `architecture/MEMORY_BUDGETS.md` |
| AI indexing rules | `docs_ai/FOR_AI.md` |

If any doc disagrees with code (e.g. Room version), **code wins** — then fix the stale doc.

If the app repo also keeps shipping Help / release notes elsewhere, keep them in sync with `docs_ai/user/`.

## Tone

- Direct, concrete, scannable tables
- Package paths and class names where useful
- No marketing fluff in engineering pages

## Secrets

Never document real keys. Describe **names** of `gradle.properties.local` entries only.

## Public package

Assume `docs_ai/` may be published **without** the rest of the repo. Prefer relative links inside `docs_ai/`; avoid hard dependencies on private paths.
