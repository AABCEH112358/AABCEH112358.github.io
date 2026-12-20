# Anes Khacha — Personal Website

Minimal cyber-themed personal site built with [Astro](https://astro.build) and deployed to GitHub Pages.

**Live:** https://aabceh112358.github.io

## Structure

- `/` — brief intro and selected project links
- `/contact/` — contact details

## Edit

- `src/consts.ts` — name, email, GitHub, LinkedIn, location
- `src/pages/index.astro` — intro and project list
- `src/pages/contact.astro` — contact page
- `src/styles/global.css` — theme

## Commands

| Command | Action |
| :-- | :-- |
| `npm install` | Install dependencies |
| `npm run dev` | Local dev server |
| `npm run build` | Production build to `dist/` |
| `npm run check` | Type check |

Pushes to `main` deploy automatically via `.github/workflows/deploy.yml`.
