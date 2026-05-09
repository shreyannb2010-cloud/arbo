# docs/PLAN.md — Build Sequence

## How to Use This File

Work through phases in order. Do not jump ahead. At the end of each phase, pause and confirm with the user before continuing.

Each phase should result in visually verifiable output — the user will check the browser before you proceed.

---

## Phase 0 — Foundation (do first, always)

**Goal:** Working Next.js 15 page with correct global styles, fonts loaded, and AmbientBackground canvas running.

Tasks:
- [ ] Confirm `next.config.ts`, `tailwind.config.ts`, and `tsconfig.json` are correct for Next.js 15 App Router
- [ ] `app/globals.css`: add `html, body { overflow-x: hidden; background: #0D0B09; }`, hide scrollbar CSS, define keyframes for `pulse-glow`
- [ ] `app/layout.tsx`: load Playfair Display + DM Sans via `next/font/google`, set metadata (`title: "Arbo — Coming Soon"`, description)
- [ ] `components/AmbientBackground.tsx`: implement particle canvas (see ARCHITECTURE.md spec)
- [ ] `app/page.tsx`: render `<AmbientBackground />` on a `#0D0B09` full-viewport page, confirm particles visible in browser
- [ ] Install dependencies: `framer-motion`, `three`, `@types/three`, `@supabase/supabase-js`

**Checkpoint:** Browser shows `#0D0B09` background with slow-drifting copper particles. ✓

---

## Phase 1 — Hero Scene

**Goal:** Scene 1 fully implemented and looking production-quality.

Tasks:
- [ ] `components/ui/CopperRule.tsx`
- [ ] `components/ui/DiamondEyebrow.tsx`
- [ ] `components/ui/GlassCard.tsx`
- [ ] `components/scenes/SceneHero.tsx`: eyebrow, rule, wordmark, tagline, SVG tree, scroll hint
- [ ] SVG tree: all 6 branches hand-coded, draw animation on mount, node pulse after draw
- [ ] Entry animations: wordmark + tagline fade up, staggered

**Checkpoint:** Hero scene renders correctly. Wordmark in pale gold Playfair Display. Tree draws itself. Particles behind. ✓

---

## Phase 2 — Scroll Infrastructure + Scenes 2–3

**Goal:** Scroll-jacking working. Scenes 1–3 transition correctly.

Tasks:
- [ ] `app/page.tsx`: set up scroll container (`600vh` height), sticky viewport, `useScroll`, per-scene `useTransform` progress values
- [ ] `components/scenes/SceneTransition.tsx`: copper rule sweep, editorial text fade
- [ ] `components/scenes/SceneMorph.tsx`: tree retraction, coin SVG, tumbling flip
- [ ] Verify scroll progress drives all transforms smoothly

**Checkpoint:** Scrolling through scenes 1–3 is smooth and cinematic. Morph is satisfying. ✓

---

## Phase 3 — Globe Scene

**Goal:** Scene 4 — Three.js globe with typewriter text working.

Tasks:
- [ ] `components/scenes/SceneGlobe.tsx`: Three.js canvas mount/dispose lifecycle
- [ ] Globe geometry, material, lighting, rotation
- [ ] Fade + scale in on scene enter
- [ ] Left typewriter sequence
- [ ] Right typewriter sequence (starts after left)
- [ ] Cursor blink

**Checkpoint:** Globe renders, rotates, typewriter text plays in sequence. No Three.js console errors. ✓

---

## Phase 4 — Wallet Scene

**Goal:** Scene 5 — CSS 3D wallet with 6 fanned cards.

Tasks:
- [ ] `components/scenes/SceneWallet.tsx`: CSS perspective container
- [ ] 6 glassmorphic cards with correct content
- [ ] Fan-out deal animation on scene enter (scroll-driven)
- [ ] Hover: card rises, others dim
- [ ] Section heading with eyebrow

**Checkpoint:** Cards fan out on scroll. Hover works. Cards look premium. ✓

---

## Phase 5 — News Feed Scene

**Goal:** Scene 6 — newspaper layout news feed.

Tasks:
- [ ] `components/scenes/SceneNewsFeed.tsx`: CSS Grid newspaper layout
- [ ] 5 hardcoded news items (from SCENES.md)
- [ ] Lead card (large left column)
- [ ] 4 standard cards (right columns)
- [ ] "Arbo explains:" text in copper italic on every card
- [ ] Section heading with eyebrow
- [ ] Staggered fade-in on scene enter

**Checkpoint:** Layout looks like a premium financial newspaper. "Arbo explains:" branding clear. ✓

---

## Phase 6 — CTA Scene + Supabase

**Goal:** Scene 7 — waitlist capture fully functional.

Tasks:
- [ ] `lib/supabase.ts`: Supabase client
- [ ] `components/scenes/SceneCTA.tsx`: heading, subheading, email form, social proof line
- [ ] Form: glassmorphic input + copper pulsing button, inline layout
- [ ] Supabase insert on submit
- [ ] Success state: pale gold "You're on the list." message
- [ ] Error state: DM Sans error message
- [ ] Footer: copyright + Instagram link

**Checkpoint:** Email submits to Supabase. Success/error states work. Page feels complete. ✓

---

## Phase 7 — Polish Pass

**Goal:** Holistic review and refinement.

Tasks:
- [ ] Full scroll-through: timing, easing, any jank
- [ ] Typography: consistent scale, correct fonts rendering
- [ ] Colour: no off-palette colours anywhere
- [ ] Ambient particles: not too prominent, not invisible
- [ ] Console: zero errors and zero warnings
- [ ] Performance: no unnecessary re-renders (check with React DevTools)
- [ ] Vercel deploy: confirm production build works (`npm run build` passes)

**Checkpoint:** Page is production-ready. Deployable. ✓

---

## Absolute Rules

1. **Never skip a phase checkpoint.** Show the user before proceeding.
2. **Never build app features.** If a task would add anything beyond the landing page, stop and ask.
3. **One component per file.** No multi-export component files.
4. **All colours from the locked palette.** No arbitrary Tailwind colour classes like `text-yellow-400`.
5. **No `// TODO` comments left in final code.**
