# Anes Khacha — Personal Website

Personal portfolio and writing site built with [Astro](https://astro.build) and deployed to GitHub Pages.

**Live:** https://aabceh112358.github.io

## What's inside

- **Home** — intro, featured projects, recent writing, contact CTA
- **Projects** — all projects plus notes on other GitHub repositories, with a detail page per project
- **Resume** — web resume that prints cleanly to PDF from the browser
- **Writing** — blog powered by Astro content collections, with an [RSS feed](/rss.xml)
- **Dark / light theme** — follows system preference, toggleable and persisted
- **SEO** — canonical URLs, Open Graph/Twitter meta, JSON-LD, sitemap, robots.txt

## Project structure

```text
/
├── .github/workflows/deploy.yml   # GitHub Pages build + deploy on push to main
├── public/                        # favicon, robots.txt
├── src/
│   ├── components/                # Header, Footer, ProjectCard, PostListItem
│   ├── content/
│   │   ├── projects/              # project entries (Markdown)
│   │   └── blog/                  # blog posts (Markdown)
│   ├── layouts/BaseLayout.astro   # HTML shell, meta tags, theme bootstrap
│   ├── pages/                     # routes (home, projects, resume, blog, rss)
│   ├── styles/global.css          # design tokens and all site styles
│   ├── consts.ts                  # name, email, links, nav
│   ├── content.config.ts          # content collection schemas
│   └── utils.ts                   # date + reading time helpers
├── astro.config.mjs
└── package.json
```

## Editing content

- **Name, email, LinkedIn, bio, nav** — `src/consts.ts`
- **Projects** — add/edit Markdown files in `src/content/projects/`. Frontmatter fields: `title`, `summary`, `tags`, `year`, `featured`, `order`, `repo`, `demo`, `status`.
- **Blog posts** — add/edit Markdown files in `src/content/blog/`. Frontmatter fields: `title`, `description`, `pubDate`, `tags`, `draft`.
- **Resume** — `src/pages/resume.astro`
- **Styles** — `src/styles/global.css` (colors, spacing, typography are CSS custom properties at the top)

## Commands

| Command           | Action                                       |
| :---------------- | :------------------------------------------- |
| `npm install`     | Install dependencies                         |
| `npm run dev`     | Start dev server at `localhost:4321`         |
| `npm run build`   | Build production site to `./dist/`           |
| `npm run preview` | Preview the production build locally         |
| `npm run check`   | Run Astro + TypeScript diagnostics           |

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which runs the type check and build, then deploys `dist/` to GitHub Pages via GitHub Actions. The repository (`AABCEH112358.github.io`) must have **Settings → Pages → Build and deployment → Source** set to **GitHub Actions**.
