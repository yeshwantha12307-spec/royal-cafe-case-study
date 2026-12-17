# Prompt Engineering Log — Building Royal Cafe

This log summarizes the structured prompts and iterative engineering milestones used to take **Royal Cafe • ராயல் கஃபே** from static HTML to a production Vercel web application.

---

## Prompt 1 — Architecture Migration & Core Brand Rules
- **Goal**: Migrate monolithic `index.html` into Next.js App Router + React + TypeScript + Tailwind CSS v4 + Framer Motion + Lucide Icons.
- **Constraints Applied**:
  - Move `img/` to `public/img/`.
  - Modularize `DiagonalBackground.tsx`, `Navbar.tsx`, `HeroSection.tsx`, `MenuAndCart.tsx`, `HeritageAndLocation.tsx`, `Footer.tsx`, and `menuData.ts`.
  - Unify menu into one responsive grid, replace all icon placeholders with food photos, and enforce **zero occurrences of `"vibe"` / `"வைப்"`** across `src/`.

## Prompt 2 — Metallic Copper-Gold Thali Menu & Scroll-Driven Torn Paper
- **Goal**: Elevate the visual craft of the background seam and menu cards.
- **Constraints Applied**:
  - Bind `scrollYProgress` directly (`1:1`, no spring lag) to a 3-layer SVG metallic gold-leaf seam (`#F7E3A1` → `#D4A359` → `#9A6B26` → `#FFF2C2`).
  - Frame circular dish thumbnails inside layered hammered copper-gold rims (`conic-gradient`) with transparent inter-plate spacing so the background remains clearly visible.

## Prompt 3 — Real-Time IST Gopuram Surya Vaasal & Filter Kaapi Pour Media
- **Goal**: Connect the background and hero collage to Madurai's cultural rhythm.
- **Constraints Applied**:
  - Ground `/img/gopuram-vaasal.png` seamlessly below the viewport bottom edge (`bottom-[-36px] sm:bottom-[-48px]`, `translate-y-[9%]`, zero bottom gap) with an `Asia/Kolkata` IST solar arc and night *deepam* lamp glow inside the doorway.
  - Fetch/prepare a real Madurai filter coffee pour clip (`public/video/royal-cafe-loop.mp4`) and embed a clean continuous auto-play `<video>` without overlay badges.

## Prompt 4 — Editorial Scrapbook Hero, Pasted Meme Poster & Responsive Overhaul
- **Goal**: Eliminate wide empty desktop side margins (`max-w-[1640px]`), restore the tilted editorial collage, integrate the Madurai Road GRB Ghee meme, and add live craft polish.
- **Constraints Applied**:
  - Replace mismatched stock images (receipt / blueprint) in `HeritageAndLocation.tsx` with Madurai temple & evening imagery, and style `/img/madurai_road_meme.jpg` as a wall-pasted paper poster with masking tape + 3 continuously wobbling reaction/WhatsApp pills.
  - Add staggered Framer Motion shake/wobble micro-animations across hero scrapbook stickers and menu tags.
  - Switch contact & WhatsApp configuration in `CAFE_INFO` to `+91 86674 68455` (`https://wa.me/918667468455`) and anchor `Footer.tsx` cleanly at the bottom with temple arch line artwork.

## Prompt 5 — Animated Tea Master Intro & Frameless Serif Identity
- **Goal**: Build an authentic opening brand moment without adding an opaque splash screen.
- **Constraints Applied**:
  - Animate `/img/tea-master-mascot.png` in `IntroOverlay.tsx` directly over the existing `DiagonalBackground.tsx` with *kaapi aathura* pouring motion, steam wisps, and golden splashes (`w-72 sm:w-96 md:w-[28rem] lg:w-[32rem]`).
  - Dynamically measure `#royal-cafe-logo-badge` and glide the mascot directly into the frameless header spot alongside heritage serif `ROYAL CAFE • ராயல் கஃபே` gradient typography.

## Prompt 6 — Production Debugging & Vercel Deployment Parity
- **Goal**: Resolve live browser scroll/video bugs, align Git authorship, and deploy live cleanly to `https://royal-cafe-pi.vercel.app`.
- **Constraints Applied**:
  - Replace `overflow-x: hidden` on `html, body` with `overflow-x: clip` to restore laptop trackpad & mouse-wheel vertical scrolling.
  - Re-encode DASH fragmented `royal-cafe-loop.mp4` into progressive H.264 `yuv420p` `+faststart` MP4 with mount `.play()` enforcement.
  - Fix Vercel `404: NOT_FOUND` by setting Framework Preset to `Next.js` and pushing with matched GitHub author `yeshwantha12307-spec <yeshwanth.a12307@gmail.com>`.
