
# Init Textbook — Feature #0: New Textbook Scaffold

> Formerly the standalone skill `init-textbook`.

## Purpose

This skill drops a complete, sensible default scaffold into an empty (or
nearly empty) project directory so the user can run `zensical serve` and see a
working intelligent textbook within minutes. The book is built with **Zensical**,
which reads the same `mkdocs.yml` (MkDocs remains an alternative). The scaffold matches the
consensus pattern across our recent textbooks (cybersecurity, networking,
information-systems, ancient-history, statistics-course, token-efficiency,
quantum-computing, world-history, intelligent-textbooks, book-mascots) so the
project starts from the same baseline as everything else in the workspace.

The scaffold is intentionally **minimal-but-complete**: it ships only the
features that every recent textbook ends up using anyway (search, code copy,
admonitions, math via arithmatex, side navigation, CC BY-NC-SA license, the
intelligent-textbook URI scheme, the glightbox image lightbox, **a `cover.png`
plus a theme override that advertises that cover in the home page's social
preview tags**, and a GitHub Actions workflow that deploys the site).
Everything else — mascots, slide viewer, learning graph viewer, custom 404,
Cairo-based per-page social cards, Google Analytics, comments, kanban, etc. —
is left commented out or
absent so the user can layer it on incrementally via the other
book-installer features once they actually need it.

This separation of concerns matters: the feature #0 scaffold is run **once** at
project birth; the other book-installer features are layered on **many times**
thereafter. Trying to ship every feature in the initial scaffold turned out to
make new books slow to start and littered with config the user didn't
understand. The 40-feature list under book-installer is the menu, not the
default order.

## When to Use

Trigger this skill when the user says any of:

- "init textbook" / "initialize textbook" / "init-textbook"
- "create a new textbook"
- "scaffold a new book"
- "start a new intelligent textbook"
- "set up a new zensical textbook project" / "set up a new mkdocs textbook project"
- "I'm in an empty directory and want to start a book about X"

Do **not** trigger when:

- The directory already has a `mkdocs.yml` and `docs/` — that's a job for
  the other book-installer features or for individual generator skills.
- The user is asking how to *use* an existing textbook — that's a docs
  question, not a scaffolding job.

## What This Skill Creates

Relative to the project root the user is in:

```
<project-root>/
├── .github/
│   └── workflows/
│       └── docs.yml               # builds with Zensical, deploys to GitHub Pages
├── .gitignore                     # Python, Zensical/MkDocs, OS, and editor ignores
├── {{REPO_NAME}}.code-workspace   # VS Code workspace file
├── mkdocs.yml                     # rendered from assets/init-textbook/mkdocs.yml
├── AGENTS.md                      # agent instructions — the single source of truth
├── CLAUDE.md                      # contains only `@AGENTS.md` (one line, no other content)
├── CONTENT-GENERATION-GUIDE.md    # read-before-generating rules: CIS-driven word-count
│                                   # targets, anti-padding, MicroSim, and Markdown rules
├── overrides/
│   └── main.html                  # theme override: per-page og:image / twitter:image tags
├── hooks/
│   └── mkdocs_serve_warning.py    # MkDocs-only guard: warns on `mkdocs serve`
└── docs/
    ├── index.md                   # home page
    ├── about.md                   # audience + how to read
    ├── course-description.md      # seed for learning-graph-generator
    ├── contact.md                 # LinkedIn contact info
    ├── license.md                 # CC BY-NC-SA 4.0 deed
    ├── chapters/
    │   └── index.md               # "list of chapters" landing page
    ├── learning-graph/
    │   └── index.md               # learning-graph section landing page
    ├── sims/
    │   └── index.md               # MicroSim catalog landing page
    ├── css/
    │   └── extra.css              # cover-image + iframe styles
    ├── js/                        # empty — populated by book-installer features
    └── img/
        ├── cover.png              # generic 1731×909 cover (replace with book-specific art)
        └── license.png            # CC BY-NC-SA 4.0 badge image
```

All template files use `{{PLACEHOLDER}}` markers that the skill substitutes
with values gathered from the user.

## Inputs the Skill Must Gather

Before writing any files, ask the user for the following. Provide sensible
defaults where possible and let the user accept them with a single yes.

