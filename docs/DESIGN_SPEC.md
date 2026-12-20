# DESIGN_SPEC.md — AniChart Reference Study & KDramaCal Visual System

> **Approval Notice:** Per project rules, the final brand color palette, typography pairing, and brand mark remain **pending user approval**. This document records the AniChart UX study, core design principles, token architecture, and concrete candidate proposals for selection before Phase 2 UI build-out.

---

## 1. AniChart Reference Analysis (`https://anichart.net/`)

### Observed UX Strengths Worth Adapting
1. **Immediate Chart Utility:** Landing straight into actionable seasonal cards without marketing fluff or hero banners pushing content below the fold.
2. **Year & Season Navigation:** Prominent top-level switcher for `Winter / Spring / Summer / Fall` plus `Archive` and `Airing` calendar views, allowing effortless movement across timelines.
3. **High-Density Poster Cards:** Crisp 2:3 cover artwork paired with compact metadata (title, studio/network, episode count, next-episode countdown, genre pills) so users can scan 12–20 titles rapidly.
4. **Grid vs. List View Flexibility:** Visual poster browsing for discovery alongside tighter tabular/list layouts for rapid schedule scanning.
5. **Inline Airing Countdowns:** Real-time countdown badges directly on currently airing cards immediately answer *"when is the next episode?"*.
6. **Lightweight Personal Filtering:** One-click status highlighting/filtering directly on cards without forcing page reloads.
7. **Dark-First Contrast for Artwork:** Deep slate/charcoal surfaces allow vibrant drama posters to stand out cleanly with low eye strain.

### Key Divergences for KDramaCal
| Dimension | AniChart (Anime) | KDramaCal (Korean Dramas) |
| :--- | :--- | :--- |
| **Primary Entry** | Seasonal chart first | **Today & Episode Calendar first**, with Seasonal Charts as a co-equal core view |
| **Release Cadence** | Mostly 1 ep/week | Multi-ep/week (Mon–Tue, Fri–Sat, etc.), full-season drops, split parts, specials, `TBA` |
| **Origin Metadata** | Animation studio & source (Manga/LN) | **Network / OTT platform** (tvN, JTBC, Netflix, Disney+, TVING) + **Korean Hangul title** + **Lead cast** |
| **Ratings/Scores** | Heavily AniList-score driven | Avoid fabricated scores; highlight **schedule verification status** and transparent KDramaCal interest counts |
| **Theme Support** | Dark-first | **Both Dark and Light themes** supported cleanly via semantic design tokens |

---

## 2. Visual Direction & Guardrails

### Desired Aesthetic
- **Editorial Fan Utility:** Sharp, high-craft, information-forward interface reminiscent of modern editorial calendars and curated cultural indexes.
- **Poster-Respecting Layouts:** Consistent 2:3 poster aspect ratios (`aspect-[2/3]`), clean image framing, zero AI face alteration.
- **Bilingual Typography Harmony:** Clean pairing between Latin UI fonts and Korean Hangul (`Pretendard` or `Noto Sans KR`) so Korean titles look intentional rather than system-fallback awkward.

### Explicitly Forbidden Patterns
- Generic SaaS/AI-generated bento dashboards with glowing gradients.
- Excessive border-radius pill bloat or oversized empty whitespace.
- Emoji-driven navigation icons (`🔥`, `📅`, `📺`) — use crisp custom/Lucide monochrome vector icons instead.
- Netflix-style horizontal carousel walls that hide schedule data.
- Gratuitous spring animations or layout-shifting hover expansions.

---

## 3. Proposed Brand & Color Palette Candidates (Pending Approval)

All palettes define both **Dark Theme** (default candidate for late-night drama browsing) and **Light Theme** (crisp editorial daylight mode) using semantic tokens in `packages/design-tokens`.

