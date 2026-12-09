# Paint Picker: build notes

Current version: v4, 9 Dec 2026 (canvas grid added). A standalone web app hosted on GitHub Pages from this repository.

## Decisions (4 Dec 2026)
- Storage: on each device only (IndexedDB). No sync between iPad and iPhone; a Backup file (JSON with photos as data URLs) moves projects between devices via AirDrop or Files. Restore merges: adds missing items, updates newer ones, never deletes.
- Hosting: GitHub Pages (photos and projects never leave the device).
- Installable: manifest, icons, service worker (network-first for the page, cache-first for other files and the Roboto font), so it opens offline and can be added to the Home Screen from Chrome.

## Files
- index.html (whole app), sw.js, manifest.webmanifest, icons/ (192, 512, 512 maskable, apple-touch-icon 180), README.md with VS Code and GitHub Pages steps, CLAUDE.md (notes for Claude Code, including the saved-data structure).
- Updating: replace index.html, commit and sync in VS Code. Change VERSION in sw.js only if the icons change.

## What it does
- Projects: each holds its own reference photo (reduced to 1600 px), the subset of owned paints to use, saved mixes and an optional grid. Photos come from the photo library or camera. Delete from each home card or the ⋯ menu.
- My paints: one inventory shared by all projects. Add paints searches 539 colours: Liquitex Heavy Body (116), Soft Body (99), Basics (80), Basics Fluid (48), Acrylic Gouache (50); Winsor & Newton Professional Acrylic (80) and Galeria (66); plus 32 generic colours. Custom colours and "pick colour from a photo" for calibration.
- Project bar (9 Dec 2026): Photo, Values and Map are in one dropdown with a short explanation of each. The old Fit button is now "Show whole photo", shown on the photo only after zooming in.
- Mix tab: drag on the photo (loupe, pinch to zoom); reads the spot as hue family, value (0 to 10) and chroma; recipe in parts. Practice mode hides the recipe until the user picks paints, then compares.
- Palette tab: k-means breakdown with a mix for each; Map and Values views.
- Grid (added 9 Dec 2026): a Grid button in the project bar turns it on and off; a Grid tab holds the settings, saved per project and included in backups.
  - Canvas size in cm or inches, typed or chosen from common sizes (cm: 20×20 to 70×100, A4, A3; inches: 5×7 to 24×36), with Rotate to swap width and height.
  - Lines either as squares of a chosen size (stepper, plus buttons for sizes that give whole squares on that canvas) or as a chosen number of columns and rows.
  - The photo is cropped to the canvas proportions; the parts left off are faded. Zoom and left-right / top-bottom sliders choose the crop; "Show whole canvas" frames the canvas area while the grid is on.
  - Dark or light lines, optional column letters and row numbers, optional diagonals. Shown in Photo, Values and Map views; colour reading works as before.
  - "Marking your canvas" lists each line's distance from the left and top edges (inches to the nearest 1/16) for drawing the same grid on the canvas.
- Learn to mix: hue, value and chroma with live demos using the user's own paints.
- Design: white interface, Roboto, Phthalo Green (#0e5a4a) accent, flat square swatches, light neutral grey around the photo.

## Catalogue sources (fetched 4 Dec 2026)
- Liquitex: colour selectors on liquitex.com product pages per range; Heavy Body pigments from the 2018 Heavy Body booklet.
- Winsor & Newton: Professional Acrylic composition table on winsornewton.com; Galeria colour selector on the UK site.
- Swatch colours and tinting strengths are estimates from names and pigments, not measurements. Basics ranges get 0.85x strength.

## Mixing model
- Single-constant Kubelka-Munk on 38-band spectra reconstructed from sRGB, using data and method from spectral.js 3.0.0 (MIT). Runs in a Web Worker.
- Parts are linear; each paint's weight = strength^2 x luminance. Solver searches 1, 2 and 3-paint mixes, preferring fewer paints. Objective: OKLab distance with lightness weighted 1.4x.
- Chroma labels: OKLCh chroma with an allowance for dark colours (thresholds 0.025, 0.06, 0.13).

## Tested
- 4 Dec 2026 (headless Chrome): create project, save mix, add catalogue paint, reload: all persist. Backup download and restore into a fresh browser profile: project, photo, mix and paints restored. Delete persists. Opens offline after first load.
- 9 Dec 2026 (headless Chrome, iPad 1180 px and phone 390 px with touch): grid on/off, presets, rotate, square sizes, columns and rows, cm/inch switch, zoom and crop sliders, labels, diagonals, light lines; colour reading and pinch with the grid on; grid persists after reload; backup includes it and restore into a fresh profile brings it back; Palette, Map and Learn unaffected; no console errors.
- Not yet tested on a real iPad or iPhone.

## Known limits / next steps
- Mix ratios and catalogue colours are estimates; not validated against real mixes.
- The Palette breakdown still covers the whole photo, not only the part on the canvas.
- Ideas: strength calibration from photographed tints, a shopping list across projects.
