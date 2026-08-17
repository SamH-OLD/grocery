# Source

repo: SamH-OLD/grocery
branch: main

## Last sync

date: 2026-08-17T12:00:00Z
note: repository is empty (no commits on `main`), so nothing was imported or recreated — the app was authored from the written brief.

### Updated in this project

- Added `index.html` — the whole PWA (markup, styles, script inline): List, Meals, Week tabs.
- Added `manifest.json`, `sw.js` (offline precache) and `icon.svg`.
- All state in one `localStorage` key `groceryApp.v1` via single `load()` / `save()`.
- Restyled on the Organic design system: cream ground, terracotta accent, sage second voice, pill and 16/28px rounding; light only.
- Added "Load sample meals" in Settings so the library can be restored after Clear all data.

## Screen map

| Screen | Repo files |
| --- | --- |
| List tab | (new) index.html |
| Meals tab + meal detail/edit sheets | (new) index.html |
| Week tab + day picker | (new) index.html |
| Settings sheet | (new) index.html |
