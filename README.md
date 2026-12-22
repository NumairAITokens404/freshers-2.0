# JASHN — The Memories

A visual retrospective for JASHN, CSB Freshers ’26. Vertical scrolling takes visitors through a horizontal gallery of eleven event photos, ending with a group-photo reveal.

Built with HTML, CSS, and vanilla JavaScript, with no frontend framework or runtime npm dependencies.

## Features

- Event introduction and photo backdrop.
- Pinned, scroll-driven horizontal memory gallery.
- Eleven captioned photo cards with decorative connecting paths.
- Left/right keyboard navigation when the gallery is focused.
- Layout that adapts to each photo's aspect ratio.

## Run locally

With Node.js and npm installed:

```bash
git clone https://github.com/NumairAITokens404/freshers-2.0.git
cd freshers-2.0
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Set `PORT` to change the port. `npm start` runs the same local server.

## Build and deploy

```bash
npm run build
```

The build copies the page, styles, script, and assets into `dist/`. Publish that directory on a static host; a Vercel configuration is included. Google Fonts requires a network connection unless fonts are hosted locally.

## Customize

| Path | Purpose |
| --- | --- |
| `index.html` | Hero, event text, and group-photo section |
| `script.js` | Captions, card creation, and scroll behavior |
| `style.css` | Typography, colors, layout, and transitions |
| `public/images/timeline/` | Numbered memory photos |
| `build.cjs` | Static output generation |
| `server.cjs` | Local file server |

Keep numbered image filenames aligned with the captions array in `script.js`. This photo showcase has no registration backend or database.
