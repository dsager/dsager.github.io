# AGENTS.md

Daniel Sager's personal homepage at <http://daniel.sager1.de>, hosted with GitHub Pages
from the `master` branch. It works like a business card or CV that doesn't depend on
LinkedIn or other platforms.

## Guiding principle: keep it plain

The site is meant to be very plain and lightweight, in both content and tech ("a bit like
we had them in the 90s"). When making changes:

- Use static HTML and CSS only. Don't add a build step, a package manager, a JavaScript
  framework, a static-site generator config, analytics or tracking.
- Don't add new dependencies or CDN includes to the main pages. Bootstrap 3.2.0 is
  vendored locally in `css/bootstrap.min.css`.
- Write short, factual, first-person content in English. Don't add marketing language or
  extra sections unless asked.
- Make the smallest change that does the job. Don't redesign, reformat or "modernize"
  markup that you weren't asked to touch.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Main page: intro, profile links, photo, "About me" bio. Most edits happen here. |
| `legalnotice.html` | "About this Website": address, e-mail, disclaimer, acknowledgements (Glyphicons, Bootstrap). |
| `css/bootstrap.min.css` | Vendored, customized Bootstrap 3.2.0 (grid and basics). Don't edit it. |
| `css/main.css` | Site styles: photo, sticky dark footer, contact icons. This is the stylesheet the pages load. |
| `images/` | Profile photo (`photo.jpg` 255px, `photo-small.jpg` 124px), footer logo, 24px contact icons, favicon. |
| `talks/2015-monolith-vs-soa/` | Old conference talk: a remark.js slideshow (`index.html` loads `index.md` from a CDN script). The site doesn't link to it, but its URL is kept live. |
| `CNAME` | Custom domain for GitHub Pages. Don't change it. |
| `keybase.txt` | Signed Keybase ownership proof. Never edit it, or the proof breaks. |
| `README.md` | Minimal readme with the site URL. |
| `AGENTS.md` / `CLAUDE.md` | This file (`CLAUDE.md` is a symlink to it). |
| `_config.yml` | Jekyll settings. Only lists files to exclude from the published site. |

## Conventions

- **Shared markup is duplicated.** `index.html` and `legalnotice.html` have the same
  `<head>` (except `<title>`) and the same `<footer>`. If you change one, change the other
  to match. There are no includes or templates.
- **Grid:** Bootstrap 3 classes (`container`, `row`, `col-xs-*`, `col-md-*`,
  `hidden-xs`, `visible-*`). Stick to Bootstrap 3 syntax, not 4 or 5.
- **Photo and icons** are CSS background images on empty elements (`.photo`,
  `.footer-logo`, `.button-icon-*`), not `<img src>`. The photo switches between the two
  sizes at a 768px breakpoint in `main.css`.
- **E-mail address** is written as HTML numeric character entities, both in the
  `mailto:` link and on the legal page, to deter scrapers. Keep any new or changed
  address in that form and never write it in plain text.
- **Indentation:** 2 spaces in HTML, 4 spaces in CSS.
- **Dates to update by hand:** the footer copyright year (`&copy; Daniel Sager 2024`)
  in both pages, and the "Last updated" date in `legalnotice.html` when its content
  changes.
- **Profile links** appear in two places: the list in `index.html` and the footer icons
  in both pages. Keep them consistent when you add or remove a profile.

## Hosting details

- GitHub Pages builds the site with Jekyll. Files without YAML front matter are copied
  as-is. Don't add front matter to `.md` files
  (for example the talk's `index.md`), because Jekyll would then turn them into HTML and
  break the slideshow.
- Files and folders whose names start with `_` or `.` are not published, and neither are
  symlinks. Anything else is public unless it is listed under `exclude` in
  `_config.yml`. When you add a repo-only file (notes, design sources, tooling), add it
  there too.
- Pushing to `master` deploys the site. Commit or push only when asked.

## Previewing locally

No build is needed. Serve the folder with any static server and open
<http://localhost:8000>:

```bash
python3 -m http.server 8000
```

Check both pages at desktop width and at phone width (below 768px), because the layout
and photo size change at that breakpoint.

## Things not to do

- Don't edit `keybase.txt`, `CNAME` or `css/bootstrap.min.css`.
- Don't delete the `talks/` directory. External links may point to it.
- Don't add personal details beyond what's already published (city-level address,
  obfuscated e-mail) without being told to.
