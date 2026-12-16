
# Google Analytics — Feature #25: Register a Book with GA4

> Formerly the standalone skill `register-book-analytics`.

This guide registers a new Zensical (or MkDocs Material) site as a Google Analytics 4 (GA4) property,
captures the Measurement ID, writes it into `mkdocs.yml`, verifies the tag is injected,
and commits/deploys.

## Inputs to gather first

Read these from the repo and/or confirm with the user:

- **Repo path** – local folder containing `mkdocs.yml` (e.g. `~/Documents/ws/<book>`).
- **Site URL** – usually `site_url:` in `mkdocs.yml` (e.g. `https://dmccreary.github.io/<book>/`).
- **GA settings** (defaults below, override if the user says otherwise):
  - Reporting time zone: **US / Chicago** (GMT-05:00 Chicago Time)
  - Business size: **Small – 1 to 10 employees**
  - Industry category: **Jobs & Education** (GA4 has no literal "Education and Training"
    option; "Jobs & Education" is the correct closest match — use it unless told otherwise)
  - Business objective: **Understand web and/or app traffic** (best fit for a docs site)

Open `mkdocs.yml` and confirm there is no existing `extra.analytics` block before starting.

## Step 1 — Create the GA4 property (Claude in Chrome)

Requires the Claude in Chrome extension connected and the user logged into Google Analytics.

1. Navigate to `https://analytics.google.com/analytics/web/` and wait for it to load.
2. Open **Admin → Create property** (or the "Create property" card on Home). This launches a
   4-step wizard: Property creation → Business details → Business objectives → Data collection.
3. **Property creation:** enter the property **name** (match the book's `site_name`). Change
   the **Reporting time zone** — click the time-zone dropdown, type `Chicago`, select
   "(GMT-05:00) Chicago Time". Leave currency as USD. Click **Next**.
4. **Business details:** open the **Industry category** dropdown, type `Education`, select
   **Jobs & Education**. Select **Small - 1 to 10 employees**. Click **Next**.
5. **Business objectives:** check **Understand web and/or app traffic**. The action button on
   this step is labeled **Create** (not "Next") — click it to create the property.

## Step 2 — Create the Web data stream and capture the Measurement ID

The number shown in the stream list (e.g. `15014865793`) is the **Stream ID, NOT** the
Measurement ID. The Measurement ID (format `G-XXXXXXXXXX`) only appears in the Google tag.

1. On the **Data collection** step choose **Web** as the platform.
2. In "Set up your web stream": set **Website URL** (protocol `https://` + host/path, e.g.
   `dmccreary.github.io/<book>/`) and a **Stream name** (the book name). Leave Enhanced
   measurement on. Click **Create & continue**.
3. The "Set up a Google tag" panel appears. Read the **Measurement ID** from the snippet —
   it appears as `gtag/js?id=G-XXXXXXXXXX` and `gtag('config', 'G-XXXXXXXXXX')`.
4. **Verify the exact characters** by zooming into the code block (don't trust a quick glance;
   `0/O`, `1/I`, `Q/O` are easy to misread). Record the `G-...` value.

## Step 3 — Add the ID to mkdocs.yml

Zensical and MkDocs Material both read analytics from `extra.analytics`. If an `extra:` block already exists,
**merge** into it rather than adding a second `extra:` key (duplicate top-level keys break YAML).

```yaml
extra:
  analytics:
    provider: google
    property: G-XXXXXXXXXX
  # ...keep any existing schema/social/etc. keys here...
```

## Cookie consent: do not add a consent form by default

Do not add `extra.consent` as part of this feature. A consent form is easy to add, but it
leaves readers with the impression that they are being tracked as individuals, which is not
our intent. We use Google Analytics to see how a book is used, not to identify readers.

If the author asks about it or asks for one, give them the facts so they can decide:

- GA4 sets first-party cookies (`_ga`, `_ga_<ID>`) holding a random ID for each browser. It
  does not give the site owner a reader's name or email.
- EU and UK rules generally require consent for those cookies even so, and some schools may
  not approve a site that tracks without it.

## Step 4 — Build and verify the tag (do this before deploying)

Build and confirm the ID is injected into the HTML:

```bash
cd <repo>
zensical build                               # in the `zensical` env; writes site/
grep -c "G-XXXXXXXXXX" site/index.html       # expect >= 1
grep -o "googletagmanager.com/gtag/js?id=G-XXXXXXXXXX" site/index.html
```

For a book still on MkDocs, build with `mkdocs build -q -d /tmp/site_verify`
(`mkdocs-material` must be installed) and grep that directory instead.

A non-zero count confirms the theme picked up the analytics config.

## Step 5 — Commit, push, deploy

```bash
cd <repo>
git add mkdocs.yml
git commit -m "Add Google Analytics property G-XXXXXXXXXX to mkdocs.yml"
git push origin main  # Zensical: the docs.yml workflow builds and deploys
```

For a book still on MkDocs, follow the push with `mkdocs gh-deploy`, which
builds and pushes the site to the `gh-pages` branch.

After deploy, optionally confirm the live tag:
`curl -s https://dmccreary.github.io/<book>/ | grep -o "G-XXXXXXXXXX"`.

## Environment notes / known limitations

These matter when running inside the Cowork sandbox (vs. the user's own terminal):

- **GitHub credentials:** the Cowork Linux sandbox has **no push credentials**. `git push`
  (and, for MkDocs books, `mkdocs gh-deploy`) will fail with
  "could not read Username for https://github.com". When this happens, do the GA registration,
  the `mkdocs.yml` edit, the build-verify, and the local `git commit`, then hand the user the
  exact `git push` (MkDocs books: also `mkdocs gh-deploy`) command to run in their own terminal.
- **Mount delete restrictions:** the sandbox mount may forbid deleting files. This can (a) break
  a build that cleans the existing `site/` dir (do not pass `--clean`; with MkDocs, build to a
  temp dir), and
  (b) leave stale `.git/*.lock` files after a commit. If you see
  `unable to unlink .git/HEAD.lock` / `index.lock`, tell the user to run
  `rm -f .git/HEAD.lock .git/index.lock .git/objects/maintenance.lock` before their next git command.
- **Generator:** verification needs `pip install zensical` in its own environment (MkDocs books:
  `pip install mkdocs-material`).
