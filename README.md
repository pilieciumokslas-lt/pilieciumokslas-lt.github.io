# pilieciumokslas.lt

Website of the Lithuanian Citizen Science Association (Piliečių mokslo asociacija), in Lithuanian and English.

- Content lives in `content/` (news, projects, initiatives, resources, services, about). The team edits it through Pages CMS, configured in `.pages.yml`.
- Templates and styles live in `src/`. The site is built with Eleventy.
- Every change pushed to `main` is built and published by GitHub Actions (`.github/workflows/deploy.yml`).

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:8090.

## Site rules

- **No news post without a real image.** Every post needs a picture in the Nuotrauka field and its source in Nuotraukos šaltinis. Use the event's or organiser's own visual, usually the main picture of the page the post links to (its og:image), and credit that organiser. If the source has no usable picture, make a PMA-branded card in the style of the "Dalyvauk! Vilnius" one (blue background, white headline, cube motif, pilieciumokslas.lt). The grey cube cover is only a fallback for old posts.
- The build stops for any post dated from 30 November 2026 onwards that has no image, no credit, or an image file that is missing.
- Keep images under about 1 MB, about 1500 px wide.
