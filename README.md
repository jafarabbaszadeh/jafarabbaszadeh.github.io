# Personal homepage

Static academic homepage — plain HTML and CSS, no build step, no dependencies.

## Files

| File | What it is |
|---|---|
| `index.html` | the whole page; edit the text here |
| `assets/style.css` | all styling (light + dark, responsive) |
| `assets/photo.jpg` | your photo — **add this**, square crop, ~600×600 |
| `assets/cv.pdf` | your CV — **add this** |
| `.nojekyll` | tells GitHub Pages to serve the files as-is |

## Before you publish — fill these in

Search `index.html` for these and replace:

- `YOUR_ID` — Google Scholar profile id
- `YOUR_USERNAME` — GitHub username
- `YOUR_HANDLE` — LinkedIn handle
- `TITLE OF YOUR ACC 2023 PAPER` — the ACC 2023 title
- To show your photo: add `assets/photo.jpg`, then delete `hidden` from
  `<img class="photo hidden" ...>`

Remove any link line you do not want (e.g. LinkedIn) — just delete that `<a>`.

## Publish on GitHub Pages

A **personal site** must live in a repo named exactly `<username>.github.io`.
It is then served at `https://<username>.github.io` — no extra configuration.

```bash
cd /Users/schessa/Downloads/jafar-github-site
git init -b main
git add .
git commit -m "Personal homepage"

# create the repo on github.com first, named <username>.github.io, then:
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
The site is live in a minute or two.

## Preview locally

```bash
cd /Users/schessa/Downloads/jafar-github-site
python3 -m http.server 8000
# open http://localhost:8000
```

Or just double-click `index.html`.

## Updating later

Edit `index.html`, then:

```bash
git add . && git commit -m "Update publications" && git push
```
