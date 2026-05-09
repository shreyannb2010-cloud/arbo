# docs/SCENES.md — Seven Scene Specifications

Each scene is a full-viewport section. Scenes 1–6 are scroll-jacked (Framer Motion `useScroll`). Scene 7 is normal flow.

---

## Scene 1 — Hero

**Component:** `components/scenes/SceneHero.tsx`

**Purpose:** First impression. Brand identity. Establish the tree metaphor.

### Layout
- Full viewport, centred content, `#0D0B09` background
- `AmbientBackground.tsx` canvas layer behind everything (`z-0`)
- Content stack (`z-10`):
  1. Diamond eyebrow: `◆ COMING SOON ◆` in copper
  2. Copper header rule (60px wide, 1px, copper)
  3. Wordmark: **ARBO** — Playfair Display, `clamp(4rem, 8vw, 7rem)`, pale gold `#E8C882`
  4. Tagline: *"Money moves the world. Arbo moves you."* — DM Sans, body white 0.75 opacity
  5. Animated SVG knowledge tree (see below)
  6. Scroll hint: `◆ scroll to explore ◆` in muted copper, DM Sans, subtle bounce animation

### SVG Knowledge Tree
- Centred below tagline, `400px × 320px` viewBox
- Central trunk: vertical line, copper stroke, `stroke-width: 2`
- 6 branch nodes radiating outward: Personal Finance, Stock Markets, Corporate Finance, Banking, Entrepreneurship, Macro Economics
- Each node: small circle (`r=6`), copper fill, with label text in DM Sans 10px
- Branches animate in on mount: `strokeDasharray` / `strokeDashoffset` draw animation, staggered 0.15s each, total 1.8s
- After branches draw, nodes pulse gently (scale 1 → 1.15 → 1, infinite, staggered)
- **Do not use an SVG library.** Hand-code the paths with absolute coordinates.

### Entry Animation
- Wordmark: fade up from `y: 30`, `opacity: 0` → full, 0.8s, delay 0.2s
- Tagline: fade up, delay 0.5s
- Tree: begins drawing after 0.7s

---

## Scene 2 — Horizontal Clear

**Component:** `components/scenes/SceneTransition.tsx`

**Purpose:** Visual palette cleanser between hero and the coin morph. Creates cinematic breathing room.

### Behaviour
- As user scrolls from Scene 1 → Scene 3, this scene is the middle frame
- Background shifts from `#0D0B09` to a very slightly lighter charcoal (`#131210`) and back
- A single copper horizontal rule animates across the full viewport width (left to right, 0.5s)
- The tree from Scene 1 shrinks and fades out (`scale: 0.3, opacity: 0`) as this scene enters
- Optional: a single line of editorial text fades in: *"Finance, finally understood."* — Playfair Display italic, pale gold, centred

### Implementation Note
This scene has very low visual weight intentionally — it is a transition, not a destination.

---

## Scene 3 — Tree-to-Coin Morph

**Component:** `components/scenes/SceneMorph.tsx`

**Purpose:** Visual metaphor — knowledge becomes wealth. The tree transforms into a coin.

### Behaviour
- Scroll-driven: as user scrolls through this scene's range, the morph progresses 0% → 100%
- At 0%: the SVG knowledge tree is visible (same asset as Scene 1)
- At 50%: tree branches retract toward centre, trunk thickens
- At 100%: a gold coin SVG occupies the same space — circular, with a stylised tree engraved on it
- The coin then executes a **tumbling flip**: 3D `rotateY` 0 → 360deg, driven by `useSpring`, duration ~1s after morph completes

### Coin SVG
- Circle: `r=80`, stroke `#C87941`, `stroke-width: 3`, fill `rgba(200, 121, 65, 0.15)`
- Inner circle: `r=65`, stroke `#A0692E`, `stroke-width: 1`
- Engraved tree: simplified version of Scene 1 tree, stroke `#E8C882`, much thinner lines
- "ARBO" text around coin arc: DM Sans, 8px, `#E8C882`, using `<textPath>`

### Flanking Text
As the coin fully forms:
- Left: *"Every lesson"* fades in — Playfair Display italic
- Right: *"builds your wealth."* fades in — Playfair Display italic
- Both in pale gold, centred vertically with the coin

---

## Scene 4 — Globe

**Component:** `components/scenes/SceneGlobe.tsx`

**Purpose:** Finance is global. Arbo is for everyone.

### Three.js Globe
- Canvas mounted in this scene only (not a persistent canvas — init on scene enter, dispose on scene exit)
- Sphere geometry, `radius: 2`, `widthSegments: 64`, `heightSegments: 64`
- Material: `MeshPhongMaterial`, base colour `#1a1512`, wireframe overlay at `rgba(200, 121, 65, 0.3)`
- Ambient light: `#0D0B09`, intensity 0.5. Point light: `#C87941`, intensity 1.5, position `(5, 3, 5)`
- Globe auto-rotates: `rotation.y += 0.003` per frame
- On scroll into scene: globe fades in (`opacity 0 → 1`, 0.8s) and scales up (`scale 0.6 → 1`)

### Typewriter Text — Flanking
Split layout: globe centred, text columns left and right (or stacked on narrow viewports).

**Left column** — typewriter sequence (one at a time, 60ms per character):
```
"Financial freedom"
"starts with one lesson."
```

**Right column** — typewriter sequence (begins after left completes):
```
"Join thousands"
"building their financial future."
```

Typewriter cursor: `|` in copper, blink animation 0.8s.

### Layout
```
[LEFT TEXT]  [GLOBE]  [RIGHT TEXT]
```
Three equal columns, items centred vertically.

---

## Scene 5 — Wallet / Learning Tracks

