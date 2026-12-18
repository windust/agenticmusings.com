# agenticmusings.com

Freddy's personal blog about building software with AI agents, with a focus on small local
models. It is a Hugo static site, published to GitHub Pages by a GitHub Actions workflow. The
source repo is public: anything pushed to any branch is visible to everyone.

## Layout

- `hugo.toml`: site config (title, menus, the `tags` and `series` taxonomies, code highlighting).
- `content/posts/`: one Markdown file per post. Posts appear on the home page and in `/index.xml`.
- `content/series/small-weights/_index.md`: intro text for the **Small Weights** series, the
  posts about getting small local models to do real software work. A post joins the series with
  `series: ["Small Weights"]` in its front matter; the series has its own page and feed at
  `/series/small-weights/`.
- `content/about.md`: the About page.
- `layouts/`: the site's own templates (no third-party theme, on purpose: fewer moving parts and
  nothing to break on Hugo upgrades). `baseof.html` is the page shell; `home.html`, `list.html`,
  `taxonomy.html` and `single.html` fill its `main` block; shared pieces are in `layouts/_partials/`.
- `static/css/site.css`: the only stylesheet.
- `archetypes/default.md`: the front matter every new post starts with.
- `.github/workflows/hugo.yml`: builds and deploys on every push to `main`.

## Build and preview

Hugo is installed locally as a snap (`/snap/bin/hugo`, v0.172.3). Keep `HUGO_VERSION` in the
workflow equal to the local version when upgrading.

- Preview with drafts: `hugo server -D`, then open http://localhost:1313.
- Production build check: `hugo --gc --minify` (writes `public/`, which is gitignored). It must
  finish with no `WARN` or `ERROR` lines; fix deprecation warnings rather than ignore them.
- The snap build cannot write outside the home directory (for example `/tmp`); build into the
  repo's `public/`.

## Writing a post

1. `hugo new content posts/<slug>.md`. The slug becomes the URL (`/posts/<slug>/`), so choose
   it once and never change it after publishing: links and feed readers depend on it.
2. Fill in `title`, `summary` (one or two sentences, shown on the lists and in search results),
   `tags`, and `series` if it belongs to one. Images go next to the post as a page bundle
   (`content/posts/<slug>/index.md` plus image files) or in `static/images/`.
3. The post stays `draft: true` until Freddy approves it. Drafts are not built in production,
   but the file is still public once pushed, so draft on a branch only if it is fine for
   anyone to read it early.
4. Run the production build check above before proposing the change.

## Publishing

Merging or pushing to `main` publishes: the workflow builds with Hugo and deploys to Pages in
about a minute. Only publish (set `draft: false`, push or merge to `main`) when Freddy asks.
Check the run with `gh run list --workflow hugo.yml` and the live page afterwards.

The workflow builds with `--baseURL` taken from the Pages settings, so links are correct both at
`https://windust.github.io/agenticmusings.com/` and at the custom domain once it is configured.

## Content rules

- Lead with the evidence: model, hardware, pass counts, what was measured and how. Say when a
  result comes from one run. Link the public evidence (for example the NOME repo's `research/`
  folder) rather than restating it unsourced.
- Never publish secrets, private hostnames, local file paths, or details of private repos or
  clients. Check code snippets and logs for these before publishing.

## One-time setup status

- [x] GitHub: Settings -> Pages -> Source = "GitHub Actions" (enabled 2026-12-17).
- [ ] Custom domain `agenticmusings.com`: set it in Settings -> Pages, add the DNS records GitHub
      lists (apex A/AAAA records, `www` CNAME to `windust.github.io`), then enable "Enforce HTTPS".
- [ ] `smallweights.com`: register it and redirect it to
      `https://agenticmusings.com/series/small-weights/` (a registrar or DNS-level redirect; it
      does not need its own site).

Update this list as steps are done.
