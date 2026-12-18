# markrichardson.org

Static copy of Mark Richardson's site, moved off WordPress in December 2026.
Hosted free on Cloudflare Pages; every push to `main` deploys automatically.

## Layout

- `index.html` — home page (bio, links, lists of writing)
- `<slug>/index.html` — one folder per review page, served at `/<slug>/`
- `css/site.css` — all styling (mimics the old WordPress "Arke" theme)
- `_redirects` — old WordPress post addresses pointing at their new homes
- `404.html` — "page not found" page
- `tuner/index.html` — guitar tuner at `/tuner/` (one self-contained file; it uses the phone's microphone and stores nothing)

## Common edits

- **Add a review link to the home page:** open `index.html`, find the section
  (a `<p><strong>…</strong></p>` heading followed by a `<ul>`), and add a line:
  `<li>Artist: <em><a href="URL" target="_blank" rel="noreferrer noopener">Title</a></em></li>`
- **New section:** copy an existing `<p><strong>Heading</strong></p>` + `<ul>…</ul>` pair.
- **New full-text page:** copy one of the review folders, rename it, and edit the
  `<title>`, `<h1>` and the text inside `<div class="entry-content">`.

No build step: the files are served as they are.
- The full WordPress export (XML) taken before the move is kept outside this repo (Mark's Downloads folder and the project files), so it is never served publicly.
