# docs/DESIGN.md — Design System

## Aesthetic Direction

**"Old money meets new technology."**

The Arbo waitlist page should feel like a Bloomberg terminal crossed with a luxury watch brand. Deep charcoal base, copper and brass accents, with glimmers of pale gold. Dense, editorial, and alive — not airy or soft.

The user should feel like they've discovered something serious and premium, not a generic startup landing page.

---

## Colour Palette

| Name       | Hex / Value                       | Usage                                      |
|------------|-----------------------------------|--------------------------------------------|
| Base       | `#0D0B09`                         | Page background, never pure black          |
| Copper     | `#C87941`                         | Primary accent, CTAs, highlights           |
| Brass      | `#A0692E`                         | Secondary accent, borders, hover states    |
| Pale Gold  | `#E8C882`                         | Display text on dark, premium shimmer      |
| Glass      | `rgba(200, 121, 65, 0.08)`        | Card backgrounds                           |
| Glass border | `rgba(200, 121, 65, 0.15)`      | Card borders                               |
| Body text  | `rgba(255, 255, 255, 0.75)`       | All body copy                              |
| Muted text | `rgba(255, 255, 255, 0.4)`        | Labels, captions, secondary info           |

---

## Typography

### Display Font: Playfair Display
- All `<h1>`, `<h2>`, scene titles, hero wordmark
- Load via `next/font/google`
- Use italic variant for emphasis (Playfair italic is exceptional)
- Letter spacing: tight (`-0.02em`) for headings

### Body Font: DM Sans
- All body copy, labels, button text, form inputs
- Weight 300 for body, 500 for labels/buttons
- Letter spacing: `0.02em` for uppercase labels

### Scale
```
Hero wordmark:    clamp(4rem, 8vw, 7rem)   — Playfair Display, pale gold
H2 scene titles:  clamp(2.5rem, 4vw, 3.5rem) — Playfair Display
Body:             1rem / 1.6 line-height   — DM Sans
Label/eyebrow:    0.75rem uppercase, DM Sans, letter-spacing 0.12em
```

---

## Glassmorphic Card Style

All glass cards use this exact pattern:
```css
background: rgba(200, 121, 65, 0.08);
border: 1px solid rgba(200, 121, 65, 0.15);
backdrop-filter: blur(12px);
-webkit-backdrop-filter: blur(12px);
border-radius: 12px;
```

For elevated cards (scene 5 wallet):
```css
background: rgba(200, 121, 65, 0.12);
border: 1px solid rgba(200, 121, 65, 0.25);
box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(200, 121, 65, 0.1);
```

---

## Recurring UI Motifs

### Copper Header Rule
A 1px horizontal line in copper (`#C87941`) above section headings, 60px wide, centered.
```jsx
<div className="w-15 h-px bg-copper mx-auto mb-6" />
```

### Diamond Eyebrow Separator
Used between eyebrow label and main heading:
```
◆ EYEBROW TEXT ◆
```
Font: DM Sans, 0.75rem, uppercase, `#C87941`, letter-spacing 0.12em.

### Pulsing CTA Glow
The primary CTA button has an animated pulse:
```css
animation: pulse-glow 2s ease-in-out infinite;

@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 20px rgba(200, 121, 65, 0.4); }
  50% { box-shadow: 0 0 50px rgba(200, 121, 65, 0.7), 0 0 80px rgba(200, 121, 65, 0.3); }
}
```

### Ambient Particle Background
- Component: `components/AmbientBackground.tsx`
- Pure canvas API — no library
- 80–120 particles, copper/brass/pale-gold colours only
- Very slow drift, opacity 0.1–0.3 — subtle, never distracting
- Fixed position, `z-index: 0`, pointer-events none
- Rendered once at mount, never re-initialised on scroll

---

## Scroll Behaviour

- Page uses a **scroll-jacked** model for scenes 1–6
- `overflow: hidden` on `<html>` and `<body>`
- A single `useScroll` Framer Motion hook drives all scene transitions
- Each scene occupies `100vh` of scroll progress
- Scene 7 (CTA) is normal document flow after scroll-jacking ends
- Smooth scroll easing: `[0.76, 0, 0.24, 1]` cubic bezier

---

## Animation Principles

- **Never animate purely for decoration.** Every animation should reinforce the brand story.
- **Spring physics** for interactive elements (Framer Motion `spring` type)
- **Ease-in-out** for scroll-driven transforms
- **Duration:** 0.6s for most transitions, 1.2s for scene changes
- **Stagger:** 0.08s between sibling elements entering
- **Copper shimmer:** Subtle `background-position` animation on gradient text, 3s loop
