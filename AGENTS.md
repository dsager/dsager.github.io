# AGENTS.md

Daniel Sager's personal homepage at <https://daniel.sager1.de>, hosted with GitHub Pages
from the `master` branch. It works like a business card or CV that doesn't depend on
LinkedIn or other platforms.

## Guiding principle: keep it plain

The site is meant to be very plain and lightweight, in both content and tech ("a bit like
we had them in the 90s"). When making changes:

- Use static HTML and CSS only. Don't add a build step, a package manager, a JavaScript
  framework, a static-site generator config, analytics or tracking.
- Don't add dependencies, CSS frameworks or CDN includes to the main pages. All styling
  lives in `css/main.css`. Bootstrap was removed in favour of a few lines of plain CSS;
  don't bring it or a similar framework back.
- Write short, factual, first-person content in English. Don't add marketing language or
  extra sections unless asked.
- Make the smallest change that does the job. Don't redesign, reformat or "modernize"
  markup that you weren't asked to touch.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Main page: intro, photo, "About me" bio (ending with a LinkedIn link). Most edits happen here. |
| `legalnotice.html` | "About this Website": address, e-mail, disclaimer, acknowledgements (Simple Icons). |
| `css/main.css` | The only stylesheet: base typography, layout, photo, dark footer, contact icon sizing. |
| `images/` | Profile photo (`photo.jpg` 255px, `photo-small.jpg` 124px), footer logo, favicon. |
| `talks/2015-monolith-vs-soa/` | Old conference talk: a remark.js slideshow (`index.html` loads `index.md` from a CDN script). The site doesn't link to it, but its URL is kept live. |
| `CNAME` | Custom domain for GitHub Pages. Don't change it. |
| `keybase.txt` | Signed Keybase ownership proof. Never edit it, or the proof breaks (it still says `http://`, which is fine). |
| `README.md` | Minimal readme with the site URL. |
| `AGENTS.md` / `CLAUDE.md` | This file (`CLAUDE.md` is a symlink to it). |
| `_config.yml` | Jekyll settings. Only lists files to exclude from the published site. |

## Conventions

- **Shared markup is duplicated.** `index.html` and `legalnotice.html` have the same
  `<head>` (except `<title>`) and the same `<footer>`. If you change one, change the other
  to match. There are no includes or templates.
- **Layout** is a tiny flexbox grid in `main.css`. `.container` is centered and fixed at
  750/970/1170px from the 768/992/1200px breakpoints. Each `.row` holds columns that are
  full width by default; `.half` and `.quarter` apply from 768px, `.main` (2/3) and
  `.side` (1/3) from 992px. `.wide-only` hides an element below 768px, `.narrow-only`
  from 768px. Extend these few classes rather than adding a grid system.
- **Photo** is an `<img>` with `alt` text. `srcset`/`sizes` pick `photo-small.jpg` (124px)
  below 768px and `photo.jpg` (255px) otherwise; `main.css` sets the matching size.
- **Footer logo** is a CSS background image on an empty link (`.footer-logo`).
- **Contact icons** in the footer are inline SVGs (24x24 viewBox, `fill` from
  `currentColor`, so they're white on the dark footer). Brand marks come from
  [Simple Icons](https://simpleicons.org) (CC0), the envelope is hand-drawn. Each link
  has a `title` and an `aria-label`, and the SVG is `aria-hidden`. Don't switch to an icon
  font, sprite library or CDN.
- **Links:** internal links are relative (`./`, `legalnotice.html`), so the site works
  on any host or path. External links and any reference to the site itself use `https://`.
- **E-mail address** is written as HTML numeric character entities, both in the
  `mailto:` link and on the legal page, to deter scrapers. Keep any new or changed
  address in that form and never write it in plain text.
- **Indentation:** 2 spaces in HTML, 4 spaces in CSS.
- **Date to update by hand:** the "Last updated" date in `legalnotice.html` when its
  content changes. The footer copyright deliberately has no year, so it never goes stale.
- **Profile links** live in the footer icons of both pages (keep them identical). The
  only profile linked from the page body is LinkedIn, at the end of "About me".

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

- Don't edit `keybase.txt` or `CNAME`.
- Don't delete the `talks/` directory. External links may point to it.
- Don't add personal details beyond what's already published (city-level address,
  obfuscated e-mail) without being told to.
