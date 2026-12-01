# FORENSIC SPEC — Epione: The Signature Series → Signature Smile Dental

Reference: Epione — The Signature Series (doctor-led cosmetic dermatology, Dr. Simon Ourian, Epione Beverly Hills)
Imaginary rebuild: **Signature Smile Dental, Hyderabad, India** (doctor-led dental clinic, 8-step smile-care routine, consultation booking)
Spec written: 2026-11-30. All brand facts for Signature Smile are invented and flagged as such; no real prices, addresses, phone numbers, or real doctor/staff names are used anywhere.

## 1. Reference identification

- Awwwards nominee page: **NOT FOUND.** Searched `Epione Signature Series Awwwards`, `site:awwwards.com Epione`,
  `"epioneskincare.com" Awwwards nominee` — no Awwwards result indexed. `https://www.awwwards.com/sites/epione`
  returns 404. The Awwwards directory search `https://www.awwwards.com/websites/?search=epione` (curl, 200)
  returned a generic directory page with no Epione entry on page 1. **The nominee-page URL is unverified.**
- Live site URL: **VERIFIED — https://epioneskincare.com**
  - Confirmed by fresh text crawl 2026-11-30 13:41 UTC (browser.open): title
    "Epione Skin Care | Clinical Skincare by Dr. Simon Ourian", hero "Clinical *skincare* by Dr. Simon Ourian",
    "The Signature Series · Beverly Hills".
  - Direct curl GET returns **HTTP 403 Cloudflare managed challenge** ("Verifying your connection…",
    `Cf-Mitigated: challenge`, 2026-11-30). Raw HTML/CSS/JS could NOT be fetched by curl.
  - Headless Chromium (Playwright, Chromium 131) in this VM cannot egress at all:
    `ERR_TUNNEL_CONNECTION_FAILED` even for example.com, with or without the VM egress proxy
    (`ERR_NO_SUPPORTED_PROXIES` with `--proxy-server`). So no rendered-DOM forensics were possible.
- Wayback snapshot (closest, 2026-08-07, `web.archive.org/web/20260807221204/https://epioneskincare.com/`)
  is the **OLD site** (pre-redesign): Shopify Dawn theme, plain e-commerce homepage. It does NOT match the
  current redesigned homepage seen in the 2026-11-30 crawl. Old-site facts are recorded separately below
  and were NOT used as the rebuild's visual basis.

## 2. Current live site — verified structure & copy (from the 2026-11-30 fresh crawl)

Sections in order, with the copy as crawled (paraphrased only where noted):

1. **Announcement bar** — "Vegan, cruelty-free and fragrance-free. Free US shipping over $50."
2. **Header / nav** — Home, Shop (Serums / Tools and Devices / Home and Apparel), Our Story, About Dr. Simon Ourian M.D., Search, Log in, Cart.
3. **Hero** — Eyebrow: "Clinical *skincare*" / "by Dr. Simon Ourian". Kicker: "The Signature Series · Beverly Hills".
   Sub: vegan / cruelty-free / fragrance-free, free US shipping over $50.
4. **"What's inside *comes first*"** — three ingredient pillars:
   Brightening — "Tranexamic and kojic acid"; Firming — "Peptides, retinoid ester";
   Hydration — "Hyaluronic acid, vitamin C". Lead: "Tranexamic acid, peptides, vitamin C".
5. **"Vegan. *Cruelty-free.* — All eight formulas"** — "No animal-derived ingredients and no animal
   testing, in any of the eight formulas. Each one is formulated by Dr. Simon Ourian at Epione Beverly Hills."
6. **Quote** — "It really turned my *skin around.*" — Lisa Vanderpump, on Restoration Serum.
   "Lisa Vanderpump partnered with Dr. Ourian on the Signature Series. Restoration is the serum she calls
   a favorite, used with Hydration and Flawless."
7. **Numbered-step intro** — "1 / Cleanser / Step 1 · Morning and evening".
8. **"Eight *formulas* — The series"** — "Seven serums and a tinted SPF. Vegan, cruelty-free and
   fragrance-free, numbered so you never have to guess the order."
