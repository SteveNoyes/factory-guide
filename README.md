# How to Build a Factory — A Plain-Language Field Guide

This repository contains two things that work together:

1. **`index.html`** — A standalone, self-contained HTML document that explains — in
   plain language, with no coding required — how to set up a folder-and-text-file
   workflow that walks an AI assistant through a job one step at a time, pausing for
   human review between each step.

2. **`factory/`** — A working implementation of that workflow: a structured,
   role-based pipeline for building JavaScript/TypeScript SaaS applications in a
   regulated environment. The filesystem *is* the orchestration.

The guide is designed to be **read in a browser, printed, shared, and edited.** The
factory is designed to be **run by an AI assistant reading top-down through the
folder tree.**

---

## `index.html` — The guide

A single-file, self-contained web page. Everything it needs to render — layout,
styling, diagrams, and interactivity — is in the one file. No build step, no
package manager, no server required.

### How to view it

- **Open directly** — double-click `index.html`, or drag it into any modern browser.
- **Serve locally** (optional) — useful for a clean `http://localhost` context:

  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

### What's inside the guide

| #  | Section | Covers |
|----|------------------------------|--------------------------------------------------------|
| 01 | The idea, in plain words | Why breaking a job into small, labeled steps works |
| 02 | The floor plan | An SVG "floor plan" of the whole folder structure |
| 03 | The parts, one by one | What each folder is for, in plain English |
| 04 | How the work flows | The six work stations and the human checkpoint between |
| 05 | What's on each station's note | The "job card" format: inputs, process, outputs |
| 06 | Why it works | The habits that make the workflow reliable |
| 07 | Build your own — step by step | A hands-on setup walkthrough |
| 08 | Copy-paste starters | A full folder tree plus two ready-to-copy templates |

It closes with a caveat section on responsible use — keeping human sign-off, being
careful about what material you feed an AI tool, and verifying real output.

### Features

- **Fully self-contained** — one file, no build, no dependencies to install.
- **Responsive** — adapts from desktop to mobile (layout reflows below ~780px).
- **Print-ready** — a tuned `@media print` stylesheet produces a clean PDF/printout.
- **Accessible** — skip-to-content link, visible focus outlines, `aria-label` on the
  floor-plan diagram, honors `prefers-reduced-motion`.
- **Copy-to-clipboard buttons** on the folder tree and starter templates.
- **Scroll-reveal animations** with graceful fallback for older browsers.

### Printing / saving as PDF

The page includes a dedicated print stylesheet. Use **File → Print** (or
`Ctrl/Cmd + P`) and choose **Save as PDF** as the destination. The page
automatically switches to a light, ink-friendly theme and hides interactive
buttons.

### Customizing

Most of the look-and-feel is driven by CSS custom properties in the `:root`
block:

```css
:root{
  --paper:#f3eee2;     /* page background        */
  --ink:#1b2333;       /* primary text color     */
  --accent:#b8400f;    /* headings, stamps, links */
  --teal:#13615f;      /* link color             */
  --maxw:1080px;       /* overall content width  */
}
```

### Browser support

Built for current evergreen browsers (Chrome, Edge, Firefox, Safari). The modern
clipboard API requires a secure context (HTTPS or `localhost`) — the page includes
a fallback for `file://`. Without internet, Google Fonts won't load but the page
still renders correctly with system-font fallbacks.

---

## `factory/` — A working implementation

The `factory/` folder contains a complete, ready-to-use pipeline that implements
the methodology described in the guide. It is a **JavaScript/TypeScript SaaS
factory** designed for regulated-adjacent work (PHI, MLR, GxP, client-reviewed
content).

### How it's organized

The factory defines three "workspaces" — each a complete pipeline for a different
kind of job:

| Workspace | Use it to… | Stages | Gates |
|-----------|------------|--------|-------|
| `factory/workspaces/new-saas-app` | Build a brand-new application (greenfield) | 9 | 4 |
| `factory/workspaces/new-saas-feature` | Add a new feature to an existing application | 8 | 3 |
| `factory/workspaces/feature-update` | Change or extend an existing feature | 7 | 2 |

Each workspace runs a fixed sequence of stages (research → story → spec → build →
test → validate → document, with a final package stage for greenfield work). Human
approval gates sit at meaningful artifact boundaries — the pipeline stops and
waits for review before advancing.

### The five layers

The agent reads down five layers, stopping when it has what it needs:

```
Layer 0  INSTRUCTIONS.md               Where am I?              Always loaded
Layer 1  workspaces/<ws>/CONTEXT.md    Where do I go?           On entry to a workspace
Layer 2  .../stages/<NN>/CONTEXT.md    What do I do here?       Per stage
Layer 3  engineering-vault/**          What rules apply?        Selectively, per stage contract
Layer 4  .../stages/<NN>/output/**     What am I working with?  Prior-stage handoffs
```

### The engineering vault

All durable knowledge lives once at `factory/engineering-vault/` — conventions,
compliance rules, example features, stack defaults, agent briefs, and templates.
Stages reference it by relative path; nothing here references back into a
workspace. Update a rule here once and every stage that references it is updated.

### Getting started

1. Pick the workspace that matches your task (see the table above).
2. Run its `setup/questionnaire.md` once to populate `_config/project-config.md`.
3. Open stage 01's `CONTEXT.md` and follow the inputs/process/outputs contract.
4. Write each stage's output to its `output/` folder — the next stage reads from
   there.
5. Stop at every gate for human review.

See `factory/README.md` for the full documentation of the factory's structure,
stages, compliance notes, and limitations.

---

## File structure

```text
factory-guide/
├── index.html         # the entire guide — markup, inline CSS, inline JS, SVG
├── README.md          # this file
└── factory/           # a working implementation of the guide's methodology
    ├── INSTRUCTIONS.md
    ├── _core/CONVENTIONS.md
    ├── engineering-vault/
    ├── workspaces/
    └── README.md
```

---

*Note on filename:* this file is named `README.md` (the conventional capitalization
that GitHub and most tooling auto-detect and render). If you specifically need a
lowercase `readme.md`, it can simply be renamed.
