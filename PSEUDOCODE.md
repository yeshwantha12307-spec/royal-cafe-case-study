# Core Algorithms & Pseudocode

Clean, language-agnostic pseudocode for the key interactive and visual engines inside Royal Cafe.

---

## 1. Real-Time IST Solar & Surya Vaasal Engine (`DiagonalBackground.tsx`)

Maps Indian Standard Time (`Asia/Kolkata`) to solar elevation, ray intensity, and temple *deepam* glow passing through the grounded Madurai Temple Gopuram cutout.

```text
FUNCTION getISTDecimalHours():
    istString ← formatDate(NOW, timeZone = "Asia/Kolkata")
    istDate   ← parseDate(istString)
    RETURN istDate.hours + (istDate.minutes / 60.0)

FUNCTION computeSolarState(h):
    IF 5.5 <= h < 7.0:                          // Dawn / Sunrise (05:30–07:00 IST)
        t ← (h - 5.5) / 1.5
        RETURN { sunY: 100 - 8 * t, sunOpacity: 0.38 + 0.52 * t, rayOpacity: 0.24 + 0.36 * t, deepam: max(0, 0.55 * (1 - t)), palette: "dawn_gold" }

    ELSE IF 7.0 <= h < 11.5:                    // Morning Ascent (07:00–11:30 IST)
        t ← (h - 7.0) / 4.5
        RETURN { sunY: 92 - 50 * t, sunOpacity: 0.88, rayOpacity: 0.54 + 0.22 * t, deepam: 0, palette: "morning_amber" }

    ELSE IF 11.5 <= h < 13.0:                   // Midday Surya Vaasal Alignment
        t ← (h - 11.5) / 1.5
        RETURN { sunY: 42 - 4 * sin(PI * t), sunOpacity: 0.92, rayOpacity: 0.78, deepam: 0, palette: "noon_bright" }

    ELSE IF 13.0 <= h < 17.25:                  // Afternoon Descent
        t ← (h - 13.0) / 4.25
        RETURN { sunY: 42 + 44 * t, sunOpacity: 0.86, rayOpacity: 0.60 - 0.14 * t, deepam: 0, palette: "warm_afternoon" }

    ELSE IF 17.25 <= h < 18.5:                  // Dusk / Sunset (17:15–18:30 IST)
        t ← (h - 17.25) / 1.25
        RETURN { sunY: 86 + 14 * t, sunOpacity: 0.85 * (1 - 0.7 * t), rayOpacity: 0.46 * (1 - 0.72 * t), deepam: 0.68 * t, palette: "sunset_terracotta" }

    ELSE:                                       // Night (18:30–05:30 IST)
        RETURN { sunY: 104, sunOpacity: 0, rayOpacity: 0, deepam: 0.75, palette: "night_deepam" }

ON MOUNT:
    syncSolar()
    SET_INTERVAL(syncSolar, 60_000 ms)
```

---

## 2. 1:1 Scroll-Driven Metallic Gold-Leaf Deckle Seam (`DiagonalBackground.tsx`)

Generates a deterministic organic torn-paper diagonal path and binds scroll progress `0.0 → 1.0` directly (`no spring lag`) to SVG `pathLength`.

```text
FUNCTION generateTearGeometry():
    seed ← 17
    points ← []
    FOR i FROM 0 TO 72:
        t ← i / 72
        baseX ← 950 - 430 * t
        jitter ← (pseudoRandom(seed) - 0.5) * 22
        notch  ← IF pseudoRandom(seed) < 0.14 THEN -pseudoRandom(seed) * 18 ELSE 0
        APPEND { x: baseX + jitter + notch, y: t * 900 } TO points

    seamPath ← "M" + points[0] + JOIN("L" + p FOR p IN points[1..])
    brownFillPath ← seamPath + " L1440 900 L1440 0 Z"
    RETURN { seamPath, brownFillPath }

RENDER:
    tearProgress ← mapRange(window.scrollYProgress, [0, 1], [0.15, 1.0])
    parallaxY    ← mapRange(window.scrollYProgress, [0, 1], [0px, -30px])
    DRAW Layer1: Full Ivory Rect + Terracotta Clip Path (`brownFillPath`)
    DRAW Layer1b: Triple-stacked SVG Seam (DropShadow, Turbulent GoldGradient, Specular #FFF2C2) with stroke pathLength = tearProgress
    DRAW Layer2: Grounded SVG Sun + Volumetric Ray Polygons + Night Deepam (cy=560)
    DRAW Layer3: /img/gopuram-vaasal.png centered & anchored below viewport bottom (`bottom-[-48px] translate-y-[9%]`)
```

