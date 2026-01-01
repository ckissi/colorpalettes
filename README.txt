Actionable Color Palettes
========================

This Astro site showcases curated color palettes. The production-like HTML is replicated using `src/data/palettes.json` as the data source and `src/pages/index.astro` for rendering the grid, detail sections, SVG art, and copy-to-clipboard helpers.

Getting Started
---------------
1) Install deps: `npm install`
2) Run dev server: `npm run dev`
3) Build: `npm run build`
4) Preview build: `npm run preview`

Key Files
---------
- src/data/palettes.json  : palette data (id + colors)
- src/pages/index.astro   : homepage rendering grid, detail sections, SVG art, hover copy helper
- src/layouts/Base.astro  : base layout shell
- src/styles/global.css   : Tailwind base imports and global styles
- _assets/page.html       : original exported HTML reference

Notes
-----
- Copy-to-clipboard chips appear on hover below the SVG in each palette detail block.
- Buy Me a Coffee widget is embedded in the top-right, matching the original export.
- `.gitignore` excludes node_modules, build artifacts, env files, and IDE/OS cruft.