9. **Routine split** — "Morning: 6 steps, cleanser to SPF" / "Evening: 5 steps, cleanser to Flawless".
10. **"All eight. *One gift box.* — The Signature Series Set"**.
11. **"Shop the Signature Series"** — "Each formula has one job and one place in the order. Start with the
    step your skin needs most, or take both routines home."
12. **"Every ingredient, in the order on the bottle"** — "Each formula is listed the way its label prints
    it, first to last. Tap any ingredient to see what it is and why it is there." / "Bars show label order,
    not amounts." / "Full ingredient list".
13. **"One pump, twice a day."** — "From the Epione photo shoot: the same bottles, on real skin."
14. **"The textures"** — "A silky emulsion, a bright serum, a sheer tint and an overnight cream, each made
    to layer cleanly under the next."
15. **Doctor** — "Formulated by the doctor behind Epione Beverly Hills." / "The doctor" /
    "Dr. Simon Ourian is the cosmetic dermatology doctor behind Epione Beverly Hills and the innovator of
    Coolaser and Neustem technologies. The Signature Series puts his approach to skin into a routine you
    can follow at home." Image: Dr. Simon Ourian at Epione Beverly Hills.
16. **FAQ — "Before you order"** (4 Q&As):
    - Who developed Epione Skin Care? → Dr. Simon Ourian, Epione Beverly Hills.
    - In what order do I apply the serums? → Morning: Cleanser, Pore Minimizing, Correction, Hydration,
      Eye Rejuvenation, then Skin Tint Moisturizer SPF 30+. Evening: Cleanser, Pore Minimizing, Restoration,
      Eye Rejuvenation, then Flawless.
    - What are the formulas free of? → vegan, cruelty-free, fragrance-free, GMO-free, sulfate-free.
    - Shipping → free US over $50, $4.99 below. Advice → "book a consultation with Epione Beverly Hills"
      (links to epionebh.com).
17. **Final CTA** — "The whole routine, in one gift box." / "All eight formulas, numbered for morning and
    evening. $789.95, which is $230.05 less than buying them one by one."
18. **Footer** — Shop / Our Story / About Dr. Ourian / Contact Us / Right of Withdrawal / newsletter
    "SIGN UP FOR EXCLUSIVE OFFERS!" / payment methods / "© 2026, Epione Skincare / Powered by Shopify".

The eight formulas (verified names, in routine order): 1 Cleanser Serum, 2 Pore Minimizing Serum,
3 Correction Serum, 4 Hydration Serum, 5 Eye Rejuvenation Serum, 6 Restoration Serum, 7 Flawless Serum,
8 Skin Tint Moisturizer / SPF 30+ Broad Spectrum Sunscreen.
Morning routine (6): Cleanser → Pore Minimizing → Correction → Hydration → Eye Rejuvenation → SPF Tint.
Evening routine (5): Cleanser → Pore Minimizing → Restoration → Eye Rejuvenation → Flawless.
Images seen on the live page: product bottle shot
(`epioneskincare.com/cdn/shop/products/Epione11.jpg`) and a photo of Dr. Simon Ourian
(`cdn/shop/files/IMG_3747_RET.jpg`). **Neither is used in the rebuild.**

## 3. Old site (Wayback, Aug 2026) — recorded, not the redesign

- Platform: Shopify, theme **Dawn 6.0.2** (theme id 130609021115), `base.css` + Dawn component CSS.
- Font: **Cabin** (400/700, normal + italic), served from `fonts.shopifycdn.com`.
- Meta description: "Do you want better, younger looking skin? Epione Skin Care products can help you
  achieve it. You will see amazing results in just a few weeks."
- Homepage then: hero "EPIONE Skin Care — Your journey to luminously flawless skin." + "ORDER THE COLLECTION",
  product grids (bundles, serums, VIBRÄTA device, home/apparel), all products shown "Sold out".
  Prices then (reference only, NOT reused): bundles $189.99 / $334.00, serums $40–$195, VIBRÄTA $89.99.
- Scripts: Shopify Dawn `global.js`, `product-form.js`, `quick-add.js`, `cart-notification.js`, Userway widget.
  No Lenis, no GSAP, no custom canvas in the old build.

