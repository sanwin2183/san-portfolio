# CLAUDE.md — San Portfolio Codebase Guide

This file provides guidance for AI assistants working on this repository.

## Project Overview

A static HTML5 portfolio website for **San Win**, a Creative Director with 9+ years of experience. The site showcases video production work and provides contact information. It is deployed via **GitHub Pages** with a custom domain (`sanwin.asia`).

## Architecture

**Single-file static site** — no build system, no package manager, no framework.

```
san-portfolio/
├── index.html          # Entire application (HTML + CSS + JS)
├── CNAME               # GitHub Pages custom domain: sanwin.asia
├── css/
│   └── bootstrap-4.4.1.css   # Local Bootstrap CSS (legacy reference)
├── js/
│   ├── bootstrap-4.4.1.js    # Local Bootstrap JS (legacy reference)
│   ├── jquery-3.4.1.min.js   # Local jQuery (legacy reference)
│   └── popper.min.js          # Local Popper.js (legacy reference)
├── images/
│   ├── profile.jpg             # Profile photo (About section)
│   └── card-img.png            # Card image asset
└── videos/
    └── background.mp4          # Hero section background video
```

> Note: Bootstrap, jQuery, and Font Awesome are loaded from **CDN** in `index.html`. The local `css/` and `js/` files are legacy copies not actively referenced.

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | Bootstrap 5.3.3 (CDN) + inline `<style>` |
| Icons | Font Awesome 6.4.0 (CDN) |
| Animations | AOS (Animate On Scroll) 2.3.4 (CDN) |
| Fonts | Google Fonts — Montserrat (headings) + Open Sans (body) |
| JS | Vanilla JavaScript + jQuery 3.4.1 + Bootstrap 5 bundle |
| Deployment | GitHub Pages |

## Page Sections

All content lives in `index.html`. Sections are anchor-linked:

| Section ID | Description |
|------------|-------------|
| `#hero` | Full-viewport background video with name/tagline overlay |
| `#about` | Profile photo, biography, and background card |
| `#stats` | Animated counter — "1000+ projects directed & produced" |
| `#portfolio` | 10+ embedded YouTube video iframes |
| `#contact` | Social media links (Facebook, Instagram, LinkedIn, WhatsApp, Email) |

## Styling Conventions

- **Color palette**: Dark backgrounds (`#000`, `#111`), white text, accent color `#00ffcc` (cyan/turquoise)
- **Custom CSS** is written in a `<style>` block inside `<head>` — do not create external CSS files
- **Responsive breakpoint**: `@media (max-width: 768px)` for mobile overrides
- **Navbar behavior**: Transparent on load → semi-opaque on scroll (JavaScript-driven class toggle)
- **Section padding**: `80px 20px` standard; `60px 20px` for portfolio

## JavaScript Conventions

All JS is written in a `<script>` block at the bottom of `<body>`. Key behaviors:

1. **Navbar scroll effect**: Adds/removes `.scrolled` class on `nav.navbar` based on `window.scrollY`
2. **Counter animation**: Increments `#counter` element from 0 to target value on page load
3. **AOS initialization**: `AOS.init()` called on DOM ready with `duration: 800`

No module system, no build pipeline. Keep all JS inline in the single script block.

## Development Workflow

Since there is no build process, editing is direct:

1. Edit `index.html` directly
2. Open in a browser to preview (or use a local server: `python3 -m http.server 8080`)
3. Commit and push to deploy

```bash
git add index.html
git commit -m "Describe the change"
git push -u origin <branch-name>
```

## Deployment

- **Platform**: GitHub Pages
- **Custom domain**: `sanwin.asia` (configured via `CNAME` file — do not delete or modify)
- **Branch**: `main` branch is the live production branch
- **No build step**: Pushing to main deploys immediately

## Key Conventions for AI Assistants

1. **Edit only `index.html`** for content, style, or behavior changes. Do not create additional files unless explicitly requested.
2. **Preserve CDN links** — all external libraries are loaded from CDN in `<head>`. Do not replace these with local copies or npm packages.
3. **Keep all CSS inline** in the `<style>` block inside `<head>`. Do not create external `.css` files.
4. **Keep all JS inline** in the `<script>` block at the bottom of `<body>`. Do not create external `.js` files.
5. **Do not introduce a build system** (no webpack, vite, npm, etc.) unless the user explicitly requests a migration.
6. **Do not modify `CNAME`** — it controls the custom domain routing.
7. **Maintain the dark theme** — default color scheme is dark background with `#00ffcc` accents. Changes should stay consistent with this aesthetic.
8. **YouTube embeds**: Portfolio videos use `<iframe>` with `youtube.com/embed/VIDEO_ID`. Use `?rel=0` query param to suppress related videos.
9. **AOS animations**: Add `data-aos="fade-up"` and optional `data-aos-delay="NNN"` attributes to animate elements on scroll.
10. **Responsive images**: Use Bootstrap's `img-fluid` class and keep profile images square or near-square.

## Contact Information in Site

- **Email**: sanwin@medianinjagroup.com
- **Facebook**: sanvx
- **Instagram**: santhename
- **LinkedIn**: san-win-4278a21b7
- **WhatsApp**: +66657592379

## Git Branch Strategy

- `main` — production branch (live on sanwin.asia)
- Feature branches prefixed with `claude/` are used for AI-assisted changes
