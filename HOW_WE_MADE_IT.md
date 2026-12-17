# How We Made It — Royal Cafe Engineering Story

This document captures the complete engineering journey behind **Royal Cafe • ராயல் கஃபே** — from an initial monolithic HTML prototype to a polished, production-deployed Next.js 15 App Router web application on Vercel.

---

## Phase 1: From Monolithic `index.html` to Modular Next.js 15 App Router

The project started as a single-file static `index.html` with local photos in `img/`. To scale maintainability and animation craft while preserving zero-backend simplicity:

- Initialized a **Next.js 15 (`App Router`) + React 19 + TypeScript + Tailwind CSS v4 + Framer Motion + Lucide Icons** workspace.
- Moved all legacy photography into `public/img/` and configured `images: { unoptimized: true }` in `next.config.ts` so every static `/img/*.jpg` and `/img/*.png` loads reliably without runtime optimizer dependencies.
- Extracted all domain data into `src/data/menuData.ts`:
  - `CAFE_INFO` single source of truth (`+91 86674 68455`, `tel:+918667468455`, `waNumber: "918667468455"`, KK Nagar address, hours).
  - `MENU_ITEMS` (**40 curated dishes** across 5 categories with single-select variant options and Veg/Non-Veg diet flags).
  - Replaced placeholder SVG food/drink icons and mismatched legacy stock assets (like an old receipt image and architectural floorplan) with real food and Madurai temple photography (`/img/gopuram.jpg`, `/img/s_night.jpg`, `/img/madurai_road_meme.jpg`, etc.).

---

## Phase 2: Editorial Layout Craft & Zero-"Vibe" Madurai Localization

Across iterative UI passes, we refined the visual identity to authentically reflect Madurai (*Thoonga Nagaram*):

1. **Diagonal Gold-Leaf Torn-Paper Split & Real-Time IST Surya Vaasal (`DiagonalBackground.tsx`)**
   - Built a fixed `z-0 pointer-events-none` layered backdrop splitting Warm Sunlit Ivory (`#FAF7F2`) top-left and Deep Roasted Terracotta-Brown (`#4A251B`) bottom-right.
   - Bound Framer Motion `useScroll().scrollYProgress` directly (`1:1`, with no sluggish spring delay) to the SVG `pathLength` of a triple-stacked metallic gold-leaf seam (`#F7E3A1` → `#D4A359` → `#9A6B26` → `#FFF2C2`).
   - Grounded `/img/gopuram-vaasal.png` (`bottom-[-36px] sm:bottom-[-48px] translate-y-[9%]`) so the temple stone base never floats off the bottom edge on tall monitors, paired with an **IST (`Asia/Kolkata`) solar engine** projecting sunrise, midday Surya Vaasal alignment, sunset, and night *deepam* lamp glow through the central temple doorway.

2. **Frameless Tea Master Intro Choreography (`IntroOverlay.tsx` + `HomeExperience.tsx`)**
   - Coordinated page reveal cleanly with a 3-second kinetic intro:
     - **0.0s–1.6s**: Center entrance (`w-72 sm:w-96 md:w-[28rem] lg:w-[32rem]`) with swaying *kaapi aathura* motion, steam wisps, and golden splash drops.
     - **1.6s–2.7s**: Dynamically reads `getBoundingClientRect()` of `#royal-cafe-logo-badge` in the mounted sticky header and arcs cleanly into position.
     - **2.7s–3.1s**: Hands off seamlessly to the frameless mascot cutout beside `ROYAL CAFE • ராயல் கஃபே` typography and unmounts (`pointer-events-none` throughout, plus bottom-right `Skip Intro →` button).

