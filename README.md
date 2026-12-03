<div align="center">

<img src="docs/screenshots/paint-icon.png" width="72" alt="Paint icon">

# loukag.com

### A developer portfolio, painted in Paint 🎨

The portfolio of **Louka Gauthier**, a full-stack developer, runs inside a working recreation of Windows 7 Paint.<br>
Scroll, and Paint erases, writes, fills and types the story out for you.

[![Live site](https://img.shields.io/badge/▶_Visit-loukag.com-2b579a?style=for-the-badge)](https://loukag.com)

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

[Tour](#-the-tour) · [Features](#-features) · [Getting started](#-getting-started) · [Deploy](#-deploy-with-docker) · [Structure](#-project-structure)

<br>

<img src="docs/screenshots/demo.gif" alt="Scrolling through the site: the eraser wipes the intro, the timeline is written out, a project opens, and the bucket fills the canvas for the contact page" width="880">

</div>

<br>

## 🖼️ The tour

The whole site lives in one canvas. Each scroll stage is a Paint action, and scrolling back up undoes it exactly.

| | |
|:---:|:---:|
| <img src="docs/screenshots/intro.png" alt="Introduction with a hand-drawn portrait"> | <img src="docs/screenshots/erasing.png" alt="A square eraser wiping the introduction"> |
| **① Hello.** A handwritten intro beside a Paint-style portrait. | **② Erase.** A square eraser wanders across the real bitmap pixels. |
| <img src="docs/screenshots/timeline.png" alt="Education and experience timeline"> | <img src="docs/screenshots/project-picker.png" alt="Windows 7 Open dialog with three projects"> |
| **③ Timeline.** Text boxes and a pencil write out the education and work history, with doodles. | **④ Projects.** A Windows 7 *Open* dialog lists the work. |
| <img src="docs/screenshots/project.png" alt="Just Flip A Coin project sheet"> | <img src="docs/screenshots/contact.png" alt="Contact details on a black canvas"> |
| **⑤ Project sheet.** An illustrated PNG for each project, with a link to the live project. | **⑥ Let's talk.** The bucket floods the canvas black and the contact links type in. |

<details>
<summary><b>📱 On mobile</b></summary>
<br>
<p align="center">
  <img src="docs/screenshots/mobile-intro.png" alt="Mobile layout" width="260">
</p>
On narrow screens the intro and portrait stack, touch scrolls the story, and the ribbon scrolls sideways.
</details>

<br>

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🖌️ Paint really works</h4>
      Brushes, colors, sizes, shapes, zoom, gridlines, clear, and full undo/redo. Visitor drawings still work after the intro has been erased.
    </td>
    <td width="50%" valign="top">
      <h4>🔁 Every stage reverses exactly</h4>
      Erase → timeline → projects → fill → contact all follow the scroll position. Scroll up and every pixel returns. Your strokes stay on the page where you drew them.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>💾 Real save</h4>
      <kbd>Ctrl/Cmd</kbd>+<kbd>S</kbd> exports the canvas as a PNG. The title-bar Save icon downloads the CV as a PDF.
    </td>
    <td valign="top">
      <h4>🗂️ Paint-style navigation</h4>
      <b>File → Recent images</b> jumps between sections. The <b>Projects…</b> button reopens the picker. Clippy shows tips along the way.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>♿ Accessible</h4>
      The canvas has a descriptive accessible name, resume text is mirrored in semantic HTML, and Help opens a modal dialog. <code>prefers-reduced-motion</code> swaps the animations for single transitions.
    </td>
    <td valign="top">
      <h4>⌨️ Shortcuts</h4>
      <kbd>Ctrl/Cmd</kbd>+<kbd>Z</kbd> undo · <kbd>Ctrl/Cmd</kbd>+<kbd>Y</kbd> or <kbd>Ctrl/Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redo · <kbd>Ctrl/Cmd</kbd>+<kbd>S</kbd> save
    </td>
  </tr>
</table>

> [!NOTE]
> Clipboard, text editing, selection, crop, resize and rotate are shown on the ribbon but disabled. Fill colors the entire canvas. Drawing history is kept in memory only and resets when the page reloads.

<br>

## 🚀 Getting started

> [!TIP]
> Requires **Node ≥ 22.23.4**. `.nvmrc` pins Node 26, so `nvm use` selects the right version.

```sh
nvm use
npm ci
npm run dev        # → http://127.0.0.1:4321
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Astro dev server |
| `npm run build` | Build the static site into `dist/` |
| `npm run preview` | Serve the built site |
| `npm run check` | Run Astro and TypeScript checks |
| `npm test` | Run the Playwright end-to-end suite (uses the installed Google Chrome) |

<details>
<summary><b>🧪 What the tests cover</b></summary>
<br>

The initial layout · drawing, undo/redo and clear · PNG and CV downloads · real erased pixels and cursor alignment · exact scroll reversal · the timeline build · the project picker · the bucket fill and contact page · Clippy · responsive layouts · reduced motion

</details>

<br>

## 🐳 Deploy with Docker

The `Dockerfile` builds the site with Node, then serves `dist/` from Nginx. The server does not need Node installed.

```sh
docker build -t loukag-com .
docker run -d --name loukag-com --restart unless-stopped -p 8080:80 loukag-com
```

The site is then available at **http://localhost:8080** (or `http://YOUR_SERVER_IP:8080`). Use `-p 80:80` to serve it on port 80. For HTTPS on `loukag.com`, point DNS at the server and have a reverse proxy forward to the container.

<details>
<summary><b>Updating after a pull</b></summary>

```sh
docker build -t loukag-com . && docker rm -f loukag-com && \
docker run -d --name loukag-com --restart unless-stopped -p 8080:80 loukag-com
```

See also [Astro's Docker deployment guide](https://docs.astro.build/en/recipes/docker/).
</details>

<br>

## 🗺️ Project structure

```
src/
├── pages/index.astro              # Document metadata + hydrated React island
├── scenes/PaintScene.tsx          # Pinned scene, scroll progress, motion preference
├── components/paint/
│   ├── PaintWindow.tsx            # Window chrome, ribbon, menus, shortcuts, help, status bar
│   ├── PaintCanvas.tsx            # Responsive canvas, cached artwork, history, PNG export
│   ├── PaintRibbon.tsx            # Ribbon tools (+ ToolGlyph.tsx SVG icons)
│   ├── ProjectPicker.tsx          # Windows 7 "Open" dialog
│   ├── Clippy.tsx                 # Section hints
│   ├── paint-build.ts             # Text-box / pencil / bucket choreography
│   ├── intro-artwork.ts           # Intro layout + shared eraser path
│   ├── resume-artwork.ts          # Timeline (+ resume-doodles.ts)
│   ├── project-artwork.ts         # Illustrated project sheets
│   └── contact-artwork.ts         # Contact page
└── styles/global.css
tests/scene.spec.ts                # Playwright suite
docs/                              # Design notes + README media
```

The design notes are in [`docs/paint-only-design.md`](docs/paint-only-design.md). The components in `src/components/desktop` and `src/components/three` belong to an earlier Windows 7 desktop scene. They are no longer rendered, and Three.js is not loaded.

<br>

## 📜 Credits & license

All artwork is served locally. Handwritten text uses Comic Sans MS, Chalkboard SE or Segoe Print, falling back to the system cursive font. Windows and Paint are trademarks of Microsoft. See [ASSET-CREDITS.md](ASSET-CREDITS.md) for where each asset comes from.

Code is released under the [MIT License](LICENSE).

<div align="center">
<br>
<sub>Made with 🖍️ by <a href="https://github.com/LoukaG">Louka Gauthier</a></sub>
</div>
