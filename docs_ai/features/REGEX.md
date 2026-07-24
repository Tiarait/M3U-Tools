# Regex find & replace

## UI

`RegexEditorScreen` + `RegexEditorViewModel`.

- Build preview lines from playlist (header + channel blocks)
- Highlight matches, replace one/all
- Apply writes back through repository

## Pro

Ready-made **templates** (`RegexTemplates`) gated behind Pro. Manual regex remains available on free.

## Engine

`data.regex.RegexReplaceEngine` — operates carefully on large text; prefer streaming/batch patterns already used by repository when applying.