3. **Transparent Copper-Gold Thali Menu & WhatsApp Cart (`MenuAndCart.tsx` + `CartContext.tsx`)**
   - Replaced heavy boxed cards with floating circular copper-gold thali plates over transparent columns (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`) so the temple gopuram backdrop shines through between dishes.
   - Added overlapping compact white label pills, smart-scroll-layering on the floating bottom-right cart button (`z-[5] opacity-40` while actively scrolling, `z-40 opacity-100` when idle), and a slide-over drawer generating itemized WhatsApp checkout messages with 5% GST.

4. **Pasted Paper Meme Poster & KK Nagar Hub (`HeritageAndLocation.tsx`)**
   - Rendered `/img/madurai_road_meme.jpg` unboxed like a wall-pasted poster (`-rotate-2`, translucent masking-tape top strip, 3 continuous-wiggle reaction/share pills) in the upper-right terracotta area beside **Our Roots. Madurai Spirit.**
   - Built a dark-espresso and gold neighborhood SVG map card with a pulsing location pin, drive times, parking strip, quick-call `+91 86674 68455`, and weekend unplugged jam equalizer card.

---

## Phase 3: Deep Debugging & Production Fixes

Three subtle real-world bugs surfaced during testing and deployment — here is how each was diagnosed and permanently resolved:

### Bug 1: Native Trackpad & Mouse Wheel Scroll Blocked
- **Symptom**: Dragging the scrollbar thumb moved the page, but two-finger laptop trackpad gestures and mouse wheels froze at the top.
- **Root Cause**: Applying `overflow-x-hidden` on **both** `<html>` and `<body>` alongside `overscroll-behavior-y: none` caused Chromium to implicitly treat `<body>` as a secondary scrollable box (`overflow-y: auto`), trapping wheel events without scrolling.
- **Fix**: Updated `src/app/globals.css` and `src/app/layout.tsx` to use modern `overflow-x: clip` (which clips horizontal overflow from tilted stickers **without** creating a scroll container) with `html { overflow-x: clip; overflow-y: auto; height: auto; }` and `body { overflow-x: clip; overflow-y: visible; height: auto; }`, plus `overflow-x-clip` on the root wrapper in `src/app/page.tsx`.

### Bug 2: Hero Filter Kaapi Video Showing Static Frame Instead of Playing
- **Symptom**: The bottom-right Hero video tile displayed a still image instead of continuously pouring filter kaapi.
- **Root Cause**: Inspection of `public/video/royal-cafe-loop.mp4` atoms (`ftyp`, `moov`, `sidx`, `moof`, `mdat`) revealed a YouTube DASH fragmented MP4 (`ftypdash`), which stalls/refuses seamless looping in `<video>` tags across several browsers, compounded by a `poster="..."` cover attribute and missing mount `play()` trigger.
- **Fix**: Re-encoded via `ffmpeg` (`-c:v libx264 -pix_fmt yuv420p -profile:v main -level 3.1 -crf 20 -movflags +faststart -an`) into a progressive non-fragmented MP4 (`2,755,028` bytes), removed `poster`, added `preload="auto"`, and wired a `useEffect` hook in `HeroSection.tsx` forcing `muted = true` + `.play().catch(() => {})`.

### Bug 3: Vercel Production `404: NOT_FOUND` & Team Permission Block
- **Symptom**: Initial deploy on `royal-cafe-pi.vercel.app` returned `404 NOT_FOUND`, and auto-builds rejected commits due to an unaligned local Git author email (`yeshwantha1237@gmail.com` vs primary GitHub account `yeshwanth.a12307@gmail.com`).
- **Root Cause**: Inspecting the Vercel project (`prj_8kbuiKMIg6u1d2RG0CSuWdIOpdED`) via CLI showed **Framework Preset** was still set to `Other` (`Output Directory: public`), serving `public/` (which has no `index.html`) rather than `.next/`.
- **Fix**: Aligned Git local author to `yeshwantha12307-spec <yeshwanth.a12307@gmail.com>`, updated Vercel project preset via `vercel project update royal-cafe --framework nextjs --auto-detect build-command --auto-detect output-directory --auto-detect install-command`, and ran a cache-free `vercel deploy --prod --force --yes` — verified live at `HTTP 200 OK` on [https://royal-cafe-pi.vercel.app](https://royal-cafe-pi.vercel.app).
