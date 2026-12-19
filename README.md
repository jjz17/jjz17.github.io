# 📊 Jason Zhang — Data Science & AI Engineering Portfolio

> A minimalist, high-end single-page portfolio powered by a **JSON data layer**.  
> **Zero build steps.** Just HTML + CDN. Edit one JSON file to update the content.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat&logo=alpinedotjs&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222?style=flat&logo=githubpages&logoColor=white)

---

## 🔀 Two Versions

The repo holds two designs of the same site. Both read `data/portfolio.json`, so a content change shows up in both.

| Version | File | Look |
|---|---|---|
| **v1** (the homepage) | `index.html` | Centered hero, cards, dot-grid background, glass navbar, Playfair Display + Inter, indigo accent, dark-mode toggle |
| **v2** | `v2.html` | A label column beside each section, rows instead of cards, Geist + Geist Mono, slate blue accent, sticky top bar, light/dark follows the system (no toggle) |

Key Features and Design Decisions below describe v1. v2's layout, colors and motion are covered under "Two Versions" in [MAINTAIN.md](MAINTAIN.md). To change which one is the homepage, see [Switching Between v1 and v2](#switching-between-v1-and-v2).

---

## ✨ Key Features

| Feature | Why it matters |
|---|---|
| **JSON-driven content** | All dynamic content lives in `data/portfolio.json`. Update one file — the site re-renders automatically. Only a few page-shell strings (tab title, section headings and intros, loading and error messages) live in the page files (`index.html`, `v2.html`). |
| **"How I Work" Pipeline** | An interactive, clickable methodology diagram (currently Frame → Reconcile → Model → Build → Evaluate). Shows process thinking to hiring managers. |
| **Optional sections** | Publications & Talks, Currently Reading and an Activity Heatmap are built in and stay hidden until their JSON has data. |
| **Dark Mode** | OS-aware + manual toggle. Powered by Alpine.js + Tailwind's `dark:` variant. |
| **Dot-grid notebook aesthetic** | Pure CSS, zero image assets. Evokes the analytical identity of a data scientist. |
| **Glassmorphism navbar** | Frosted-glass sticky header that stays present without competing with content. |
| **Mobile-first responsive** | Fully responsive with a hamburger menu for mobile navigation. |

---

## 🎨 Design Decisions

### Why a dot-grid background?
Data scientists live in notebooks — Jupyter notebooks, graph paper, whiteboards. The subtle CSS dot-grid pattern nods to that analytical identity without overwhelming the content. It's generated with pure CSS (`radial-gradient`), so there are **zero extra image assets**.

### Why Playfair Display + Inter?
- **Playfair Display** (Serif, headings) evokes editorial credibility — the kind you see in *The Economist* or *The New York Times*. For a data scientist, it signals that you take communication as seriously as computation.
- **Inter** (Sans-serif, body) is one of the most legible screen fonts available, designed specifically for UI. The pairing creates a sophisticated contrast between narrative headings and clean, scannable body text.

### Why Tailwind CSS via CDN?
- **No build step.** Each version of the site is one HTML file plus the shared JSON file.
- **Utility-first classes** make it trivial to adjust spacing, colours, and responsive behaviour.
- **Dark mode** is handled natively via Tailwind's `dark:` variant.

### Why Alpine.js?
Alpine.js provides reactive, declarative behaviour (dark-mode toggle, data fetching, template rendering) in about 20 KB gzipped. It loads from a CDN — one `<script>` tag. It's the engine that reads `portfolio.json` and renders all sections dynamically.

### Why a JSON data layer?
Separating content from presentation means:
- **Non-technical collaborators** can update your portfolio by editing a JSON file.
- **Adding new entries** (projects, publications, jobs) never requires touching HTML.
- **Version control** diffs are clean — you see exactly what content changed.
- **Future-proof** — the same JSON can feed a future React/Svelte rebuild.

---

## 🗂️ Project Structure

```
.
├── index.html              # Single-page portfolio (reads from JSON)
├── v2.html                 # Version 2: a second design on the same JSON
├── data/
│   └── portfolio.json      # ★ ALL editable content lives here
├── README.md               # You are here
├── MAINTAIN.md             # Technical guide for making changes
├── CLAUDE.md               # Instructions for Claude Code sessions
└── assets/
    └── Jason_Zhang_Resume.pdf  # CV linked by meta.cvPath
```

---

## 📝 Architecture: How the JSON Data Layer Works

```
┌─────────────────────┐       fetch()        ┌──────────────────────┐
│                     │  ──────────────────>  │                      │
│    index.html       │                       │  data/portfolio.json │
│  (Alpine.js app)    │  <──────────────────  │  (all content)       │
│                     │       JSON data        │                      │
└─────────────────────┘                       └──────────────────────┘
         │
         ▼
   Alpine.js renders
   all sections via
   x-for / x-text / x-html
```

On page load:
1. Alpine.js `init()` fires a `fetch('data/portfolio.json')` request.
2. The JSON response populates the reactive `d` object.
3. All `<template x-for>` loops and `x-text` bindings render the content.
4. Lucide icons are re-initialized after render via `$nextTick`, and the scroll observer fades sections in.

