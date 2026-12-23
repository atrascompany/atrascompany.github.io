# ATRAS Website — Changelog

## v1.1.6 (2026-12-23)
**Tighter Hero Scroll Distance (`0.7×`)** (`https://atrascompany.github.io/`):
- Scaled actual hero scroll travel (`trackHeight - 100vh`) to `0.7×`: desktop `370vh → 290vh` (`270vh → 190vh` scroll), mobile `270vh → 220vh` (`170vh → 120vh` scroll), keeping the 2-revolution rotation and `ATRAS` wordmark timing intact.

## v1.1.5 (2026-12-22)
**Factory Address & Prominent Partner Marquee** (`https://atrascompany.github.io/`):
- Updated factory address across JSON-LD, `/contact`, `/about`, and footer (FA & EN) to **اصفهان، شهرک صنعتی نائین** (`Naein Industrial Town, Isfahan, Iran`).
- Enlarged and elevated partner marquee chips with full-contrast `#F1F5F9` bold typography (`1.06rem` desktop / `0.98rem` mobile), larger crimson icon badges, dark bordered cards, and a subtler eyebrow label (`0.74rem` / `0.70rem`) so partner names stand out clearly on both mobile and desktop.

## v1.1.4 (2026-12-22)
**Hero Timing Polish & Dark Custom Scrollbar** (`https://atrascompany.github.io/`):
- Tuned hero scroll track to 80% of v1.1.3 travel (`370vh` desktop / `270vh` mobile) for a crisp, well-paced 2-revolution spin.
- Kept the `ATRAS` wordmark in front of the spinning shaft `1.75×` longer (`p > 0.32` instead of `0.18`) before ducking behind the gear.
- Added `color-scheme: dark` and a sleek slim dark scrollbar (`7px`, `#2A3442` on `#0C0F13`) to replace the default light Windows scrollbar.

## v1.1.3 (2026-12-22)
**Enhanced Scroll-Driven Hero Rotation** (`https://atrascompany.github.io/`):
- Extended hero scroll track to `440vh` on desktop and `310vh` on mobile (up from `270vh` / `165vh`) so quick mouse scrolls or thumb swipes showcase the full rotation smoothly.
- Increased gear shaft rotation from `1.0` to `2.0` full revolutions (`HERO_LOOPS = 2.0`), tuned swarf rotation to `60deg`, and kept the shaft cleanly framed vertically throughout the track.
- Increased scroll-follow responsiveness (`0.20` desktop / `0.36` mobile instead of `0.095`) and accelerated background idle preloading (`8` frames/batch) with zero extra download weight.
- Added a subtle GPU-composited crimson scroll-progress hairline (`#heroProgressBar`, `scaleX`) at the bottom of the sticky hero stage.

## v1.1.2 (2026-12-22)
**Official GitHub Pages Release** (`https://atrascompany.github.io/`) — mobile route-transition stability fix and migration to the dedicated **ATRAS** GitHub account.

### Fixed & Changed
- **Eliminated Mobile RFQ Blank-Screen / Hang:** Replaced `window.location.hash` mutation with `history.pushState` (+ duplicate `hashchange` guard), replaced smooth-scroll-on-route-change with synchronous `forceScrollTop()`, and changed `html { scroll-behavior: auto; }`.
- **RTL Honeypot Layout Fix:** Switched `.hp-field` from `left: -9999px` to `clip-path: inset(50%)` inside `position: relative` `.rfq-form`.
- **Mobile GPU Optimization:** Disabled heavy `backdrop-filter`, `perspective`, `preserve-3d`, permanent `will-change`, and `.noise-overlay` on `<= 768px`, paused animations when `#view-home` is hidden, and stopped background hero-frame preloading on non-`/` routes.
- **Hidden Floating CTA Over Initial Hero:** Kept `.floating-cta` hidden on `/` while `scrollY < 260` so the mobile scroll cue remains unobstructed.
- **Cache-Busting & URL Migration:** Added `?v=1.1.2` to `styles.css` and `app.js`, and updated canonical, Open Graph, Twitter Card, `og-cover.jpg`, JSON-LD `Organization` schema, `robots.txt`, and `sitemap.xml` to `https://atrascompany.github.io/`.

