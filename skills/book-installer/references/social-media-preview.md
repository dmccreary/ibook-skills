# Social Media Preview Override

Add `og:*` and `twitter:*` meta tags to pages that declare an `image:` field in
their frontmatter, using a theme override. Pages without `image:` are
untouched. The override works under Zensical (the default generator) and under
MkDocs.

## Why an Override and Not a Hook

Older books did this with an MkDocs hook, `plugins/social_override.py`, loaded
by `hooks:` in `mkdocs.yml`. **Zensical silently ignores `hooks:`**, so those
books build cleanly and lose their social tags. A `theme.custom_dir` template
override has no such problem and needs no Python.

## When to Use This Reference

Use this guide when the user asks for any of:

- "social media preview", "social card", "social meta tags"
- "og:image", "Open Graph image override"
- "Twitter Card image", "Twitter image"
- "LinkedIn preview", "Facebook preview", "Slack unfurl"
- A failing `bk-check-social-cover` run

The Material theme emits no `og:*` or `twitter:*` tags of its own, so this
override is what makes `image:` frontmatter do anything.

New books already have it: the `init-textbook` scaffold (feature 0) ships
`overrides/main.html`. Use this guide for older books, or to fix a failing
check.

For auto-generated per-page card images, the `social` plugin
(`mkdocs-material[imaging]`, needs Cairo) is **MkDocs only**; Zensical does not
support it yet.

## Prerequisites

- Existing Zensical or MkDocs Material project with `site_url:` set in `mkdocs.yml`
- A cover image at `docs/img/cover.png` if the home page (or any other
  page) should have a custom preview. **The basename MUST be `cover.png`**
  for `bk-check-social-cover` to pass — the verifier hard-fails on any
  other filename. Resize/rename existing covers if needed.

## What This Installs

| File | Purpose |
|------|---------|
| `overrides/main.html` | Emits the meta tags for pages that declare `image:` |
| `mkdocs.yml` (edited) | Sets `theme.custom_dir: overrides`; removes any old social hook |

## Installation Workflow

### Step 1: Create the Override

Create `overrides/main.html` at the project root (NOT under `docs/`). If the
file already exists (for an announcement bar, say), do not replace it: add the
`extrahead` block below to it, or add the block's contents to its existing
`extrahead` block.

```jinja
{% extends "base.html" %}

{#
  Per-page social preview meta tags (og:image / twitter:image), driven by a
  page's own `image:` frontmatter. A no-op for pages without `image:`.
  A template override works under both Zensical and MkDocs; a `hooks:` entry
  would be silently ignored by Zensical.
#}
{% block extrahead %}
  {{ super() }}
  {% if page and page.meta and page.meta.image %}
    {% if page.meta.image[:4] == "http" %}
      {% set image_url = page.meta.image %}
    {% else %}
      {% set image_url = config.site_url ~ page.meta.image %}
    {% endif %}
    {% set social_title = (page.meta.title if page.meta.title else config.site_name) %}
    {% set social_description = (page.meta.description if page.meta.description else config.site_description) %}
    <meta property="og:type" content="website">
    <meta property="og:title" content="{{ social_title }}">
    <meta property="og:description" content="{{ social_description }}">
    <meta property="og:image" content="{{ image_url }}">
    <meta property="og:url" content="{{ page.canonical_url }}">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="{{ social_title }}">
    <meta name="twitter:description" content="{{ social_description }}">
    <meta name="twitter:image" content="{{ image_url }}">
  {% endif %}
{% endblock %}
```

This matches `assets/init-textbook/overrides/main.html`.

### Step 2: Wire It into `mkdocs.yml`

```yaml
theme:
  name: material
  variant: classic          # Zensical: the Material look. MkDocs ignores it.
  custom_dir: overrides
```

**Migrating from the old hook:** remove `plugins/social_override.py` from the
`hooks:` list (and the whole `hooks:` key if it was the only entry), then delete
the file. Keep other hooks, such as `hooks/mkdocs_serve_warning.py`. Also
remove any `social_override` entry under `plugins:`. Ask before deleting a hook
file that was customized beyond the social tags.

### Step 3: Add `image:` Frontmatter to Pages That Need It