| Variable | Default | Notes |
|----------|---------|-------|
| `SITE_NAME` | (none — must ask) | The book's title in title case (e.g. "Quantum Computing") |
| `SITE_DESCRIPTION` | (none — must ask) | One-sentence description for SEO + social sharing |
| `SITE_AUTHOR` | "Dan McCreary" | Always "Dan McCreary" (capital C in both Mc and Creary) for this author. Do NOT copy `git config user.name`, which is "Dan Mccreary" (lowercase c) |
| `GITHUB_USERNAME` | "dmccreary" | Inferred from `git remote get-url origin` if available |
| `REPO_NAME` | basename of current directory | Inferred from `pwd` |
| `LINKEDIN_URL` | "https://www.linkedin.com/in/danmccreary/" | Author's LinkedIn — optional override |
| `PRIMARY_COLOR` | "indigo" | Material palette primary — common picks: indigo, blue, green, brown, deep orange |
| `ACCENT_COLOR` | "orange" | Material palette accent |
| `YEAR` | current year (2026) | For the copyright line |

If the user is in a hurry and says "use defaults", accept the inferred values
and proceed. Always confirm the substituted values back to the user in a
single block before writing files, so they can spot a wrong repo name or a
typo'd title.

## Workflow

### Step 1 — Verify the directory is fit for scaffolding

Run `ls -la` in the project root. The skill should refuse to overwrite when
any of these already exist:

- `mkdocs.yml`
- `docs/index.md`
- `docs/license.md`

If any are present, stop and tell the user — they likely want
`book-installer` instead. Do not silently merge or overwrite; the user's
existing content is the authoritative source.

### Step 2 — Gather inputs

Infer what you can:

```bash
git config user.name                 # → SITE_AUTHOR fallback
git remote get-url origin 2>/dev/null # → parse for GITHUB_USERNAME and REPO_NAME
basename "$(pwd)"                    # → REPO_NAME fallback
date +%Y                             # → YEAR
```

**Ensure the git branch is `main`.** This project's convention is `main`,
never `master` (see `edit_uri: 'blob/main/docs'` in
`assets/init-textbook/mkdocs.yml`, and every generated GitHub Pages URL). A
bare `git init` still defaults to `master` on many systems unless the user
has set `init.defaultBranch`, so don't rely on it:

```bash
if [ ! -d .git ]; then
  git init -b main                    # new repo — create it on main directly
else
  current_branch=$(git branch --show-current)
  if [ -z "$current_branch" ]; then
    # repo exists but has no commits yet — safe to repoint before the first commit
    git symbolic-ref HEAD refs/heads/main
  elif [ "$current_branch" != "main" ]; then
    echo "Repo is already on branch '$current_branch', not 'main'."
  fi
fi
```

If the repo already has commits on a branch other than `main`, do not rename
it silently — that can break anything already pushed to a remote under that
name. Tell the user and ask before running `git branch -m main`. Once they
confirm, **rename the existing branch** (`git branch -m <old> main`) rather
than creating a parallel `main` beside it — a second branch splits the
history in two and leaves the original as the one the remote still tracks.

Then ask the user once, in a single grouped prompt, for the remaining values
(`SITE_NAME`, `SITE_DESCRIPTION`, palette preferences) and to confirm the
inferred values. Do not pepper them with one-question-at-a-time prompts.

### Step 3 — Confirm the substitution table

Before writing anything, echo the resolved values back so the user can
correct them in one shot. Example:

```
About to scaffold:
  SITE_NAME         = Quantum Computing for Skeptics
  SITE_DESCRIPTION  = An interactive intelligent textbook examining...
  SITE_AUTHOR       = Dan McCreary
  GITHUB_USERNAME   = dmccreary
  REPO_NAME         = quantum-computing
  PRIMARY_COLOR     = indigo
  ACCENT_COLOR      = orange
  YEAR              = 2026

Site URL will be: https://dmccreary.github.io/quantum-computing/
Proceed? (yes/no)
```

### Step 4 — Create directories and copy templates

Create the directory tree shown above with `mkdir -p`. Then copy each file
from `assets/init-textbook/` into the project, performing placeholder
substitution on the text files. Include the hidden files (`.gitignore` and
`.github/workflows/docs.yml`); a `cp assets/init-textbook/*` glob skips them,
so use `cp -R assets/init-textbook/. <project-root>/`.