### Candidate A (Recommended): *Seoul Ink & Celadon*
Inspired by Korean celadon ceramics, ink typography, and crisp broadcast telemetry.
- **Dark Surfaces:** Background `#0E1116`, Elevated Card `#161B22`, Subtle Border `#262D38`
- **Light Surfaces:** Background `#F7F7F5`, Elevated Card `#FFFFFF`, Subtle Border `#E4E6EB`
- **Primary Accent:** Celadon Teal `#2AA198` (Dark: `#38C6BA`) — calm, distinctive, non-generic
- **Secondary / Highlighted Drama Accent:** Warm Persimmon `#E86A42` (used for `Interested` badge/star and live episode indicators)
- **Status Semantics:**
  - Confirmed / Airing: `#22C55E` (muted emerald)
  - Delayed / Estimated: `#F59E0B` (amber)
  - Cancelled: `#EF4444` (crimson)
  - TBA: `#64748B` (slate)

### Candidate B: *Midnight Slate & Cobalt*
Closer to AniChart's cool blue-slate familiarity, paired with warm gold highlights.
- **Dark Surfaces:** `#111622` / `#182030` / `#263147`
- **Light Surfaces:** `#F5F7FA` / `#FFFFFF` / `#DCE2EC`
- **Primary Accent:** Electric Cobalt `#3B82F6`
- **Highlight Accent:** Warm Amber `#F59E0B`

---

## 4. Proposed Typography Pairing (Pending Approval)

- **Display & UI (Latin):** `Plus Jakarta Sans` or `Inter` (clean geometric legibility at compact 12px–14px metadata sizes).
- **Korean Hangul Fallback / Paired Font:** `Noto Sans KR` or `Pretendard` (matched stroke weight and baseline alignment).
- **Monospace / Timestamps / Episode Numbers:** `JetBrains Mono` or tabular numerals (`font-variant-numeric: tabular-nums`) so `21:20 KST`, `EP 08`, and countdown timers align cleanly in calendar columns and list views.

---

## 5. Design Token Architecture (`packages/design-tokens`)

Tokens will be exported in platform-agnostic JSON/TS form and consumed by both Tailwind CSS (`apps/web`) and React Native StyleSheet/NativeWind (`apps/mobile`):
- **Colors (Semantic):** `bg.canvas`, `bg.surface`, `bg.elevated`, `border.subtle`, `border.strong`, `text.primary`, `text.secondary`, `text.muted`, `accent.primary`, `accent.highlight`, `status.confirmed`, `status.estimated`, `status.delayed`, `status.cancelled`, `status.tba`
- **Spacing Scale:** `4, 8, 12, 16, 20, 24, 32, 48, 64` (4px base grid)
- **Radii:** Sharp/controlled (`xs: 4px`, `sm: 6px`, `md: 8px`, `lg: 12px`) — avoiding bubbly `24px+` containers
- **Typography Scale:** `xs (11px)`, `sm (12px)`, `base (14px)`, `md (16px)`, `lg (18px)`, `xl (22px)`, `2xl (28px)`
- **Breakpoints (Web):** `sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`, `2xl: 1440px`

---

## 6. Key Component Specs (Cross-Platform)

1. **Drama Poster Card (Grid):** 2:3 poster image, top-left status/pattern badge (e.g., `SAT–SUN` or `FULL DROP`), top-right `Interested` bookmark/star button, countdown pill when airing next, primary title (2-line clamp), Korean title (1-line subtle), network + premiere/episode count footer. Hover/tap reveals concise genre/cast/synopsis preview or navigates to `/drama/[slug]`.
2. **Compact Drama List Item (List):** 48x72 thumbnail, title + Korean title, status badge, network, schedule pattern, premiere date, genres, next episode time, and inline `Interested` button.
3. **Episode Release Item (Today & Calendar):** Poster thumbnail, `EP X` monospace badge, local time (or `TBA`), status pill (`Confirmed`, `Delayed`, `Cancelled`), drama title, network, and `Interested` indicator.
4. **Calendar Day Cell / Column:** Day header (`Mon Dec 21`), today highlight border, sorted chronological list of `Episode Release Items`, plus dedicated `Time TBA` section at the bottom of the day.
