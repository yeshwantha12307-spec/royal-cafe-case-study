# Royal Cafe • ராயல் கஃபே — Engineering Case Study

> **From Temple Town Storytelling to Production Next.js 15**: A full breakdown of how we migrated, choreographed, debugged, and deployed **Royal Cafe** (`80 Feet Road, KK Nagar, Madurai 625020`) into a responsive Next.js App Router experience with zero backend database overhead and instant WhatsApp ordering.

- **Live Production URL**: [https://royal-cafe-pi.vercel.app](https://royal-cafe-pi.vercel.app)
- **GitHub Repository**: [https://github.com/yeshwantha12307-spec/royal-cafe](https://github.com/yeshwantha12307-spec/royal-cafe)
- **Contact & Order Line**: `+91 86674 68455` (`https://wa.me/918667468455`)

---

## Folder Contents

| Document / Folder | Purpose |
| :--- | :--- |
| [README.md](./README.md) | Executive case study overview, visual system, key features, and screenshot tour |
| [HOW_WE_MADE_IT.md](./HOW_WE_MADE_IT.md) | Step-by-step engineering build narrative, real bugs solved, and deployment fixes |
| [PSEUDOCODE.md](./PSEUDOCODE.md) | Clean pseudocode for the IST solar engine, intro arc choreography, cart/GST checkout, and scroll fix |
| [PROMPTS.md](./PROMPTS.md) | Chronological prompt architecture and iterative design-engineering workflow |
| [assets/architecture.svg](./assets/architecture.svg) | System & deployment architecture vector diagram |
| [screenshots/](./screenshots/) | Live full-page, desktop section, cart drawer, intro mascot, and mobile viewport captures |

---

## System Architecture

![Royal Cafe System Architecture](./assets/architecture.svg)

---

## Tech Stack & Production Metrics

| Layer | Technology / Choice |
| :--- | :--- |
| **Framework** | Next.js `15.5.29` (App Router, static `/` route pre-render) |
| **UI & Styling** | React `19.0.0`, TypeScript `5.7.3`, Tailwind CSS `v4` (`@tailwindcss/postcss`) |
| **Motion** | Framer Motion `12.x` (`useScroll`, `useTransform`, `AnimatePresence`, spring physics) |
| **Icons & Typography** | `lucide-react`, Fraunces, Plus Jakarta Sans, Noto Serif Tamil, JetBrains Mono, Space Grotesk |
| **Media & Checkout** | Unoptimized static images (`next.config.ts`), H.264 `+faststart` MP4 loop, zero-backend WhatsApp checkout |
| **Hosting** | Vercel Production (`yeshwantha12307-specs-projects/royal-cafe`, Framework Preset: `Next.js`) |

**Measured Build Stats (`next build`):**
- Static Route `/`: `74.6 kB` route payload (`177 kB` First Load JS, `103 kB` shared)
- Catalog Size: **40 menu items** across 5 categories (`Hot Brews: 8`, `Cold Coffee & Shakes: 8`, `Sandwiches & Burgers: 8`, `Bites & Mains: 10`, `Desserts: 6`)
- Tracked Static Assets: **62 files** in `public/`

---

## Key Visual & UX Highlights

1. **Animated Tea Master Mascot Intro & Frameless Header Integration**
   - Full-screen Phase 1 kinetic *kaapi aathura* entrance over the live `#FAF7F2` / `#4A251B` diagonal background (`IntroOverlay.tsx`), transitioning along a measured Bezier curve directly into `#royal-cafe-logo-badge` inside the frosted `Navbar.tsx`.
2. **Real-Time IST Temple Gopuram Surya Vaasal Backdrop (`DiagonalBackground.tsx`)**
   - Fixed `z-0 pointer-events-none` backdrop combining a 1:1 scroll-driven metallic gold-leaf torn-paper seam (`useScroll` + `useTransform` on SVG `pathLength`) with an IST (`Asia/Kolkata`) solar engine aligning sunrays and night *deepam* glow through `/img/gopuram-vaasal.png`.
3. **Editorial Scrapbook Hero + Progressive Filter Kaapi Video Loop (`HeroSection.tsx`)**
   - Unbroken Fraunces headline, wiggling Tamil/GPS scrapbook badges, doubled circular heritage seal, overlapping Gopuram & Nayakkar pillar cards, re-encoded H.264 `+faststart` filter kaapi video (`royal-cafe-loop.mp4`), and continuous horizontal `Famous Madurai • மதுரை ஸ்பெஷல்` marquee.
4. **Floating Copper-Gold Circular Thali Menu & WhatsApp Cart Drawer (`MenuAndCart.tsx`, `CartContext.tsx`)**
   - Single-row sticky filter/search bar paired with a 4-column transparent circular plate grid so the temple gopuram shines between dishes, plus a smart-scroll-layering floating cart dock and 3-mode (Dine-In / Self-Pickup / Delivery) GST-calculated WhatsApp checkout.
5. **Madurai Roots, Pasted Paper Meme & KK Nagar Neighborhood Guide (`HeritageAndLocation.tsx`)**
   - Unboxed pasted-paper Madurai Road GRB Ghee meme poster with masking tape and 3 shaking reaction pills alongside 4 equal-height frosted glass heritage cards and the dark-espresso/gold KK Nagar interactive hub map.

---

## Live Screenshot Tour

> Captured directly against the running production-parity Next.js application.

### 1. Full-Page Desktop Experience (`1440px`)
![Full Page Desktop View](./screenshots/07-full-page-desktop.png)

### 2. Tea Master Mascot Intro & Hero Scrapbook
| Phase 1 Mascot Entrance | Hero Scrapbook & Marquee |
| :---: | :---: |
| ![Intro Mascot Phase 1](./screenshots/01-intro-mascot.png) | ![Hero Section Desktop](./screenshots/02-hero-desktop.png) |

### 3. Copper-Gold Menu Plates & WhatsApp Order Drawer
| 4-Col Floating Thali Plates | Slide-Over Order Cart Drawer |
| :---: | :---: |
| ![Menu Circular Plates](./screenshots/03-menu-plates.png) | ![Slide-Over Order Cart Drawer](./screenshots/04-cart-drawer.png) |

### 4. Heritage, Pasted Meme, KK Nagar Map & Mobile View
| Pasted Meme & Heritage Cards | KK Nagar Map & Heritage Footer | Mobile (`390×844`) Layout |
| :---: | :---: | :---: |
| ![Heritage & Pasted Meme](./screenshots/05-heritage-meme.png) | ![Neighborhood Guide & Footer](./screenshots/06-neighborhood-footer.png) | ![Mobile Full Responsive View](./screenshots/08-mobile-view.png) |