## 4. UNVERIFIED — could not be extracted (recorded honestly)

- **Awwwards nominee page URL** (see §1). The nomination itself is taken from the task brief, not verified.
- **Current redesign's exact fonts, colour hex values, type scale, spacing tokens, CSS, JS bundle,
  scroll engine (Lenis / GSAP / custom canvas), pin/runway/hold behaviour, and routes.** All blocked by
  the Cloudflare challenge (curl 403) + no egressing headless browser in this VM.
- Therefore the rebuild keeps the **verified structure, copy-shape, and numbered-8 logic exactly**, and
  uses a faithful editorial interpretation for tokens: warm ivory ground, near-black ink, one deep
  clinical accent, large serif display with italic accent words, small-caps eyebrows, generous whitespace,
  numbered editorial lists. Tokens are the rebuild's own, not claimed as Epione's.
- No screenshot of the live redesign was obtainable in this VM.

## 5. Mapping to Signature Smile Dental (invented brand facts — flagged)

- Brand: **Signature Smile Dental** — doctor-led dental clinic, Hyderabad, India. (Invented.)
- Doctor: **Dr. Ananya Rao, MDS** — fictional founder / lead dentist. (Invented; no real person.)
- No real address, phone, prices, or staff names anywhere. Consultation booking is a front-end-only form
  (no backend, no data sent); the "Book" CTA scrolls to it.
- The 8 formulas → **The 8 steps of the Signature Smile Series** (same numbering, same morning/evening split):
  1. Cleanse — Exam & polish · 2. Refine — Gum-line detailing · 3. Correct — Cavity & sensitivity care ·
  4. Hydrate — Enamel remineralisation · 5. Restore — Root & enamel repair · 6. Renew — Whitening ·
  7. Perfect — Veneers & shaping · 8. Shield — Fluoride shield & night guard.
  Morning routine (6 steps, "start the day"): 1 → 2 → 3 → 4 → 6 → 8.
  Evening routine (5 steps, "end the day"): 1 → 2 → 5 → 6 → 7.
- "What's inside comes first" → "What's underneath comes first": Enamel (fluoride, hydroxyapatite),
  Gums (chlorhexidine-free care, vitamin C), Alignment (clear aligners, gentle pressure).
- "Vegan. Cruelty-free." → "Gentle. Honest. — All eight steps." (painless-first, transparent, no hidden steps).
- Quote: invented patient, first name only — "It really turned my *smile around.*" (illustrative).
- "Shop the Signature Series" → "Book the Signature Series" (step cards, no prices).
- "Every ingredient, in the order on the bottle" → "Every step, in the order we do it" — tap a step to see
  what it is and why it is there; "Bars show sequence, not minutes."
- "One pump, twice a day" → "One visit, twice a year." (photo story from the clinic).
- "The textures" → "The finishes": a matte ceramic, a gloss enamel, a sheer tint, an overnight guard.
- Gift box CTA → "All eight steps. One plan." (no price; consultation booking).
- FAQ "Before you order" → "Before you book" (same 4-question shape, dental answers).
- Imagery: 4 photorealistic images generated for this build and stored in `assets/` — hero smile,
  doctor portrait (fictional person), clinic interior, treatment detail. No reference-site photos used.

## 6. Rebuild stack (own code)

- Static single page: `index.html` (entry). CSS + JS inline; vendor libs local in `vendor/`:
  Lenis 1.1.14 (`lenis.min.js`), GSAP 3.12.5 (`gsap.min.js` + `ScrollTrigger.min.js`) — downloaded via
  curl from jsdelivr, `node --check` passed. No CDN dependency for the page to load.
- Fonts vendored locally: Fraunces (variable 300–600, normal + italic, latin) for display,
  Inter (400/500/600, latin) for UI/body — woff2 in `assets/fonts/`, `@font-face` in `vendor/fonts.css`.
- Motion: Lenis smooth scroll + GSAP ScrollTrigger — hero line reveals, pinned horizontal 8-step runway
  (desktop), image parallax, section reveals, marquee. `prefers-reduced-motion` disables animation and
  leaves all content visible. Loader exits on a fixed 2.8 s CSS fallback even if all scripts fail; content
  is visible without JS (reveal states are applied by JS only, never in base CSS).
