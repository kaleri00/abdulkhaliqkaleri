# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This repository is a single-page personal portfolio site built with static HTML, CSS, and a small amount of vanilla JavaScript. There is no build system, package manifest, or external dependency management; the source files are the production assets.

Key files:
- `index.html` – main document containing all content and markup for the portfolio sections.
- `styles.css` – global stylesheet defining the visual design, layout system, and responsive behavior.

## Development & Preview

Because there is no build step or toolchain, you work directly on `index.html` and `styles.css` and then open `index.html` in a browser.

Typical ways to preview locally from the repository root:
- Open `index.html` directly in a browser (file URL).
- Or run a simple static HTTP server (if Python is available):
  - `python -m http.server 8000`
  - Then visit `http://localhost:8000/` in a browser.

There are currently **no configured commands** for:
- Building or bundling assets.
- Linting HTML/CSS/JS.
- Running automated tests.

If you introduce tooling (e.g. npm scripts, linters, or tests), also update this file with the relevant commands (build, lint, test, and how to run a single test).

## Architecture Overview

This is a static, section-based single-page layout. All content lives in `index.html`, styled globally via `styles.css`.

### Page layout and navigation (`index.html`)

- **Header and navigation**
  - `<header class="site-header">` contains the logo and primary navigation.
  - Navigation links (`.nav-links`) are simple in-page anchors pointing to section IDs: `#home`, `#about`, `#projects`, `#skills`, `#contact`.
  - A mobile menu button (`.nav-toggle`) controls visibility of the nav links on small screens; behavior is implemented with inline JS at the bottom of `index.html`.

- **Main sections** (in order)
  - `section#home.hero` – landing "hero" section with name, role, tagline, and call-to-action buttons.
  - `section#about` – two-column layout with an introduction and details blocks (Education, Interests). Content here is mostly placeholder text intended to be customized.
  - `section#projects.section-alt` – grid of `.project-card` elements, each describing a project (title, role, description, technologies, links). Cards are meant to be duplicated/edited for real projects.
  - `section#skills` – skills overview organized into `.skill-group` blocks (Programming Languages, Data Science & ML, Web & UI/UX, Tools & Platforms) with labeled proficiency.
  - `section#contact.section-alt` – contact information (email, LinkedIn, GitHub) and an optional contact form (`.contact-form`). The form is static and not wired to any backend.

- **Footer**
  - `<footer class="site-footer">` shows a copyright notice.
  - An inline script injects the current year into `<span id="year"></span>`.

### Styling system (`styles.css`)

- **Design tokens and theming**
  - `:root` defines CSS custom properties for colors, radii, shadows, and other design tokens (`--bg`, `--accent`, `--radius-lg`, `--shadow-soft`, etc.).
  - These variables are reused across layout, cards, buttons, and typography to keep the design consistent.

- **Global layout primitives**
  - `.section` – standard vertical padding for each major section.
  - `.section-alt` – variant section background using radial gradients for subtle separation.
  - `.container` – centers content and constrains width (`max-width: 1120px`).

- **Key components**
  - Header and nav: `.site-header`, `.header-inner`, `.logo`, `.main-nav`, `.nav-links`, `.nav-toggle` define the sticky header, pill-shaped nav, and mobile menu styling.
  - Hero: `.hero`, `.hero-inner`, `.hero-text`, `.hero-photo`, `.photo-placeholder` implement the main intro layout and decorative avatar card.
  - Buttons: `.btn`, `.btn.primary`, `.btn.ghost` define shared button styles and primary/ghost variants.
  - Content blocks: `.two-column`, `.about-details`, `.about-block`, `.projects-grid`, `.project-card`, `.skills-grid`, `.skill-group`, `.contact-grid`, `.contact-form` implement the grids and card-like panels used throughout the page.

- **Responsiveness**
  - Media queries at `max-width: 960px`, `max-width: 768px`, and `max-width: 480px` progressively:
    - Collapse multi-column grids (hero, projects, skills, about, contact) to fewer columns or a single column.
    - Switch navigation from inline links to a toggleable overlay menu (`.nav-links.nav-open`).
    - Adjust typography sizes and spacing for smaller screens.

### JavaScript behavior (inline in `index.html`)

- A small script at the end of `body` handles:
  - **Dynamic year**
    - `document.getElementById('year').textContent = new Date().getFullYear();` keeps the footer year current.
  - **Mobile navigation toggle**
    - Queries `.nav-toggle` and `.nav-links`.
    - On click, toggles the `aria-expanded` attribute on the button and the `.nav-open` class on `.nav-links`.
    - `.nav-open` is used in CSS to show/hide the mobile menu.

There are no modules or external JS libraries; all behavior is contained in this script block.

## Repo-specific Guidance for Warp

- When editing content, update the relevant section in `index.html` (About, Projects, Skills, Contact) and keep the section IDs (`home`, `about`, `projects`, `skills`, `contact`) stable so nav links continue to work.
- Prefer reusing existing CSS custom properties and component patterns (cards, grids, buttons) in `styles.css` when adjusting the visual design or adding new sections.
- If you add new sections or major components, ensure they follow the existing layout conventions (`.section`, `.container`, grid-based layouts) and update navigation if needed.
- If you introduce a build system or additional tooling in the future, update this WARP.md to document the new commands and any architectural shifts (e.g., moving from static HTML to a framework).