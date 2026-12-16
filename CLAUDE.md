# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio website at julia7hk.com, built with Astro (static output) and deployed to GitHub Pages via GitHub Actions. Only dependency is Astro itself — no UI frameworks, CSS libraries, or CMS.

## Development Commands

- `npm run dev` — Start dev server at localhost:4321
- `npm run build` — Build to ./dist/
- `npm run preview` — Preview production build locally

`npm run build` is the only working verification. There is no test suite and no linter.

`npm run astro check` does NOT work in this repo: `@astrojs/check` is not a dependency, so the
command stops at an interactive `npm i @astrojs/check typescript` prompt and type-checks nothing.
Run non-interactively (backgrounded, piped) it still reports exit 0, so it reads as a pass when it
never ran — do not use it as evidence. `tsconfig.json` extends `astro/tsconfigs/strict`, but nothing
in the repo enforces it; the editor is the only consumer.

## Architecture

### Two-Layout System

- **Layout.astro** — Used by all main pages (home, about, experience, projects, contact, blog index). Renders `<Navbar />`, a `<slot />` inside `<main>`, and `<Footer />`.
- **BlogPost.astro** — Used by blog posts. Same `<Navbar />` / `<Footer />` shell, plus comprehensive markdown content styling, a breadcrumb back to `/blog`, series navigation (prev/next via `dayNumber` frontmatter) in the header, and a post-footer nav.

### Shared Chrome Components

- **`src/components/Navbar.astro`** — the single source of truth for site navigation. The `links` array in its frontmatter drives every page's nav; adding an entry there makes it appear site-wide. Owns the mobile hamburger script and all nav CSS (scoped, not `is:global`). Marks the current page with `.active` + `aria-current="page"`; `/blog/<post>` keeps the Blog link active via a prefix match.
- **`src/components/Footer.astro`** — site-wide footer on every page. Its Blog column is derived from the actual posts via `import.meta.glob`, using the same title-prefix grouping and anchor-id slugging as `blog.astro`, so a new series appears automatically. A title prefix with only one post is treated as standalone (lands under Miscellaneous), matching `blog.astro`'s `isProject` rule.

If you change the grouping rule in `blog.astro`, mirror it in `Footer.astro` — both derive series names from post titles independently.

### Blog System

Blog posts are **plain markdown files** in `src/pages/blog/`, NOT Astro Content Collections. Posts are organized into series folders:

- `src/pages/blog/spotify-project/` — multi-part series
- `src/pages/blog/sase-sniping-discord-bot/` — multi-part series
- `src/pages/blog/fixing-the-sase-website/` — multi-part series
- `src/pages/blog/falconup26/` — multi-part series, grouped into milestones
- `src/pages/blog/cvirl-work/` — multi-part series
- `src/pages/blog/miscellaneous/` — standalone posts

**Blog index** (`blog.astro`) discovers posts via `Astro.glob()` and groups them by a `projectName` derived from the post **title** — the part before `" - "` (e.g. `"Spotify Project - Day 1"` → group `"Spotify Project"`). This is title-based, NOT folder-based, so a post's title prefix determines its group on the index.
**Dynamic routing** (`[...slug].astro`) uses `getStaticPaths()` with `import.meta.glob()` and groups by **folder** to compute prev/next series navigation. All posts resolve to a flat `/blog/<filename>` URL regardless of folder, so filenames must be unique across folders.

Blog post frontmatter:

- `title` — also determines the index grouping (see above)
- `date`, `description`
- `dayNumber` (optional) — series ordering, and the prev/next links in `BlogPost.astro`
- `milestone` + `milestoneTitle` (optional) — read by `blog.astro`. `milestoneTitle` only needs to be
  set on one post per milestone.
- `tags` (optional)

Collapse behaviour on the index has two shapes, and they do not nest. A series **without**
milestones gets a project-level toggle (`button.project-header`, `.project-posts.collapsed`). A
series **with** milestones gets a static header (`div.project-header.static`) and collapses at the
milestone level instead, one `.milestone-toggle` per milestone. The rule behind this: every visible
toggle must produce a visible change, and a 29-entry series must never expand all at once.

Blog images live in `public/blog-images/`.

### Home Page

`index.astro` ends with the Experience Preview section. It does not glob blog posts — the blog is reached from `Navbar.astro` and the `Footer.astro` Blog column only.

Its Featured Projects section (`.projects-preview-grid`) is a fixed 2×2 grid — `repeat(2, 1fr)`, collapsing to one column at the 768px breakpoint — so adding a fifth card makes a third row rather than reflowing the whole grid.

### Projects Page

`projects.astro` has a client-side category filter: `.filter-btn` buttons carry a `data-filter` value and each `.project-card` carries a space-separated `data-category` (e.g. `data-category="web-app machine-learning"`). A small inline script shows/hides cards on click. When adding a project, its `data-category` values must match existing filter-button `data-filter` values, or add a new button.

Screenshot galleries use `ProjectCarousel.astro`, which takes a `slides` array of
`{ src: ImageMetadata, alt, caption, href? }` and renders them through `astro:assets` `<Image>`
(responsive `widths`, first slide eager). Slide images are imported from `src/assets/`, not
referenced from `public/`, so they get hashed and optimised at build time.

### Styling

- Pure scoped CSS in `<style>` tags within each `.astro` file; global styles use `is:global`
- Font: Atkinson Hyperlegible Mono (Google Fonts, loaded in layouts)
- Color palette: #fafaf8 background, #2a2a2a primary text, #5372aa accent, #a9b4cd accent light
- Responsive breakpoint at 768px
- Card pattern: bordered containers with left accent stripe (`border-left: 3px solid #5372aa`)
- Alignment: the `.container` (1200px) is the only centered wrapper. Blocks capped narrower than it
  for readability stay left-aligned (`margin: 0`, not `0 auto`) so they line up with the section
  headings, the nav logo, and the full-width sections. Deliberately centered blocks keep
  `margin: 0 auto` — `index.astro`'s `.cta-content` (it is `text-align: center`) and
  `blog.astro`'s `#miscellaneous` (centred under the two series columns); leave those alone.

### Analytics

`src/components/Clarity.astro` (Microsoft Clarity session replay) is included by both layouts, so it
is on every page. It is deliberately fenced in three ways, and each fence matters:

- `import.meta.env.PROD` — never fires during `npm run dev`
- a runtime `location.hostname` check for `julia7hk.com` / `www.julia7hk.com` — GitHub Pages serves
  the same build at `julia7hk.github.io`, and replay must never run on the `falconup.` or `music.`
  subdomains, where the page shows other people's holdings and Spotify accounts
- a `?clarity=off` / `?clarity=on` localStorage opt-out

Project ID is public by nature and inlined, overridable via `PUBLIC_CLARITY_PROJECT_ID`.

## Deployment

- GitHub Pages via `.github/workflows/deploy.yml` (triggers on push to `main`)
- Custom domain configured via `public/CNAME` — this file must stay in `public/` so Astro copies it into `dist/`. A second `CNAME` and a `.nojekyll` sit at the repo root from the pre-Actions Pages setup; neither reaches the build output, so changing the domain means editing `public/CNAME`.
- `astro.config.mjs` sets `site: 'https://julia7hk.com'` and `base: '/'` (served at domain root, not a subpath)
