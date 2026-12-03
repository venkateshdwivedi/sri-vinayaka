# INSTRUCTIONS FOR CLAUDE CODE — Rebuild Sri Vinayaka Interior Work Landing Page

## CONTEXT — READ THIS FIRST

You have a folder containing:
- `index.html` — the CURRENT broken file (to be **completely rewritten**)
- `.antigravityrules` — ignore this file, it's from a previous tool
- `frames/` folder — contains **134 PNG frame images** extracted from a 3D walkthrough video

### The frame files are named like this:
```
frames/frame_001_delay-0.05s.png
frames/frame_002_delay-0.05s.png
frames/frame_003_delay-0.05s.png
frames/frame_004_delay-0.05s.png
(frames 005–012 are MISSING — gap in sequence)
frames/frame_013_delay-0.05s.png
frames/frame_014_delay-0.05s.png
...continues sequentially...
frames/frame_142_delay-0.05s.png
```

**Total: 134 frames present. Format: PNG. Naming: 3-digit number with `_delay-0.05s` suffix.**

Frames 005 through 012 do NOT exist on disk. Your code must skip them. Build an array of only the filenames that actually exist.

---

## WHAT WENT WRONG WITH THE CURRENT index.html

The current file is fundamentally broken and must be rewritten from scratch. Here's what's wrong:

1. **It uses Three.js to build a fake 3D room out of BoxGeometry shapes** instead of using the actual frame images. The entire hero is procedural colored rectangles — not the real interior photos.
2. **No frame images are ever loaded or displayed.** The preloader is fake — it animates a counter from 0–100 in 1.15 seconds without loading anything.
3. **All image paths are wrong.** The code references `frame_0001.webp` (4-digit, WebP) but actual files are `frame_001_delay-0.05s.png` (3-digit, PNG, with delay suffix).
4. **The hotspot section references a nonexistent image** (`frame_0120.webp`).
5. **Three.js is loaded but adds zero value** — the frame sequence IS the 3D experience. Remove Three.js entirely.

---

## YOUR TASK — REWRITE index.html COMPLETELY

Delete all existing content in index.html. Write a brand new single-file landing page (HTML + embedded CSS + embedded JS) that follows the specifications below.

**Design references for the FEEL you're going for:**
- tyshahello.win — dark, editorial, cinematic scroll pacing, full-bleed photography, sparse text
- vensaone.com — architectural, image-driven storytelling, dark palette, guided scroll
- save.design — dark theme, modern, premium

