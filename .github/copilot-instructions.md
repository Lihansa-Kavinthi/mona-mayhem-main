# Mona Mayhem Workspace Instructions

This repository is an Astro-based starter app for a GitHub Contributions Battle Arena. The main app is in `src/` and the workshop content in `workshop/` is supplemental learning material — do not treat `workshop/` as application code.

## Key Project Areas

- `src/pages/index.astro` - main landing page and UI entry point
- `src/pages/api/contributions/[username].ts` - GitHub contributions API route
- `public/` - static assets served as-is
- `astro.config.mjs` - Astro project config and server adapter
- `package.json` - build/dev scripts and dependencies

## Build / Dev Commands

- `npm install`
- `npm run dev` — local Astro dev server
- `npm run build` — production build
- `npm run preview` — preview the built app
- `npm run astro` — Astro CLI entrypoint

## Astro Best Practices for This Repo

- Keep route and page logic in `src/pages/`.
- Use server routes for dynamic data or API logic, especially `src/pages/api/...`.
- Keep static assets in `public/` and refer to them by path from the page.
- This project uses `output: 'server'` with `@astrojs/node` standalone mode, so server-side APIs are supported.
- Prefer small, focused `.astro` pages and isolate JavaScript/TypeScript inside page frontmatter or API routes.
- Avoid modifying the workshop docs unless the task explicitly targets the learning content.

## What to Edit First

- `src/pages/index.astro` for frontend page behavior and visuals
- `src/pages/api/contributions/[username].ts` for GitHub data fetching
- `astro.config.mjs` only if adapter or build output changes are required

## Notes

- There are no test suites in this repository yet.
- The app is intentionally simple and focused on Astro page/API structure.
- `workshop/` contains tutorial content and should be ignored when making app changes unless the request explicitly references it.
