# zazoo.me

The invite-only home page, served by GitHub Pages at https://zazoo.me from `main`. No build step here: `index.html` is one self-contained file.

- `index.html`: the home page. Its request form saves to the database behind `brief-api/`.
- `brief-api/`: the small Cloudflare service and its table (it also needs `assets/operating-brief.mjs`).
- `demo/`, `carwash/`, `lawbridge/`, `washbridge/`, `cvn/`: separate demo pages, reached only by their own links.

The site as it was before 26 December 2026 is kept whole on the `old-website` branch, which is not served.
