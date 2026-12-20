# FRONTEND_SPEC.md — Website Architecture & UI Specification

**Application:** `apps/web`  
**Stack:** Next.js (App Router), React, TypeScript, Tailwind CSS  
**Shared Dependencies:** `@kdramacal/types`, `@kdramacal/validation`, `@kdramacal/api-client`, `@kdramacal/design-tokens`, `@kdramacal/shared`

---

## 1. Website Routes

| Route | Rendering Strategy | Purpose |
| :--- | :--- | :--- |
| `/` | SSR + dynamic client timezone hydration | **Today** homepage: today's releases, upcoming premieres, popular airing, recently added, quick season links |
| `/calendar` | SSR shell + URL-param driven interactive view | **Calendar** hub (`?view=daily\|weekly\|monthly&date=YYYY-MM-DD&interested=true&genre=...`) |
| `/seasons` | Redirect / current season SSR | Redirects or renders current meteorological season |
| `/seasons/[year]/[season]` | SSR + shareable URL filters (`?view=grid\|list&status=...&network=...`) | **Seasonal Chart** (`winter`, `spring`, `summer`, `autumn`) |
| `/upcoming` | SSR + URL filters | **Upcoming Dramas** with verification badges & official trailers |
| `/trending` | SSR (ISR/short cache) | **Trending & Rankings** with transparent source disclosures |
| `/browse` | SSR + URL query facets + debounced search | **Browse & Search** by genre, actor, year, status, network, English/Korean title |
| `/drama/[slug]` | SSR (SEO metadata + JSON-LD) | **Drama Detail**: full metadata, cast, release schedule, countdown, related dramas |
| `/actor/[slug]` | SSR (SEO metadata) | **Actor Detail**: filmography on KDramaCal |
| `/my-list` | Client-hydrated + API batch fetch | **Personal Highlights** stored in localStorage |
| `/admin/**` | Protected client/server routes (noindex) | **Admin Dashboard** (see `ADMIN_SPEC.md`) |

---

## 2. Reusable Component Architecture

Located in `apps/web/src/components/`:
- `layout/`: `SiteHeader`, `MainNav`, `MobileDrawer`, `TimezoneSelector`, `ThemeToggle`, `SiteFooter`
- `drama/`: `DramaPosterCard`, `DramaCompactRow`, `DramaGridListContainer`, `InterestToggleButton`, `SchedulePatternBadge`, `VerificationBadge`, `NextEpisodeCountdown`, `TrailerModal`
- `calendar/`: `EpisodeReleaseRow`, `DailyAgendaView`, `WeeklyCalendarGrid` (Mon–Sun), `MonthlyCalendarGrid`, `CalendarViewSwitcher`
- `discovery/`: `SeasonSelectorBar`, `GridListSwitcher`, `FilterPanel`, `SortSelect`, `DebouncedSearchInput`, `PaginationControls`
- `feedback/`: `EmptyState`, `SkeletonCard`, `SkeletonRow`, `ErrorBanner`, `ConfirmDialog`

---

## 3. State Management & Data Fetching

1. **URL as Source of Truth for Discovery State:** Active calendar view, selected date, season filters, sort order, grid/list mode, and search queries live in URL search params so every view is bookmarkable, shareable, and preserves browser Back/Forward history.
2. **Server Components + Typed API Client:** Public SSR pages fetch canonical data from `services/api` via `@kdramacal/api-client` for fast initial paint and SEO.
3. **Client Preferences Store (Local Persistence):**
   - `kdramacal.highlights`: Array/map of highlighted drama IDs + timestamps (persisted in `localStorage`, synced across tabs via `storage` event).
   - `kdramacal.preferences`: `{ timezoneMode: 'auto' | 'manual', timezone: string, theme: 'dark' | 'light' | 'system', seasonView: 'grid' | 'list' }`.
   - Optional anonymous telemetry ping (if user consents or via anonymous client ID) to `POST /api/v1/highlights` only for aggregate highlight counts — never blocking offline/local persistence.
4. **Timezone Hydration Rule:** Server renders canonical UTC ISO strings; client converts to user's resolved IANA timezone (`Intl.DateTimeFormat().resolvedOptions().timeZone` or manual override) without hydration mismatch warnings (using deterministic UTC fallback or lightweight client time formatter).

---

## 4. SEO, Accessibility & Performance Requirements

- **SEO:** Dynamic `generateMetadata()` on `/drama/[slug]`, `/seasons/[year]/[season]`, `/actor/[slug]`, OpenGraph poster tags, canonical URLs, `sitemap.xml`, `robots.txt` (disallowing `/admin`).
- **Accessibility:** Full keyboard navigation for tabs, dropdowns, calendar day cells, and interest toggles; ARIA labels on icon-only controls; WCAG AA contrast in both Dark and Light themes.
- **Image Optimization:** `next/image` with explicit `width`/`height` or `aspect-[2/3]` containers to eliminate Cumulative Layout Shift (CLS = 0), lazy loading below the fold, clean fallback placeholder when a drama has no verified poster yet.
- **Zero Fake UI:** Every visible filter, button, sort option, and link must be wired to real behavior or omitted until implemented.