**Component:** `components/scenes/SceneWallet.tsx`

**Purpose:** Show the depth of content — six learning tracks fanned out like cards in a wallet.

### CSS 3D Wallet
- Six cards, stacked and offset using CSS `perspective` and `rotateY` / `translateX` / `translateZ`
- Resting state: cards fanned like a hand of cards, each rotated ~12deg from the previous
- On scene enter (scroll-driven): cards "deal out" from a stacked deck to fanned position
- On hover over individual card: that card rises (`translateY: -20px`, `scale: 1.05`), others dim slightly

### Card Content (one per learning track)
Each card uses the glassmorphic elevated style. Content:
1. **Personal Finance** — "Budgeting · Debt · Tax · Retirement"
2. **Stock Markets** — "Equities · ETFs · Valuation · Portfolio"
3. **Corporate Finance** — "M&A · DCF · Capital Structure"
4. **Banking & Macro** — "Central Banks · Rates · Inflation"
5. **Entrepreneurship** — "Startup Finance · Cap Tables · Fundraising"
6. **Case Studies** — "Enron · GameStop · Berkshire Hathaway"

Card dimensions: `280px × 180px`. Each card has:
- Track number (`01` – `06`) in copper, Playfair Display, top-left
- Track title in pale gold, Playfair Display, 1.1rem
- Subtitle topics in muted white, DM Sans, 0.75rem
- A thin copper rule at the bottom

### Section Heading
Above the wallet:
```
◆ SIX TRACKS ◆
Everything finance. One platform.
```

---

## Scene 6 — News Feed

**Component:** `components/scenes/SceneNewsFeed.tsx`

**Purpose:** Show Arbo's live finance news feature — content tied to what you're learning.

### Layout: Newspaper Grid
- Three-column newspaper layout (CSS Grid)
- Left column: wide "lead story" card
- Centre + right: two narrower cards each

### Card Content (static demo data — no live API call)
Five hardcoded news items that demonstrate the feature convincingly:

```js
const NEWS_ITEMS = [
  {
    tag: "STOCK MARKETS",
    headline: "Fed Signals Pause as Inflation Cools for Third Consecutive Month",
    summary: "Arbo explains: When the Fed pauses rate hikes, bond prices rise and growth stocks typically rally. Here's why that matters for your portfolio.",
    time: "2h ago",
    size: "lead" // large card
  },
  {
    tag: "PERSONAL FINANCE",
    headline: "Credit Card Debt Hits Record $1.13 Trillion in the US",
    summary: "Arbo explains: The average APR is now 24.6%. We'll show you the debt avalanche method that clears this fastest.",
    time: "4h ago",
    size: "standard"
  },
  {
    tag: "ENTREPRENEURSHIP",
    headline: "Sequoia Leads $200M Series B for Climate Fintech",
    summary: "Arbo explains: What a Series B means, how VC dilution works, and what a term sheet actually says.",
    time: "5h ago",
    size: "standard"
  },
  {
    tag: "MACRO",
    headline: "Dollar Weakens as Treasury Yields Fall on Jobs Data Miss",
    summary: "Arbo explains: The forex-bond-equity triangle — why these three always move together.",
    time: "6h ago",
    size: "standard"
  },
  {
    tag: "BANKING",
    headline: "ECB Holds Rates at 4% Amid Eurozone Growth Concerns",
    summary: "Arbo explains: Central bank independence and why politicians can't just order rate cuts.",
    time: "8h ago",
    size: "standard"
  }
]
```

### Card Style
- Tag: DM Sans uppercase, 0.65rem, letter-spacing 0.1em, coloured by track (copper for markets, brass for macro, etc.)
- Headline: Playfair Display, 1rem–1.2rem for lead
- "Arbo explains:" — this text always in copper, italic DM Sans — key brand element
- Summary: DM Sans, 0.85rem, muted white
- Time: DM Sans, 0.7rem, muted

### Section Heading
```
◆ FINANCE NEWS ◆
Tied to what you're learning.
```

---

## Scene 7 — Waitlist CTA

**Component:** `components/scenes/SceneCTA.tsx`

**Purpose:** Convert. This is the only goal of this scene.

**Note:** This scene is normal document flow — scroll-jacking ends before this scene. The user naturally scrolls to it.

### Layout
- Full viewport, centred
- `AmbientBackground.tsx` still rendering behind

### Content Stack
1. Diamond eyebrow: `◆ EARLY ACCESS ◆` in copper
2. Copper rule
3. Heading: **"Be first."** — Playfair Display, `clamp(3rem, 6vw, 5rem)`, pale gold
4. Subheading: *"Join the waitlist. Free forever."* — DM Sans, body white
5. Email input + submit button (inline, side by side on desktop)
6. Social proof line: `◆ 0 people already waiting ◆` — update this number manually before launch

### Email Input
```
[ your@email.com                    ] [ JOIN WAITLIST → ]
```
- Input: glassmorphic style, `border: 1px solid rgba(200, 121, 65, 0.3)`, placeholder in muted copper
- Button: solid copper `#C87941`, DM Sans 500, pulsing glow animation
- On submit: inserts email to Supabase `waitlist` table (column: `email`, `created_at`)
- Success state: input/button replaced by: `◆ You're on the list. ◆` in pale gold, Playfair italic
- Error state: red-tinted message, DM Sans, below the input

### Supabase Integration
```ts
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js'
export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// In SceneCTA.tsx
const { error } = await supabase.from('waitlist').insert({ email })
```

Environment variables needed:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

### Footer
Below CTA, small and minimal:
- `© 2025 Arbo. All rights reserved.` — DM Sans, 0.75rem, muted
- Social: Instagram icon linking to Arbo Instagram handle
