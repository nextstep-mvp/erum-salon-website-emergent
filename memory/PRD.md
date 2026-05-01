# Erum Salon — Website PRD

## Project Overview
Single-page luxury beauty salon website for **Erum Salon**, Roorkee, Uttarakhand, India.

**Location:** Roorkee Talkies Complex, Hotel Royal Palace, Civil Lines, Roorkee, Uttarakhand 247667  
**WhatsApp:** +91-9897194375  
**Rating:** 4.4★, 52 Google Reviews

---

## Architecture
- **Type:** Single `index.html` (pure HTML/CSS/JS, no React framework)
- **Location:** `/app/frontend/public/index.html`
- **React app:** App.js returns `null` (non-interfering)
- **Fonts:** Google Fonts — Cormorant Garamond + Jost
- **Icons:** Font Awesome 6 CDN
- **Images:** AI-generated (Imagen via Emergent) + Pexels fallback

## Color Palette
- Gold: `#C9A96E`
- Cream: `#FAF6F0`
- Charcoal: `#1A1410`
- Gold Gradient: `135deg, #C9A96E → #E3CFA4 → #B49157`

---

## Implemented Features (as of May 2026)

### Sections Built
1. **Intro Splash Screen** — Full-screen charcoal overlay with "Erum / SALON" logo, gold line, tagline. Auto-dismisses after 2.2s. Click to dismiss.
2. **Navbar** — Sticky, transparent → dark on scroll, hamburger on mobile, animated stagger entrance
3. **Hero** — Split layout (AI bridal image + headline), word-by-word staggered animation, floating gold particles, parallax on scroll
4. **About** — Editorial dark panel with quote + Elegance/Expertise/Excellence values (replaced golden room image), countUp stats (4.4★ / 52+ / 10+)
5. **Services** — 6-card grid with AI-generated images, hover lift + gold glow, stagger reveal
6. **Pricing** — 9-tab system (Men's, Hair Women, Facial, Waxing, Bleach, Hair Treatment, Mani+Pedi, Makeup, Bridal Packages)
7. **Reviews** — Auto-sliding carousel with 8 Google reviews, dot navigation, pause on hover
8. **Contact + Map** — Google Maps embed, WhatsApp link
9. **Footer** — Dark with gold top border, tagline

### Animations
- Splash screen slide-up reveal
- Hero headline word-by-word slide-up
- Gold shimmer on hero "Becomes Art" words
- Floating gold particles in hero
- Scroll reveal (IntersectionObserver) on all sections
- CountUp animation for stats
- Service cards staggered entrance + hover glow
- WhatsApp FAB pulse animation
- Custom gold dot cursor (desktop only)
- Parallax on hero image

### Interactive Elements
- Pricing tab switcher (CSS + JS)
- Reviews carousel with autoplay + dot nav
- Floating WhatsApp button (fixed bottom-right) → wa.me/919897194375
- Hamburger mobile nav

---

## Known Configuration
- Frontend restarts required when public/index.html changes are not hot-reloaded
- CRA dev server may cache public/index.html; restart with `sudo supervisorctl restart frontend`

---

## Backlog / Next Items
- P0: None critical
- P1: Add Instagram feed or gallery section
- P1: Add online appointment inquiry form
- P2: Add Google Analytics integration
- P2: Add more service-specific pricing (threading, bleach details)
- P2: SEO meta tags optimization
