# Portfolio — Riccardo Ingrasciotta

Personal portfolio of Riccardo Ingrasciotta: a single-page React site in English and Italian, with a dark and a light theme.

The design has a telemetry / instrument-panel look, a nod to the ESA Grafana monitoring work: deep navy ink, teal *signal* for data and links, amber *action* reserved for calls to action.

## Features

- **Two languages.** English by default, Italian as the second language. The choice is saved in `localStorage` and keeps `<html lang>` and the meta description in step.
- **Two themes.** Dark by default, light on request. An inline script in `index.html` applies the stored theme and language before the first paint, so there is no flash.
- **Responsive header.** Below 900px the navigation, language and theme controls move into a sidebar that slides in from the right (shadcn `Sheet` on Radix Dialog: focus trap, Escape, scrim click and scroll lock built in). Tap targets are 44px on touch screens.
- **Scroll reveals** with anime.js v4, through one `useScrollReveal` hook. Animation honours `prefers-reduced-motion` and never hides content.
- **Accessible colors.** Text holds WCAG AA (4.5:1) in both themes.
- **CV download** from `public/cv.pdf`.

## Stack

| Area | Tools |
| --- | --- |
| Build | [Vite 8](https://vite.dev), TypeScript 6 |
| UI | React 19, [Tailwind CSS 4](https://tailwindcss.com), [shadcn/ui](https://ui.shadcn.com) (Radix), lucide-react |
| Motion | [anime.js 4](https://animejs.com) |
| Tests | [Vitest](https://vitest.dev), Testing Library, jsdom |
| Lint | [Oxlint](https://oxc.rs) |

## Getting started

Requires Node.js 20.19+ or 22.12+ (the versions Vite 8 supports).

```bash
npm install
npm run dev
```

The dev server prints its local URL (by default http://localhost:5173).

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload |
| `npm run build` | Type-check (`tsc -b`) and build the production bundle into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Run the test suite once |
| `npm run test:watch` | Run the tests in watch mode |
| `npm run lint` | Lint the code with Oxlint |

A change is done when `npm test && npm run build && npm run lint` are all green.

## Project structure

```
public/
  cv.pdf              CV download (English, used by both languages)
  projects/           Project screenshots, referenced as /projects/<file>
src/
  components/         Site sections (Hero, About, Experience, Projects, …),
                      each with a colocated CSS file
  components/ui/      shadcn/ui components, tuned to the site
  data/               CV entries (cv.ts) and projects (projects.ts)
  hooks/              useScrollReveal, useTheme
  i18n/               Interface strings (en.ts, it.ts) and LocaleProvider
  lib/                Helpers (storage, cn)
  styles/
    tokens.css        Design tokens: colors, fonts, spacing, radii
    global.css        Element rules, in Tailwind's base layer
  index.css           Tailwind entry and shadcn theme variables
  test/setup.ts       jsdom stubs and per-test reset
index.html            Entry page, with the pre-paint theme/language script
```

## Editing content

**Interface strings** (labels, headings, buttons) live in `src/i18n/en.ts`. `src/i18n/it.ts` is typed as the same shape, so a missing or extra key fails the build. Components read them with `useLocale().messages`.

**Records** (CV entries, projects) keep their copy next to the data as `{ en, it }` (type `Localized<T>`). Use `both(value)` for what is identical in both languages, such as names and technologies. `content.test.ts` fails on an empty or untranslated Italian text.

**Adding a project:**

1. Put the screenshot in `public/projects/`.
2. Add an entry to `src/data/projects.ts` with `image: "/projects/<file>"` and `description: { en, it }`.
3. Run `npm test`: `projects.test.ts` fails if the image is missing.

Italian copy runs longer than English, so check the header and the cards in both languages.

## Styling

- Colors, fonts, spacing and radii come from `src/styles/tokens.css`; components reference them as `var(--…)`. `:root` holds the light palette and `.dark` overrides every color, so a new color token needs a value in both blocks.
- Token names are roles, not values: `ink` is the page background in either theme. Links use `--color-action-text`; `--color-action` is the button fill.
- Our components have one colocated CSS file each, with class names prefixed by the component (`timeline__entry`, `site-container`).
- shadcn components are styled with Tailwind utilities. New ones are added with `npx shadcn@latest add <name>` (style `radix-vega`, alias `@/` → `src/`).

## Branches

- `develop` is where work happens.
- `master` is production, updated by fast-forward merge from `develop`.
- `feature/copilot-v` keeps the previous CSS-modules version as a backup.