For text files, do a simple in-place substitution of every `{{VAR}}` token
(e.g. `{{SITE_NAME}}`, `{{SITE_DESCRIPTION}}`, etc.) with the value gathered
in Step 2. Use a small inline `sed` or Python step — do not require any
external dependencies. Leave `overrides/main.html` and
`.github/workflows/docs.yml` unchanged: their `{{ ... }}`, `{% ... %}` and
`${{ ... }}` expressions are template and Actions syntax. Replace only the
tokens listed in the inputs table.

For `docs/img/license.png` and `docs/img/cover.png`, copy the binaries as-is
(no substitution). Exclude image files from the substitution pass — running a
text rewriter over a PNG corrupts it.

**Agent instruction files — renamed on copy.** These two ship with a
`.template` suffix and must be renamed as they are copied, the same way
`project.code-workspace` becomes `{{REPO_NAME}}.code-workspace`:

| Asset | Copied to | Substitution |
|---|---|---|
| `AGENTS.md.template` | `AGENTS.md` | normal `{{VAR}}` pass |
| `CLAUDE.md.template` | `CLAUDE.md` | none — copy verbatim |

`AGENTS.md` is the single source of truth for agent rules. `CLAUDE.md` must end
up containing exactly one line, `@AGENTS.md`, so Claude Code imports the shared
rules instead of carrying a second copy that drifts. Never expand `CLAUDE.md`
with project rules — put them in `AGENTS.md` where every agent can read them.

The `.template` suffix exists because an unsuffixed `CLAUDE.md` sitting in
`assets/init-textbook/` is a live instruction file, not inert data: any agent
session whose working directory is at or below that assets directory loads it
and tries to import a template `AGENTS.md` still full of `{{PLACEHOLDER}}`
tokens. Suffixing both files keeps them inert until the scaffold renames them
into a real book. Do not drop the suffix to "simplify" the copy step.

**Ordering footgun.** If you implement the substitution as a shell loop reading
values from environment variables, export the variables *before* the loop runs.
Exporting them afterward makes every `{{VAR}}` expand to the empty string, and
the failure is silent — you get a valid-looking `mkdocs.yml` with
`site_name: ''` and `site_url: 'https://.github.io//'`. After substituting,
always assert that no tokens remain and no values are blank:

```bash
grep -rn '{{[A-Z_]*}}' . --exclude-dir=.git --exclude-dir=site || echo "no placeholders left"
grep -nE "^(site_name|site_description|site_url):" mkdocs.yml

# No asset should survive the copy still wearing its .template suffix.
find . -name '*.template' -not -path './.git/*' | grep . && echo "ERROR: unrenamed template" || echo "no stray templates"

# CLAUDE.md must be the one-line pointer, nothing more.
[ "$(tr -d '[:space:]' < CLAUDE.md)" = "@AGENTS.md" ] && echo "CLAUDE.md OK" || echo "ERROR: CLAUDE.md is not the one-line pointer"
```

### Step 5 — Verify the result builds

Zensical goes in its **own** Python environment (conda env `zensical`). Never
install it into the env that holds `mkdocs-material`: their
`pymdown-extensions` pins conflict. If the env is missing, suggest:

```bash
conda create -n zensical python=3
conda activate zensical
pip install zensical
```

Then build:

```bash
conda activate zensical
zensical build --strict
```

`--strict` aborts on warnings, so it catches broken nav links right away. The
scaffold is designed to pass with no chapter content yet, because every nav
entry that points at a not-yet-generated file is left commented out. The
lightbox and search are built into Zensical, so no plugin installs are needed.

Confirm the theme override is wired correctly by checking the built home page's
social tags:

```bash
grep -oE '(og|twitter):image" content="[^"]*"' site/index.html
# expect: both URLs are absolute and end with /img/cover.png
```

If the tags are missing, check that `mkdocs.yml` has `custom_dir: overrides`
under `theme:` and that `overrides/main.html` is at the project root, not under
`docs/`. (The override only acts on pages that declare `image:` in frontmatter;
the scaffold's `docs/index.md` does, so a clean scaffold passes on the home
page.)

Do **not** run `zensical serve` (or `mkdocs serve`) yourself — the user runs
the server in their own terminal and watches it for rebuilds.

**MkDocs alternative.** Only for someone who is staying on MkDocs, in the MkDocs
env (not the Zensical one):

```bash
pip install mkdocs mkdocs-material mkdocs-glightbox
mkdocs build --strict
```

### Step 6 — Deployment and GitHub Pages settings

