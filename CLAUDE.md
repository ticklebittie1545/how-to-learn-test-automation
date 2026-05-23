# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

`how-to-learn-test-automation` is a **community-driven, content-only documentation
site** — a curated reference of resources (blog posts, newsletters, YouTube videos,
courses, podcasts) for learning test automation. There is **no application code**.

The site is built with [MkDocs](https://www.mkdocs.org/) using the
[Material](https://squidfunk.github.io/mkdocs-material/) theme and deployed to GitHub
Pages at <https://automationhacks.io/how-to-learn-test-automation/>.

The substance of this project is **Markdown content**. Almost all changes are edits to
files under `docs/`.

## Repository layout

```
.
├── docs/                 # All site content (Markdown). This is where edits happen.
│   ├── index.md          # Landing page; manually curated links to section pages
│   ├── tech/             # Technical learning resources
│   │   ├── web.md, mobile.md, backend.md, accessibility.md,
│   │   ├── security.md, cloud.md, sast.md, test-runners.md,
│   │   ├── good-practices.md, collections.md
│   └── community/        # Community / soft-skills resources
│       ├── community.md, leadership.md, newsletters.md,
│       ├── people-to-follow.md, podcasts.md, articles.md,
│       ├── reports.md, youtube.md
│       └── images/       # PNGs referenced by community pages
├── mkdocs.yml            # MkDocs site + theme config
├── Pipfile               # Python env declaration (Python 3.8); no packages pinned
├── .github/workflows/
│   ├── ci.yml            # Auto-deploy to GitHub Pages on push to main/master
│   └── build.yml         # Validate `mkdocs build --strict` on pull requests
├── .gitignore            # Ignores build output (site/) and Python caches
├── .nojekyll             # Tells GitHub Pages not to run Jekyll
├── README.md             # Project intro + local build instructions
├── CONTRIBUTING.md       # How to contribute content
└── LICENSE
```

The site has two top-level sections, **Tech** and **Community**, mirrored by the
`docs/tech/` and `docs/community/` directories.

## Common task: adding or editing a resource

This is the dominant workflow. To add a resource:

1. Pick the most relevant existing file under `docs/tech/` or `docs/community/`.
2. Add a Markdown bullet following the existing style in that file.
3. Verify locally with `mkdocs serve` if possible (see below).
4. Commit and push.

## Content conventions

Follow the patterns already present in the files — consistency matters more than
any rule below.

- Every page starts with a single `# H1` title.
- Resources are **unordered list items** with a Markdown link:
  - `- [Resource title](https://url)` 
  - Optionally append a short description after a colon:
    `- [Title](https://url) : one-line description.`
  - Optionally append a bracketed qualifier, e.g. `[For Salesforce]`.
- Group related resources under `## H2` / `### H3` headings (e.g. "UI Testing",
  "API testing", "On Appium").
- Pages still in progress are marked simply with `WIP` (see `docs/tech/security.md`).
- Prefer adding to an existing, on-topic page over creating a new one. New pages are
  rare and warrant a discussion in the PR.
- Use real, working URLs only. **Never invent or guess URLs** — only add links the
  user supplied or that exist in the repo/source material.

### Linking new pages into the site

`mkdocs.yml` does **not** define a `nav:` section, so MkDocs auto-generates navigation
from the files in `docs/`. However, `docs/index.md` contains a **manually maintained**
list of section links. If you add a brand-new page, also add a link to it from
`docs/index.md` (and from the relevant section page if appropriate) so users can find
it — otherwise it only appears in auto-generated nav.

The `meta` Markdown extension is enabled, so a page may begin with YAML-style front
matter (key: value lines) before the `# H1`. Most pages don't use it.

## Building and previewing locally

The README documents the pipenv-based flow. Note the `Pipfile` does **not** pin
`mkdocs` / `mkdocs-material`, so you typically install it explicitly:

```zsh
# Option A: with pipenv (per README)
pipenv install
pipenv run pip install mkdocs-material
pipenv run mkdocs serve

# Option B: plain pip (matches what CI installs)
pip install mkdocs-material
mkdocs serve        # live-reload preview at http://127.0.0.1:8000
mkdocs build        # static build into ./site (gitignored output)
mkdocs build --strict   # what CI runs on PRs; fails on broken links / bad config
```

`mkdocs-material` bundles MkDocs itself, so installing it is sufficient.

Run `mkdocs build --strict` before pushing content changes — it's the same check
CI runs on every pull request (see below) and catches broken internal links and
configuration errors that a plain `build` only warns about.

## CI / deployment

Two GitHub Actions workflows govern this repo:

- **`build.yml`** runs on every **pull request** targeting `main`/`master`. It installs
  `mkdocs-material` and runs `mkdocs build --strict`, failing the check if the site
  doesn't build cleanly (e.g. a broken internal link). This is the gate that protects
  `main` from content that would break the deploy. It does **not** deploy anything.
- **`ci.yml`** runs on every **push** to `main`/`master`. It installs `mkdocs-material`
  and runs `mkdocs gh-deploy --force`, which builds the site and pushes it to the
  `gh-pages` branch that GitHub Pages serves.

Deployment is **fully automated** — merging content to `main` is all that's needed to
publish. Do **not** manually run `mkdocs gh-deploy` or edit the `gh-pages` branch.

> Note on analytics: `mkdocs.yml` previously carried a deprecated `google_analytics`
> (Universal Analytics) option that newer MkDocs/Material no longer inject and that
> Google sunset in 2023. It has been removed. To re-enable analytics, configure a GA4
> property via Material's `extra.analytics` block — never invent a measurement ID.

## Git / contribution workflow

Per `CONTRIBUTING.md`, contributions go through pull requests reviewed by the
maintainer:

```zsh
git checkout -b <branch_name>
git add <files>
git commit -m "<message>"
git push --set-upstream origin <branch_name>
# then open a PR
```

Commit messages in history are short and imperative/descriptive
(e.g. "Add mobile testing resources", "Codeless tools"). Match that style.

Do not create a pull request unless explicitly asked.

## Guidance for AI assistants

- This is a **content repo, not a code repo** — the goal of most tasks is accurate,
  well-organized, well-formatted Markdown, not software changes.
- Stay within `docs/` for content edits; touch `mkdocs.yml`, `Pipfile`, or
  `.github/` only when the task is explicitly about site config or CI.
- Preserve each file's existing formatting and list style; don't reflow or
  reorganize unrelated content while making a small addition.
- Verify links resolve to real pages; never fabricate URLs.
- Keep changes minimal and focused on what was requested.
