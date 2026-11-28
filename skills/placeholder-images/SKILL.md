---
name: placeholder-images
description: Use whenever a page, mockup, prototype, component, email or document needs a placeholder image (photos, avatars, product cards, hero banners, thumbnails, social previews) instead of inventing one or linking a random image service.
---

# Placeholder images (Refine Digital Open Placeholder)

Refine Digital maintains its own fork of Open Placeholder in `refinedigital/placeholder`. Use it for every placeholder image, and refine the service in that repository when it can't do what a design needs.

## Where it runs

- **Base URL:** `https://openplaceholder.com` (the upstream instance) until Refine Digital deploys its own. When it does, replace the base URL here and in the projects that use it; the paths and parameters stay the same.
- A project's own stored placeholders come first when one fits the size, so pages keep working offline. In the Pilates Via Untitled UI library that's `v8/public/untitledui/placeholders/placeholder-<width>x<height>.svg`.

## URLs

| Form | Example | Result |
|---|---|---|
| `/<width>x<height>` | `/600x400` | 600 × 400, labeled with its size |
| `/<size>` | `/512` | 512 × 512 square |
| `/<width>x<height>/<text>` | `/800x400/Product%20Image` | Custom label |
| `/og/<text>` | `/og/Spring%20Course` | 1200 × 630 (social preview) |
| `/banner/<text>` | `/banner/Hero` | 1200 × 400 |
| `/wide/<text>` | `/wide/Video` | 1600 × 900 (16:9) |

Width and height go from 1 to 4000 pixels; invalid sizes fall back to 600 × 400. URL-encode text (spaces as `%20`).

## Query parameters

| Parameter | Values | Notes |
|---|---|---|
| `bg`, `fg` | 3 or 6 hex digits, no `#` | Explicit colors win over palette and theme |
| `palette` | `slate`, `indigo`, `sunset` | |
| `theme` | `light`, `dark`, `mono`, `gradient` | |
| `layout` | `hero`, `badge`, `split`, `poster` | Banner compositions |
| `subtitle` | text, up to 200 characters | Second line under the title |
| `align`, `valign` | `left`/`center`/`right`, `top`/`center`/`bottom` | |
| `size`, `weight` | 1–512; 400, 500, 600, 700 | Text size is capped at a third of the shorter side |
| `padding` | pixels | Clamped to a quarter of the shorter side |
| `pattern` | `grid`, `dots`, `stripes`, `none` | Tiled background |

## Recipes

- **Neutral, matching Untitled UI's gray placeholders:** `?bg=E9EAEB&fg=717680`.
- **Avatar:** a square (`/160`), made round with CSS (`rounded-full`), never a round image.
- **Product or course card:** `/600x400/Course%20Image?bg=E9EAEB&fg=717680`.
- **Hero banner:** `/banner/Spring%20Intake?layout=hero&subtitle=Starts%20in%20March`.
- **Social preview:** `/og/Page%20Title?layout=hero`.
- **Video thumbnail:** `/wide/Video?pattern=grid`.
- **Brand colors:** pass the brand's colors as `bg` and `fg` hex values from its design tokens (for Pilates Via, the released color tokens), not guessed values.

## Rules

- Always give the image real `alt` text describing what will go there, and set `width` and `height` (or an aspect ratio) so the layout doesn't shift.
- Placeholders are for drafts, mockups and prototypes. Before anything ships, list every placeholder still in use so real images can replace them.
- Never use a third-party photo or random-image service instead of this one.
- In Next.js, `next/image` needs `unoptimized` or the placeholder host added to `images.remotePatterns`.

## Refining the service

The service is this repository (Next.js on the Edge Runtime, images rendered with `@vercel/og`):

- `utils/parser.ts`: URL and size parsing, shortcuts (`og`, `banner`, `wide`).
- `utils/styles.ts`: themes, palettes and color handling.
- `utils/patterns.tsx`: background patterns.
- `utils/render.tsx`: layouts and text placement.
- `tests/`: placeholder and customization tests; add one for every new option.
- `Dockerfile`: self-hosting.

Add a feature on a branch, with tests and a README update, and open a pull request; never push to `main`. When a new option is added, update this skill's tables in the same pull request.
