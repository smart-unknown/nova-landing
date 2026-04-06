# NOVA — Creative Intelligence Landing Page [![Live Demo](https://img.shields.io/badge/Live_Demo-00ffff?style=for-the-badge&logo=googlechrome&logoColor=000000&labelColor=0f0f0f)](https://smart-unknown.github.io/nova-landing/)

> **"We don't make tools. We make weapons for creativity."**

A single-file, dark cinematic landing page built with raw HTML, CSS, and JavaScript — no frameworks, no build steps, no apologies.

![Dark futuristic landing page preview](https://picsum.photos/seed/nova-readme/1400/800)

---

## ✦ What This Is

NOVA is a fictional creative intelligence platform. This landing page is the kind of thing you'd see at 2 AM on a designer's monitor — dark, intentional, and quietly aggressive.

Every pixel exists for a reason. Every animation serves the narrative. Nothing is decoration for decoration's sake.

---

## ✦ Features & Interactions

| Effect | What It Does |
|--------|-------------|
| **Particle Text** | "NOVA" rendered as ~10,000 individual particles that scatter on mouse proximity and drift with ambient noise |
| **Custom Cursor** | Dot + ring + ambient glow that follows the mouse with eased lag; ring expands on interactive elements |
| **Text Scramble** | Navigation links and CTA headline cycle through random characters before resolving |
| **Magnetic Buttons** | Primary CTAs subtly pull toward the cursor on hover |
| **Manifesto Reveal** | Each line of the hero statement slides up sequentially on scroll |
| **Horizontal Scroll** | 4 project showcases scroll horizontally driven by vertical scroll (desktop), falls back to native swipe (mobile) |
| **Feature Spotlight** | Radial gradient follows cursor inside each card |
| **Stat Counters** | Numbers animate up with easeOut curve + scanline flash |
| **Testimonial Carousel** | Auto-rotates every 5.5s with fade transitions + manual dot navigation |
| **Animated CTA Gradient** | Panning multi-color gradient background on the final section |
| **Noise Overlay** | Procedural canvas noise texture across the entire viewport |
| **Scroll Reveal** | Elements fade up into view using IntersectionObserver |
| **Responsive** | Full mobile support with touch-friendly fallbacks |

---

## ✦ Tech Stack

- **HTML5** — Semantic structure
- **CSS3** — Custom properties, backdrop-filter, gradient animations, media queries
- **Vanilla JavaScript** — Canvas rendering, IntersectionObserver, requestAnimationFrame loops
- **Tailwind CSS** (CDN) — Utility-first layout
- **Iconify** (CDN) — Phosphor icon set
- **Google Fonts** — Space Grotesk, Inter, JetBrains Mono

**Zero build tools. Zero npm packages. One file.**

---

## ✦ Performance Notes

- Particle count auto-adjusts based on viewport (gap of 4px desktop, 7px mobile)
- Mouse interaction radius disabled on mobile (`pointer: coarse` detection)
- Custom cursor elements hidden on touch devices via CSS media query
- Canvas resize is debounced (250ms)
- All animation loops use `requestAnimationFrame`
- `prefers-reduced-motion` respected — all animations disabled

---

## ✦ File Structure

```
nova-landing/
└── index.html    ← Everything lives here
```

That's it. One file. Open it in a browser.

---

## ✦ Quick Start

```bash
# Clone the repo
git clone https://github.com/smart-unknown/nova-landing.git

# Open it
open index.html
# or
npx serve .
# or just double-click the file
```

No `npm install`. No `npm run dev`. It just works.

---

## ✦ Color System

| Token | Hex | Usage |
|-------|-----|-------|
| `nova-bg` | `#050507` | Page background |
| `nova-elevated` | `#0C0C12` | Card backgrounds |
| `nova-border` | `#1A1A25` | Subtle borders |
| `nova-text` | `#F0F0F5` | Primary text |
| `nova-muted` | `#6B6B80` | Secondary text |
| `nova-cyan` | `#00E5FF` | Primary accent |
| `nova-magenta` | `#FF2D6B` | Secondary accent |
| `nova-amber` | `#FFB800` | Tertiary accent |

---

## ✦ Browser Support

- Chrome 90+
- Firefox 95+
- Safari 15+
- Edge 90+

Requires: `backdrop-filter`, `IntersectionObserver`, `canvas`, `CSS custom properties`.

---

## ✦ Credits

- **Design & Code** — Inspired by the works of Blackmountain, Locomotive, and every dark-mode landing page that made you screenshot it at midnight.
- **Fonts** — [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) · [Inter](https://fonts.google.com/specimen/Inter) · [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Icons** — [Phosphor Icons](https://phosphoricons.com/) via Iconify
- **Images** — [Picsum Photos](https://picsum.photos)

---
