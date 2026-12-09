# Paint Picker: notes for Claude Code

A web app for someone teaching themselves acrylic painting. They load a reference photo, choose the paints they own, and drag a finger across the photo to see which mix of their paints matches each spot. It is used mainly in Chrome on iPad and iPhone, added to the Home Screen. It is hosted on GitHub Pages from the `main` branch, root folder; committing and pushing to `main` publishes it.

## Working with the owner
- The owner is not a developer. Explain anything they need to do in plain, numbered steps, and say what changed in a sentence or two.
- British English spelling in all interface text. No em dashes in interface text.
- Commit with a short descriptive message when a change is finished and tested, and push only when the owner asks.

## Files
- `index.html`: the whole app, in four parts:
  1. `<style>` blocks and HTML for each view: home (`#home`), project (`#proj`), my paints (`#paintsV`), learn (`#learnV`), plus the sheet (`#sheet`) and toast.
  2. First `<script>`: `function CORE()`, the paint-mixing engine. It reconstructs a 38-band reflectance spectrum from sRGB (data and method from spectral.js 3.0.0, MIT licence), mixes with single-constant Kubelka-Munk, and searches 1, 2 and 3-paint mixes. It also runs inside a Web Worker made from `CORE.toString()`, so it must stay self-contained: no references to anything outside the function.
  3. Second `<script>`: `CAT_R` (7 ranges) and `CAT_S` (539 catalogue paints as `rangeIndex|name|hex|strength` joined by `;`). Liquitex Heavy Body, Soft Body, Basics, Basics Fluid, Acrylic Gouache; Winsor & Newton Professional Acrylic and Galeria. Names come from the manufacturers' sites (Dec 2026). Hex colours and strengths are estimates from names and pigments.
  4. Third `<script>`: the app, wrapped in `{ }`. State lives in `S`. Rendering functions build HTML strings; every value from storage or the user goes through `esc()` or `hx()`.
- `sw.js`: service worker. Pages are network-first (updates arrive when online); other files are cache-first. Change `VERSION` only if icons or the manifest change.
- `manifest.webmanifest`, `icons/`: Home Screen name and icons.
- `README.md`: the owner's instructions for publishing and updating.

## Saved data (do not break it)
Everything is stored on the device in IndexedDB, database `paint-picker`, version 1:
- store `kv`, key `paints`: the paint list, an array of `{id, name, hex, ts, src}` (`ts` is tinting strength, `src` is brand and range).
- store `projects`, key = project id: `{id, name, w, h, paints (array of paint ids, or null for all), pins (saved mixes), grid, created, updated}`. `grid` is optional (projects saved before the grid was added have none; null means no grid). It is read through `cleanGrid()`, so adding a property with a default there needs no database version change.
- store `photos`: `'f:'+id` (full photo, longest side 1600 px) and `'t:'+id` (thumbnail), each `{buf: ArrayBuffer, type}`.

Changing this structure needs a migration in `idbOpen()` with a version bump, so existing projects survive. The Backup file is JSON `{app:'paint-picker', version:1, paints, projects:[...with full and thumb as data URLs]}`; keep restore able to read version 1 files.

## Design
White interface, Roboto, one accent colour (Phthalo Green `#0e5a4a`), flat square paint swatches, light neutral grey (`#e6e6e3`) around the photo so the interface does not tint the photo. Layout: iPad landscape puts the photo left and the panel right; portrait and phone put the photo on top. Touch targets at least 44 px.

## Grid
The Grid button in the project bar turns a grid over the photo on and off; the Grid tab holds its settings. `p.grid` is `{on, unit ('cm' or 'in'), cw, ch (canvas width and height in that unit), mode ('size': squares of side `size` measured from the top-left corner; 'count': cols x rows equal cells), z (zoom 1 to 4), ox, oy (0 to 1: where the crop sits in the spare part of the photo), tone ('dark' or 'light'), labels, diag}`. The photo is cropped to the canvas proportions (`gCrop()`), the parts left off are faded, and the "Show whole canvas" button (shown on the photo after zooming; "Show whole photo" when the grid is off) frames the crop while the grid is on. Photo, Values and Map are chosen from a dropdown in the project bar. The tab lists each line's distance from the left and top edges so the same grid can be drawn on the canvas; inches are shown to the nearest 1/16.

## Touch behaviour on the photo
One finger reads a colour after a short pause, a small movement or a lift; a second finger turns the gesture into a pinch and restores the previous reading. Keep this when changing the canvas code; test pinches on a phone-sized viewport.

## Testing
Serve the folder over http (for example `python3 -m http.server`) and open it in Chrome at phone (390 px wide) and iPad (1180 px wide) sizes. Check: create a project from a photo, drag to read a colour, save a mix, reload (data must persist), backup and restore, delete a project, and the Learn page.