`v2.html` works the same way through step 3. It has no icons or fade-in. It also keeps the raw JSON text for its source panel and builds the Experience timeline from the `dates` strings.

If the fetch fails, the page shows a "Couldn't load portfolio data" message instead of the content. The usual cause is opening the page as a file (see Local Testing).

---

## 🧩 The JSON Schema

Here's a quick reference for every section in `data/portfolio.json`:

| Key | Type | Drives Section |
|---|---|---|
| `meta` | Object | Navbar initials, hero name/tagline, CV path (`""` hides the button), footer text |
| `social` | Object | LinkedIn, GitHub, Email, Google Scholar URLs (`""` hides Scholar links) |
| `experience[]` | Array of Objects | Experience Timeline |
| `education[]` | Array of Objects | Education list |
| `projects[]` | Array of Objects | Project cards (icon, title, impact, tools, optional GitHub link) |
| `publications[]` | Array of Objects | Papers & Talks section (type, title, venue, TL;DR, link). Hidden when empty |
| `methodology[]` | Array of Objects | "How I Work" interactive pipeline |
| `stack[]` | Array of Objects | Technical Stack categories & skills |
| `reading` | Object | Currently Reading book widget. Hidden when `title` is empty |
| `metrics[]` | Array of Objects | Metric tiles, shown inside the Currently Reading section |
| `githubActivity` | Object | Activity heatmap (description + 2D array of weeks). Hidden when `weeks` is empty |

The table describes v1. v2 shows the same data with these differences:

- Projects are rows, not cards, and `icon` isn't used.
- Every methodology step is shown at once, without icons.
- `reading` is one line in the footer (without `publisher`).
- `metrics` are one line under the tagline. They show whenever the array has entries, whether or not `reading` has a title.
- The heatmap is a strip under Toolkit.
- `experience[].dates` also draws a to-scale timeline bar. It needs `Mon YYYY — Mon YYYY` or `Mon YYYY — Present`.

The full field-by-field schema is in [MAINTAIN.md](MAINTAIN.md).

---

## 🚀 Local Testing

### Option A: VS Code Live Server (Recommended)

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in VS Code.
2. Open the project folder in VS Code.
3. Right-click `index.html` (or `v2.html`) → **Open with Live Server**.
4. Your browser will open `http://127.0.0.1:5500/index.html` with hot-reload.

> ⚠️ **Important:** You must use a local server (not `file://`) because the site uses `fetch()` to load JSON, which requires HTTP. Double-clicking `index.html` shows a "Couldn't load portfolio data" message.

### Option B: Python HTTP Server

```bash
# Navigate to the project folder
cd path/to/your-portfolio

# Python 3
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser, or `http://localhost:8000/v2.html` for version 2.

### Option C: Node.js (npx)

```bash
npx serve .
```

Then open the URL printed in the terminal (usually `http://localhost:3000`).

---

## 🌐 Deploying to GitHub Pages

### Step-by-step

