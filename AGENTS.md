# AGENTS.md

Guidance for AI assistants (Claude, Posit Assistant, etc.) working in this repo.

## What this is

Personal/business website for David John Baker, served at **redgranite.group**
(see `CNAME`). Built with Quarto as a static website and published via GitHub
Pages from the `docs/` folder on the default branch.

- Remote: `git@github.com:davidjohnbaker1/davidjohnbakerdev.git`
- Tasks and known issues are tracked in `TODO.md`. Check it before starting
  work, and update it (tick items off, add new findings) when you finish.

## Layout

| Path | Purpose |
|------|---------|
| `_quarto.yml` | Site config (navbar, theme, `output-dir: docs`). The `render:` list controls which pages are published; add new pages there, or they won't be built (this also keeps `TODO.md` off the site). |
| `index.qmd` | Home page: bio, links, career timeline, recent talks |
| `about.qmd` | Redgranite Group page: services, clients, products |
| `portfolio.qmd` | Captioned gallery of visualizations. **Currently disabled** (commented out of `render:` and the navbar in `_quarto.yml`); kept for possible future use. |
| `styles.css` | Custom CSS (currently empty) |
| `assets/portfolio/` | Source images for the portfolio page |
| `assets/resume/` | Resume PDF(s) (not currently linked from the site) |
| `docs/` | **Rendered output; this is what GitHub Pages serves.** Do not hand-edit. |
| `CNAME`, `.nojekyll` | GitHub Pages config; Quarto copies these into `docs/` |

## Workflow

1. Edit the `.qmd` source files (never edit files in `docs/` directly).
2. Render from the project root: `quarto render`
3. Preview locally if needed: `quarto preview`
4. Commit **both** the source changes and the regenerated `docs/`, then push.
   The site only updates once `docs/` is pushed.

## Conventions

- Content is plain Markdown in `.qmd`; there are no executable code chunks.
- Career timeline in `index.qmd` is reverse-chronological, formatted
  `- YYYY-YYYY: Role, [Org](url)`.
- Portfolio entries are a single image with a caption written as Markdown alt
  text: `![caption](/assets/portfolio/file.ext)`. Image paths are root-absolute,
  which works because the site is served at a domain root.
- External links must include the scheme (`https://`); bare `www.` links are
  treated as relative paths by Quarto and break.
- Keep images reasonably sized (aim for < 500 KB; resize to ~1600-2000 px wide)
  before adding them to `assets/portfolio/`.

## Things to avoid

- Don't commit editor/build state: `.Rproj.user/`, `.quarto/`, `.Rhistory`,
  `.DS_Store`, `_site/`.
- Don't change `CNAME` or `output-dir` without checking with the owner; both
  affect the live site.
- Don't rewrite bio/career content without being asked; it is personal copy.
  Fixing typos and broken links is fine.
