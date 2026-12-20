# ROADMAP.md — Phased Development Plan & Acceptance Criteria

---

## Phase 0 — Repository Audit & Planning *(Current — Complete, Awaiting Sign-Off)*
- **Deliverables:** Repository audit, AniChart UX analysis, monorepo & architecture design, all root & `docs/` documentation files, unresolved decisions list.
- **Acceptance Criteria:**
  - All 16 documentation files populated with concrete specifications (no empty templates).
  - Unresolved architectural, branding, and tooling decisions explicitly surfaced for approval.
  - Zero premature application code written.

---

## Phase 1 — Foundation
- **Scope:**
  - Initialize Git repository and workspace monorepo (`pnpm` + `turborepo` or approved equivalent).
  - Scaffold `packages/types`, `packages/validation`, `packages/api-client`, `packages/design-tokens`, `packages/shared`.
  - Scaffold `services/api` (NestJS + Prisma + PostgreSQL schema migration + dev-only seed fixture script).
  - Scaffold `apps/web` (Next.js App Router + Tailwind + design tokens) and `apps/mobile` (Expo + Expo Router + TypeScript).
  - Provide `.env.example` with placeholders only.
- **Acceptance Criteria:**
  - `db:migrate` applies cleanly to PostgreSQL; schema supports all required K-drama release patterns.
  - `apps/web`, `apps/mobile`, and `services/api` boot and type-check cleanly using shared packages.
  - Unit tests pass for `@kdramacal/shared` timezone/UTC conversion and `@kdramacal/validation` schemas.

---

## Phase 2 — Frontend Experience (Web & Mobile UI with Dev Fixtures / Read API)
- **Scope:**
  - Build shared design system components (Grid cards, Compact list rows, Calendar day cells, Badges, Skeletons, Empty states, Dark/Light themes).
  - Implement all public pages/screens on both Web and Mobile: **Today**, **Calendar** (Daily, Weekly Mon–Sun, Monthly), **Seasons** (Grid & List + URL filters), **Upcoming**, **Trending**, **Browse/Search** (English + Hangul), **Drama Detail**, **Actor Detail**, **My List** (local persistence).
- **Acceptance Criteria:**
  - All navigation routes and mobile bottom tabs work with real interactions (zero dead links/buttons).
  - Local `Interested` highlights persist across reloads/app restarts without login.
  - Responsive layout verified on desktop, tablet, and mobile viewports; no layout shift on images.

---

## Phase 3 — Backend API & Admin Dashboard
- **Scope:**
  - Complete all public REST endpoints in `services/api` with pagination, filtering, and OpenAPI/Swagger documentation.
  - Implement Admin authentication + RBAC (`SUPER_ADMIN`, `EDITOR`, `REVIEWER`).
  - Build `/admin` dashboard: KPI overview, Drama CRUD + Archive + Duplicate check, Episode & Bulk Schedule editor (with `TBA`, delays, cancellations, split parts), Review Queue UI, Data Sources view, Audit Logs.
- **Acceptance Criteria:**
  - Integration tests verify API contracts, validation errors, and strict RBAC enforcement on `/api/v1/admin/*`.
  - Admins can create a multi-weekly or full-season-drop drama and immediately see it accurately rendered on Web and Mobile calendars in local timezones.
  - Manual edits set `is_manual_override = true` and record immutable `change_logs`.

---

## Phase 4 — Hybrid Data Ingestion & Selective Publishing
- **Scope:**
  - Scaffold `services/ingestion` worker with PostgreSQL job locking, retries, rate limiting, and `external_records` raw capture.
  - Implement verified provider adapter(s) after licensing review.
  - Build normalization, deduplication, `publishing_rules` engine, `review_queue` proposal generation, partial approval, and rejected-proposal fingerprint suppression.
- **Acceptance Criteria:**
  - Re-running ingestion on identical payloads produces zero duplicate dramas, episodes, or releases.
  - Admin-overridden fields are never overwritten automatically; conflicting updates land in `review_queue`.
  - Partial approval updates selected fields, marks overrides, and suppresses re-queuing of rejected values.

---

## Phase 5 — End-to-End Integration, QA & Hardening
- **Scope:**
  - Connect all Web and Mobile views exclusively to live `services/api` endpoints (remove dev-only UI mocks).
  - Run comprehensive automated test suites: timezone/DST edge cases, full-season & multi-weekly patterns, ingestion idempotency & conflicts, admin workflows, responsive & accessibility checks.
  - Performance profiling (DB query plans/indexes, image loading, SSR latency).
- **Acceptance Criteria:**
  - All unit, integration, and E2E user journey tests pass after final edits.
  - Lighthouse / accessibility audit shows clean semantic HTML and keyboard navigation.

---

## Phase 6 — Release Preparation & Deployment
- **Scope:**
  - Configure staging and production environments, secrets, CORS, rate limiting, and error monitoring.
  - Verify SEO metadata, `sitemap.xml`, `robots.txt` (excluding `/admin`).
  - Configure automated PostgreSQL backups and run migration verification.
  - Configure EAS Build profiles for Android (`.aab`/`.apk`) and iOS (`.ipa`) store submissions.
- **Acceptance Criteria:**
  - Production deployment checklist signed off; backups verified; Web, API, Worker, and Mobile builds verified on staging before production launch.
