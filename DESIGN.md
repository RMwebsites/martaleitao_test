---
name: Marta Leitão — Psicóloga Clínica — design system
based_on: Claude DESIGN.md (https://getdesign.md/claude/design-md)
colors:
  primary: #2F6F73 (petrol — from her Instagram)
  primary-active: #235457
  terra: #C4714F / text #A35537
  canvas: #F7F1E6
  card: #EFE5D3
  ink: #23302F
  dark: #1E2928
typography: Cormorant Garamond (display, as on her Instagram) + Karla (body)
---

## Concept
**Passado · Presente · Futuro** — her own sentence becomes the structure: a three-line hero, a calm sea horizon, then three 'acts' (Compreender / Viver / Olhar com calma). Presencial/Online segmented switch swaps the room photo. Slower easing than the other sites.

## Kept from Claude
Cream canvas, serif display at regular weight, cream feature cards, dark band, colour-block depth (no heavy shadows), 8–16px radii.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Deep petrol #0B3D40 · terracotta #E2673A · white. No beige, cream or pastel backgrounds.
- **Typography:** Cormorant Garamond (as on her Instagram) + Mrs Saint Delafield (signature) + Work Sans.
- **Slogan policy:** only the client's own words from Instagram. Real bio slogan verbatim: "Ajudo-te a compreender o passado, ter paz com o futuro e a viver o presente".
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).
