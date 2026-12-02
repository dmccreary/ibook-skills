# TODO: Known gaps surfaced by the Zensical migration

**Repository:** ibook-skills
**Date:** 2026-12-02
**Status:** All items below are pre-existing content gaps or a required
plugin removal, not fixed here — see each item for why.

## glightbox removed from mkdocs.yml (both builders)

`plugins: - glightbox` used to be active for both MkDocs and Zensical.
Zensical's own bundled reimplementation of glightbox
(`zensical/extensions/glightbox.py`) hard-crashes `zensical build` with
`RuntimeError: Python error: TypeError: expected string or bytes-like
object, got 'xml.etree.ElementTree.Element'` once enough pages with raw,
unfenced HTML content are present. The crash is in the interaction between
the `toc` extension's inner-HTML rendering and glightbox's raw-HTML-stash
postprocessor — confirmed via bisection to depend on the *combination* of
several pages under `docs/prompts/` (heavy with captured agent-session
transcripts containing raw HTML fragments), not any single file. Removing
`glightbox` from `plugins:` was the only reliable fix found; per this
project's own standing policy, a third-party plugin being dropped under
Zensical is an accepted, non-blocking loss, so it was removed from the
shared config rather than left broken only for one builder. The lightbox
zoom-on-click behavior is gone on every image site-wide. If glightbox is
wanted back, it would need either an upstream fix in Zensical or isolating
and restructuring the specific transcript pages that trigger the crash.

## Pre-existing dead links: stale chapter-numbering scheme

`faq.md`, `learning-graph/diagram-table.md`, `learning-graph/diagram-details.md`,
`sims/claude-code-tshirt-design/index.md`, and
`sims/microsim-file-relationship-diagram/index.md` all link to chapter
paths like `chapters/02-getting-started-ibook-skills/index.md`,
`chapters/09-ibook-skills-architecture-development/index.md`, etc. — a
chapter-numbering/naming scheme that doesn't match any chapter actually on
disk (the real chapters use slugs like
`chapters/02-ai-agents-textbook-intelligence/index.md`). This is a
pre-existing, large-scale (202 of `mkdocs build --strict`'s warnings, 207
of `zensical build -s`'s) generated-report mismatch from an earlier
chapter restructure whose cross-reference generators were never rerun —
not introduced by this migration, and not something to guess-fix across
75+ individual anchors. Needs the author to either regenerate these report
pages or manually reconcile the chapter slugs.

## Missing MicroSim index screenshot

`docs/sims/index.md`'s `image:`/`og:image:` frontmatter points at
`sims/index-screen-image.png`, which doesn't exist anywhere in the repo —
the same recurring gap seen in several other repos across this fleet
rollout. Resolves to a dead URL live until a real screenshot is added.

## Duplicate nav entry (fixed, noted for visibility)

`mkdocs.yml`'s Learning Graph section listed `learning-graph/chapter-metrics.md`
twice (once as "Metrics", once as "Chapter Metrics"). The redundant
"Metrics" entry was removed as a safe mechanical fix — no content change,
the page itself is untouched.
