# reddit-corpus

## Stack
Python 3.13+ • uv • click • praw • stdlib sqlite3 • platformdirs • pytest • ruff • ty (beta) • src/ layout

## Build & test
`uv sync` | `uv run pytest`

Quality gates (CI matrix Win/Linux/macOS): `uv run ruff check .` • `uv run ruff format --check .` • `uv run ty check` • `uv run pytest`

## Structure
- `src/reddit_corpus/` — package: `reddit/` (network), `corpus/` (storage), `cli/` (presentation)
- `tests/` — pytest tests in `tests/unit/`; PRAW fakes in `tests/fakes/`
- `scripts/` — pre-flight `check_prereqs.py` + `.sh` / `.ps1` shims
- `docs/ai/` — initiative planning, status, decisions
- Entry point: `reddit-corpus` (declared in `pyproject.toml [project.scripts]`)

## Key patterns
- **Layer direction:** `cli → corpus → reddit`. `corpus` uses only the `Post` / `Comment` dataclasses from `reddit_corpus.reddit`; it never imports `reddit.client` or `reddit.ingest` (testability).
- **Errors:** stdlib exceptions; PRAW errors caught at `reddit/` boundary, surfaced from CLI with actionable messages.
- **Config:** `platformdirs.user_data_dir("reddit-corpus")` + `config.toml`; precedence env > CLI > file.
- **Secrets:** Reddit OAuth credentials in `config.toml` (gitignored) or env (`REDDIT_CORPUS_*`). Never commit them: this repo is public.
- **DB:** local SQLite, gitignored. Drift policy: overwrite (no score/edit history).

## Where to look
- `CONTEXT.md` — canonical domain terms. Check it before you name something or change the data model; it wins over any other doc or the code's wording.
- `docs/adr/` — why the foundational choices were made. Read the relevant one before you change such a choice.
- `docs/ai/reddit-scraper-status.md` — what is done and what is blocked. `docs/ai/reddit-scraper-slices.md` has the scope of each slice and `docs/ai/reddit-scraper-design.md` the architecture.

Open only what the task needs. Do not store session state or task notes in this file.
