# Contributing to Stepgate

Thanks for your interest in contributing to Stepgate! All external contributions happen via pull requests from a fork.

## Workflow

1. Fork this repository and create a branch from `main`.
2. Make your changes in small, reviewable commits.
3. Run the local checks before opening a pull request.
4. Open a pull request against `main` with a clear description of what changed and how it was verified.

## Repository Layout

- `plugins/stepgate/commands/*.md` - Canonical workflow commands shared by all hosts. Edit these instead of duplicating workflow logic across hosts.
- `plugins/stepgate/references/` - Host-specific conventions (`codex.md`, `kimi.md`, `agy.md`).
- `plugins/stepgate/skills/` and `skills/` - Generated thin wrappers for Codex and Antigravity CLI. If you change command metadata, run `python3 scripts/build-codex.py` to regenerate them.
- `tests/` - Automated validation tests.

## Local Checks

Run both checks from the repository root before opening or updating a PR (CI runs the same commands):

```bash
python3 scripts/build-codex.py --check
python3 -m unittest discover -s tests -v
```

If you changed user-facing behavior, update `README.md` (and `CHANGELOG.md` when appropriate).

## Style and Commits

- Use English for code, docs, and commit messages.
- Use hyphens (`-`) rather than em dashes.
- Follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, etc.).
- Do not add `Co-Authored-By` trailers.
- Keep command prompts host-neutral and driven by `.stepgate/config.md` rather than hard-coded project details.
