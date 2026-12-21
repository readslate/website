# Slate Landing Page

Landing page for Slate, a local-first reading app. The app itself lives at https://github.com/readslate/slate.

Live at https://readslate.app.

## Stack

- Astro
- TypeScript
- Tailwind CSS v4

## Development

Requires Node.js 22.22+ and pnpm.

```sh
pnpm install
pnpm dev      # start dev server at http://localhost:4321
pnpm build    # build to dist/
pnpm preview  # preview the build
pnpm check    # type check
```

## Structure

- `src/pages/index.astro`: the landing page, including all copy and sections
- `src/layouts/Base.astro`: document head, metadata and font preloads
- `src/components/Icon.astro`: inline icons
- `src/styles/global.css`: Tailwind import, fonts and color tokens
- `src/assets/`: images processed by Astro
- `public/`: static files such as logos, favicon, fonts, OG image and robots.txt

## Notes

- The hero shows `src/assets/slate-reader.png` in light mode and `src/assets/slate-reader-dark.png` in dark mode.
- Dark mode follows `prefers-color-scheme`. The page ships no client-side JavaScript.
- Fonts: Literata and Inter, self-hosted. Licenses are in `public/fonts/licenses/`.
