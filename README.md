# How to Build a Factory — A Plain-Language Field Guide

A single-file, self-contained HTML document that explains — in plain language, with
no coding required — how to set up a folder-and-text-file workflow that walks an AI
assistant through a job one step at a time, pausing for human review between each step.

The guide is designed to be **read in a browser, printed, shared, and edited.**

---

## What this is

`index.html` is a standalone web page. Everything it needs to render — layout, styling,
diagrams, and interactivity — is contained in the one file. There is no build step, no
package manager, and no server required. You can open it by double-clicking it.

The only external dependency is **Google Fonts** (loaded over the web). If there's no
internet connection, the page still renders correctly using system-font fallbacks; only
the typography changes.

## How to view it

Pick whichever is easiest:

- **Open directly** — double-click `index.html`, or drag it into any modern browser.
- **Serve locally** (optional) — useful if you want a clean `http://localhost` context
  (see the note on the copy buttons below):

  ```bash
  # from the folder containing index.html
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

## Printing / saving as PDF

The page includes a dedicated print stylesheet, so it's built to print cleanly:

1. Open the page in your browser.
2. Use **File → Print** (or `Ctrl/Cmd + P`).
3. Choose your printer, or **Save as PDF** as the destination.

When printing, the page automatically switches to a light, ink-friendly theme, hides the
interactive buttons, inverts the dark diagram for legibility, and avoids awkward page
breaks inside cards and code blocks.

---

## What's inside the guide

The content is organized as a numbered walkthrough, from concept to a working setup:

| #  | Section | Covers |
|----|------------------------------|--------------------------------------------------------|
| 01 | The idea, in plain words     | Why breaking a job into small, labeled steps works     |
| 02 | The floor plan               | An SVG "floor plan" of the whole folder structure      |
| 03 | The parts, one by one        | What each folder is for, in plain English              |
| 04 | How the work flows           | The six work stations and the human checkpoint between |
| 05 | What's on each station's note | The "job card" format: inputs, process, outputs        |
| 06 | Why it works                 | The habits that make the workflow reliable             |
| 07 | Build your own — step by step | A hands-on setup walkthrough                           |
| 08 | Copy-paste starters          | A full folder tree plus two ready-to-copy templates    |

It closes with a caveat section on responsible use — keeping human sign-off, being
careful about what material you feed an AI tool, and verifying real output — which is
worth keeping in place if this is shared in a regulated or workplace setting.

## Features

- **Fully self-contained** — one file, no build, no dependencies to install.
- **Responsive** — adapts from desktop to mobile (layout reflows below ~780px).
- **Print-ready** — a tuned `@media print` stylesheet produces a clean PDF/printout.
- **Accessible** — includes a "skip to content" link, visible keyboard focus outlines,
  a descriptive `aria-label` on the floor-plan diagram, and honors the
  `prefers-reduced-motion` setting (animations are disabled for users who request it).
- **Copy-to-clipboard buttons** on the folder tree and starter templates, with a
  graceful fallback for older browsers.
- **Scroll-reveal animations** that degrade gracefully — if the browser lacks
  `IntersectionObserver`, all content simply shows immediately.

## Customizing

Most of the look-and-feel is driven by CSS custom properties (variables) defined in the
`:root` block near the top of the `<style>` section — so you can re-theme the page
without hunting through the stylesheet. For example:

```css
:root{
  --paper:#f3eee2;     /* page background        */
  --ink:#1b2333;       /* primary text color     */
  --accent:#b8400f;    /* headings, stamps, links accent */
  --teal:#13615f;      /* link color             */
  --maxw:1080px;       /* overall content width  */
}
```

Adjust those values to match a different brand palette, then re-check the result in both
screen and print views. Page copy lives directly in the `<body>` markup and can be edited
in any text editor.

## Browser support & things to check

Built for current evergreen browsers (Chrome, Edge, Firefox, Safari). A few notes worth
flagging before wide distribution:

- **Copy buttons & `file://`** — the modern clipboard API works in a secure context
  (HTTPS or `localhost`). When the file is opened directly via `file://`, some browsers
  restrict it; the page includes a fallback, but if you want the copy buttons to be
  fully reliable, serve it over `localhost` (see above) or host it.
- **Offline rendering** — without internet access the Google Fonts won't load, and the
  page falls back to system fonts. Content and layout are unaffected.
- **Older browsers** — the page uses modern CSS (`clamp()`, custom properties) and
  `IntersectionObserver`. These are widely supported today; on legacy browsers, styling
  may differ and animations are skipped, but the content remains readable.

## File structure

```text
index.html        # the entire guide — markup, inline CSS, inline JS, and SVG diagram
README.md         # this file
```

---

*Note on filename:* this file is named `README.md` (the conventional capitalization that
GitHub and most tooling auto-detect and render). If you specifically need a lowercase
`readme.md`, it can simply be renamed.