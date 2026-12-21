# aneskhacha.com

Personal site of Anes Khacha, Software Engineering student at the University of Calgary. Live at https://aneskhacha.com.

**At a glance:** a one-page site (research, projects, contact) plus a contact page, rebuilt and deployed to GitHub Pages by a GitHub Actions workflow on every push to `main`. Papers are served from `/papers/`.

## Tech stack

Astro, CSS, GitHub Actions, GitHub Pages

## Run

```bash
npm install
npm run dev      # local preview
npm run build    # production build in dist/
```

Edit `src/consts.ts` for name and links, and `src/pages/index.astro` for the research and project lists. Papers go in `public/papers/`.

## Status

Live.