- Images: `assets/hero-smile.jpg` (1280×1920), `assets/doctor-portrait.jpg` (1280×1920),
  `assets/clinic-interior.jpg` (1920×1280), `assets/treatment-detail.jpg` (1920×1280) — all valid JPEGs.

## 7. Routes

Single-page site. In-page anchors only: `#series` (the 8 steps), `#routines`, `#steps` (explorer),
`#clinic` (photo story), `#doctor`, `#faq`, `#book` (consultation form). No other pages.

## 8. Fix log — 2026-12-01 (motion/static verdict)

Dinesh's verdict on the live site: static — no images/video/content, no animation, scrolling,
motion, Lenis, GSAP, smooth transitions. Diagnosis (headless Chromium, local serve; the
`/opt/meta-chromium` binary would not start in this VM — "Hatch WebGL domain policy is required
for browser startup" — so probes used the Playwright Chromium 1148 build; the live URL itself
returns 200 via curl, but the fix was verified against the local served copy, not the live URL):

- Libraries were NOT the problem: Lenis 1.1.14 + GSAP 3.12.5 + ScrollTrigger load (200), init
  cleanly (36 ScrollTriggers, pin spacer present, wheel smoothing active, marquee running,
  zero console errors). The failure was UX-visible, not a load failure.
- Root cause 1 — hero entrance played behind the loader: hero `gsap.from` ran at parse
  (delay 0.15 s, done ~1.5 s) while the loader stayed opaque until the 1.6 s JS kill, so the
  first viewport arrived already static. Fix: loader now fades (`.leaving`, 0.6 s) at 1.0 s
  and the hero intro (`playHero`) runs only via `onLoaderDone` — verified: hero line at
  translateY 19 px / sub opacity 0.17 while the loader fades, completing after it leaves.
- Root cause 2 — phone runway was unreachable: `overflow-x:auto` sat on `.runway-track`
  itself, but the track is `width:max-content`, so its scrollWidth == clientWidth and
  scrollLeft stayed 0 (verified: 2552 == 2552); the parent `.runway-pin` clipped the rest,
  so steps 2–8 were cut off on a 390 px phone. Fix: the pin is now the horizontal scroller
  on ≤900 px (track `overflow:visible`), with scroll-snap, a "Swipe →" label, and the head /
  progress / counter `position:sticky; left:0` so they don't scroll away with the cards.
  Verified by real CDP touch drag: pin scrollLeft 0 → 336, programmatic 20 → 652, max 2162.
- Root cause 3 — phone scroll was native: Lenis was built with `smoothWheel` only, no
  `smoothTouch`. Fix: `smoothTouch:true, touchMultiplier:1.15`. Verified: touch drag moves
  scrollY 800 → 985 during the drag and eases to 1025 after release.
- Root cause 4 — thin media: 4 images, no video, text-only step cards. Fix: 8 verified
  Unsplash photos added (all visually checked: dental scans, consult/X-ray, teal + orange
  clinic chairs, 3 smile portraits, 1 portrait; 2 candidates rejected — cameras, Spanish
  hospital signage), 1 photo per step card, story grid 2 → 4 figures; plus a real looping
  film `assets/clinic-film.mp4` (H.264, 854×480, 8.52 s, Ken Burns pan + crossfades, built
  with ffmpeg from local images) with a `clinic-film.webm` (VP8) first source — the MP4
  alone reports MEDIA_ERR_SRC_NOT_SUPPORTED in open-source Chromium (no H.264 codec); the
  WebM plays there (verified: readyState 4, currentTime advancing 2.12 → 3.01 → 4.33),
  and the MP4 remains for real Chrome/Safari. Film plays only when ≥25% visible
  (IntersectionObserver), paused under `prefers-reduced-motion`.
