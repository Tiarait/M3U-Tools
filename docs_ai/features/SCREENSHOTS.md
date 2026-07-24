# Screenshot placeholders (Help / store)

Visual assets are **not** stored in this repo yet. Use this checklist when preparing Play listing or Help illustrations.

## Suggested captures

| ID | Screen | Shows | Priority |
|----|--------|-------|----------|
| S01 | Playlists home | Cards, add FAB, filters | High |
| S02 | Add playlist sheet | URL / file / empty / online | High |
| S03 | Import URL | Probe warning + Import enabled | Medium |
| S04 | Playlist detail | Paged list, search, group chips | High |
| S05 | Channel edit Fields | Basic + DRM section | High |
| S06 | Channel edit Raw | Syntax-colored block | Medium |
| S07 | Bulk edit | Multi-select actions | Low |
| S08 | URL check session | Status filters | Medium |
| S09 | Refresh preview | Diff lists | Medium |
| S10 | Regex editor | Preview highlights | Medium |
| S11 | Export sheet | File / share / online | High |
| S12 | Settings Support | Pro plans (free flavor) | Medium |
| S13 | Accounts | Connected services (Pro) | Medium |
| S14 | Privacy lock | PIN / masked URLs | Medium |

## Conventions

- Prefer **freeDebug** or Play screenshots without real paid stream URLs (use fake `https://example.com/...`).
- Dark + light if theme is marketed.
- Phone frame optional; consistent status bar time helps store review.
- Do not include API keys, account emails, or personal Dropbox paths.

## Where files will live (when added)

Suggested (create later, do not invent binaries now):

```text
docs_ai/assets/screenshots/
  s01_playlists_home.png
  ...
```

Link from [../user/USER_GUIDE.md](../user/USER_GUIDE.md) only after assets exist.