Only pages that declare `image:` in their frontmatter get a custom social
preview. For most intelligent textbooks this means the home page
(`docs/index.md`) and nothing else — sharing a chapter URL on Slack should
still brand the unfurl with the book cover, which happens naturally because
chapter pages don't override the image, and Material's defaults take over.

If the project was scaffolded by `home-page-template.md`, the home page
frontmatter already declares `image: img/cover.png`:

```yaml
---
title: {{Book Title}}
description: {{One- or two-sentence book description.}}
image: img/cover.png
hide:
  - toc
---
```

Notes:

- The override reads `image:`, and uses the page's `title:` and `description:`
  for `og:title` / `og:description` and their Twitter equivalents, falling back
  to `site_name:` and `site_description:`.
- A relative `image:` is joined to `site_url` as written, so write it without a
  leading slash and keep the trailing slash on `site_url`.
- Older templates may also include `og:image:` and `twitter:image:` keys —
  those are harmless but unused. Only `image:` is read.

### Step 4: Build and Verify Locally

```bash
zensical build          # or `mkdocs build` for a book still on MkDocs
grep -E '(og|twitter):image' site/index.html
```

The `og:image` and `twitter:image` URLs on a page with `image:` frontmatter
should be absolute (start with `site_url`) and point at the declared image.
A page without `image:` frontmatter gets none of these tags.

### Step 5: Run the Cover-Page Verifier

The verifier (`~/.local/bin/bk-check-social-cover`) checks the deployed
home page over HTTP. To test the local build before deploying, stage the
site under a `/<project>/` path and serve it:

```bash
# Replace <project> with the repo / site path segment, e.g. "psychology"
PROJ=<project>
rm -rf /tmp/bk-serve && mkdir -p /tmp/bk-serve/$PROJ
cp -r site/* /tmp/bk-serve/$PROJ/
(cd /tmp/bk-serve && python -m http.server 8765 >/tmp/bk-serve.log 2>&1 &)
sleep 1
~/.local/bin/bk-check-social-cover http://127.0.0.1:8765/$PROJ/
# cleanup:
pkill -f "python -m http.server 8765"
rm -rf /tmp/bk-serve /tmp/bk-serve.log
```

The script verifies:

1. `og:title` is present and reasonable length (warn outside 40-60 chars).
2. `og:description` is present and reasonable length (warn outside 55-200).
3. `og:image` is present, basename is **exactly** `cover.png`, and the
   image URL is reachable (HTTP 200).

The image-reachability check HEAD-requests the URL the override produced — which
is `site_url + image`, i.e. the production URL. As long as the deployed site
already has `cover.png` at that path, this passes even when running the
verifier against a local server. (On a brand-new project with no deploy yet,
deploy first (Step 6), then re-run.)

A successful run exits 0. Warnings are non-fatal. Errors are fatal —
typically caused by:

| Error | Fix |
|-------|-----|
| `og:image MISSING` | The override didn't load. Check `theme.custom_dir: overrides`, and that the page declares `image:`. |
| `og:image basename MUST be "cover.png"` | Rename the file to `cover.png` and update `image:` frontmatter. |
| `cover image not reachable (HTTP 404)` | Deploy first (Step 6), or fix the `image:` path. |

### Step 6: Deploy

Commit and push to `main` (when the user asks you to). For a Zensical book,
`.github/workflows/docs.yml` builds and publishes it; see `init-textbook.md`
Step 6 if the workflow or the Pages setting is missing.

For a book still on MkDocs:

```bash
mkdocs gh-deploy --force
```

After deploy, run the verifier against the live URL with no localhost
plumbing:

```bash
~/.local/bin/bk-check-social-cover <project>
# or
~/.local/bin/bk-check-social-cover https://<user>.github.io/<project>/
```

## Forcing a Social Cache Refresh

When a preview image is wrong on a *deployed* site — typically because an
earlier deploy shipped the broken value and someone already shared the URL
— fixing the override and redeploying is not enough. LinkedIn, Facebook, and
Slack cache `og:image` per URL for days or weeks. Future shares of the
same URL keep pulling the cached (broken) preview until the cache is
explicitly invalidated.

### Verify the Fix Is Actually Live First

Before fighting any cache, confirm the deployed HTML is correct.
Otherwise the scrapers will re-cache the broken value and you'll be back
where you started:

