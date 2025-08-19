# Rhino Innovators – Showcase (HTML)

A lightweight single-page presentation to showcase modern workflows around Rhino, Grasshopper, VisualARQ and OpenBIM, focusing on architecture, timber, robotics and fabrication.

- Live page: open `rhino_modern_showcase_html.html` directly in a browser (no build required).
- All images are stored locally in `assets/images` for offline demos.

## Highlights
- Sticky header, responsive grid cards, subtle gradients (modern, dark UI).
- Use-cases: DFAB House, MX3D Bridge, Morpheus Hotel, openBIM Schweiz, robotic timber joints, parametric cabinetry.
- Collaboration/Schnittstellen: Rhino.Inside, VisualARQ (IFC), Speckle, RoboDK, KUKA|prc, OpenNest.
- Printing: includes a simple print-to-PDF button.

## Project Structure
See `PROJECT_STRUCTURE.md` for the current file layout and assets list.

## How to Run
- Double-click `rhino_modern_showcase_html.html` or drag it into your browser.
- Works fully offline.

## Content Sources
- cadwork Schreinerei: https://cadwork.swiss/loesungen/schreinerei/
- KUKA Case Study Holzpavillon: https://www.kuka.com/de-ch/branchen/loesungsdatenbank/2019/07/icd-holzpavillon-buga
- openBIM Schweiz Verband: https://openbim.ch/
- Grasshopper Scripts & Tutorials (Copete David): https://www.copetedavid.com/

## What’s implemented
- Modern HTML/CSS layout with responsive grid
- Local image assets for offline use
- Project cards with tags, text and external links
- Collaboration section with actionable CTAs
- Basic performance tweaks: lazy-loading on images

## To‑Do / Next Implementation Steps
- Split inline CSS into `assets/styles.css` for maintainability
- Add favicons/OpenGraph meta for sharing
- Add `srcset` responsive images (WebP/JPEG) with multiple sizes
- Optional theming: light/dark toggle and reduced-motion preferences
- Add a minimal JS to animate scroll-to anchors and track outbound link clicks
- Accessibility: improve focus outlines and color contrast checks
- Create a small deploy script (zip export) and an optional GitHub Pages index
- Curate/optimize image sizes, compress heavy JPGs (e.g. morpheus_photo.jpg)
- Replace placeholder SVGs where better photos exist
- Remove unused ICD/ITKE image assets if not needed

## Maintainers’ Notes
- Keep `PROJECT_STRUCTURE.md` up-to-date when adding/removing assets
- Record planning and tactical notes in `AI_Agent_nextsteps.md`

## License
- Content and brand assets may be subject to third-party rights. Ensure you own or have permission for any non-CC images before publishing.
