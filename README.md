# EdtechGenerator

### A Computer Science Lesson, built as an interactive static web experience

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deployed-GitHub%20Pages-222?logo=github)
![Status](https://img.shields.io/badge/Status-Early--stage-blue)

**EdtechGenerator** is a Hebrew-first, interactive teaching site for a single Computer Science lesson on `for`-loop counter steps (Java), built entirely with static HTML, CSS and vanilla JavaScript. It packages a lesson hub, a slide presentation, a practice worksheet, homework, and a small interactive loop-visualizer game into one consistent, GitHub Pages–deployable structure.

> **Origin & attribution.** The lesson content (lesson plan, slides, worksheets) started from teaching materials created by Ofer (and a partner, Tarek) for a CS-education methodology course, shared with the original author's personal permission. This repository is my own workspace for restructuring, maintaining and extending that material as the basis for a broader lesson-generation project — the content itself is **not** released under an open-source license; please don't redistribute the lesson content without checking with the original authors first.

## Architecture

![Architecture diagram](docs/architecture.svg)

The diagram above reflects what's actually in this repository today: static content pages, no backend, no database, no external API calls. (See [`docs/architecture.html`](docs/architecture.html) for a standalone, full-size view.)

## Features & engineering decisions

- **Zero dependencies, vanilla JS** — no build step, no framework, no `npm install`. Every page is a self-contained `index.html`/`presentation.html`/etc. that works by opening it directly or serving it statically. Chosen so the project stays trivially easy to clone, run and deploy anywhere that serves static files.
- **Consistent per-lesson convention** — every lesson folder (`lessons/<topic>/`) follows the same file set: `index.html` (hub), `presentation.html`, `lesson-plan.html` (+ printable `.pdf`), `practice.html`, `homework.html`, `roadmap.html`. Adding a new lesson means following one documented pattern rather than inventing structure each time.
- **RTL / Hebrew-first UI** — all content is authored right-to-left in Hebrew, including correctly bidi-isolated inline code snippets (`dir="ltr"` spans inside RTL paragraphs) so Java code reads correctly inside Hebrew sentences.
- **Interactive, not just slides** — the `games/loop-boom` demo and the in-page multiple-choice self-checks give students something to click and predict against, instead of only reading static text.
- **GitHub Pages–ready** — the repository is laid out to be served as-is from the `main` branch with no build pipeline.

## Project structure

```
EdtechGenerator/
├── README.md
├── .gitignore
├── docs/
│   ├── architecture.html      # standalone architecture diagram (viewable in a browser)
│   └── architecture.svg       # same diagram, embeddable in Markdown
└── cs_material/
    ├── README.md               # content-authoring notes (Hebrew)
    ├── index.html              # site landing page / lesson index
    ├── games/
    │   └── loop-boom/
    │       └── index.html      # interactive for-loop counter visualizer
    └── lessons/
        └── for-step/
            ├── index.html       # lesson hub
            ├── presentation.html
            ├── lesson-plan.html
            ├── lesson-plan.pdf
            ├── practice.html
            ├── homework.html
            └── roadmap.html
```

A natural next step as this grows into a multi-lesson generator would be to flatten `cs_material/` into the repo root (`lessons/`, `games/`, `assets/`) and split `docs/` for contributor-facing documentation versus the published site — left as-is for now since the current size doesn't yet justify the churn of re-uploading every file.

## Quick start

This is a static site — no install step required.

```bash
git clone https://github.com/anatmiller/EdtechGenerator.git
cd EdtechGenerator/cs_material
python -m http.server 8000   # or any static file server
```

Then open `http://localhost:8000` in a browser. Alternatively, just open `cs_material/index.html` directly, or visit the live GitHub Pages URL once Pages is enabled (Settings → Pages → Deploy from a branch → `main` / root).

## License

No open-source license is granted. The code structure here is free to reference, but the lesson content is used with the original author's personal permission and is not cleared for redistribution — see **Origin & attribution** above.