**The goal: a scroll-driven frame sequence (like Apple's AirPods Pro page) where the user scrolls and the interior walkthrough video plays frame-by-frame on a canvas. Text cards appear and disappear at key scroll milestones overlaying the canvas.**

---

## SECTION-BY-SECTION SPECIFICATIONS

### EXTERNAL DEPENDENCIES (CDN in `<head>`)
```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

<!-- GSAP + ScrollTrigger -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
```

**DO NOT include Three.js. It is not needed.**

---

### DESIGN TOKENS
```
Background:          #0a0a0a (dark obsidian)
Secondary BG:        #121212, #181818
Primary Accent:      #d4af37 (warm gold)
Gold Hover:          #f1c40f
Glass BG:            rgba(18, 18, 18, 0.75) + backdrop-filter: blur(16px) + border: 1px solid rgba(212, 175, 55, 0.25)
Text Primary:        #f5f3ee
Text Secondary:      #b8b3a8
Headings Font:       'Cinzel', serif
Body Font:           'Inter', sans-serif
```

---

### SECTION 0: PRELOADER (#loader)

- Fixed fullscreen overlay, `z-index: 99999`, background `#0a0a0a`.
- Shows brand text "SRI VINAYAKA INTERIORS" in gold Cinzel.
- Shows "Loading Craftsmanship 0%" that updates as frames actually load.
- Thin progress bar that fills as frames load.

**CRITICAL — PRELOADER JAVASCRIPT LOGIC:**

```javascript
// 1. Build the array of ACTUAL frame filenames that exist on disk:
const frameFileNames = [];

// Frames 1–4 exist
for (let i = 1; i <= 4; i++) {
    frameFileNames.push(`./frames/frame_${String(i).padStart(3, '0')}_delay-0.05s.png`);
}
// Frames 5–12 are MISSING — skip them
// Frames 13–142 exist
for (let i = 13; i <= 142; i++) {
    frameFileNames.push(`./frames/frame_${String(i).padStart(3, '0')}_delay-0.05s.png`);
}

const totalFrames = frameFileNames.length; // Should be 134

// 2. Preload all frames as Image objects into an array
const frameImages = [];
let loadedCount = 0;

function preloadFrames() {
    return new Promise((resolve) => {
        frameFileNames.forEach((src, index) => {
            const img = new Image();
            img.onload = img.onerror = () => {
                loadedCount++;
                const pct = Math.round((loadedCount / totalFrames) * 100);
                // Update counter text and progress bar width
                updateLoaderUI(pct);
                if (loadedCount === totalFrames) resolve();
            };
            img.src = src;
            frameImages[index] = img;
        });
    });
}

// 3. When all loaded, fade out preloader with GSAP, then init ScrollTrigger
```

This is the most important part. The preloader MUST actually load every frame image. Do not fake it.

---

### SECTION 1: NAVIGATION BAR

- Fixed top, 80px height, `rgba(10, 10, 10, 0.85)` with backdrop blur.
- Left: "SRI VINAYAKA INTERIOR WORK" in gold Cinzel, 1.2rem, letter-spacing 2px.
- Center links: "Craftsmanship", "Interactive Specs", "Services", "Google Reviews" — linking to their respective section IDs.
- Right: Gold button "Book Inspection" linking to `#booking-form`.
- Mobile: hamburger menu that opens a drawer with the same links.

---

### SECTION 2: HERO — SCROLL-DRIVEN FRAME SEQUENCE (THE CORE FEATURE)

**Structure:**
```html
<section class="scrolly-container"> <!-- height: 500vh; position: relative -->
    <div class="sticky-wrapper"> <!-- position: sticky; top: 0; width: 100vw; height: 100vh; overflow: hidden -->
        <canvas id="hero-canvas"></canvas> <!-- fills 100% width and height -->

        <!-- Overlay cards positioned over the canvas -->
        <article class="scrolly-card" id="card-1">...</article>
        <article class="scrolly-card" id="card-2">...</article>
        <article class="scrolly-card" id="card-3">...</article>

        <!-- Scroll progress indicator (thin vertical line on right side) -->
        <!-- Scroll cue at bottom: "Scroll to Explore" with animated line -->
    </div>
</section>
```

**CANVAS RENDERING LOGIC (CRITICAL):**

```javascript
const canvas = document.getElementById('hero-canvas');
const ctx = canvas.getContext('2d');

function resizeCanvas() {
    const dpr = window.devicePixelRatio || 1;
    canvas.width = window.innerWidth * dpr;
    canvas.height = window.innerHeight * dpr;
    ctx.scale(dpr, dpr);
    canvas.style.width = window.innerWidth + 'px';
    canvas.style.height = window.innerHeight + 'px';
}

function drawFrame(index) {
    const img = frameImages[index];
    if (!img || !img.complete) return;

    const cw = canvas.width;
    const ch = canvas.height;

    // Cover-fit: scale image to cover canvas without stretching
    const imgRatio = img.naturalWidth / img.naturalHeight;
    const canvasRatio = cw / ch;
    let drawW, drawH, drawX, drawY;

    if (canvasRatio > imgRatio) {
        drawW = cw;
        drawH = cw / imgRatio;
    } else {
        drawH = ch;
        drawW = ch * imgRatio;
    }
    drawX = (cw - drawW) / 2;
    drawY = (ch - drawH) / 2;

    ctx.clearRect(0, 0, cw, ch);
    ctx.drawImage(img, drawX, drawY, drawW, drawH);
}
```

**GSAP SCROLL SCRUBBING:**

```javascript
const scrollState = { frame: 0 };

ScrollTrigger.create({
    trigger: '.scrolly-container',
    start: 'top top',
    end: 'bottom bottom',
    scrub: 0.5,
    onUpdate: (self) => {
        const frameIndex = Math.min(
            Math.floor(self.progress * (totalFrames - 1)),
            totalFrames - 1
        );
        drawFrame(frameIndex);
    }
});
```

**Draw frame 0 immediately after preloading completes** so the canvas isn't blank.

**OVERLAY CARDS (3 cards, glassmorphism style):**

Position these floating over the left side of the canvas (`left: 8%`, `top: 50%`, `transform: translateY(-50%)`, max-width `480px`).

**CARD 1** (visible during scroll progress 10%–25%):
- Step label: "01 / Structural Core"
- Heading: "18mm HDHMR & Solid Timber Foundation"
- Body: "Every Sri Vinayaka creation begins with raw 18mm high-density moisture-resistant boards, commercial plywood, and teak battens engineered specifically for Bangalore's climate."

**CARD 2** (visible during scroll progress 40%–60%):
- Step label: "02 / Architectural Cladding"
- Heading: "WPC Fluted Louvers & Marble Acrylic"
- Body: "Precision-installed dark walnut WPC vertical louvers layered beneath high-gloss white and gold-veined marble acrylic feature panels."

**CARD 3** (visible during scroll progress 75%–90%):
- Step label: "03 / Ambient Illumination"
- Heading: "Concealed 2800K LED Integration"
- Body: "Floating cream laminate console with aluminum G-profile handle channels illuminated by warm 2800K recessed cove backlighting."

Animate each card: fade in from `opacity: 0, y: 30` to `opacity: 1, y: 0`, then fade out to `opacity: 0, y: -30` — synced to scroll progress using a GSAP timeline with ScrollTrigger scrub.

Also animate an intro overlay (brand headline + scroll cue) that fades out in the first 8% of scroll.

**Add a subtle vignette overlay on the canvas** (CSS radial gradient, pointer-events: none) for cinematic feel.

---

### SECTION 3: INTERACTIVE HOTSPOT EXPLORER (#hotspot-section)

- Background: `#121212`, padding `6rem 2rem`.
- Header: "EXAMINE THE FINISHED CRAFTSMANSHIP" with subtitle "Click any hotspot pin to reveal material specifications".
- Shows a full-width responsive image: `./frames/frame_142_delay-0.05s.png` (the last frame — the finished room).
- 4 pulsing gold hotspot pins positioned over the image using percentage-based positioning:

**PIN 1** (`top: 45%; left: 48%`):
- Label: "Marble Acrylic TV Backdrop"
- Spec: "1.5mm high-gloss white marble-finish acrylic sheet mounted on dual-layer 18mm HDHMR board with concealed 2800K LED edge strip channels."

**PIN 2** (`top: 40%; left: 65%`):
- Label: "Dark Walnut WPC Louvers"
- Spec: "Waterproof, termite-proof WPC (Wood-Plastic Composite) vertical acoustic fluted louvers with matte dark walnut timber texture."

**PIN 3** (`top: 72%; left: 45%`):
- Label: "Floating Laminate Console"
- Spec: "Cream high-gloss laminate floating unit featuring soft-close telescopic drawers and concealed aluminum G-profile handle channels."

**PIN 4** (`top: 50%; left: 82%`):
- Label: "Dual-Tone Sliding Wardrobe"
- Spec: "Floor-to-ceiling dual-tone teak and charcoal laminate sliding wardrobe featuring soft-close floor runners and internal sensor lighting."

**Interaction:** Clicking a pin opens a slide-out glassmorphism drawer panel (on the right side on desktop, below the image on mobile) showing the material spec. Clicking another pin switches the content. The active pin should have a highlighted state. CSS animated pulsing rings on each pin (gold color, `@keyframes`).

---

### SECTION 4: SERVICES GRID (#services-section)

- Background: `#0a0a0a`, padding `6rem 2rem`.
- Header: "OUR SPECIALIZED SERVICES IN BANGALORE".
- 4-column responsive grid (4 cols on desktop, 2 on tablet, 1 on mobile).
- Each card: glassmorphism background, gold SVG icon at top, heading, description paragraph. Hover: subtle lift (`translateY(-6px)`) and border brightens.

**Card 1:** "Bespoke Modular Kitchens" — "Custom acrylic, lacquered glass, and PU-finish modular cabinets with quartz countertops and tandem drawer systems."

**Card 2:** "TV Units & Media Walls" — "Integrated marble backdrop panels, WPC fluted louvers, floating consoles, and hidden cove LED lighting."

**Card 3:** "Factory-Finished Wardrobes" — "Sliding and hinged wardrobe solutions crafted from 18mm HDHMR with custom organizer drawers and loft storage."

**Card 4:** "Complete Flat Interiors" — "Turnkey interior execution including false ceilings, wooden wall paneling, shoe racks, and custom joinery."

---

### SECTION 5: TRUST & BOOKING FORM (#booking-form)

- Background: `#121212`, padding `6rem 2rem`.
- Two-column layout (stacks on mobile).

**LEFT COLUMN — Google Maps Trust:**
- Large 4.9★ rating badge with gold stars.
- Headline: "Bangalore's Trusted Joinery & Interior Workshop"
- Subtext: "Located in Singasandra on Hosur Main Road. Serving home owners across Singasandra, Electronic City, HSR Layout, JP Nagar, Sarjapur Road, and Bellandur."
- Area tags (small pills): Singasandra, Electronic City, HSR Layout, JP Nagar, Sarjapur Road, Hosur Road, Bellandur, Whitefield, Greater Bangalore.
- Button: "View Live Workshop Location on Google Maps" linking to: `https://www.google.com/maps/place/Sri+Vinayaka+Interior+Work/@12.8470137,77.5805246,17z/data=!4m15!1m8!3m7!1s0x3bae6b528432f8a5:0xd3e68458b79cf3d3!2sSri+Vinayaka+Interior+Work!8m2!3d12.8470137!4d77.5805246!10e5!16s%2Fg%2F11xycqr1h7!3m5!1s0x3bae6b528432f8a5:0xd3e68458b79cf3d3!8m2!3d12.8470137!4d77.5805246!16s%2Fg%2F11xycqr1h7` — opens in new tab.

**RIGHT COLUMN — WhatsApp Booking Form:**
- Title: "Schedule Free Site Consultation"
- Fields:
  1. Full Name (text input)
  2. Phone Number (tel input)
  3. Bangalore Location / Apartment Complex (text, placeholder: "e.g. HSR Layout, Precious Heights")
  4. Project Scope (dropdown: "Full Apartment Interior", "Modular Kitchen", "TV Feature Wall", "Custom Wardrobes")
- Submit button: "SEND TO SRI VINAYAKA WHATSAPP"
- **On submit JS:** Prevent default, capture values, open `https://wa.me/919886000000?text=Hi%20Sri%20Vinayaka%20Interior%20Work,%20my%20name%20is%20[Name]%20from%20[Location].%20I%20want%20to%20discuss%20a%20[Scope]%20project.%20My%20phone%20number%20is%20[Phone].` — with values URL-encoded.

---

### SECTION 6: FOOTER & FLOATING WhatsApp FAB

**Floating WhatsApp Button:**
- Fixed `bottom: 30px; right: 30px; z-index: 9999`.
- Green circle (#25d366) with WhatsApp SVG icon.
- CSS pulsing glow animation.
- Links to: `https://wa.me/919886000000?text=Hi%20Sri%20Vinayaka%20Interior%20Work,%20I%20would%20like%20to%20book%20a%20site%20consultation.`

**Footer:**
- Background: `#080808`, padding `3rem 2rem`, centered text.
- Line 1: "Sri Vinayaka Interior Work — Master Carpenters in Bangalore"
- Line 2: "Singasandra, Hosur Main Road, Bengaluru, Karnataka 560068"
- Line 3: "Interactive 3D Experience Built by [QuantraWorks](https://ind.quantraworks.com/)" — link in gold.

---

## DESIGN PRINCIPLES — MAKE IT FEEL HANDCRAFTED, NOT AI-GENERATED

1. **Typography rhythm matters.** Use generous line-height (1.6–1.8 for body), ample section padding (6rem+), and let the content breathe. Don't cram elements together.

2. **The frame sequence is the hero, not text.** The canvas should dominate. Cards overlay it subtly — they're glass panels floating over cinematic imagery, not boxes with hard borders.

3. **Scroll cue.** Show a "Scroll to Explore" text with a small animated downward line at the bottom center of the viewport on initial load. Fade it out once the user starts scrolling.

4. **Smooth everything.** Use `scrub: 0.5` on ScrollTrigger for buttery frame scrubbing. Card transitions should feel organic (ease: "power2.out").

5. **Vignette on the canvas.** Add a CSS overlay with `background: radial-gradient(ellipse at center, transparent 50%, rgba(10,10,10,0.7) 100%)` over the canvas for cinematic depth. Set `pointer-events: none`.

6. **Thin vertical scroll progress bar** on the right edge of the hero section — a thin gold line that fills downward as you scroll through the frame sequence.

7. **Keep CSS clean.** Use CSS custom properties for all colors/fonts. Smooth scrollbar styling. Selection color in gold. Avoid over-using box-shadows and glows — one or two subtle ones max.

8. **Mobile responsive.** Nav collapses to hamburger. Cards go full-width. Services grid goes single column. Booking form stacks vertically. Hotspot drawer goes below image.

---

## CRITICAL REMINDERS

- **DO NOT use Three.js.** The frame images ARE the 3D experience.
- **DO NOT fake the preloader.** Actually load every frame image.
- **Use the EXACT file naming pattern:** `./frames/frame_001_delay-0.05s.png` etc.
- **Skip frames 005–012** — they don't exist on disk.
- **The last frame for hotspot section is:** `./frames/frame_142_delay-0.05s.png`
- **Write the COMPLETE file.** Do not truncate CSS or JS. Do not use placeholder comments like "// rest of code here". Every line must be production-ready.
- **Single file only.** All CSS in `<style>`, all JS in `<script>`, everything in `index.html`.
- **Test mentally:** After writing, verify that every `./frames/frame_XXX_delay-0.05s.png` path your code references actually exists in the frame list (001–004, then 013–142).
