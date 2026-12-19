# Maintenance Guide

This document explains how to make changes to this website codebase. It applies equally to human developers and Claude Code working in this repository.

---

## Project Overview

A single-page portfolio website with zero build tooling. It has two page versions that read one content file:

- **`index.html`** — v1, the current homepage: HTML structure, CSS styles, and Alpine.js JavaScript
- **`v2.html`** — v2, a second design built from the same data (see [Two Versions](#two-versions))
- **`data/portfolio.json`** — The site's content: almost everything a visitor reads

Libraries are loaded from CDN at runtime. There is no `package.json` and no build step, but the page must be served over HTTP to load its JSON (see [Local testing](#local-testing)).

---

## File Map

```
test_website/
├── index.html              # v1 page, the homepage (HTML + CSS + JS)
├── v2.html                 # Version 2 page: a second design on the same data
├── data/
│   └── portfolio.json      # Site content (edit this for content changes)
├── assets/
│   └── Jason_Zhang_Resume.pdf  # CV linked by meta.cvPath (a copy; replace it when the resume changes)
├── README.md               # Setup and deployment guide
├── MAINTAIN.md             # This file
└── CLAUDE.md               # Instructions for Claude Code sessions
```

---

## Two Versions

`index.html` (v1) and `v2.html` (v2) are two designs of the same site. Both read `data/portfolio.json` and link `meta.cvPath`, so a content change shows up in both. Both sit at the repo root and use the same relative paths, so either file works under either name.

GitHub Pages always serves `index.html` as the homepage. The other file stays live at its own URL (`/v2.html` today), so you can check a version on the real site before switching.

### Switching the homepage

To make v2 the homepage:

```bash
git mv index.html v1.html
git mv v2.html index.html
```

Commit and push; the change is live in about a minute. Run the two renames the other way round to switch back. The rest of this guide calls v1 `index.html`; after a swap, read that as `v1.html` and update the File Map.

v2's file:// error message builds its local URL from its own filename. v1's points to `http://localhost:8000`, which opens whichever page is `index.html`.

### What's different in v2

| | v1 (`index.html`) | v2 (`v2.html`) |
|---|---|---|
| Layout | Centered hero, cards, glass navbar, hamburger menu | A label column and a content column per section, rows instead of cards, a sticky top bar (initials on phones) |
| Fonts | Playfair Display + Inter | Geist + Geist Mono (figures, dates and labels) |
| Colors | `surface-*` / `ink-*` pairs with `dark:` variants, indigo accent | One token set (`paper`, `ink`, `muted`, `faint`, `rule`, `accent`), slate blue accent; no `dark:` variants |
| Icons | Lucide 1.84.0 + inline SVG | None: text arrows and one inline SVG check mark; no Lucide script |
| Reveal | `.fade-section` + `initScrollObserver()` | Everything visible at load |
| Methodology | One step at a time, on click | All steps visible |
| Optional sections | Their own sections | Publications get a Research section; reading is a footer line; metrics are a line under the tagline; activity is a strip under Toolkit |
| Fields not shown | — | `projects[].icon`, `methodology[].icon`, `reading.publisher` |
| Dark mode | Follows the OS, plus a toggle | Follows the OS only, no toggle |
| Alpine component | `portfolio()` | `portfolioV2()` |

### v2 layout and screen sizes

- **Below 640px** each section stacks, label above content. From Tailwind's `sm` breakpoint (640px) up, the 136px label column appears beside the content.
- **Wide screens:** the page column is capped at `52rem`, so wide screens get wider margins instead of longer lines.
- **Navbar:** sticky (`sticky top-0`), with a hairline that appears once `scrolled` is true. Phones show `meta.initials` in place of the full name so the bar stays one row, and the links' `after:` classes widen their tap areas.
- **Tagline:** two lines, one highlight each: `taglineBefore` + `taglineHighlight1`, then `taglineMiddle` + `taglineHighlight2`. Keep each half short enough to fit one line on a laptop; on phones the second line may wrap.
- **Jump offset:** sections carry `scroll-mt-20` so a jump lands below the bar. Raise it if the bar gets taller.
- **Hover:** hover styles apply only on devices that can hover: `future.hoverOnlyWhenSupported` in the Tailwind config, plus an `@media (hover: hover)` rule for `.link`. On a touch screen a tapped link doesn't keep its hover look.

### v2 colors and dark mode

Each color is a CSS variable holding RGB channels (`--accent: 46 90 136;`) in v2's `<style>` block, wired into Tailwind as `rgb(var(--accent) / <alpha-value>)`. Use them as normal Tailwind classes (`text-accent`, `border-rule`, `bg-accent/20`). The dark theme redefines the variables, so the same classes work in both themes and `dark:` variants aren't needed.

The light values are on `:root`; the dark values are under `@media (prefers-color-scheme: dark)`. v2 follows the visitor's system setting only. It has no theme toggle and no dark-mode state in the Alpine component.

### v2 motion

Most of v2's animation is in its `<style>` block. The arrow nudges on links use Tailwind `motion-safe:` classes, and the source panel uses Tailwind transition classes.

| Class | What it does |
|---|---|
| `.hl`, `.hl-draw` | Tagline highlighter that draws once when the content appears. `hlTiming()` gives each stroke a duration from its length (one pen speed) and starts the second after the first |
| `.label-mark` | A section label's highlighter mark after a jump to `#section` (CSS `:target`) |
| `.link`, `.link-bare` | Underline that draws in on hover and leaves to the right; `.link-bare` has no resting underline (navigation) |
| `.tl-sweep` | Experience bar sweep, added once by `watchTimeline()` |
| `.chk`, `.is-done` | Copy button check mark |

The `prefers-reduced-motion` block at the end of the style block gives each one a still version; extend it when you add motion. Content never waits on an animation: the timeline rests fully drawn, and the sweep only replays it.

### v2 page blocks

Blocks in order, each under a banner comment like v1's: `LOADING STATE` → `ERROR STATE` → `MAIN CONTENT`, which holds `NAVBAR` → `INTRO` → `WORK` → `EXPERIENCE` → `RESEARCH` → `APPROACH` → `TOOLKIT` (with the activity strip) → `EDUCATION` → `CONTACT` → `FOOTER` (with the reading line) → the raw data panel. The `ALPINE.JS COMPONENT` script comes last.

Section ids: `intro`, `work`, `experience`, `research`, `approach`, `toolkit`, `education`, `contact`. The navbar links to all of them except `intro` (the name links there), `toolkit` and `education`. `#source` is the raw data panel that the footer's `portfolio.json` button opens.

To add a section to v2:

1. Put it inside `<main>` with a banner comment and a unique `id`.
2. Copy the classes of a section such as Approach (`grid scroll-mt-20 gap-y-2.5 sm:grid-cols-[136px_minmax(0,1fr)] sm:gap-x-7`), so it gets the label column and lands below the bar after a jump.
3. Wrap the label text in `<span class="label-mark">`, so a jump to the section gets the mark.
4. Add a link to the single `<nav>` if it should appear there.

There's no `fade-section` in v2. Optional data still goes in a `<template x-if>`.

### v2 state and init()

| Variable | Purpose |
|---|---|
| `scrolled` | Page scrolled past the top; shows the navbar's hairline |
| `loaded`, `loadError`, `d` | As in v1 |
| `rawJson` | The JSON file's text, shown in the source panel |
| `updated` | The footer's "Updated" date; `''` hides it |
| `timeline` | The Experience bar (`{ segs, ticks }`), or `null` when a `dates` string doesn't parse |
| `swept` | Set once the bar first scrolls into view |
| `hoverJob` | The role highlighted in both the bar and the list |
| `copyState`, `copyMessage`, `copyTimer` | The Copy button's state, its screen-reader message and its reset timer |
| `srcOpen` | Source panel open |

`init()` fetches the JSON, reads `Last-Modified` into `updated`, keeps the text in `rawJson`, parses it into `d`, builds `timeline` and sets `loaded`. There's no `$nextTick` step, because v2 has no icon library or scroll observer to start. If v2 ever needs a library that has to be initialized, add a `$nextTick` after `loaded` is set, as v1 does.

### v2 helpers

| Function | Purpose |
|---|---|
| `fmt(text)` | Escapes the text and sets figures (`~32M`, `819K`, `5%`) in mono. Used with `x-html` on descriptions, TL;DRs and methodology details |
| `hlTiming(index)` | The tagline highlighter's inline duration and delay: one pen speed for both phrases, and the second starts after the first |
| `buildTimeline(jobs)` | Turns `experience[].dates` into the to-scale bar. Both ends must read `Mon YYYY` (or `Present`); if any entry doesn't, it returns `null` and the bar hides, while the list still shows every date. `2026 — Present` hides it |
| `watchTimeline(el)` | Starts the sweep the first time the bar is well into view |
| `copyEmail()` | Copies the address, or selects it when the browser refuses clipboard access |
| `formatDate(header)` | The footer's "Updated" date, from the JSON response's `Last-Modified` header. On GitHub Pages that's the last deploy |

---

## Rule #1: Content Changes Go in JSON

Almost every visible change — name, job titles, projects, skills, publications — belongs in `data/portfolio.json`. **Do not edit `index.html` or `v2.html` just to update content.**

A few strings live in `index.html` because they belong to the page shell or must exist before the JSON loads:

| Text | Where in `index.html` |
|---|---|
| Browser tab title and link-preview description | `<title>` and `<meta name="description">` in `<head>` (crawlers don't run the JSON fetch) |
| Section headings and their one-line intros (e.g. "Selected Projects", "Let's Connect") | Each section's `<h2>` and the `<p>` below it |
| Loading and error messages | The `LOADING STATE` and `ERROR STATE` blocks |

If `meta.name` or `meta.title` changes, update `<title>` and the meta description to match, in both `index.html` and `v2.html`. `v2.html` keeps its own copies of the strings in this table; its section headings are the labels such as Work and Experience.

The JSON schema:

```jsonc
{
  "meta": {
    "name": "Full Name",
    "initials": "AB",
    "title": "Job Title",                    // Small uppercase line above the name
    "taglineBefore": "Text before first highlight",
    "taglineHighlight1": "highlighted phrase",
    "taglineMiddle": "text between highlights",
    "taglineHighlight2": "second highlight", // The page adds a period after it
    "cvPath": "assets/cv.pdf",               // Relative path; "" hides the CV links (v1's Download CV button)
    "footer": "Text shown after the © year and name"  // The year is filled in automatically
  },
  "social": {
    "linkedin": "https://...",
    "github": "https://...",
    "email": "user@example.com",
    "scholar": "https://..."                 // "" hides every Google Scholar link
  },
  "experience": [
    {
      "dates": "Jun 2025 — Present",          // "Mon YYYY — Mon YYYY" or "Mon YYYY — Present"; v2's timeline needs this form
      "role": "Senior Engineer",
      "company": "Company Name",
      "description": "What you did there."
    }
  ],
  "education": [
    {
      "degree": "Ph.D. Computer Science",
      "institution": "University Name",
      "year": "2021",
      "detail": "Thesis or focus area"        // Optional; HTML allowed (x-html); "" hides it
    }
  ],
  "projects": [
    {
      "icon": "chart-column",                 // v1 only: Lucide icon name (kebab-case)
      "title": "Project Title",
      "impact": "Key result or metric",
      "description": "Short description.",
      "tools": ["Python", "SQL"],
      "github": "https://github.com/..."      // Optional; "" hides the project's GitHub link
    }
  ],
  "publications": [                           // Optional; [] hides the section and the Research nav link
    {
      "type": "paper",                        // "paper" | "talk"
      "title": "Title of Work",
      "venue": "Conference or Journal",
      "year": "2024",
      "link": "https://...",
      "tldr": "One-sentence summary."
    }
  ],
  "methodology": [
    {
      "step": "Frame",                        // Short text label, under the icon in v1 (a string, not a number)
      "icon": "target",                       // v1 only: Lucide icon name
      "label": "Step Label",                  // Longer label; also v1's detail panel heading
      "detail": "Explanation; v1 shows it when the step is clicked, v2 always"
    }
  ],
  "stack": [
    {
      "category": "Languages",
      "skills": ["Python", "SQL", "R"]
    }
  ],
  "reading": {                                // Optional; an empty title hides it (in v1, the metrics too)
    "title": "Book Title",
    "author": "Author Name",
    "publisher": "Publisher",                 // v1 only
    "progress": 65                            // Integer 0–100 (percentage)
  },
  "metrics": [                                // v1: inside Currently Reading. v2: a line under the tagline
    { "value": "42", "label": "Projects shipped" }
  ],
  "githubActivity": {                         // Optional; an empty weeks array hides the section
    "description": "Caption text for the heatmap",
    "weeks": [
      [0, 1, 2, 3, 4, 5, 0],                  // One inner array per week: 7 values, Mon–Sun
      ...                                     // Values: 0 = none, 1–5 = intensity levels
    ]
  }
}
```

### Optional Sections

Publications, Currently Reading (with its metrics) and the Activity heatmap render only when they have data. Leaving them empty hides them; filling them in brings them back with no HTML change. Each one's `<section>` is wrapped in a `<template x-if="...">`.

v2 does the same for its Research section, footer reading line and activity strip, each in its own `<template x-if>`. Its metrics line uses `x-show` and doesn't depend on `reading`.

### Icon Names

This applies to v1 only; v2 loads no icon library. Icons come from [Lucide](https://lucide.dev/icons/), pinned to version 1.84.0. Use the kebab-case name exactly as shown on the Lucide website (e.g., `chart-column`, `book-marked`, `search`). A name that doesn't exist in that version renders as nothing, with an "icon name was not found" warning in the browser console.

`lucide.createIcons()` runs once, after the JSON loads and the sections render. As a result:

- **Lucide 1.x has no brand icons**, so GitHub and LinkedIn are inline `<svg>` elements in `index.html` (hero, contact, and the project card's GitHub link). Don't switch them back to `data-lucide`.
- An `<i data-lucide>` that Alpine adds or changes after load isn't converted. Put every icon on the page at load and show or hide it with `x-show`, as the dark-mode toggle and the methodology detail panel do. Don't put an icon inside an `x-if` that becomes true later, or change its `data-lucide` value after load.

---

## Making Style Changes

This section describes v1. v2 keeps its styles in the same two places in `v2.html`; see [v2 colors and dark mode](#v2-colors-and-dark-mode) and [v2 motion](#v2-motion). The `@apply` rule below applies to both.

All v1 styles live in `index.html` in two places:

### 1. Tailwind Theme Config (in `<head>`)

Custom design tokens — colors, fonts — are defined in the inline `tailwind.config` script:

```html
<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: {
        fontFamily: {
          serif: ['"Playfair Display"', 'Georgia', 'serif'],
          sans:  ['"Inter"', 'system-ui', 'sans-serif'],
        },
        colors: {
          surface: { light: '#fafaf9', dark: '#0f0f0f' },
          ink:     { light: '#1c1917', dark: '#e7e5e4' },
          accent:        '#6366f1',
          'accent-hover':'#818cf8',
        },
      },
    },
  };
</script>
```

To change the accent color, update `accent` and `accent-hover` here. These token names are used throughout the HTML as Tailwind classes (e.g., `text-accent`, `bg-accent`). A few hard-coded `#6366f1` values in the `<style>` block (`.timeline-line`, `.pipeline-connector`) need the same change.

### 2. Custom CSS Block (the `<style>` block in `<head>`)

Animations and non-Tailwind effects are in the `<style>` block:

| Class | What it does |
|---|---|
| `.dot-grid` | Repeating dot background pattern |
| `.glass-nav` | Frosted-glass navbar (backdrop-filter) |
| `.hover-lift` | Cards rise on hover with box-shadow |
| `.fade-section` | Opacity 0 → 1 on scroll (via IntersectionObserver) |
| `.heatmap-cell` | GitHub-style contribution squares (hover scales up) |
| `.pub-line` | Colored left border on publication items |
| `.timeline-line` | Vertical bar in the experience section |
| `.skeleton-pulse` | Loading shimmer animation |
| `.badge` | Tag/label pill styling (plain CSS) |
| `.pipeline-connector` | Horizontal connecting lines between methodology steps |

Do not delete `.fade-section` — it is required by the scroll observer in the Alpine component.

### Adding a New CSS Class

Add it to the `<style>` block near semantically similar classes. Keep names in kebab-case.

Don't use `@apply` in this block. The Tailwind CDN only processes `<style type="text/tailwindcss">`, so `@apply` in a plain `<style>` block is silently ignored. Write plain CSS, or put the utility classes on the element.

---

## Making HTML / Structural Changes

### Page Sections

Each block starts with a three-line banner comment:

```html
<!-- ========================================================== -->
<!--  SECTION NAME                                               -->
<!-- ========================================================== -->
```

Blocks in order: `LOADING STATE` → `ERROR STATE` → `MAIN CONTENT` wrapper, which holds `NAVBAR` → `HERO` → `EXPERIENCE` → `EDUCATION` → `PROJECTS` → `PUBLICATIONS` → `METHODOLOGY` → `TECHNICAL STACK` → `CURRENTLY READING + LIVE METRICS` → `ACTIVITY HEATMAP` → `CONTACT` → footer. The `ALPINE.JS COMPONENT` script comes last.

Section ids: `hero`, `experience`, `education`, `projects`, `publications`, `methodology`, `stack`, `reading`, `activity`, `contact`. The navbar links to all of them except `hero` (the logo links there), `reading` and `activity`.

v2's blocks and ids are under [v2 page blocks](#v2-page-blocks).

### Adding a New Section

1. Create the HTML block inside the `MAIN CONTENT` wrapper, with a banner comment and a unique `id` on the `<section>` tag.
2. Put `fade-section` on the section's inner container, as every section does (`<div class="max-w-3xl mx-auto fade-section">`), so it fades in on scroll.
3. Add a nav link to both the desktop and mobile lists in the `NAVBAR` block if it should appear in navigation.
4. If the section displays data from JSON, add the new key to `portfolio.json` and bind it with Alpine.js directives (see below). If the data is optional, wrap the `<section>` in `<template x-if="...">`, as Publications does.

### Modifying an Existing Section

Read the section in `index.html` before editing. Each section is self-contained. Look for:

- **`x-for`** directives — these loop over JSON arrays. Change the loop template, not the data.
- **`x-text` / `x-html`** — these bind JSON values. `x-html` allows HTML tags inside the value string.
- **`:class`** — dynamic Tailwind class expressions bound to Alpine state.

---

## Making JavaScript Changes

v1's JavaScript lives in a single Alpine.js component defined at the bottom of `index.html`. v2's `portfolioV2()` sits in the same place in `v2.html` and is described under [v2 state and init()](#v2-state-and-init).

```html
<script>
  function portfolio() {
    return {
      // --- State ---
      darkMode: false,
      mobileNav: false,
      loaded: false,
      loadError: '',
      activeStep: null,
      d: {},

      // --- Lifecycle ---
      init() { ... },

      // --- Helpers ---
      initScrollObserver() { ... },
      heatmapColor(level) { ... },
      heatmapLabel(level) { ... },
    };
  }
</script>
```

### State Variables

| Variable | Type | Purpose |
|---|---|---|
| `darkMode` | boolean | Drives `dark` class on `<html>` |
| `mobileNav` | boolean | Controls mobile hamburger menu visibility |
| `loaded` | boolean | Set once the JSON loads; replaces the loading state with the main content |
| `loadError` | string | `''` normally; `'file'` if the fetch failed on a `file://` URL; `'data'` if it failed over HTTP (missing or invalid JSON). Either value shows the error state |
| `activeStep` | number\|null | Tracks selected methodology step |
| `d` | object | All portfolio data (from JSON fetch) |

### Adding New State

Add the property to the returned object, initialize it in `init()` if needed, and bind it in the HTML using Alpine directives (`x-show`, `:class`, `@click`, etc.).

### Modifying `init()`

Alpine calls the component's `init()` method automatically on page load; there's no `x-init` attribute. It:
1. Reads OS dark mode preference
2. Fetches `data/portfolio.json` (a `.then()` chain), assigns the result to `this.d` and sets `loaded`
3. On the next tick, calls `lucide.createIcons()` inside `try`, so a blocked or broken icon CDN can't stop step 4
4. Calls `this.initScrollObserver()` to register the fade-in observer

If the fetch fails, `init()` sets `loadError` instead, and the page shows the error state.

Keep step 4 reachable whenever sections render. `.fade-section` starts at `opacity: 0`, so if the observer never runs, every section stays invisible and the page looks blank.

If you add a new CDN library that requires initialization, call it in the same `$nextTick` callback, wrapped in `try` like the Lucide call.

### Common Alpine.js Directives Reference

```html
x-data="portfolio()"          <!-- Mount component (on <html> tag); Alpine then calls init() -->
x-text="d.meta.name"          <!-- Set text content -->
x-html="edu.detail"           <!-- Set inner HTML (allows tags) -->
x-show="d.social.scholar"     <!-- Toggle display; bindings inside still evaluate -->
x-if="loaded"                 <!-- Conditional render (inside <template>); nothing inside evaluates while false -->
x-for="item in d.projects"    <!-- Loop (inside <template>) -->
@click="darkMode = !darkMode" <!-- Event listener -->
:class="{ 'dark': darkMode }" <!-- Dynamic class binding -->
:href="d.social.github"       <!-- Dynamic attribute binding -->
```

Don't add `x-init="init()"`: Alpine already calls `init()`, so it would run twice. Use `x-if` rather than `x-show` when the bindings inside would fail on missing data.

---

## Dark Mode

This describes v1. v2 follows the system setting only; see [v2 colors and dark mode](#v2-colors-and-dark-mode).

v1's dark mode is controlled by:
- Alpine state: `darkMode` boolean, which starts from the OS preference and isn't saved between visits
- Tailwind config: `darkMode: 'class'`
- Applied as: `:class="{ 'dark': darkMode }"` on the `<html>` element

When writing new HTML:
- Always provide both a light and dark variant (e.g. `bg-white dark:bg-neutral-800`)
- The page background and body text use the semantic tokens `surface-light / surface-dark` and `ink-light / ink-dark`. Cards, borders and secondary text use Tailwind's built-in `neutral-*` scale, and badges use `indigo-*` and `emerald-*`. Match the surrounding section rather than inventing new values
- Accent color (`text-accent`, `bg-accent`) works in both modes as-is

---

## Responsive Design

Both versions use Tailwind's standard breakpoints. v2's patterns are under [v2 layout and screen sizes](#v2-layout-and-screen-sizes). Common patterns already in use in v1:

```html
<!-- Stack vertically on mobile, side-by-side on sm+ -->
class="flex flex-col sm:flex-row"

<!-- Project cards: 1 col mobile → 2 col from tablet up (add lg:grid-cols-3 for 3 on desktop) -->
class="grid sm:grid-cols-2"

<!-- Hide desktop nav links on mobile -->
class="hidden sm:flex"
```

Always test changes at mobile width (< 640px) and desktop width (≥ 1024px).

---

## CDN Libraries

| Library | Pinned URL |
|---|---|
| Tailwind CSS (Play CDN) | `https://cdn.tailwindcss.com/3.4.17` |
| Alpine.js | `https://cdn.jsdelivr.net/npm/alpinejs@3.17.6/dist/cdn.min.js` (keep `defer`) |
| Lucide | `https://unpkg.com/lucide@1.84.0/dist/umd/lucide.min.js` |
| Google Fonts | Inter and Playfair Display, one `<link>` |

`v2.html` loads the same Tailwind and Alpine versions, plus Geist and Geist Mono from Google Fonts. It doesn't load Lucide.

Versions are pinned on purpose. An unpinned `lucide@latest` moved to 1.x and silently dropped the GitHub and LinkedIn icons. To upgrade, change one version, serve the site locally, and check the browser console and every section before deploying.

The Tailwind Play CDN logs a "should not be used in production" warning. It's expected for a build-free site.

### Adding a New CDN Library

1. Add the `<script>` or `<link>` tag in the `<head>` section, near the existing CDN imports, with an exact version.
2. If the library needs initialization, call it inside the `$nextTick` callback in `init()`, wrapped in `try`.
3. Add it to the table above.

---

## Deployment

The site deploys to GitHub Pages as a static site. No build step is required. This folder isn't a git repository yet; README.md covers the first push. After that:

1. Push changes to the branch GitHub Pages serves (usually `main`).
2. Changes are live in about a minute.

Keep `meta.cvPath` and any other asset paths relative (`assets/cv.pdf`, not `/assets/cv.pdf`). A leading slash resolves to the domain root, which breaks on a project site (`username.github.io/repo-name`) and in local testing.

### Local Testing

Serve the folder over HTTP. Opening `index.html` directly doesn't work: browsers block `fetch('data/portfolio.json')` on `file://` URLs (confirmed in Edge and Chrome), and the page shows a "Couldn't load portfolio data" message instead.

```bash
# Python, then open http://localhost:8000 (v2: http://localhost:8000/v2.html)
python -m http.server 8000

# Node (npx)
npx serve .
```

---

## Instructions for Claude Code

When working in this codebase, follow these rules:

### What to read before making changes

- Always read the relevant section of the page you're editing (`index.html` or `v2.html`) before editing it.
- Always read `data/portfolio.json` before adding or modifying fields.
- Check this file (MAINTAIN.md) if uncertain about patterns or conventions.

### Where changes belong

| Change type | File to edit |
|---|---|
| Text content, links, dates, descriptions | `data/portfolio.json` |
| Tab title, meta description, section headings and intros | `index.html` — `<head>` or the relevant section |
| Site colors, fonts | `index.html` — `tailwind.config` block |
| Animations, non-Tailwind styles | `index.html` — `<style>` block |
| Page layout, section structure | `index.html` — relevant section block |
| Interactivity, state, event handling | `index.html` — `portfolio()` function |
| New content fields | Both: JSON for data, HTML for template |

For v2, the same rows apply to `v2.html`, with two differences: its component is `portfolioV2()`, and its colors are CSS variables in the `<style>` block (see [v2 colors and dark mode](#v2-colors-and-dark-mode)). A new content field shows only in the page or pages whose template binds it.

### Conventions to preserve

- Section comments: the three-line banner shown under [Page Sections](#page-sections)
- CSS class names: kebab-case
- Alpine state / JS variables: camelCase
- JSON keys: camelCase
- Icon names: kebab-case Lucide names (verify at lucide.dev); only v1 uses them
- Do not introduce npm, build tools, or inline `<style>` tags outside the existing `<style>` block.

### Things to avoid

- Do not hardcode content in HTML that belongs in JSON (the exceptions are listed under Rule #1).
- Do not add inline `style=""` attributes when a Tailwind utility class exists.
- Do not create new `.js` or `.css` files — keep everything in the page files (`index.html`, `v2.html`) and `portfolio.json`.
- Do not remove the `fade-section` class from v1's section containers — it is required by the scroll observer.
- Do not use `document.querySelector` or manual DOM manipulation — use Alpine.js directives instead. The one existing exception is v1's `initScrollObserver()`, which selects the `.fade-section` elements to observe. v2 has none: `watchTimeline()` observes the element Alpine passes it (`$el`), and `copyEmail()` selects the address through `$refs.email`.
- Do not use `@apply` in the `<style>` block, or unpinned CDN versions (`@latest`, `3.x.x`).
- Do not add a build step or `package.json` unless the user explicitly requests it and understands the tradeoff.

### Typical task patterns

**Update a job entry:**
Edit the matching object in `experience[]` in `data/portfolio.json`. No HTML changes needed. Keep `dates` in the `Mon YYYY — Mon YYYY` (or `— Present`) form so v2's timeline bar still shows.

**Add a new project:**
Append an object to `projects[]` in `data/portfolio.json`. Use a valid Lucide icon name; v1 shows it and v2 ignores it.

**Add a publication or talk:**
Append an object to `publications[]`. The section and the Research nav link appear automatically.

**Update the CV:**
Copy the new PDF over `assets/Jason_Zhang_Resume.pdf`. Keeping the name means no JSON change; a different name needs `meta.cvPath` updated to match.

**Change accent color:**
Update `accent` and `accent-hover` in the `tailwind.config` block in `index.html`, plus the hard-coded `#6366f1` values in the `<style>` block. In v2, change `--accent` in both the light `:root` block and the dark `@media` block of the `<style>` block.

**Add a new section:**
Add the HTML block with a unique `id`, put `fade-section` on its inner container, add a nav link, and if data-driven, extend the JSON schema and bind with Alpine directives. For v2, follow the steps under [v2 page blocks](#v2-page-blocks).

**Change a font:**
Update `fontFamily` in `tailwind.config` and ensure the Google Fonts `<link>` in `<head>` includes the new font family. Both pages keep their fonts in these two places.
