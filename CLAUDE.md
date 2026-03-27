# CLAUDE.md

This file documents the codebase structure, conventions, and development workflows for AI assistants working in this repository.

## Project Overview

`mysite` is a static website project hosted at GitHub under `yfunaki0726/mysite`. Currently it is in its initial state with a single entry point file. There are no build tools, frameworks, or dependencies — it is plain HTML/CSS/JS.

## Repository Structure

```
mysite/
└── index.html    # Main entry point (currently empty — to be developed)
```

As the project grows, the expected structure is:

```
mysite/
├── index.html          # Main HTML entry point
├── css/                # Stylesheets
├── js/                 # JavaScript files
├── images/             # Static images and assets
└── CLAUDE.md           # This file
```

## Branches

| Branch | Purpose |
|---|---|
| `master` | Production-ready code |
| `claude/*` | AI-assisted feature branches |

- Develop on feature branches, never commit directly to `master`.
- The current working branch for AI-assisted work is `claude/add-claude-documentation-GoqV3`.
- Push with: `git push -u origin <branch-name>`

## Development Conventions

### HTML
- Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
- Include `lang` attribute on `<html>` and a descriptive `<title>`.
- Keep indentation at 2 spaces.
- Reference external CSS before `</head>` and scripts before `</body>`.

### CSS
- Place stylesheets in `css/` and link from HTML as `<link rel="stylesheet" href="css/styles.css">`.
- Use CSS custom properties (variables) for colors and repeated values.
- Mobile-first approach with responsive breakpoints.

### JavaScript
- Place scripts in `js/` and load as `<script src="js/main.js" defer></script>`.
- Prefer vanilla JS; only add a framework if there is clear justification.
- No inline `onclick` / `onload` attributes — use `addEventListener`.

### Assets
- Place images in `images/`; use descriptive, lowercase, hyphenated filenames.
- Always provide `alt` text on `<img>` elements.

## Git Workflow

1. Check out the appropriate branch before making changes.
2. Make focused, atomic commits with clear messages describing *why* the change was made.
3. Push to origin when done: `git push -u origin <branch-name>`.
4. Do not force-push to `master`.

### Commit Message Style

```
<short imperative summary (≤72 chars)>

<optional body explaining why, not what>
```

Example:
```
Add navigation bar to index.html

Needed a persistent top-nav for site-wide links before adding
sub-pages.
```

## No Build Step (Current State)

There is currently no build pipeline, package manager, or test runner. Files can be previewed by opening `index.html` directly in a browser or serving with any static file server:

```bash
# Quick local preview (Python)
python3 -m http.server 8080

# Quick local preview (Node)
npx serve .
```

If a build system is introduced in future (e.g. Vite, webpack), update this section accordingly.

## Key Notes for AI Assistants

- The project is in its earliest stage. Prefer minimal, dependency-free solutions.
- Do not introduce npm/node unless the user explicitly asks for a build tool.
- Do not create extra files unless they are necessary for the task at hand.
- Always work on the designated feature branch, not `master`.
- Read existing files before editing them.
- Commit and push changes when the task is complete.
