# Slate Website

Source code for the Slate marketing site, hosted at https://readslate.app.

## Tech Stack

- Astro
- TypeScript
- Tailwind CSS v4

## Development

Requires Node.js 22.22+ and pnpm.

```sh
pnpm install
pnpm dev      # local dev server at http://localhost:4321
pnpm build    # production build to dist/
pnpm preview  # preview the production build
pnpm check    # Astro + TypeScript diagnostics
```

## Structure

- `src/pages/index.astro` — the single landing page, containing all sections
- `src/layouts/Base.astro` — document head, metadata and font preloads
- `src/components/Icon.astro` — inline icons
- `src/styles/global.css` — Tailwind import, fonts, light/dark color tokens and shared classes
- `src/assets/` — source images imported by Astro
- `public/` — static files: logos, favicon, fonts, OG image

## Notes

- `src/assets/slate-reader.png` (light) and `src/assets/slate-reader-dark.png` (dark) are screenshots captured from the Slate desktop app; the hero uses `<picture>` + `prefers-color-scheme` to show the matching theme.
- Dark mode follows `prefers-color-scheme`; the page ships no client-side JavaScript.
- Color tokens mirror Slate's own light and dark themes. Literata (reading) and Inter (UI) are self-hosted; licenses live in `public/fonts/licenses/`.
- All project links point to https://github.com/readslate/slate.
