# Siyuan Bian — Academic Personal Website

A static, dependency-free personal website (HTML + CSS + vanilla JS) with light/dark mode,
responsive layout, and a publication list with thumbnails.

## Structure
```
index.html        # all page content
css/style.css     # theme + layout (CSS variables, dark mode)
js/main.js        # theme toggle, mobile nav, footer year
assets/
  profile.jpg     # portrait
  pubs/*.jpg       # publication teaser thumbnails
```

## Preview locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages
1. Create a repo (e.g. `biansy000.github.io` for a user site, or any repo for a project site).
2. Commit and push the contents of this folder to the default branch.
3. In **Settings → Pages**, set the source to the branch root (`/`).

## Editing
- **Bio / name / role:** edit the `#about` (hero) section in `index.html`.
- **News:** edit the `<ul class="news-list">` items.
- **Publications:** each is an `<article class="pub">`; the extra three are in the
  `<details class="more-pubs">` block.
- **Colors / fonts:** change the CSS variables at the top of `css/style.css`
  (`:root` for light, `html[data-theme="dark"]` for dark).
- **Profile photo:** replace `assets/profile.jpg` (square image recommended).
