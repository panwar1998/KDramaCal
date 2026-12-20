# PRODUCT_SPEC.md — KDramaCal Product Specification

**Product Name:** KDramaCal  
**Tagline:** *Never miss an episode.*  
**Category:** Korean drama discovery, release calendar, and personal interest tracking.  
**Non-Goals:** Video streaming, episode hosting, piracy links, unauthorized embeds, or fabricated popularity/schedule data.

---

## 1. Core Questions KDramaCal Answers

Every screen and endpoint exists to answer one or more of these fan questions quickly and accurately:
1. What Korean dramas are releasing **today**?
2. Which episodes are releasing **this week** (Monday–Sunday)?
3. What **premieres** are coming **this month**?
4. Which dramas are coming in the **next season** (Winter, Spring, Summer, Autumn)?
5. What is **currently airing**?
6. When does the **next episode** release in **my local timezone**?
7. Which dramas am **I interested in**?
8. What is **trending** or **most anticipated** (with transparent metric provenance)?

---

## 2. Target Audience & Personas

- **Active Weekly Watcher:** Follows 3–8 currently airing K-dramas across different broadcast days (Mon–Tue, Wed–Thu, Fri–Sat, Sat–Sun) and streaming drops; needs a local-timezone calendar filtered to *My List*.
- **Seasonal Explorer:** Browses upcoming and past seasons (`Spring 2026`, `Winter 2027`) in AniChart-style poster grids and compact lists to plan what to watch next.
- **International Fan:** Lives outside Korea (`Asia/Seoul` / KST) and needs automatic local timezone conversion, Hangul + romanized/English titles, and official platform labels (tvN, JTBC, KBS2, SBS, MBC, Netflix, Disney+, TVING, Coupang Play, Wavve, etc.).
- **Editorial Administrator:** Curates drama metadata, confirms official broadcaster schedules, handles delays/cancellations, and reviews incoming automated metadata proposals.

---

## 3. Navigation & Information Architecture

### Website Primary Navigation
1. **Today** (`/`) — Calendar-first landing page.
2. **Calendar** (`/calendar`) — Daily, Weekly (Mon–Sun), and Monthly views.
3. **Seasons** (`/seasons` and `/seasons/[year]/[season]`) — Seasonal discovery charts (Grid & List).
4. **Upcoming** (`/upcoming`) — Upcoming premieres with schedule verification status.
5. **Trending** (`/trending`) — Transparently sourced rankings.
6. **Browse** (`/browse`) — Multi-facet discovery (genre, actor, year, status, network/platform, search).
7. **My List** (`/my-list`) — Anonymous persistent highlighted dramas.

*(Protected `/admin` route is separated from consumer navigation and accessible only to authenticated staff.)*

### Mobile Primary Navigation
- **Bottom Tab Bar (5 tabs):**
  1. `Today`
  2. `Calendar`
  3. `Seasons`
  4. `Browse` (includes Search, Upcoming & Trending entry points)
  5. `My List` (includes Preferences / Timezone settings)
- Stack routes for `Drama Detail`, `Actor Detail`, `Upcoming`, `Trending`, and `Search`.

---

## 4. Feature Specifications

### A. Homepage — Today
- **Hero / Focus Strip:** Today's date in user's local timezone + quick timezone indicator (`Auto: <IANA TZ>` with manual override).
- **Today's Episode Releases:** Poster thumbnail, primary + Korean title, episode number (e.g., `EP 7` or `EP 1–8` for full-season drop), local release time (or `TBA`), release status (`CONFIRMED`, `AIRING_TODAY`, `DELAYED`, `CANCELLED`, `ESTIMATED`), network/platform badge, and quick `Interested` toggle.
- **Upcoming Premieres:** Next 7–30 days of new drama premieres.
- **Popular Airing Dramas:** Currently airing dramas ranked via documented metrics.
- **Recently Added Dramas:** Newly verified catalog additions.
- **Quick Seasonal Access:** Jump directly to current and next season charts.
- **Empty State:** Meaningful message when today has zero scheduled releases, showing the next upcoming release day and a shortcut to Weekly Calendar / Seasons.

### B. Episode Release Calendar
- **Three Views:**
  1. **Daily View:** Full day agenda with chronological release timeline and `TBA`-time bucket.
  2. **Weekly View:** Explicit **Monday through Sunday** columns/sections showing every episode releasing each day.
  3. **Monthly View:** Month grid displaying release counts and highlighted drama indicators, with click-to-inspect day drawer/list.
- **Card/Item Content:** Drama title, poster thumbnail, episode number, local release time (or `TBA`), release status badge, network/platform, and interest indicator.
- **Timezone Handling:** Canonical timestamps stored in UTC; original announced timezone (typically `Asia/Seoul`) preserved; automatic browser/device timezone conversion with user preference override.
- **Filters:** `Interested Only`, `Currently Airing Only`, `Genres`, `Networks/Platforms`, `Date Range`.

### C. Seasonal Charts (Distinct from Episode Calendar)
- **Season Definitions (Meteorological / Broadcast Quarters):**
  - `Winter`: Jan – Mar
  - `Spring`: Apr – Jun
  - `Summer`: Jul – Sep
  - `Autumn`: Oct – Dec
