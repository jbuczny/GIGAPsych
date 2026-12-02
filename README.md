# GIGAPsych website

The public website for **GIGAPsych** — an open science platform for secure raw data sharing,
merging, harmonizing, evaluation and synthesis.

Live site: <https://jbuczny.github.io/GIGAPsych/>
Platform prototype: <https://demo.gigapsych.eu/>

---

## What is in here

A plain static website. No build step, no framework, no dependencies to install — the files in
this repository are exactly what the browser receives.

```
index.html        Home — the problem, what the platform does, how it works, who it is for
platform.html     What the platform does with donated data, plus the architecture
roadmap.html      The two development tracks and the longer-term direction
team.html         The people, with links to their profiles
contact.html      Contacts, how to donate data, how to request data, about the project
404.html          Not-found page (uses absolute /gigapsych/… paths — see note below)
assets/css/       One stylesheet
assets/js/        One script: theme toggle, mobile menu, reveal-on-scroll
assets/img/       Logo / favicon
.nojekyll         Tells GitHub Pages to serve the files as they are
```

### Design notes

- **Dark by default**, with a light theme behind the toggle in the header. The choice is stored
  in `localStorage` and applied before first paint, so there is no flash.
- **No JavaScript required.** The scroll animations only hide content once the script has
  confirmed it is running (`.js` class on `<html>`); with scripting off, everything is visible.
- **Colour, spacing and radius** come from CSS custom properties at the top of
  `assets/css/styles.css`. Change them there and the whole site follows.

---

## Editing the site

Open the relevant `.html` file and edit the text. A few conventions worth keeping:

- The header and footer are repeated in each page. If you change a navigation link or the
  footer, change it in all six files.
- Roadmap and platform items carry a status badge: `badge--live` (Prototype),
  `badge--build` (In development / Active) and `badge--plan` (Planned / Next / Later). Keep these
  honest — they are the reason a reader can trust the rest of the page.
- `.reveal` on an element makes it fade in when scrolled into view. It is decorative; adding or
  removing it never changes the content.

### Previewing locally

```bash
python3 -m http.server 8777
```

Then open <http://127.0.0.1:8777/>. Opening the files directly with `file://` also works, but a
local server matches how GitHub Pages serves them.

---

## Deployment

GitHub Pages serves this repository from the `main` branch, root folder. Pushing to `main`
publishes; there is no build and no workflow to wait for.

**If the repository is ever renamed or moved to a custom domain**, update:

1. the absolute paths in `404.html` (`/gigapsych/…`);
2. the `<link rel="canonical">` and `og:url` tags at the top of each page.

Everything else uses relative paths and will follow automatically.

---

## A note on project documents

The GIGAPsych product requirements document and the letter of intent are **not** part of this
repository and must not be added to it. They live outside this folder, and `.gitignore` blocks
`*.docx` and `*.pdf` as a second line of defence.

Before any push, a quick check that nothing unintended is staged:

```bash
git ls-files | grep -iE '\.(docx|pdf)$'
```

No output is the expected result.
