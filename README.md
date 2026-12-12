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

- **No news post without a real image.** Every post needs a picture in the Nuotrauka field and its source in Nuotraukos šaltinis. Use the event's or organiser's own visual, usually the main picture of the page the post links to (its og:image), and credit that organiser. If the source has no usable picture, use a related openly licensed photo (Wikimedia Commons, Unsplash) and credit the author and licence. Real photos only: no generated cards. To fetch pictures from the web into the repo, run the "Fetch images" workflow (Actions tab) with lines "URL|assets/uploads/news/name.jpg". 
- The build stops for any post that has no image or whose image file is missing, and for posts from 30 November 2026 onwards without a credit.
- Keep images under about 1 MB, about 1500 px wide.
