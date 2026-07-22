# Palette Garden

By [Aaron Gorman](https://aarongorman.dev) · more work at [aarongorman.dev/work](https://aarongorman.dev/work/)

A tiny, dependency-free web app for browsing, generating, and exporting color
palettes. Point it at a folder of `.gpl` palette files (the format GIMP and
Aseprite use), or generate new palettes from a base color using classic color
theory. It runs entirely in your browser — **there is no backend and nothing is
ever uploaded.**

## Try it

Open `index.html` in any modern browser. That's it — no build step, no server,
no install.

Because it's fully static, you can also host it anywhere that serves files
(GitHub Pages, Netlify, an S3 bucket). To publish it on **GitHub Pages**: push
this repo, then in *Settings → Pages* choose the `main` branch / root folder.

## What it does

- **Browse** a gallery of palettes as swatch cards, with a live palette count.
- **Bring your own palettes** — pick a folder or drag `.gpl` files onto the
  page. They're parsed locally in your browser; nothing leaves your machine.
- **Generate** palettes from a base color using schemes like complementary,
  analogous, triadic, and monochromatic, with adjustable steps and hue shift.
- **Copy & export** any palette as plain hex, CSS custom properties, JSON, or
  a GIMP `.gpl` file.
- **Favorite** palettes; favorites are pinned to the top and remembered in your
  browser's `localStorage`.

A handful of original starter palettes ship in `sample-palettes.js` so the
gallery isn't empty on first load. Delete or replace them freely.

## What's interesting about it

- **No backend, no dependencies, no build.** The entire app is one HTML file
  plus a small palette-data file. State (favorites, a cache of loaded palettes)
  lives in `localStorage`, so every visitor gets their own private sandbox.
- **A real `.gpl` parser and writer in the browser.** It reads GIMP palette
  files, and the exporter round-trips back out to `.gpl` — plus hex, CSS, and
  JSON.
- **Color theory in ~1KB of logic.** The generator computes harmonies in HSL
  and converts to RGB/hex on the fly.

## Palette format

A `.gpl` file is plain text:

```
GIMP Palette
Name: Harbor Dawn
Columns: 0
#
 27  38  59	Deep Navy
 65  90 119	Slate Blue
247 183  49	Amber
```

Each color row is `R G B` (0–255) followed by a tab and an optional name. See
`sample-palettes.js` for more examples.

## License

[MIT](./LICENSE) © 2026 Aaron Gorman
