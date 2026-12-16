# Zensical Audit of the Skills Library

**Date:** 2026-12-16

## Request

Find every place in `skills/` that mentions MkDocs without mentioning Zensical,
and make Zensical the default tool for building a website from Markdown.
`skills/archived/` was left verbatim because those skills are never loaded.

## Scope

149 files and about 989 mentions of "mkdocs" at the start.

## Approach

A blind find-and-replace would have broken books, so each mention was judged:

- **Changed:** commands (`zensical serve`, `zensical build --strict`), deploy
  steps (push to `main`, GitHub Actions), and prose naming the generator.
- **Kept:** the `mkdocs.yml` filename (Zensical reads it), package and
  identifier names, URLs, theme names, history notes, and statements that are
  only true of MkDocs. "MkDocs" remains as the labelled alternative.

The scaffold was updated first. Three agents then swept `book-installer`, the
MicroSim and xAPI skills, and the remaining skills, using one shared rulebook.

## Scaffold changes (`skills/book-installer/assets/init-textbook/`)

- Added `.github/workflows/docs.yml`: builds with Zensical, deploys to Pages.
- Added `overrides/main.html` for `og:image` / `twitter:image` tags, and removed
  `plugins/social_override.py`. Zensical silently ignores `hooks:`.
- Added `hooks/mkdocs_serve_warning.py`, which warns on `mkdocs serve`.
- `mkdocs.yml`: `variant: classic`, `custom_dir: overrides`, no `watch:` block.
- Updated `AGENTS.md.template`, `CONTENT-GENERATION-GUIDE.md`, `docs/index.md`.

## Behavior differences found and handled

- Zensical has no `gh-deploy` command.
- Zensical does not support the `social` or `blog` plugins yet.
- Zensical rewrites relative paths in raw HTML tags (`iframe`, `img`, `script`,
  `audio`, `a`); MkDocs does not. Guides for pronounce buttons, causal-loop
  articles, mascot images and the content guide were updated.
- Invalid YAML frontmatter fails a Zensical build; MkDocs silently drops it.
- A CLD fullscreen link was wrong on both generators and is fixed.

## Verification

- A rendered copy of the new scaffold passed `zensical build --strict`
  (Zensical 0.1.4) and `mkdocs build --strict`; both emitted the social tags.
- Edited Python files parse.
- Not run: the GitHub Actions workflow on a real repository, `zensical serve`,
  and `node --check` (local Node is broken: missing `libllhttp.9.4.dylib`).
- Not verified under Zensical: the `document$` scripts (feedback, quiz, Giscus,
  copy button, KaTeX), the `[TAGS]` marker, the announcement-bar override, and
  whether the new Zensical badge renders.

## Follow-ups (outside `skills/`)

- Existing books moving to Zensical need pronounce-button audio paths and
  causal-loop article script paths updated.
- `scripts/` still packages the old `social_override` plugin.
- The repo's `CLAUDE.md`, `docs/`, `commands/ibook.md` and the global publish
  command (`mkdocs gh-deploy`) were not reviewed or changed.
- `skills/archived/` keeps the old advice.