## v1.1.1 (2026-12-22)
**Initial GitHub Pages Edition** — fast, VPN-free static hosting with zero backend internals exposed publicly.

### Changed & Added
- Migrated canonical URL, Open Graph, Twitter Card, `og-cover.jpg`, JSON-LD `Organization` schema, `robots.txt`, and `sitemap.xml` to GitHub Pages.
- Added `.nojekyll`, `README.md`, `strict-origin-when-cross-origin` referrer meta, and a tight Content Security Policy (CSP) meta tag.
- Upgraded `/contact` RFQ form for clean static hosting (zero failing API calls): generates a cryptographic tracking code (`ATR-2026-XXXXXX`), displays honest bilingual confirmation, adds a **Copy Full Summary** button, pre-filled `mailto:` button, and direct phone call (`09132233870`).
- Excluded server-only files (`_worker.js`, `schema.sql`, `_routes.json`, `_headers`) from the public repository.

## v1.1.0 (2026-12-22)
Production release deployed to **Cloudflare Pages** with a serverless **Cloudflare D1** RFQ backend.

### Performance & Bug Fixes
- **On-Demand `requestAnimationFrame`:** Hero animation loop now pauses completely when settled, scrolled past the hero, or on secondary routes (0% idle CPU).
- **Zero Scroll Layout Reflow:** Removed `letterSpacing` mutation inside the scroll animation loop.
- **Progressive 48-Frame Preloading:** Eager frame `0` → 12 keyframes → remaining 36 frames on `window.load` / `requestIdleCallback`.
- **Self-Hosted Fonts (`assets/fonts/`):** Bundled `Vazirmatn`, `Inter`, and `Space Grotesk` variable WOFF2 subsets locally with `font-display: swap` (zero Google Fonts blocking).
- **Edge-Cleaned Hero Frames:** Applied alpha defringing to all 48 spinning gear frames (`f_00.webp`..`f_47.webp`) to eliminate white matte halos on dark backgrounds.
- **Fixed LTR Toast Centering:** Toast now centers accurately in both Persian (RTL) and English (LTR).
- **Fixed Mobile Part Card Padding:** Applied compact padding cleanly to `.part-caption` instead of `.part-meta`, and consolidated fragmented `@media (max-width: 768px)` rules without `!important` conflicts.
- **Removed Dead Code:** Deleted unused `assets/hero_gear.webp` and wired `#profileModal` to real buttons on `/about` and the footer.

### Features & Backend
- **Serverless RFQ Backend (`_worker.js` + Cloudflare D1):** `GET /api/health`, `POST /api/rfq` (honeypot, SHA-256 IP rate limiting, `ATR-2026-XXXXXX` tracking code), and constant-time authenticated `GET/PATCH /api/rfq`.
- **Real `/contact`, `/capabilities`, and `/about` Pages:** Complete bilingual content (adhering strictly to brand truthfulness rules — no fake certifications or invented tolerances).
- **Enhanced Catalog & Lightbox:** Technical part-code badges on cards, interactive Lightbox modal with keyboard navigation and prefilled RFQ action, live search in `/portfolio`, and featured horizontal card layout for single-item categories (PTFE).
- **Hero CTAs & Animated Scroll Cue:** Clear primary actions and subtle scroll indicator at the bottom of the Hero stage.
- **SEO & Brand Assets:** Generated `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `og-cover.jpg` (1200×630), `capabilities-hero.webp`, `about-qa.webp`, Open Graph/Twitter tags, fixed JSON-LD schema, `robots.txt`, and `sitemap.xml`.

## v1.0.0 (2026-12-22)
First bilingual static release (FA/EN, 4 categories, 24 real machined parts, 48-frame Hero).
