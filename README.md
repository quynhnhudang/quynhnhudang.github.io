# quynhnhudang.github.io

Personal portfolio of **Quynh Nhu Dang**, a software engineer working across AI/ML, systems, full-stack development and cybersecurity.

**Live site:** https://quynhnhudang.github.io/

![Hero section of the portfolio: name, hand-drawn portrait and "A software engineer" typewriter heading](docs/screenshot.jpg)

## Overview

A single-page, static site that presents professional experience, education and leadership, technical skills and projects in one place. It has no build step and no runtime dependencies to install: the whole site is one HTML file plus a portrait image, served by GitHub Pages.

## Features

- **Sections:** About, Technical Stack, Experience (timeline), Education & Leadership, Projects and Contact, linked from a fixed navigation bar that highlights the section in view.
- **Project filters:** buttons filter the project cards by category (AI & ML, Systems & Cloud, Full-Stack & Mobile, Security, Hardware & Embedded, Research). Counts are calculated automatically, and a live region announces the result to screen readers.
- **Project groups:** featured projects with expandable "Engineering notes", a "More builds" grid, and an "Early builds & experiments" grid.
- **Responsive layout:** breakpoints at 1500, 1280, 1080, 900 and 560px. Below 900px the navigation collapses into a menu button, which also closes with <kbd>Esc</kbd>.
- **Interactive touches:** a typewriter heading that switches "A"/"An" to match the role, a custom cursor and a 3D tilt on the hero portrait. The cursor and tilt only turn on for mouse or trackpad users, and the tilt only above 1080px.
- **Accessibility:** a skip-to-content link, ARIA labels on icon links, `aria-pressed` filter buttons, screen-reader text for the animated heading, and support for `prefers-reduced-motion`, which turns off the animations, smooth scrolling, cursor and tilt.

## Technology stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 in an inline `<style>` block: custom properties, Grid, Flexbox and media queries |
| Behaviour | Vanilla JavaScript in an inline `<script>` block (`IntersectionObserver`, `matchMedia`, Web Animations API) |
| Font | [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts |
| Icons | [Devicon](https://devicon.dev/) from the jsDelivr CDN, plus inline SVGs for GitHub, LinkedIn and email |
| Hosting | GitHub Pages, deployed from the `main` branch |

## Architecture

All of the site lives in [`index.html`](index.html), which has three parts:

1. **`<head>` and `<style>`**: metadata (description, Open Graph tags, an inline SVG favicon) and every style rule. Colours and sizes are defined once as CSS custom properties in `:root`, such as `--primary-color: #F8B3C3` and `--bg-color: #0a0a0a`.
2. **`<body>` markup**: the navigation, social sidebar, hero, then `<main>` with the six numbered sections (`#about`, `#skills`, `#experience`, `#education`, `#projects`, `#contact`) and a footer.
3. **`<script>`**: a few independent behaviours:
   - **Navigation:** toggles the mobile menu, adds the scrolled style, and marks the active link (`aria-current`) with an `IntersectionObserver`.
   - **Project filters:** reads each card's `data-categories` attribute, shows or hides cards, hides empty groups along with their headings, and updates the counts and status text.
   - **Custom cursor and hero tilt:** turned on only when the device has a fine pointer and the visitor hasn't asked for reduced motion.
   - **Typewriter:** cycles through the `roles` array.

## Directory structure

```
.
├── index.html          # The entire site: markup, styles and scripts
├── image_58a85e.jpg    # Hand-drawn portrait used in the hero and as the Open Graph image
├── docs/
│   └── screenshot.jpg  # Screenshot used in this README
└── README.md
```

## Prerequisites

- A modern web browser.
- Any static file server for local preview. The commands below use **Python 3**, which ships with macOS and most Linux distributions.
- An internet connection, so the Google Fonts and Devicon stylesheets load. Without it the page still works, but falls back to system fonts and the skill icons are missing.

## Run it locally

```bash
git clone https://github.com/quynhnhudang/quynhnhudang.github.io.git
cd quynhnhudang.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly in a browser also works.

There are no environment variables, configuration files or secrets.

## Editing content

| To change | Edit in `index.html` |
| --- | --- |
| Hero roles | The `roles` array in the typewriter script, e.g. `["AI ENGINEER", "FULL-STACK DEVELOPER", "SOFTWARE ENGINEER"]` |
| Colours | The custom properties in `:root` |
| Experience | Add an `<li>` to `ol.timeline`, newest first. Badges: `badge-industry`, `badge-research`, `badge-community` |
| Projects | Copy an existing `<article class="card project-card">` into the right group: `data-group="featured"`, `"more"` or `"early"` |
| "At a glance" numbers | The `.facts` list in the About section |

**Project categories.** Each project card's `data-categories` attribute lists space-separated values from `ai`, `systems`, `fullstack`, `security`, `hardware` and `research`. Filter counts update automatically. A new category also needs a matching `<button class="filter-btn" data-filter="…">` in the filter bar.

**Hard-coded numbers.** The About section's "At a glance" figures (roles, projects, GPA, certifications) are typed by hand. Update them whenever you add or remove an entry.

**Section ids.** Sections are linked from the navigation by id. When you add or rename a section, update both the `id` and the matching `<a href="#…">` in `.nav-links`.

## Testing

There's no automated test suite. Before pushing:

1. Preview the site locally and check it at desktop, tablet and phone widths. Your browser's device toolbar works well for this; the site has been checked at 1440, 1280, 1024, 768, 390 and 320px.
2. Click every filter button and make sure the counts match the cards shown.
3. Open the menu below 900px wide, and check that it closes when you pick a link or press <kbd>Esc</kbd>.
4. Make sure the browser console shows no errors.
5. Check that the external links still resolve:

   ```bash
   grep -oE 'href="https?://[^"]+"' index.html | sed 's/href="//;s/"$//' | sort -u |
     while read -r url; do
       printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' -L --max-time 15 "$url")" "$url"
     done
   ```

   LinkedIn returns `999` to automated requests, and the bare `fonts.googleapis.com` and `fonts.gstatic.com` hosts return `404`. Both are expected: the font hosts are only used for `preconnect`.

## Deployment

GitHub Pages serves the site from the root of the `main` branch, so pushing to `main` publishes it:

```bash
git add index.html
git commit -m "Describe the change"
git push origin main
```

The rebuild usually takes under a minute. To check its status with the [GitHub CLI](https://cli.github.com/):

```bash
gh api repos/quynhnhudang/quynhnhudang.github.io/pages/builds/latest --jq '.status'
```

## Known limitations

- Devicon is loaded from `devicon@latest`, so a future Devicon release could rename or remove an icon class. Pin a version in the stylesheet URL if the icons need to stay stable.
- The "At a glance" figures in the About section aren't calculated, so they have to be updated by hand (see [Editing content](#editing-content)).

## Contact

- Email: [qndang10@gmail.com](mailto:qndang10@gmail.com)
- LinkedIn: [linkedin.com/in/quynh-nhu-dang](https://www.linkedin.com/in/quynh-nhu-dang/)
- GitHub: [@quynhnhudang](https://github.com/quynhnhudang)
