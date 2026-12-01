# Habitos

## Agent skills

### Issue tracker

GitHub Issues on `danisousa/habitrogue`, via `gh`. See `docs/agents/issue-tracker.md`.

### Skills

Adding, editing or updating a skill: read `docs/agents/skills.md` first.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Code comments

Overrides the global comment rule:

- `//!` at the top of every module: its responsibility.
- `///` on every `pub` item: what it is, in `GLOSSARY.md` terms, and what it returns or when it fails.
- `//` only for a non-obvious why.

Explanations of Rust mechanics (`?`, `&mut`, `Box<dyn>`) belong in the learning workspace, never in the code.

## Learning mode

The owner is learning Rust through this repo. Implement issues with `/skill:learn-from-pr <issue>` instead of `/implement` until the learning workspace `../habitos-learning/` records that every success criterion in its `MISSION.md` has passed a checkpoint.