1. **Create a GitHub repository**
   - Go to [github.com/new](https://github.com/new).
   - Name it `your-username.github.io` for a user site, or any name for a project site.
   - Set it to **Public**.

2. **Push your code**
   ```bash
   git init
   git add .
   git commit -m "Initial commit — portfolio site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repo → **Settings** → **Pages** (left sidebar).
   - Under **Source**, select **Deploy from a branch**.
   - Choose **`main`** branch and **`/ (root)`** folder.
   - Click **Save**.

4. **Wait ~60 seconds**, then visit:
   - User site: `https://your-username.github.io`
   - Project site: `https://your-username.github.io/repo-name`

### Switching Between v1 and v2

GitHub Pages serves `index.html` as the homepage; `v2.html` stays reachable at `/v2.html`. To make v2 the homepage, swap the filenames, then commit and push:

```bash
git mv index.html v1.html
git mv v2.html index.html
```

Both pages read the same `data/portfolio.json`, so nothing else changes. See "Two Versions" in [MAINTAIN.md](MAINTAIN.md).

### Custom Domain (Optional)

1. In **Settings → Pages**, enter your custom domain (e.g., `example.com`).
2. Add a `CNAME` file to the repo root containing just your domain.
3. Configure your DNS provider with the [GitHub Pages IP addresses](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

---

## 🛠️ Maintenance Guide

> **The golden rule:** To update content, you only ever edit `data/portfolio.json`.  
> You only touch the page files (`index.html`, `v2.html`) to change layout, add sections, or edit the tab title, section headings and their intros.

### 👤 Updating Personal Info

Edit the `meta` and `social` objects at the top of `portfolio.json`. If you change your name or title, also update `<title>` and `<meta name="description">` in both `index.html` and `v2.html`:

```jsonc
"meta": {
  "name": "Your Name",
  "initials": "YN",
  "title": "Your Title",
  // ...
},
"social": {
  "linkedin": "https://linkedin.com/in/yourprofile",
  "github": "https://github.com/yourusername",
  "email": "you@email.com",
  "scholar": "https://scholar.google.com/citations?user=YOURID"
}
```

### 📄 Updating the CV

The CV is `assets/Jason_Zhang_Resume.pdf`, set as `"cvPath"` in `meta`. It's a copy, so when the resume changes, copy the new PDF over it under the same name. Keep the path relative (no leading `/`). Setting `cvPath` to `""` hides the CV links (v1's Download CV button, v2's Résumé (PDF) links).

### 📅 Adding a New Experience Entry

Add a new object to the `experience` array (newest first). Write both ends of `dates` as `Mon YYYY` (or `Present`), as the existing entries do. v2 draws its timeline bar from these dates and hides the bar if any entry uses another form:

```jsonc
{
  "dates": "Jan 2026 — Present",
  "role": "Lead Data Scientist",
  "company": "NewCo",
  "description": "Describe your impact here."
}
```

### 🎓 Adding a New Education Entry

Add a new object to the `education` array:

```jsonc
{
  "degree": "Ph.D. Machine Learning",
  "institution": "MIT",
  "year": "2028",
  "detail": "Dissertation on causal inference in recommender systems."
}
```

### 📦 Adding a New Project Card

Add a new object to the `projects` array:

```jsonc
{
  "icon": "brain",          // v1 only. Any Lucide icon name: https://lucide.dev/icons
  "title": "Project Name",
  "impact": "↑ 30% revenue",
  "description": "What it does and why it matters.",
  "tools": ["Python", "TensorFlow", "Airflow"],
  "github": "https://github.com/you/project"
}
```

### 📄 Adding a New Publication or Talk

Add to the `publications` array. The section and its "Research" nav link appear once the array has an entry:

```jsonc
{
  "type": "paper",           // "paper" or "talk"
  "title": "Your Paper Title",
  "venue": "Conference Name 2026",
  "year": "2026",
  "link": "https://arxiv.org/abs/...",
  "tldr": "One-sentence summary of the contribution."
}
```

### 🔬 Editing the "How I Work" Pipeline

Update or add steps in the `methodology` array. v1 shows one step at a time on click; v2 lists every step:

```jsonc
{
  "step": "Validate",        // Short label (v1 shows it under the icon)
  "icon": "shield-check",    // v1 only. Lucide icon name
  "label": "A/B Validation", // Full label
  "detail": "Explain what this step involves."
}
```

### 🧰 Adding / Removing Skills

Edit the `stack` array. Each entry has a `category` and a `skills` array:

```jsonc
{
  "category": "GenAI & LLMs",
  "skills": ["LangChain", "LlamaIndex", "OpenAI", "Anthropic", "vLLM"]
}
```

### 📖 Updating "Currently Reading"

The section is hidden while `title` is empty; fill it in to show it. In v2 it's one line in the footer: title, author and a progress bar.

```jsonc
"reading": {
  "title": "New Book Title",
  "author": "Author Name",
  "publisher": "Publisher, 2026",
  "progress": 40
}
```

### 📊 Updating Metrics

These are fixed values. v1 shows them as tiles inside the Currently Reading section, so they hide along with it. v2 shows them as one line under the tagline whenever the array has entries:

```jsonc
"metrics": [
  { "value": "12", "label": "Models in Production" },
  { "value": "5.1M", "label": "Daily Predictions" }
]
```

### 🟩 Updating the Activity Heatmap

The `githubActivity.weeks` is a 2D array where each sub-array is a week (7 days, Mon–Sun) and each value is an intensity level from `0` (no activity) to `5` (intense). Add or remove weeks to change the width. The section is hidden while `weeks` is empty. v2 shows it as a strip under Toolkit:

```jsonc
"githubActivity": {
  "description": "Contributions in the last 20 weeks",
  "weeks": [
    [0,2,3,1,4,2,0],
    [1,3,4,2,5,3,1],
    // ... add more weeks
  ]
}
```

---

## 📝 Tech Stack Summary

| Layer | Technology | Purpose |
|---|---|---|
| Structure | HTML5 | Semantic single-page layout |
| Styling | Tailwind CSS 3.4.17 (CDN) | Utility-first, responsive, dark mode |
| Interactivity | Alpine.js 3.17.6 (CDN) | Data fetching, rendering, v1's dark-mode toggle |
| Data | JSON (`data/portfolio.json`) | Single source of truth for the content |
| Fonts | Google Fonts | v1: Playfair Display + Inter. v2: Geist + Geist Mono |
| Icons | Lucide 1.84.0 (CDN) + inline SVG for GitHub/LinkedIn | v1 only (Lucide 1.x has no brand icons). v2 uses text arrows and no icon library |
| Hosting | GitHub Pages | Free, fast, global CDN |

CDN versions are pinned; see [MAINTAIN.md](MAINTAIN.md) before upgrading one.

---

## 📄 License

No license file is included yet. Add a `LICENSE` file (for example, [MIT](https://opensource.org/licenses/MIT)) if you want others to reuse the code.

---

<p align="center">
  <em>Built with ☕ and curiosity.</em>
</p>
