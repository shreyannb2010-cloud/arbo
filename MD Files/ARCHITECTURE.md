# docs/ARCHITECTURE.md — File Structure & Component Map

## Directory Structure

```
/
├── app/
│   ├── layout.tsx          # Root layout — font loading, metadata, global styles
│   ├── page.tsx            # Landing page — orchestrates all 7 scenes
│   └── globals.css         # Tailwind base + custom CSS (keyframes, scrollbar hide)
│
├── components/
│   ├── AmbientBackground.tsx   # Canvas particle system — fixed behind everything
│   ├── scenes/
│   │   ├── SceneHero.tsx       # Scene 1: Hero + animated SVG tree
│   │   ├── SceneTransition.tsx # Scene 2: Horizontal clear / palette reset
│   │   ├── SceneMorph.tsx      # Scene 3: Tree-to-coin morph + tumbling flip
│   │   ├── SceneGlobe.tsx      # Scene 4: Three.js globe + typewriter text
│   │   ├── SceneWallet.tsx     # Scene 5: CSS 3D wallet with 6 track cards
│   │   ├── SceneNewsFeed.tsx   # Scene 6: Newspaper-layout news feed
│   │   └── SceneCTA.tsx        # Scene 7: Waitlist email capture
│   └── ui/
│       ├── CopperRule.tsx      # Reusable copper 1px horizontal rule
│       ├── DiamondEyebrow.tsx  # Reusable ◆ LABEL ◆ eyebrow component
│       └── GlassCard.tsx       # Reusable glassmorphic card wrapper
│
├── lib/
│   └── supabase.ts         # Supabase client (email insert only)
│
├── public/
│   └── (static assets if needed)
│
├── docs/
│   ├── DESIGN.md
│   ├── SCENES.md
│   ├── ARCHITECTURE.md     (this file)
│   └── PLAN.md
│
└── CLAUDE.md               # Session entry point
```

---

## app/page.tsx — Scroll Orchestration

The root page is responsible for:
1. Setting up `useScroll` from Framer Motion on a container ref
2. Passing `scrollYProgress` down to scenes that need it
3. Rendering all 7 scene components in order
4. Managing the total scroll height (scenes 1–6 = `600vh`, scene 7 = `100vh`)

```tsx
// Conceptual structure — not copy-paste code
<ScrollContainer ref={containerRef}>    {/* overflow hidden, height 700vh */}
  <StickyViewport>                       {/* position sticky, height 100vh */}
    <AmbientBackground />                {/* z-0, fixed */}
    <SceneHero progress={scene1Progress} />
    <SceneTransition progress={scene2Progress} />
    <SceneMorph progress={scene3Progress} />
    <SceneGlobe progress={scene4Progress} />
    <SceneWallet progress={scene5Progress} />
    <SceneNewsFeed progress={scene6Progress} />
  </StickyViewport>
  <SceneCTA />                           {/* normal flow, after sticky section */}
</ScrollContainer>
```

Each scene receives a `progress` prop: a `MotionValue<number>` from 0 to 1 representing scroll progress through that scene's portion of the total scroll range.

---

## Scroll Progress Mapping

Total scroll-jacked height: `600vh` (scenes 1–6, 100vh each)

Use `useTransform` to derive per-scene progress:
```ts
const scene1Progress = useTransform(scrollYProgress, [0, 0.167], [0, 1])
const scene2Progress = useTransform(scrollYProgress, [0.167, 0.333], [0, 1])
const scene3Progress = useTransform(scrollYProgress, [0.333, 0.5], [0, 1])
const scene4Progress = useTransform(scrollYProgress, [0.5, 0.667], [0, 1])
const scene5Progress = useTransform(scrollYProgress, [0.667, 0.833], [0, 1])
const scene6Progress = useTransform(scrollYProgress, [0.833, 1.0], [0, 1])
```

---

## AmbientBackground.tsx

- `position: fixed`, `inset: 0`, `z-index: 0`, `pointer-events: none`
- Canvas fills viewport via `window.innerWidth` / `window.innerHeight`
- 100 particles initialised on mount, never re-initialised
- Each particle:
  - `x, y`: random initial position
  - `vx, vy`: very slow velocity (`±0.15` max)
  - `radius`: 1–3px
  - `opacity`: 0.1–0.3
  - `color`: randomly selected from `['#C87941', '#A0692E', '#E8C882']`
- Animation loop: `requestAnimationFrame`, wrap-around at viewport edges
- On unmount: cancel animation frame

---

## Shared UI Components

### CopperRule.tsx
```tsx
// A 60px-wide, 1px-tall horizontal rule in copper
// Props: className?: string
export function CopperRule({ className }: { className?: string }) {
  return <div className={`w-15 h-px bg-[#C87941] mx-auto ${className}`} />
}
```

### DiamondEyebrow.tsx
```tsx
// ◆ LABEL TEXT ◆ in copper, uppercase, letter-spaced
// Props: children: string, className?: string
```

### GlassCard.tsx
```tsx
// Glassmorphic card wrapper
// Props: children, className, elevated?: boolean
// elevated=true uses the stronger shadow style
```

---

## lib/supabase.ts

```ts
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)
```

Supabase `waitlist` table schema:
```sql
create table waitlist (
  id uuid primary key default gen_random_uuid(),
  email text not null unique,
  created_at timestamptz default now()
);
```

---

## Dependencies to Install

```bash
npm install framer-motion three @types/three @supabase/supabase-js
```

Fonts loaded via `next/font/google` in `app/layout.tsx` — no separate install needed.

---

## Environment Variables

Required in `.env.local`:
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

---

## What NOT to Create

Do not create or scaffold:
- `/app/dashboard/` or any route other than `/`
- `/app/api/` routes (direct Supabase client insert is sufficient)
- Auth middleware (`middleware.ts`)
- Any Clerk-related files
- Zustand store
- Any Supabase table other than `waitlist`
