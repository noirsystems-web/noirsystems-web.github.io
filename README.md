# noirsystems homepage

Static one-pager for the noirsystems brand (https://www.youtube.com/@noirsystems).
No build step, no dependencies, no external requests: plain HTML + CSS + local assets.

## Files
- `index.html` — the whole site (markup + CSS + tiny reveal script inline)
- `assets/hero.mp4` — neon-sign intro loop (muted autoplay background, 720p, ~360 KB)
- `assets/poster.jpg` — hero poster frame / fallback
- `assets/og.jpg` — social preview image (1200x630)
- `assets/favicon.png` — neon-sign icon (512x512)
- `assets/th_*.jpg` — YouTube thumbnails of the featured videos
- `fonts/` — Quicksand + IBM Plex Mono (latin subsets, self-hosted woff2)

## Deploy (GitHub Pages)
1. Push this folder to the repo (e.g. `noirsystems-web.github.io` or any repo with Pages enabled on the default branch, root).
2. Settings → Pages → deploy from branch → root. Done.

Featured video links were verified live (titles via YouTube oEmbed). Update the
"Case Files" section in `index.html` when new videos go public.
