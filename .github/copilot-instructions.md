# Rawi Studio site

## Architecture

- This is a static GitHub Pages site served from the repository root. `index.html` contains the page markup and its inline CSS; there is no JavaScript, framework, package manifest, or build step.
- `assets/` contains the local brand SVGs, WOFF2 fonts, and WebP portfolio images. Portfolio images use paired `*-480.webp` and `*-800.webp` variants.

## Editing

- Keep changes lightweight and dependency-free. Make page and style changes in `index.html`; add or replace media under `assets/` and reference it with repository-relative paths.
- Preserve the existing visual system, responsive layout, semantic HTML, accessible image alt text, and reduced-motion behavior. For portfolio images, keep `srcset`, dimensions, lazy loading, and async decoding consistent with neighboring entries.
- Do not alter unrelated portfolio copy, pricing, contact details, or brand assets.

## Verification

- There is no project build or test command. For page or asset changes, inspect the diff, check that every referenced local asset exists, and open the page at mobile and desktop widths when browser preview is available.
- For documentation-only changes, review the rendered Markdown and run `git diff --check`.
