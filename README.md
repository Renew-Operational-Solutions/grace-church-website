# Grace Church of Wichita — website

Static site (no build step). Hosted on Cloudflare (Workers static assets). The site files live in `public/`; `wrangler.jsonc` tells Cloudflare to serve that folder.

- `public/index.html` — the whole site. Each menu page is a `<main class="page">` section, switched by the link's `#name` (home, events, kids, members, beliefs, about).
- `public/img/` — photos and logo files.
- Latest sermon: the homepage embeds the YouTube uploads playlist for @GraceChurchOfWichita, so the newest public video shows automatically.

To update: edit `public/index.html` (or replace a photo in `public/img/` with the same file name) and commit. Cloudflare redeploys in about a minute.

Still to add: permanent PayPal Donate link (Members → Give) and the retreat SignUpGenius link (Members → Sign-Ups).
