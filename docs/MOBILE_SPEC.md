# MOBILE_SPEC.md — React Native (Expo) Mobile App Specification

**Application:** `apps/mobile`  
**Stack:** React Native, Expo, Expo Router, TypeScript  
**Targets:** Android (API 26+) & iOS (iOS 15+)  
**Shared Dependencies:** `@kdramacal/types`, `@kdramacal/validation`, `@kdramacal/api-client`, `@kdramacal/design-tokens`, `@kdramacal/shared`

---

## 1. Architectural Principles

1. **First-Class Native Experience:** Built with native navigation stacks, bottom tabs, native flat lists/flash lists, pull-to-refresh, and native haptics/gestures — never a WebView wrapper.
2. **Single Canonical Backend:** Consumes the exact same REST API endpoints and Zod-validated contracts as `apps/web`. Contains **no** embedded copy of the drama database.
3. **Platform-Appropriate Density:** Adapts AniChart-inspired high-density layouts to mobile viewports (2-column poster grid on phones, 3–4 columns on tablets, compact cards for single-hand scrolling).

---

## 2. Navigation Structure (Expo Router)

### Bottom Tab Navigator (`(tabs)`)
1. **Today (`index`)** — Today's releases in device local timezone, upcoming premieres strip, popular airing, recently added.
2. **Calendar (`calendar`)** — Segmented control for **Daily** (horizontal day-strip agenda), **Weekly** (Mon–Sun collapsible/grouped list), and **Monthly** (compact month dots + selected day release list).
3. **Seasons (`seasons`)** — Year/Season picker sheet + `Grid` / `List` toggle + filter bottom sheet.
4. **Explore (`explore`)** — Search bar (English + Korean Hangul), quick shortcuts to **Upcoming**, **Trending**, and **Browse by Genre / Actor / Network**.
5. **My List (`my-list`)** — Highlighted dramas + quick header gear icon to **Preferences** (Timezone, Theme, Default Calendar View).

### Modal & Stack Screens
- `/drama/[slug]` — Native parallax/clean poster header, metadata pills, `Interested` FAB/button, synopsis, horizontal cast list, complete episode schedule grouped cleanly, live countdown when confirmed, external official trailer link.
- `/upcoming` — Dedicated Upcoming Premieres stack screen.
- `/trending` — Dedicated Trending & Rankings stack screen with source explanations.
- `/browse` — Faceted filter & search results screen.
- `/actor/[slug]` — Actor credits screen.
- `/preferences` — Timezone selector (auto-detect via `expo-localization` or manual IANA search), theme (`Dark` / `Light` / `System`), and future notification opt-in placeholder marked clearly as coming later (or omitted until Phase 6+ if not yet functional — never render nonfunctional switches).

---

## 3. Local Persistence & Timezone Behavior

- **Storage Engine:** `@react-native-async-storage/async-storage` (or `react-native-mmkv` if prebuild/dev-client is enabled; start with `AsyncStorage` for Expo Go compatibility unless native modules require dev builds).
- **Persisted State:**
  - `highlights`: Set of interested drama IDs + added timestamp.
  - `preferences`: Timezone mode/value, theme preference, preferred season view (`grid`/`list`).
  - `recentSearches`: Last 10 search queries (local only).
- **Timezone Detection:** Uses `expo-localization` (`getCalendars()[0].timeZone`) for automatic local timezone resolution, paired with `@kdramacal/shared` formatting utilities so mobile and web display identical release times.

---

## 4. Mobile Performance & Future Push Readiness

- **List Virtualization:** Use `FlatList` / `@shopify/flash-list` for large seasonal charts and browse results.
- **Image Caching:** Use `expo-image` for smooth poster loading, memory/disk caching, and fixed aspect-ratio placeholders (zero layout jump).
- **Offline Tolerance:** Graceful network error states with retry actions and clear offline banners (no stale fake data).
- **Push Notifications (Future Phase):** Architecture leaves room for registering Expo Push Tokens in `user_devices` (linked to `client_id` / `user_id`) in a post-MVP phase without blocking initial release.
