# Accountium — Claude Code Instructions

## Project Overview

Static marketing website for **Accountium**, an AI-powered accounting software.
Built with **Astro 5** (static output), TypeScript, vanilla CSS.

## Key Files

- `DESIGN.md` — Design system: typography, spacing, component patterns (its color tables describe an older dark theme; `src/styles/global.css` is the source of truth for colors)
- `GUIDE-CC.md` — Build guide: Astro conventions, data architecture, component patterns
- `src/data/` — All site content as typed TypeScript arrays
- `src/components/` — Reusable `.astro` components
- `src/layouts/` — Page layout templates
- `src/styles/global.css` — CSS custom properties and global styles
- `user-website-content/` — Raw user-provided content (text, images, fonts)

## Conventions

- **Data lives in `src/data/*.ts`** — never hardcode content in components
- **Components are PascalCase** — `FeatureCard.astro`, not `feature-card.astro`
- **Pages are kebab-case** — `about.astro`, `our-team.astro`
- **Images in `public/images/`** — reference as `/images/filename.ext`
- **Scoped styles** preferred — use `<style>` inside `.astro` files
- **No frameworks** — vanilla JS only for interactivity (Astro islands if needed)

## Site URL

Production: `https://www.accountium.io` (`accountium.io` redirects there).
Set as `site` in `astro.config.mjs` and as the custom domain in `public/CNAME` — keep the two in sync.

## Adding Content

1. Add/edit entries in `src/data/*.ts`
2. A new page (e.g. blog post) is auto-generated when `getStaticPaths()` iterates the data

## Deployment

GitHub Pages, via `.github/workflows/deploy.yml`. Every push to `main` builds the site and
publishes it live (the workflow can also be run manually from the Actions tab).
The FTP and Netlify/Vercel sections in `GUIDE-CC.md` are generic templates, not used here.

## Contact Form

No form service. `src/pages/contact.astro` opens the visitor's email app with a message
to `site.email` (from `src/data/site.ts`), with the subject and body filled in from the form.
GitHub Pages can't receive form posts, so a hosted service such as Formspree would be needed
to send messages without the email app.

## Design Principles

- **Light theme** — "Iceberg" palette, `--color-bg: #f0f7f9`, accent `#0891b2`
- **Minimal chrome** — let content breathe, negative space is a feature
- **Glass morphism** — conic gradient borders, backdrop blur on floating elements
- **Responsive motion** — cursor-following zoom on cards, smooth easing
- See `src/styles/global.css` for the full token reference

## Commands

```bash
npm run dev       # Start dev server at localhost:4321
npm run build     # Production build to ./dist
npm run preview   # Preview production build
```
