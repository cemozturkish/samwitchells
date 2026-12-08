# samwitchells

The site is a single page: the silver logo on black.

- `index.html`, `home.css`, `logo.js` — the homepage. `logo.js` lights the logo
  like polished metal: the mouse is the light on desktop, tilting the phone
  moves it on mobile.
- `assets/` — textures for the shader, generated from `background.png` by
  `python3 _tools/build_logo_maps.py` (needs pillow, numpy, scipy). Re-run it
  if the logo artwork changes.
- `404.html` — sends any other URL back to the homepage.
- `robots.txt` — blocks AI training crawlers; search engines stay allowed. The
  homepage also carries a copyright line and a `tdm-reservation` meta tag that
  reserves the music, lyrics and artwork from AI training and data mining.
- `.well-known/tdmrep.json` — the same reservation for the whole site, so it also
  covers files fetched on their own, such as the logo. `_config.yml` tells
  Jekyll to publish this dot-folder; folders starting with `_` stay offline.

## Parked pages

Music, Merch, Inspiration and the Inspiration admin live in `_parked/` with
their stylesheet, script, data and images. GitHub Pages does not publish
folders that start with an underscore, so they are offline but intact.

To bring them back, move the contents of `_parked/` to the repository root
(`git mv _parked/* .`) and link to them from `index.html`.
