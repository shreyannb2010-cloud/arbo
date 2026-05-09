# CLAUDE.md — Arbo Waitlist Page

## Session Protocol

Read these files in order before writing any code:
1. `CLAUDE.md` (this file)
2. `docs/DESIGN.md`
3. `docs/SCENES.md`
4. `docs/ARCHITECTURE.md`
5. `docs/PLAN.md`

After reading all five, confirm your understanding and **wait for approval before writing any code.**

---

## Project in One Sentence

Build a cinematic, scroll-jacked waitlist landing page for **Arbo** — a gamified finance education web app (Duolingo for finance). The page is a seven-scene scroll experience. Nothing else is in scope.

---

## What Is and Isn't In Scope

**IN SCOPE — Waitlist page only:**
- All seven scroll scenes (see `docs/SCENES.md`)
- Email capture (Supabase `waitlist` table insert)
- Animations: Framer Motion, Three.js, SVG, canvas
- Responsive: desktop only for now — mobile deferred

**OUT OF SCOPE — Do not build, scaffold, or mention:**
- App authentication (Clerk)
- User accounts or profiles
- Knowledge tree app logic
- Lesson player
- XP / streak / gamification systems
- Supabase RLS, pgvector, or any table other than `waitlist`
- Stripe / payments
- Any page other than `/` (the landing page)

---

## Stack

- **Framework:** Next.js 15 (App Router)
- **Styling:** Tailwind CSS
- **Animation:** Framer Motion + Three.js (scene 4) + canvas API (ambient background)
- **Database:** Supabase (waitlist email capture only)
- **Fonts:** Playfair Display (display) + DM Sans (body) — load via `next/font/google`

---

## Design System (Locked — Do Not Deviate)

```
BASE:       #0D0B09
COPPER:     #C87941
BRASS:      #A0692E
PALE GOLD:  #E8C882
GLASS:      rgba(200, 121, 65, 0.08)
```

- Playfair Display → all headings, display text, hero wordmark
- DM Sans → all body copy, labels, UI text
- Glassmorphic cards: `background: rgba(200, 121, 65, 0.08)`, `border: 1px solid rgba(200, 121, 65, 0.15)`, `backdrop-filter: blur(12px)`
- Copper glow: `box-shadow: 0 0 40px rgba(200, 121, 65, 0.3)`

Full design details in `docs/DESIGN.md`.

---

## Key Principles

1. **No placeholders.** Every scene must be implemented — no `// TODO` blocks.
2. **No generic aesthetics.** This page should feel like a premium fintech brand, not a template.
3. **Framer Motion for all transitions and scroll choreography.**
4. **Never touch files outside `/app`, `/components`, `/lib`, `/public`.**
5. **Keep components small and single-purpose.** One file per scene component.
6. **All scene components live in `/components/scenes/`.** Shared UI in `/components/ui/`.