---

## 3. 3-Phase Mascot Intro & Navbar Target Lock (`IntroOverlay.tsx` + `HomeExperience.tsx`)

```text
STATE IN HomeExperience:
    revealPage   ← false
    mascotLanded ← false
    introActive  ← true

ON IntroOverlay MOUNT:
    // Optional transparency safety net for raster assets
    IF cornerAlpha(mascotImage) >= 16:
        FLOOD_FILL_EDGE_WHITE_TO_ALPHA(mascotImage, threshold = 240)

    PHASE_1 (0ms → 1600ms):
        SHOW mascot centered at hero scale (w-72 sm:w-96 md:w-[28rem] lg:w-[32rem])
        ANIMATE pop-in scale [0.75, 1.05, 1] + kinetic pouring sway [-3°, +3°, -2.5°, +2.5°, 0°]
        EMIT rising steam wisps & golden filter-kaapi droplets

    AT t = 1600ms (MEASURE & GLIDE):
        heroRect  ← heroBoxRef.getBoundingClientRect()
        badgeRect ← document.getElementById("royal-cafe-logo-badge").getBoundingClientRect()
        dx ← centerX(badgeRect) - centerX(heroRect)
        dy ← centerY(badgeRect) - centerY(heroRect)
        targetScale ← max(0.08, (badgeRect.width * 0.94) / heroRect.width)
        SET phase ← "glide"   // Animates x, arc y (mid-lift -32px), and scale down

    AT t = 1950ms:
        revealPage ← true     // Navbar & main content smoothly fade in underneath

    AT t = 2700ms:
        mascotLanded ← true   // Permanent frameless Navbar mascot becomes visible
        SET phase ← "dissolve"

    AT t = 3100ms:
        introActive ← false   // Unmounts overlay completely; zero pointer-event blocking

ON USER CLICK "Skip Intro →":
    revealPage ← true; mascotLanded ← true; introActive ← false
```

---

## 4. Cart State, Smart-Scroll Layering & WhatsApp Checkout (`CartContext.tsx` + `MenuAndCart.tsx`)

```text
FUNCTION addToCart(item, optionIdx):
    key ← item.id + ":" + optionIdx
    IF cart CONTAINS key: increment line.qty
    ELSE: append { key, item, optionIdx, qty: 1 }
    flashButtonFeedback(key, duration = 900ms)

ON WINDOW SCROLL (MenuAndCart):
    isScrolling ← true      // Lowers floating cart FAB behind cards (z-[5], opacity: 0.4, scale: 0.9)
    RESET debounceTimer(350ms → isScrolling ← false)   // Restores z-40, opacity: 1.0, scale: 1.0

FUNCTION handleCheckout(mode, customerFields, cart):
    IF cart IS EMPTY: RETURN error("Add at least one dish")
    IF mode == "pick" AND empty(name): RETURN error("Enter name for self-pickup")
    IF mode == "del" AND (empty(name) OR digits(phone).length != 10 OR address.length < 6):
        RETURN error("Enter valid name, 10-digit mobile number, and landmark")

    subtotal   ← SUM(opt.price * line.qty)
    gst        ← ROUND(subtotal * 0.05)
    grandTotal ← subtotal + gst

    message ← BUILD_WHATSAPP_SUMMARY(mode, customerFields, cart, subtotal, gst, grandTotal)
    RETURN "https://wa.me/918667468455?text=" + URL_ENCODE(message)
```

---

## 5. Video Progressive Remuxing & Native Scrollport Fix

```bash
# Convert YouTube DASH fragmented MP4 (ftypdash / moof) -> Progressive H.264 MP4 (+faststart)
ffmpeg -y -i public/video/royal-cafe-loop.mp4 \
  -c:v libx264 -pix_fmt yuv420p -profile:v main -level 3.1 \
  -crf 20 -preset medium -movflags +faststart -an \
  royal-cafe-h264.mp4
```

```css
/* Native document scroll without triggering an implicit nested body scrollport */
html {
  overflow-x: clip;
  overflow-y: auto;
  height: auto;
  scroll-padding-top: 96px;
}

body {
  overflow-x: clip;
  overflow-y: visible;
  height: auto;
}
```