- Also added: page scroll-progress bar (teal, top, scaleX by ScrollTrigger, native fallback),
  runway live counter (01/08 → 08/08) + progress bar driven by the pin scrub, hero Ken Burns
  settle + scroll parallax, story/doctor image scale+parallax scrub, hover lifts on pillars /
  cards / finishes, `ScrollTrigger.refresh()` on load + lazy-image load, inline SVG favicon
  (kills the favicon 404).
- Final probe (local serve, Playwright Chromium): desktop 1440 — 44 ScrollTriggers, pin
  scrub track −2260 px, counter 08/08, progress scaleX(1), 14/14 images loaded, 36/36 reveals,
  tabs/explorer/FAQ/booking all work, zero console/network errors. Phone 390 — runway
  swipeable, touch scroll eases, no sideways page scroll, 36/36 reveals, zero errors.
  The 3 thumbs unread in one phone run (cards 06–08) were lazy images never swiped to in
  that run; after swiping to the end all 8 thumbs load. NOT pushed — no repo created, no
  push; live site still serves the old build until Dinesh orders a deploy. No brand, price,
  doctor-name, address, or phone changes.

## 9. Fix log — 2026-12-01, round 2 (visibility gate)

Live-browser check 2026-12-01: round-1 fixes NOT visible live. Re-probe with a VISIBILITY
gate (local serve, Playwright Chromium 1148; `currentTime` advancing alone does NOT count
as proof — screenshots 4 s apart must differ, computed opacity must be 1, heading readable
at scroll 0). Live HTML (curl) was byte-identical to local `index.html` before the fix.

- NOT a defect — video: `#clinicFilm` computed opacity 1, visibility visible, nothing
  covering its centre (elementFromPoint returns the VIDEO itself), plays when in view
  (currentTime 0.62 → 7.5 desktop, 0.79 → 5.49 phone over 4 s), film-region pixel diff
  70.6% desktop / 15.0% phone. Poster is replaced by the playing frame; no covering
  img/poster/overlay. Untouched.
- NOT a defect — hero readability: at scroll 0 after 3 s, h1 opacity 1, both `.line-inner`
  transforms identity, sub/fig opacity 1, loader `display:none`, on desktop AND phone,
  and still opacity 1 after scrolling away and back to top (no re-blur). Untouched.
- NOT a defect — Lenis glide: single wheel input, scrollY keeps moving after input ends
  (desktop 60 ms samples: 296 → 510 → 599 → 600; phone 150 ms samples: 311 → 525 → 585 →
  595 → 599 → 600). `window.__lenis` present. Untouched.
- DEFECT (the round-2 find) — zero at-rest motion in the first viewport: screenshots at
  3 s vs 7 s at scroll 0, no scrolling, were PIXEL-IDENTICAL on both viewports
  (meanAbsDiff 0.0, 0 pixels changed of 144,000 desktop / 36,660 phone). The hero Ken
  Burns was a one-shot settle (scale 1.1 → 1, done ~2.9 s) and then stopped; the marquee
  IS animating (translateX −228 → −583 desktop in 4 s) but sits below the fold
  (top 1127 px desktop / 1474 px phone), so at rest the user sees a static page.
  Fix (`index.html`, `playHero`): when the settle `fromTo` completes, start an infinite
  slow breathe on the hero photo — `gsap.to(".hero-fig img", {scale: 1.07, duration: 7,
  ease: "sine.inOut", yoyo: true, repeat: -1})`. Scale only; the scroll scrub owns
  yPercent on the same element, so the two tweens never fight. Skipped under
  `prefers-reduced-motion` (whole motion block is guarded).
- Re-probe after fix (same script, same gate): rest pixel diff 3 s vs 7 s — desktop
  meanAbsDiff 4.59, 3.85% pixels changed (5,543 sampled); phone meanAbsDiff 11.51,
  6.88% changed (2,522 sampled). Hero-img scale sampled live: 1.0096 → 1.0414 → 1.0659
  at ~3.5 / 5.5 / 7.5 s; h1 opacity 1 throughout. Film unchanged (70.8% desktop /
  16.5% phone). Zero console/page errors both viewports. NOT pushed — files edited in
  place only; live verification still pending (VM Chromium cannot egress, so the live
  URL was not re-probed in a browser — do NOT claim a live pass).