```bash
curl -s https://<user>.github.io/<project>/ | grep -E '(og|twitter):image'
~/.local/bin/bk-check-social-cover <project>
```

`og:image` should point at the intended `cover.png` and the verifier
should exit 0. Only then run the per-platform refresh below.

### Per-Platform Cache Invalidation

| Platform | Tool | URL |
|----------|------|-----|
| LinkedIn | Post Inspector | https://www.linkedin.com/post-inspector/inspect/ |
| Facebook / Threads | Sharing Debugger | https://developers.facebook.com/tools/debug/ |
| X (Twitter) | Card Validator (legacy but still triggers a re-fetch) | https://cards-dev.twitter.com/validator |
| Slack | Re-unfurl the link in any channel after deleting the prior message; Slack caches per-message, not per-URL | — |

Paste the page URL into the inspector and click Inspect / Scrape Again /
Preview. The platform re-fetches the page, replaces its cached metadata,
and subsequent shares of that URL use the new image.

### Cache-Bust with a Query String (Fallback)

If a platform still serves stale metadata after the inspector run
(LinkedIn occasionally does this for ~24 hours), share the URL with a
throwaway query parameter, e.g. `https://<user>.github.io/<project>/?v=2`.
Crawlers treat that as a new URL and fetch fresh metadata. Bump the value
again if needed.

This is a workaround, not a fix — the canonical URL will catch up on its
own once the platform's TTL expires.

## Best Practices

### Pair the Override with a Cover Image Only Where You Want One

The override is opt-in per page. If the project doesn't have a cover image yet
but you want one on the home page, route the user to
`cover-image-generator.md` first, then add `image: img/cover.png` to
`docs/index.md`. For most books the home page is the only one that needs it,
since that's the URL most often shared. A chapter that should unfurl with an
image needs its own `image:` line.

### Compatibility with the Material Social Plugin (MkDocs Only)

The `social` plugin requires Cairo (`brew install cairo` on macOS, plus
`pip install "mkdocs-material[imaging]"`); without it every build fails with a
`cairosvg` import error. The override adds tags and does not replace the
plugin's, so with both enabled a page that declares `image:` can carry two sets.
Check the built HTML, and prefer one approach per book. For most intelligent
textbooks the plugin isn't needed.

### Don't Hand-Edit the Generated HTML

If a verifier failure tempts you to patch `site/index.html` directly, stop.
The fix belongs in either the override or the frontmatter. Hand-edits get
clobbered on the next build.

## Footgun: Frontmatter Key Collisions

YAML frontmatter keys with colons (`og:image:`, `twitter:image:`) parse as
**namespaced keys** in YAML, and unknown keys are silently ignored. Authors who add `og:image: /img/cover.png`
to frontmatter and inspect the rendered HTML often find no meta tag and
assume the build is broken.

The fix is to use the plain `image:` key (no colons in the key name) that
the override actually reads. `og:image:` and `twitter:image:` in frontmatter
are no-ops.

## Troubleshooting

### "og:image is missing on my home page"

- Confirm `docs/index.md` frontmatter has `image: img/cover.png` (the
  plain `image:` key, not `og:image:` or `twitter:image:`).
- Confirm `custom_dir: overrides` is under `theme:` in `mkdocs.yml`.
- Confirm the file is at `overrides/main.html` relative to `mkdocs.yml`, not
  under `docs/`.
- If the tags appear under `mkdocs build` but not `zensical build`, the book is
  still using the old hook (see Step 2).

### "og:image points to localhost, not the production URL"

- The override uses `site_url` from `mkdocs.yml`. Confirm it's set to the
  production URL (e.g. `https://dmccreary.github.io/<project>/`), not a
  localhost address.

### "Title is too short / description missing" warning from bk-check-social-cover

These are content fixes. Edit the page's `title:` / `description:` frontmatter,
or `site_name:` / `site_description:` in `mkdocs.yml`.

### "I want a different preview image on a specific chapter"

Add `image: img/chapters/01-foo.png` (or any path under `docs/`) to that
chapter's frontmatter.

## Related References

- `home-page-template.md` — establishes the frontmatter the override reads
- `cover-image-generator.md` — generates the `cover.png` it points to
- `mkdocs-features.md` — the MkDocs-only `social` plugin (Cairo-based)
