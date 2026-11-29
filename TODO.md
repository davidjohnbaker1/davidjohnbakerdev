# TODO

Survey date: 2026-11-29. Update this file as items are done or new ones arise.

## Repo hygiene (do first)

- [x] Expand `.gitignore` to cover `.Rproj.user/`, `.quarto/`, `_site/`,
      `.Rhistory`, `.DS_Store`. Current file only has
      `/.quarto/` and `.Rproj.user`, and those were committed before being
      ignored, so they are still tracked.
- [x] Untrack files that should never have been committed (keeps local copies):
      `git rm -r --cached .Rproj.user .quarto _site .Rhistory .DS_Store assets/.DS_Store assets/resume/.DS_Store`
- [x] Delete the stale `_site/` directory. It is left over from before
      `output-dir: docs` was set (no `portfolio.html`, old content) and is not served.
- [x] Decide whether to keep `davidjohnbakerdev.Rproj` (only useful if you
      still open this in RStudio). Removed 2026-11-29.
- [x] Replace the placeholder `README.md` ("rememeber to rnder on commmand line
      then push") with a short description plus the render/publish steps from
      `AGENTS.md`.

## Broken links / content bugs

- [x] `index.qmd:21`: `[Redgranite Group](www.redgranite.group)` lacks
      `https://`, so it renders as a broken relative link. Since the site *is*
      redgranite.group, consider linking to `about.qmd` instead. Done: now links to `about.qmd`.
- [x] `portfolio.qmd:13`: references `www.bolerodashboard.com`; everywhere else
      uses `hellobolero.com`. Confirm the current domain and make it a real link. Done: now links to hellobolero.com.
- [x] `about.qmd:40`: apprenticeship standard link uses `http://` and an old
      `findapprenticeshiptraining` URL. Check it still resolves (`index.qmd:24`
      uses a newer skillsengland URL for the same thing). Done: switched to the skillsengland URL.
      The DSW link on line 39 also returned 404, so it now points to the DSW homepage.
- [x] Typos in `portfolio.qmd` captions: "worht", "minuetes", "mateirals",
      "Custon", "product. offering", "goverment", "o quarter-to-quarter",
      "avalible", "generatd", "pallette", "form tickets" (from tickets).
- [x] `index.qmd` "Links" lists Bolero twice in effect (intro + list) and the
      Redgranite link points to the About page; check the link list is what you want. Owner reviewed it and kept it as is.
- [x] `about.qmd`: "DB990 ... (Coming Soon...)": confirm still accurate or update. Removed (project shelved).

## Build / deploy

- [x] Re-render with the current Quarto. `docs/` was built with Quarto 1.4.554;
      local install is 1.10.18. Expect a large `site_libs/` diff on first
      re-render; review the result in `quarto preview` before pushing.
      Done 2026-11-29. Added a `render:` list to `_quarto.yml` because Quarto
      was also publishing `TODO.md` as a page.
- [ ] Consider moving to a GitHub Actions publish (`quarto publish gh-pages` or
      the `quarto-dev/quarto-actions` workflow) so `docs/` no longer needs to be
      committed by hand. Optional; the current manual flow works.
- [ ] Add a link checker (e.g. `lychee`) either locally or in CI.

## Assets

Note: the portfolio page was taken off the site on 2026-11-29 (source kept).
The portfolio image items below only matter if it is brought back.

- [ ] Resize/compress oversized images (sources and `docs/` copies are duplicated,
      ~7 MB each):
      - `new_business_usa.jpeg`: 3.0 MB, 4500x2700
      - `rev_course.gif`: 1.9 MB
      - `rev_gift_market_share_2022_gg.jpeg`: 1.3 MB, 3600x1800
- [ ] Portfolio captions live in image alt text, which makes alt text very long
      for screen readers. Consider short `fig-alt` text plus a separate caption.
- [ ] `assets/resume/baker_resume_20250603.pdf` is not linked anywhere and so is
      not deployed. Either add a "Resume" link (navbar or `index.qmd`) or remove it.
      If linking, update to a current version first (dated June 2025).

## Config / styling (low priority)

- [ ] `_quarto.yml`: `fontsize: "10"` has no units (margins removed 2026-11-29 to fix mobile layout);
      was: `fontsize: "10"` and `margin-left/right: "200"` have no
      units; verify they do what you expect (likely want e.g. `1rem` / `200px`)
      or remove them.
- [ ] `styles.css` is empty; delete the `css:` entry or start using it.
- [ ] Site title "DJB/RGG" vs domain redgranite.group vs repo name
      `davidjohnbakerdev`: decide whether the site is primarily personal or
      Redgranite-branded and align navbar labels accordingly.
- [ ] Add `site-url`, `description`, and `open-graph`/`twitter-card` metadata in
      `_quarto.yml` for nicer link previews.
- [x] Add a favicon. Done: shuffle icon (SVG) used for both navbar logo and favicon.