**Default route.** Push to `main`; `.github/workflows/docs.yml` runs
`zensical build --clean` and publishes the site. There is no `gh-deploy` command
in Zensical and no `gh-pages` branch. The repository's Pages setting must be
**Settings → Pages → Source: GitHub Actions**. Changing that setting needs the
user's confirmation, so tell them and ask. Set it before the first push, or
re-run the workflow afterward.

**Default branch check.** Run this whenever a GitHub remote exists:

```bash
gh repo view --json defaultBranchRef -q '.defaultBranchRef.name' 2>/dev/null
```

- No `gh` CLI, not authenticated, or no `origin` remote yet (brand-new local
  scaffold that hasn't been pushed) → skip silently, but tell the user this
  check should be re-run after the first push.
- Result is `main` → fine, nothing to do.
- Anything else → report it plainly and **ask before fixing it** — changing a
  repository setting needs explicit confirmation:

  ```
  ⚠️  This repo's default branch on GitHub is "gh-pages", not "main".
  Want me to fix it? I'd run:
    gh repo edit <owner>/<repo> --default-branch main
  ```

  `main` must already exist as a remote branch for this to succeed — if
  `git push -u origin main` hasn't happened yet, do that first.

**MkDocs alternative: guard against `gh-pages` becoming the default branch.**
**This has happened twice before.** If `mkdocs gh-deploy` pushes the `gh-pages`
branch to GitHub before `main` has been pushed there, GitHub can silently pick
`gh-pages` as the repository's default branch, since it is the only branch that
exists yet. Such a repo shows the built site (not the source) as the landing
page, breaks the `edit_uri` links in `mkdocs.yml`, and confuses PR targeting.
So always `git push -u origin main` *before* the first `mkdocs gh-deploy`. A
book deployed this way also needs its Pages source set to the `gh-pages` branch,
and should delete `.github/workflows/docs.yml` so the two routes don't compete.

### Step 7 — Print the next-steps menu

End by pointing the user at `book-installer` for everything else. Show this
exact list (it mirrors the book-installer feature checklist) so the user
knows what is **not** in the scaffold and how to add each thing later:

```
Scaffold complete. Next steps via book-installer features:

  Branding & content polish
    2.  Site logo                       (book-installer 2)
    3.  Favicon                         (book-installer 3)
    4.  Cover image & social preview    (book-installer 4)
    5.  Math equations (KaTeX/MathJax)  (book-installer 5)
    8.  Mermaid diagrams                (book-installer 8)
   11.  Custom prompt admonitions       (book-installer 11)

  Educational features
   12.  Interactive quizzes             (book-installer 12)
   23.  Learning graph viewer           (book-installer 23)
   30.  Learning mascot                 (book-installer 30)
   31.  Instructor's guide              (book-installer 31)
   33.  Document status indicators      (book-installer 33)
   37.  Slide generator                 (book-installer 37)

  Engagement & analytics
   15.  Simple feedback (thumbs)        (book-installer 15)
   16.  Detailed comments (Giscus)      (book-installer 16)
   25.  Google Analytics                (book-installer 25)

  Project hygiene
   24.  Skill usage tracker             (book-installer 24)
   29.  Feature checklist (auto-detect) (book-installer 29)
   34.  Kanban project board            (book-installer 34)
   36.  About page (richer)             (book-installer 36)
   38.  Reading level analysis          (book-installer 38)

Then, when the course-description.md is filled in:
   - course-description-analyzer  (validate completeness)
   - learning-graph-generator     (build 200-concept DAG)
   - book-chapter-generator       (design chapter structure)
   - chapter-content-generator    (fill chapters)
   - microsim-generator           (interactive sims)
   - glossary-generator, faq-generator, quiz-generator
```

The numbers match the book-installer feature checklist (Step 1 of SKILL.md)
so the user can paste the number straight back into book-installer. Feature 41
(MkDocs-serve warning) is not listed because the scaffold already installs it.

## Why these defaults and not others

Every choice here is the consensus across the 10 most recent textbooks in the
workspace. The reasoning is worth understanding so the skill can be extended
sensibly:

- **No `navigation.tabs`.** The project CLAUDE.md is explicit: these books
  use side navigation optimized for wide landscape screens. Top tabs waste
  vertical space.
- **`pymdownx.arithmatex` is enabled in its currency-safe form
  (`inline_syntax: ['round']`) but no KaTeX JS yet.** Every recent book ends
  up needing equations. Inline math is `\( ... \)` only, so prices like `$20`
  never trigger math. The renderer is a book-installer add (feature 5, KaTeX);
  until then LaTeX renders as plain text, which is harmless.
- **Zensical is the default generator.** It is the successor to MkDocs from the
  Material for MkDocs team and reads the same `mkdocs.yml`, so the config stays
  usable with MkDocs. `theme.variant: classic` gives the Material look; MkDocs
  ignores the key.
- **Deployment is a GitHub Actions workflow.** Zensical has no `gh-deploy`, so
  `.github/workflows/docs.yml` builds and publishes on every push to `main`.
- **The MkDocs serve warning ships from birth.** MkDocs does not rewrite
  relative `<iframe src>` paths the way Zensical does, so an accidental
  `mkdocs serve` shows broken MicroSim frames. `hooks/mkdocs_serve_warning.py`
  says so in the console. Zensical ignores `hooks:` entirely, so never put
  page-output logic in a hook.
- **`exclude_docs:` is populated up front.** Without it, every book ends up
  with `image-prompt*.md` and `TODO.md` files leaking into the search index
  and sitemap. The exclude block is small and cheap.
- **`extra.schema:` URI is always present.** This is how books are
  discovered as intelligent textbooks across GitHub; cost is one line, value
  is real.
- **`generator: false` is on by default.** Every recent book sets this;
  no point omitting it from the scaffold.
- **No `watch:` block.** Zensical and MkDocs both watch `docs/` and the config
  file already, and listing `mkdocs.yml` there broke builds on Zensical before
  0.0.62.
- **No `social` plugin in the default, but the theme override IS on.**
  Zensical does not support the `social` plugin yet. Under MkDocs it needs
  `pip install "mkdocs-material[imaging]"` plus a system-level Cairo install on
  macOS, so it is left commented out. Instead, the scaffold ships
  `overrides/main.html`, loaded by `theme.custom_dir`. It has one job: when a
  page declares `image:` in its frontmatter, it adds `og:*` and `twitter:*`
  tags for that page, with `site_url + image` as the image (an `image:` that
  starts with `http` is used as is). Pages without `image:` are untouched.

  The scaffold's `docs/index.md` template declares `image: img/cover.png`, so
  the home page unfurls with the book cover out of the box and verifies clean
  against `~/.local/bin/bk-check-social-cover`.

  **Historical footgun:** earlier scaffolds did this with an MkDocs hook,
  `plugins/social_override.py`, loaded via `hooks:`. Zensical silently ignores
  `hooks:`, so those books lose their social tags when built with Zensical.
  Replace the hook with the template override (see `social-media-preview.md`).

  **Second historical footgun:** a version of that hook injected tags on every
  page and defaulted every page's image to `img/cover.png` site-wide, which
  forced the book cover onto every chapter unfurl regardless of author intent.
  Keep the override per-page-explicit: no `image:` in frontmatter means no-op.
- **No mascot logo path baked in.** Several recent books point `theme.logo`
  at `img/mascot/neutral.png` — but only after the mascot exists. Pointing
  at a missing file breaks the build. The scaffold leaves `theme.logo`
  commented out and the `learning-mascot` book-installer feature wires it
  up later.
- **Light palette only at first.** Auto light/dark with custom colors (as
  in cybersecurity, networking, information-systems) requires a non-trivial
  CSS file. The scaffold uses a single Material palette pair (indigo/orange
  by default, easily swapped) and lets the user opt into dark mode later
  via book-installer if they want it.
- **`CONTENT-GENERATION-GUIDE.md` ships from birth, not bolted on later.**
  This file used to be created only by the `learning-mascot` feature (#30),
  which meant any book that skipped a mascot had no home for the
  content-generation rules that `chapter-content-generator` and
  `book-chapter-generator` actually depend on — most importantly the
  CIS-driven Elaboration Budget (Step 2.3b of `chapter-content-generator`),
  which needs the anti-padding rules right next to it to keep agents from
  padding low-tier concepts to "feel complete." Scaffolding it at project
  birth means every book gets these rules regardless of whether it ever adds
  a mascot. If `learning-mascot` is installed later, it inserts its
  `## Learning Mascot` and `## Quality Assurance & Validation` sections into
  this existing file rather than creating a second copy (see
  `learning-mascot.md`, Step 7).
- **`AGENTS.md` holds the agent rules; `CLAUDE.md` is a one-line pointer.**
  Earlier books duplicated the same instructions into both files, and the two
  copies drifted — `quantum-computing` and `information-systems` each carry a
  byte-identical 374- and 215-line pair that has to be edited twice to stay in
  sync, and any agent reading only one of them gets a stale rule set. The
  scaffold now writes the real content **once** to `AGENTS.md` and makes
  `CLAUDE.md` contain exactly `@AGENTS.md` and nothing else — Claude Code
  resolves the `@` as an import, and every other agent (Codex, Cursor, Copilot)
  reads `AGENTS.md` natively. One file to edit, every agent sees the same
  rules. `p5-textbook` is the reference implementation of this pattern.

  **Do not "helpfully" copy the rules back into `CLAUDE.md`.** A `CLAUDE.md`
  longer than one line means the split has been broken and the drift is back.

## MicroSim Status Indicators

Every scaffolded book ships with a status indicator wired into the left nav for
`docs/sims/<sim>/index.md` pages. The vocabulary is fixed at five values, and the
indicator can be read at a glance:

| Status         | Icon                  | Meaning                                                        |
|----------------|-----------------------|----------------------------------------------------------------|
| `scaffold`     | red dot               | Spec exists; no implementation yet.                            |
| `built`        | orange dot            | Implementation exists; not yet reviewed by author.             |
| `implemented`  | blue dot              | The MicroSim works (the microsim-utils pipeline's name for it). |
| `instrumented` | teal **signal** icon  | The MicroSim emits xAPI events (Full and Compact streams).      |
| `approved`     | green check           | Author tested it and approved it for learners.                  |

How to use the vocabulary:

- **`scaffold`** — every MicroSim `index.md` should be born with
  `status: scaffold` in its frontmatter. The `microsim-generator` skill (and
  any sim-scaffolding skill that follows this convention) sets this when
  it first writes the file.
- **`built`** — once a generator writes a real implementation (substantive
  HTML/JS in the sim directory, not just a placeholder), it should bump the
  status to `built`. The book author still needs to sign off.
- **`implemented`** — the working-sim status that the microsim-utils pipeline
  (`extract-sim-specs.py`, `generate-todo.py`) and most existing books use. Books
  whose sims already say `implemented` need it registered. Otherwise Material shows
  its generic "i in a circle" with no tooltip, which is what every such sim in
  learning-record-store and 3d-printing-course showed until 2026-09-26.
- **`instrumented`** — set by the `add-xapi-events-to-microsim` skill
  (`scripts/sync-status.py --apply`) on every sim whose `main.html` loads the xAPI
  runtime (`lrs-sim.js`) and whose code calls `LRSSim.create`. It marks that the
  capability is present, whether or not the teaching panel is on; readers can show
  it with `?xapi=teaching`.
  - The icon is **always** the teal "signal" (Material Design Icons
    `access-point`), the standard for xAPI instrumentation in every book.
  - Don't swap it for a dot.
  - Generators should never set `instrumented` by hand; the script derives it from
    the code.
- **`approved`** — the human author flips this manually after they've
  loaded the sim, exercised the controls, and confirmed the learning value.
  Generators should never auto-advance to `approved`, and `sync-status.py` never
  overwrites it.

The plumbing is already in place after `init-textbook` runs:

- `mkdocs.yml` has `extra.status` declaring all five names with tooltip text.
  The theme won't render the indicator unless the name is registered here.
- `docs/css/extra.css` defines a `--md-status--<name>` CSS custom property for each
  name, holding an inline SVG data URI. Its `:after` rules paint them red, orange,
  blue, teal and green, and its `:hover:after` rules use darker shades of the same
  hues.

For a book created **before** these five existed, run `add-xapi-events-to-microsim`'s
`sync-status.py --apply` when its first sim is instrumented. It appends the
`instrumented` CSS and tooltip if they're missing.

**Do not add `theme.icon.status` to `mkdocs.yml`.** The Material docs make
this look like the right knob for setting status icons; on the community
edition it is silently ignored and the indicator falls back to a generic
"i in a circle" icon with no build-time warning. The CSS-variable approach
in `extra.css` is what actually works on community Material and is the
load-bearing piece. (This footgun cost an afternoon to track down on the
xapi-course book — see `xapi-course/logs/microsim-status-icons.md` for the
full incident report.)

If a future book wants a sixth status (e.g. `in-review`) or different
colors, the pattern is: add an `extra.status.<name>` entry to `mkdocs.yml`,
and add a matching `--md-status--<name>` CSS variable + `.md-status--<name>:after`
rule + `.md-status--<name>:hover:after` rule to `extra.css`. Keep the two
files in sync — adding only one half is the failure mode.

## Footgun Avoidance

- **Never overwrite an existing `mkdocs.yml`.** The Step 1 check is
  load-bearing: the silent-overwrite footgun (delete user's careful nav
  list, replace with template) is exactly the kind of damage that's hard to
  undo if it makes it into a commit.
- **Confirm substitutions in one block before writing.** A typo in
  `REPO_NAME` ripples into the site URL, edit URI, and copyright link.
  Showing the resolved table and waiting for "yes" makes the error visible
  before files exist.
- **Do not enable plugins that need extra pip installs by default.**
  Default-enabled `social` plugin would fail-on-first-build for any user
  without Cairo installed. Users hate "fresh project doesn't build."
  The one exception is `glightbox`: it is built into Zensical, and for MkDocs
  it is a pure-Python package (`mkdocs-glightbox`).
- **The default branch is always `main` — never `master` or `gh-pages`.**
  Two independent paths lead to a wrong default: `git init` still creates
  `master` on any system without `init.defaultBranch` set (caught in
  Step 2), and, on the MkDocs alternative, a `mkdocs gh-deploy` that runs
  before `main` has ever been pushed lets GitHub adopt `gh-pages` as the default (caught in Step 6).
  Both checks are load-bearing — neither one covers the other case.
  Renaming a local branch and changing a remote's default branch are both
  shared-state edits: report the problem and get confirmation first.

## Files for this feature

```
book-installer/
└── assets/
    └── init-textbook/
        ├── .github/workflows/docs.yml         # Zensical build + GitHub Pages deploy
        ├── .gitignore                         # Python, Zensical/MkDocs, OS, editor ignores
        ├── project.code-workspace             # VS Code workspace (renamed to {{REPO_NAME}}.code-workspace)
        ├── mkdocs.yml                         # the main config template
        ├── AGENTS.md.template                 # → AGENTS.md; {{SITE_NAME}}/{{REPO_NAME}} substituted
        ├── CLAUDE.md.template                 # → CLAUDE.md; verbatim one-liner `@AGENTS.md`
        ├── CONTENT-GENERATION-GUIDE.md        # copied to project root, {{SITE_NAME}} substituted
        ├── overrides/main.html                # og:/twitter: meta-tag theme override
        ├── hooks/mkdocs_serve_warning.py      # MkDocs-only `mkdocs serve` warning
        └── docs/
            ├── index.md
            ├── about.md
            ├── course-description.md
            ├── contact.md
            ├── license.md
            ├── chapters/
            │   └── index.md
            ├── learning-graph/
            │   └── index.md
            ├── sims/
            │   └── index.md
            ├── css/
            │   └── extra.css
            └── img/
                ├── cover.png                  # generic 1731×909 cover image (replace with book-specific art)
                └── license.png                # CC BY-NC-SA 4.0 badge
```

## Examples

### Example 1: Fresh start, defaults

**User:** "init textbook"

**Skill response:**
1. `ls -la` shows directory is empty (or just has `.git/`).
2. Read `git config user.name`, `git remote get-url origin`, `basename "$(pwd)"`.
3. Ensure the repo exists and is on branch `main` (`git init -b main` if no `.git/` yet).
4. Ask the user for `SITE_NAME` and `SITE_DESCRIPTION`; offer to default the rest.
5. Echo the resolved table; wait for confirmation.
6. Create directories, copy + substitute templates, copy `license.png`.
7. Suggest `zensical build --strict` (in the `zensical` env).
8. If a GitHub remote exists, check that its default branch is `main`, and
   remind the user to set Pages to Source: GitHub Actions.
9. Print the next-steps menu pointing at `book-installer`.

### Example 2: Directory already has content

**User:** "scaffold a new textbook"

**Skill response:** notices `mkdocs.yml` is present, refuses to overwrite,
suggests the user either use other book-installer features to enrich the
existing project, or run feature #0 from a fresh directory.

### Example 3: User wants a specific palette

**User:** "init-textbook for a biology book, primary=green accent=amber"

**Skill response:** uses `green` / `amber` for the palette in mkdocs.yml,
proceeds with the rest of the defaults inferred from git, asks only for
`SITE_NAME` and `SITE_DESCRIPTION`.