- **Navigation:** Year selector + Season tabs (`Winter`, `Spring`, `Summer`, `Autumn`) + quick links for Previous, Current, and Upcoming seasons. Shareable canonical URLs (`/seasons/2026/winter`).
- **Required Views:** **Grid View** (poster-forward, high-density AniChart-inspired cards) and **List View** (compact horizontal rows for rapid scanning).
- **Card Fields:** Poster, primary title, original Korean title (`한국어 제목`), premiere date (or `TBA`), drama status (`ANNOUNCED`, `UPCOMING`, `AIRING`, `COMPLETED`, `HIATUS`, `CANCELLED`), genre tags, concise synopsis, cast preview, verified network/platform, episode count & release pattern summary, and `Interested` highlight toggle.
- **Filters & Sorting:** Genre, status, network/platform, premiere date/month, `Interested Only`; sort by Premiere Date, Most Highlighted (KDramaCal), Title, Recently Added.
- **Decoupling Rule:** A drama belongs to a season via `drama_seasons` (e.g., Premiere Window or Continuing/Leftover classification) independently of individual `episode_releases` timestamps.

### D. K-Drama Release Patterns Supported
KDramaCal must natively model and display:
- **Weekly single episode** (e.g., 1 ep/week)
- **Multi-episode weekly broadcast** (e.g., Mon–Tue, Wed–Thu, Fri–Sat, Sat–Sun — 2 eps/week)
- **Full-season streaming drop** (e.g., all 8 or 12 episodes released simultaneously on Netflix/TVING/Disney+)
- **Split-part releases** (e.g., Part 1: Eps 1–8 in March, Part 2: Eps 9–16 in May)
- **Special episodes** (`Special`, `Recap`, `Epilogue`)
- **Delayed / Preempted episodes** (explicit `DELAYED` status with revised date if announced)
- **Cancelled episodes** (explicit `CANCELLED` status without silent deletion)
- **Unannounced schedules** (`TBA` date and/or `TBA` time)

### E. Upcoming Dramas
- Chronological and filterable list of `UPCOMING` and `ANNOUNCED` dramas.
- Displays poster, title, synopsis, cast, genres, premiere date (or `TBA`), network/platform, legitimate official trailer link (e.g., official YouTube embed/link when verified), and **schedule verification status** (`VERIFIED`, `ESTIMATED`, `TBA`).
- Date-based filtering (This Month, Next 3 Months, Year, TBA).

### F. Trending & Rankings (Strict Anti-Fabrication Policy)
- Sections:
  1. **Trending This Week**
  2. **Most Anticipated Dramas** (pre-premiere)
  3. **Popular Airing Dramas**
  4. **Most Highlighted on KDramaCal**
- **Provenance Rule:** Every ranking MUST expose a clear source/methodology label (e.g., *"Ranked by anonymous KDramaCal user highlights"* or *"Sourced from [Provider] weekly popularity index"*). KDramaCal highlight counts must never be mislabeled as global Korean viewership ratings.

### G. Browse & Search
- Discovery facets: Genre, Actor, Year, Drama Status, Network/Platform.
- Debounced search supporting **English/Romanized titles**, **Alternative titles**, and **Original Korean titles (Hangul)** (`e.g., 눈물의 여왕`).

### H. Drama Detail Page (`/drama/[slug]`)
- Poster & backdrop artwork (verified legitimate sources only).
- Primary title, alternative titles, original Korean title.
- Full synopsis, genres, cast & character names, verified network/platform badges.
- Premiere date, total episode count, release pattern badge (e.g., `Sat–Sun Broadcast`, `Full Season Drop`).
- **Complete Episode & Release Schedule table** with local timezone timestamps, `TBA` indicators, and status badges (`CONFIRMED`, `DELAYED`, `CANCELLED`).
- **Next Episode Live Countdown** (rendered only when a confirmed UTC timestamp exists).
- Seasonal classification badges (linking back to `/seasons/[year]/[season]`).
- Related dramas (sequels, spin-offs, shared universe).
- `Interested` highlight control + legitimate official trailer link.

### I. Personal Highlights / My List
- Binary MVP toggle: `Interested` / `Not Interested` (no complex watch-progress tracker in MVP).
- **Zero-Auth Persistence:** Stored anonymously in browser `localStorage` (+ anonymous client token if synced to backend aggregate counts) on web, and native storage on mobile.
- **Future Sync Compatibility:** `user_highlights` and `user_preferences` tables support an anonymous `client_id` now and nullable `user_id` for future account migration.

---

## 5. Core User Journeys

1. **Today → Detail → Highlight → Weekly Calendar:** User opens homepage, sees today's episodes in their local timezone, clicks a drama, reads its Mon–Tue schedule, marks it `Interested`, opens Weekly Calendar filtered to `Interested Only`, adjusts timezone preference, and returns days later with their list intact.
2. **Seasons → Grid/List → Filter → Share:** User opens Seasons, picks `2026 / Spring`, browses poster grid, toggles to compact list view, filters by `Netflix` + `Thriller`, highlights 3 dramas, and copies the shareable URL.
