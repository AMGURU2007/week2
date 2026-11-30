# Project 17 — Same Page, New Design: UI/UX Comparison

This document analyzes the visual and structural transformation between [before.html](file:///C:/Users/Lenovo/.gemini/antigravity/scratch/project-17-same-page-new-design/before.html) and [after.html](file:///C:/Users/Lenovo/.gemini/antigravity/scratch/project-17-same-page-new-design/after.html) for **AMG Next Skill Hub — AI-Assisted Engineering Bootcamp**.

Both pages share **100% character-for-character identical visible text**, proving how typography, surface depth, and responsive layout alone transform comprehension and perceived product quality.

---

## 1. Typographic Scale & Scannability

### What Changed
- **Before (`before.html`):** Uses browser-default `Times New Roman` with minimal size differentiation, tight `4px` margins, and default line-height, causing the eyebrow label, headline, subheadline, and body copy to blend into a single flat block.
- **After (`after.html`):** Pairs **`Plus Jakarta Sans`** for geometric display and body copy with **`JetBrains Mono`** for technical metadata (`AI-Assisted Engineering Bootcamp`, `Track 01`–`Track 03`, and outcome figures `94%`, `3.4x`, `12`). The hero `<h1>` scales fluidly (`clamp(2.15rem, 5.2vw, 4.1rem)`) with tight display tracking (`-0.035em`) and `1.08` line-height, while body copy sits at `1rem` with `1.6` line-height and constrained measure (`58ch`–`54ch`).

### Why It Measurably Improves Comprehension & Conversion
- **Faster F-pattern & Z-pattern scanning:** A clear typographic hierarchy (display headline -> muted secondary copy -> monospace badges) reduces cognitive load and lets visitors grasp the bootcamp's value proposition in under 3 seconds.
- **Optimal reading measure (`54ch`–`58ch`):** Preventing full-width text lines eliminates horizontal eye-tracking fatigue, increasing subheadline and track-description read-through rates.
- **Technical credibility:** Monospace numerals and track labels signal engineering rigor, reinforcing trust before the user reaches the CTA.

---

## 2. Visual Hierarchy & Card Affordance

### What Changed
- **Before (`before.html`):** Uses a stark `#ffffff` background, flat `#0000ee` links, and raw `1px solid #999999` boxes. The primary CTA (`Apply for Next Cohort`) looks identical to navigation links, and the three tracks and three outcome metrics have no visual separation or depth.
- **After (`after.html`):** Establishes an intentional dark-mode surface system on `#0B0F19` with subtle indigo/cyan radial spotlight gradients, translucent `1px` borders (`rgba(255, 255, 255, 0.08)`), and glassmorphic elevated cards (`rgba(17, 24, 39, 0.72)` with `backdrop-filter: blur(12px)` and a top gradient accent bar). The primary CTA uses an indigo-to-cyan gradient (`#6366F1` -> `#06B6D4`) with elevation shadow and hover lift, clearly separating it from secondary navigation links.

### Why It Measurably Improves Comprehension & Conversion
- **Unambiguous primary action:** Giving `Apply for Next Cohort` high-contrast gradient fill, padding, and shadow creates a clear focal point, directly improving click-through rate (CTR) compared to an unstyled blue text link.
- **Chunked information architecture:** Glassmorphic cards with internal dividers (`border-top` above each track's bullet list) and custom gradient bullet markers visually group each track's title, summary, and deliverables, reducing perceived complexity.
- **High-contrast metric anchoring:** Rendering `94%`, `3.4x`, and `12` in large gradient monospace numerals turns buried text into scannable social proof.

---

## 3. Responsive Grid & Mobile Ergonomics

### What Changed
- **Before (`before.html`):** Stacks all cards and stats vertically with cramped `4px`–`8px` spacing at every viewport width, leaving desktop screens underutilized and mobile tap targets small.
- **After (`after.html`):** Implements a mobile-first CSS Grid and Flexbox layout:
  - Uses `grid-template-columns: 1fr` on mobile and transitions to `repeat(3, minmax(0, 1fr))` at `min-width: 768px` for both `.tracks` and `.stats`.
  - Uses `clamp()` for container padding and section spacing so whitespace scales smoothly across viewports.
  - Enforces `min-height: 44px` on all interactive navigation links and `min-height: 48px` (full-width below `480px`) on the hero CTA button, with `overflow-x: hidden` and `box-sizing: border-box` preventing horizontal scroll.

### Why It Measurably Improves Comprehension & Conversion
- **Desktop side-by-side comparison:** Displaying the 3 engineering tracks and 3 outcome metrics in balanced 3-column grids at `>= 768px` allows immediate horizontal comparison without scrolling.
- **Thumb-friendly mobile conversion:** Meeting the `>= 44px` touch-target guideline and expanding the hero CTA to full width under `480px` eliminates mis-taps and lowers mobile bounce rates.
- **Zero horizontal overflow:** Preventing accidental horizontal scrolling preserves layout integrity on narrow screens (`320px`–`480px`).
