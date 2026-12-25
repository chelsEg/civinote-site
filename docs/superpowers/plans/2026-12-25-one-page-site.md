# One-page Civinote site: implementation plan

**Goal:** a one-page description of the Civinote app, plus the privacy page in the same style.

**Architecture:** two static HTML pages share one `style.css`. Fonts and the screenshot live in `assets/`. No build step, no JavaScript.

**Spec:** `docs/superpowers/specs/2026-12-25-one-page-site-design.md`

**Execution:** inline, in one session. The owner approved the spec and asked to go straight to the pages.

## Global constraints

- `/privacy/` keeps its address and its text word for word, date included.
- No request to any other host. Relative paths only (the site lives under `/civinote-site/`).
- Colours, radii and fonts from `civinote/docs/design/DESIGN.md`. Light theme only.
- French copy comes from `civinote/store/fr-FR/` and `civinote/lib/l10n/app_fr.arb`. New strings: only those listed in the spec.
- Until the public release the Google Play line is plain text, not a link.

## Review focus

- 320 px phone: no sideways scrolling, the headline fits.
- Text zoomed to 200 %: nothing is cut off.
- Keyboard: every link shows a visible focus, on dark and on light.
- Fonts fail to load: the page stays readable with system fonts.
- Privacy opened from the app: readable at once, with a way to the home page.

## Tasks

- [x] **1. Assets.** `assets/fonts/{bricolage-600,bricolage-700,inter-400,inter-500,inter-600}.woff2`, Latin subset, with both OFL files; `assets/accueil.webp`, cropped to y 60–2060 of the raw screen, 720 px wide; `assets/icon.svg`, variant A. Check: French letters, `’ « » U+00A0 U+202F` are in every font that has them in the source.
- [x] **2. Home page.** `style.css`, `index.html`, `_config.yml` (`exclude: docs, README.md, LICENSE`). Check: sections in the order of the spec, one `h1`, numbers 190 / 209 / 258 and 40 / 45 / 32.
- [x] **3. Privacy page.** Replace the inline `<style>` with the shared one, add the header, wrap the text in `<main class="prose">`. Check: the text inside `<main>` equals the old `<body>` text.
- [x] **4. Browser check.** Both pages at 320, 390, 768 and 1280 px: screenshots, no horizontal overflow, no console errors, no third-party requests, every link resolves; Lighthouse accessibility.
