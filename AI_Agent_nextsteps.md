# AI Agent – Next Steps & Notes

Owner: Assistant

## Immediate Next Steps
- Extract inline CSS from `rhino_modern_showcase_html.html` into `assets/styles.css`; re-link from HTML.
- Add `<link rel="icon">` and OpenGraph/Twitter meta tags for better sharing and branding.
- Implement responsive images: generate smaller JPG/WebP versions, add `srcset` + `sizes` for key thumbnails.
- Reduce heavy images (optimize/compress `morpheus_photo.jpg`, `ICD_ITKE*` legacy if kept for archive).
- Add a small `assets/scripts.js` for smooth scroll on internal links and outbound click tracking.
- Accessibility pass: verify contrast, add focus states, review `alt` text specificity, and heading hierarchy.

## Content Enhancements
- Replace placeholder SVGs where available with real photographs (keep fallbacks for offline demo).
- Expand timber/cabinetry section with 1–2 additional case cards (local partners or own projects).
- Add a simple contact footer block (email/LinkedIn) for inquiries.

## Cleanup
- Remove unused legacy ICD/ITKE images if final content no longer requires them.
- Standardize image naming to lowercase with dashes; avoid spaces in filenames.

## Delivery / Deployment
- Add a `scripts/package.ps1` to zip `rhino_modern_showcase_html.html` + `assets/` for distribution.
- Optional GitHub Pages index (rename to `index.html`) or keep as standalone.

## Notes & Approach
- Keep edits incremental; after extracting CSS/JS, retest layout and print styles.
- When adding responsive images, prefer 480w/800w widths; test visually and in devtools.
- Maintain `README.md` and `PROJECT_STRUCTURE.md` after any asset or structure changes.
- Validate HTML (W3C) and do a quick Lighthouse pass for performance/accessibility.
