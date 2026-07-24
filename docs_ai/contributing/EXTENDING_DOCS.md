# Extending `docs_ai` (multi-pass)

This documentation set is intentionally built in **passes**. Prefer deepening existing pages over inventing parallel trees.

## Status

**Public docs package is ready to host.** Optional later: screenshot PNGs; open-sourcing the app (separate from docs). See [../STATUS.md](../STATUS.md).

## Conventions

1. **English only** in `docs_ai/`
2. End-user prose lives in **`user/`** (`USER_GUIDE.md`, `FAQ.md`, `CHANGELOG.md`) — keep that as the public Help book
3. When behavior changes, update the **smallest** matching engineering doc + `user/CHANGELOG.md` / `user/USER_GUIDE.md` if user-visible
4. Mark uncertainty with “verify in source” rather than inventing APIs
5. Never paste API keys, keystore passwords, or real stream URLs into docs
6. Prefer links **inside** `docs_ai/` so the folder stays publishable alone

## File naming

- `README.md` — folder index
- `UPPER_SNAKE` or `Title.md` for topics — stay consistent within a folder
- Use relative links between docs

## AI agent instructions

When asked to “continue docs_ai”:

1. Read [../README.md](../README.md) and [../STATUS.md](../STATUS.md)
2. Prefer updating `user/` for product questions; engineering folders for how-it-works
3. Expand existing files before inventing parallel trees
4. Keep commits optional — only if the user asks
