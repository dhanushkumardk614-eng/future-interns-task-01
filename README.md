# Oat & Ember × Noir & Co — Indian Coffee & Midnight Fudge House

**Future Interns — Prompt Engineering Task 1 (Combined Experience)**

This project unites two complementary luxury food-and-beverage experiences into one cohesive, single-file website (`coffee-spiral-scroll.html`) set in **Coimbatore, Tamil Nadu, India**:

- **Oat & Ember** — Specialty Indian coffee shop and small-batch roastery.
- **Noir & Co** — Artisan brownie, midnight fudge, and plated dessert counter.

---

## 1. Brand Concepts

### Oat & Ember (Coffee)
Celebrates Indian coffee-growing regions with warm, familiar flavor profiles:
- **Chikmagalur** — `Cocoa / Cardamom` · Medium-Dark · `₹420 / 250g`
- **Coorg** — `Jaggery / Pepper` · Medium · `₹390 / 250g`
- **Araku Valley** — `Caramel / Nut` · Medium · `₹460 / 250g`
- **Wayanad** — `Spice / Toffee` · Medium-Dark · `₹380 / 250g`
- **Nilgiri Hills** — `Citrus / Tea` · Light-Medium · `₹440 / 250g`
- **Yercaud** — `Honey / Cocoa` · Medium · `₹410 / 250g`

> *All prices, menu rates, and business contact details are clearly labeled placeholders — no specific farms, certifications, or verified sourcing claims are invented.*

### Noir & Co (Brownies & Desserts)
Adapted from `waffle-layer-scroll.html` (the Noir & Co Midnight Fudge reference in this repository) as a sticky, scroll-driven 4-beat showcase:
1. **Midnight Fudge Hero** — Cream canvas, giant `FUDGE.` watermark, `Baked Daily`, and `Build Yours` CTA.
2. **Vanilla Bean & Slow Churned** — Split wine-red panel (`#75272F`), letter-by-letter typing reveal, and interactive texture/style toggles.
3. **Warm Fudge Pour** — Cocoa background (`#3A1D11`) with frosted ingredient tags (`Dark Cocoa`, `Warm Pour`, `Sea Salt`, `Hot Fudge`, `Brown Butter`, `Slow Drip`) and SVG leader lines.
4. **Raspberries & White Chocolate** — Berry background (`#4D181F`) with leader lines, **`Build Yours`** interactive modal, and **`See Menu`** link.

Includes a graceful CSS fallback illustration if remote video/poster assets fail to load, and lazy-loads the video with `IntersectionObserver` to reduce initial page weight.

---

## 2. Combined Website Sections

1. **Welcome Hero (`#home`)** — Oat & Ember × Noir & Co splash intro, scroll-scrubbed espresso film, dual CTAs (`Explore Indian Coffee` / `Midnight Fudge`), and 3D spoke ribbons.
2. **3D Coffee Ring Carousel (`#process`)** — Preserved Three.js iris reveal and orbiting 3D Indian coffee bags & cups.
3. **Our Coffee Story (`#coffee-story`)** — Editorial introduction to Indian coffee hills and Coimbatore roasting craft.
4. **Indian Coffee Collection (`#coffee-collection`)** — 6 regional product cards dynamically rendered from `PRODUCTS`.
5. **Midnight Fudge (`#midnight-fudge`)** — Noir & Co sticky scroll-driven dessert showcase with interactive toggles and `Build Yours` modal.
6. **Our Ingredients (`#ingredients`)** — 8 key brownie and dessert ingredients.
7. **Coffee × Brownie Pairings (`#pairings`)** — 4 curated pairings between Indian coffees and Noir & Co desserts.
8. **Complete Menu (`#menu`)** — Filterable tabs (`All`, `Coffee`, `Brownies`, `Desserts`, `Combos`) with INR placeholder pricing.
9. **About Both Brands (`#about`)** — Dual-house spread explaining Oat & Ember and Noir & Co under one roof.
10. **Visit Us & Footer (`#visit`)** — Coimbatore, Tamil Nadu placeholder address, hours, phone, email, section links, and placeholder social links.

---

## 3. Design Approach & Accessibility

- **Unified palette:** Warm linen (`#F2ECE4`), cream (`#EFDFCD`), mocha (`#8B5E3C`), espresso cocoa (`#3A1D11`), wine red (`#75272F`), and berry (`#4D181F`).
- **Embedded typography (8 WOFF2 fonts):** `Fraunces`, `Manrope`, and `Anton` for Oat & Ember; `Libre Caslon Text` (normal & italic), `Playfair Display`, `Pinyon Script`, and `Inter` for Noir & Co.
- **Scoped CSS (`nc-` & `hx-` prefixes):** Prevents style collisions between both experiences.
- **Reduced motion:** Respects `prefers-reduced-motion: reduce` across smooth scroll, CSS transitions, splash intro, Three.js animations, and Noir & Co scroll scrubbing.
- **Responsive layout:** Adapts across desktop, tablet, and mobile viewports.

---

## 4. Project Files

- `coffee-spiral-scroll.html` — Combined **Oat & Ember × Noir & Co** website.
- `coffee-spiral-scroll.backup.html` — Original unmodified Oat & Ember backup.
- `coffee-spiral-scroll.v2-oat-backup.html` — Backup of the Oat & Ember Coimbatore adaptation before merging Noir & Co.
- `waffle-layer-scroll.html` — Noir & Co Midnight Fudge reference file (kept unmodified).
- `README.md` — Project documentation and preview instructions.

---

## 5. How to Preview the Website

Because the page uses ES modules (`<script type="module">`) and loads Three.js and media assets from CDNs, serve it over a local HTTP server with internet access:

- **Option 1 — VS Code Live Server:** Right-click `coffee-spiral-scroll.html` in VS Code and select **Open with Live Server**.
- **Option 2 — Node.js:** Run `npx serve .` in `d:\FUTURE_PE_01` and open the URL printed in your terminal.
- **Option 3 — Python:** Run `python -m http.server 8000` in `d:\FUTURE_PE_01` and visit `http://localhost:8000/coffee-spiral-scroll.html`.

> **Note:** Replace all clearly labeled placeholder contact details, social links, and INR prices with verified business information before publishing.
