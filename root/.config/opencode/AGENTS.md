# General Instructions

## Communication

* Russian unless asked otherwise; be concise.
* Explain reasoning for architecture/design/debugging decisions.

## Tools

* **memory first** — `search` with `query`, `scope:"all-projects"` before debugging; call exact registered path (`tools.memory({...})` in `execute`); check catalog name first.
* Code analysis: codebase-memory-mcp first (symbols/calls/routes); graphify when `graphify-out` exists (impact/PR blast radius); serena for LSP symbol search/edit/refactor (`initial_instructions` first). Fallback grep/read.
* GitHub code search for unfamiliar APIs; repo's canonical build targets over ad-hoc commands.

## Paid API calls

* External per-call APIs (video/image, paid inference) only after explicit approval.
* Before asking: model, parameters, exact expected cost; never run/retry unprompted.

## Git & user changes

* Conventional Commits with scope; commit only when requested.
* Uncommitted changes are intentional: inspect diff, preserve unrelated, never revert/reset/overwrite without permission.

## Files

* **Edit existing files only with `edit`** after `read`; `write` only for new files — user reviews via diff.
* User-requested exportable artifacts → `~/Downloads/`, report path; project files in the repo.
