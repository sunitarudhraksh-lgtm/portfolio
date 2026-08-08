# Rudhraksh Shukla — Portfolio Website

A single-page portfolio site for Rudhraksh Shukla, a Python developer focused on backend systems, automation, and APIs. The site is built with plain HTML and CSS, no build tools or JavaScript frameworks required.

## Overview

The page presents a hero introduction, an about section, a grid of selected projects, and a contact section with a form. The visual style uses a warm color palette, glassmorphism (blurred translucent panels), a rotated scrolling skills marquee, and an organic "blob" shape in the about section.

## Tech Stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, backdrop-filter)
- Google Fonts: Fraunces, Inter, Space Mono
- No JavaScript — the mobile navigation menu is implemented with the checkbox hack (a hidden checkbox and label, no scripting)

## File Structure

```
.
├── index.html   Page markup and content
├── style.css    All styling, layout, and animation
└── README.md    This file
```

## Sections

- **Nav** — Sticky header with logo and links to About, Work, and Contact. Collapses into a slide-in menu on small screens.
- **Hero** — Introduction and headline inside a glass card, call-to-action buttons, and a scrolling marquee of skills (Python, Django, FastAPI, Automation, REST APIs, Data Pipelines).
- **About** — A short bio, a quote from the Zen of Python inside a blob-shaped graphic, and a row of sticker-style fact tags.
- **Work** — A responsive grid of six project cards (TaskFlow API, DataSync Bot, LedgerLite, gitstat, Pipeline Forge, PulseBoard Service), each with a cover image, tag, description, and a GitHub link.
- **Contact** — Contact details and a form with name, email, and message fields.
- **Footer** — Credit line and GitHub link.

## Customization

- **Colors and fonts**: defined as CSS custom properties at the top of `style.css` under `:root` (`--canvas`, `--ink`, `--coral`, `--sun`, `--sky`, `--font-display`, `--font-body`, `--font-mono`, etc.). Update these values to change the theme globally.
- **Content**: edit the text directly inside `index.html`. Project entries live inside `.project-card` elements in the Work section; duplicate one and update the cover class, tag, title, description, and link to add a new project.
- **Contact form**: the form currently submits to `#` and has no backend handler. Connect it to a form service (such as Formspree or Netlify Forms) or your own backend by updating the `action` and `method` attributes on the `<form class="contact-form">` element.
- **Links**: replace the placeholder GitHub URL (`https://github.com/rudev12`) and email address (`rudhraksh.shukla@example.com`) with real contact details before publishing.

## Browser Support

Uses modern CSS features including `backdrop-filter`, CSS custom properties, `clamp()`, and `aspect-ratio`. Works in current versions of Chrome, Firefox, Safari, and Edge. Respects the `prefers-reduced-motion` setting by disabling animations for users who request it.

## Running Locally

No build step is required. Open `index.html` directly in a browser, or serve the folder with a simple static server, for example:

```
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## License

No license specified. Add one if you plan to share or reuse this code publicly.
