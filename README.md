# Hygieo

**Live demo:** https://het2026.github.io/Project-Hygieo/  
(If it shows a 404, turn on GitHub Pages: repo Settings → Pages → Deploy from a branch → `main` and folder `/ (root)` or `/docs` → Save, then wait 1–2 minutes.)


A restaurant food-hygiene compliance prototype for India, with two account types.

- **Restaurant owners:** dashboard, daily 16-point checklist, licence expiry tracking with three warnings, private diner feedback inbox, table QR code, reports, training and helplines.
- **New:** hygiene streak and shareable badge, photo proof on checklist items (simulated), one-page Inspection Mode with print, and an English / Hindi / Marathi switcher for menus and key headings.
- **Assistant (text and voice):** an "Ask Hygieo" chat for both owners and diners. Owners: priorities, voice checklist and temperature logging, reply drafts, inspector prep, staff quiz, rule explainer, summary. Diners: voice or text feedback, emergency guidance, restaurant finder, eating-out tips. It is a rule-based demo (no AI model or backend yet); voice needs Chrome.
- **Diners:** explore restaurants by city, scan a table QR code to send private feedback, track replies, helplines and alerts.

Light and dark (black and white) themes.

## Status

Front-end prototype only. There is no backend: sign-in accepts any valid email and a password of 6+ characters, nothing is stored or sent, and restaurants, numbers and reports are sample data. Helpline numbers in square brackets still need to be filled from official directories and the others verified before launch.

## Live demo

Published with GitHub Pages from the `docs/` folder: https://het2026.github.io/Project-Hygieo/

## Files

- `project/Main.dc.html` - the whole site (single design-canvas page)
- `project/canvas.json` - canvas index
- `docs/index.html` and `docs/support.js` - the standalone web version (same page plus the design-component runtime)

## New: 3D and interactive home page

- 3D tilt hero scene, scroll-reveal animations and counters (respects reduced-motion)
- Illustrated cards (drawn as SVG, not photos)
- Interactive demos: kitchen score and temperature danger zone
- Nine food-safety articles with search and categories (general guidance, not legal or medical advice)
