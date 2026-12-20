# AGENTS.md — Persistent Instructions for AI Coding Agents

This file defines mandatory rules, architectural boundaries, and working conventions for all AI coding agents operating in the **KDramaCal** repository.

---

## 1. What KDramaCal Is

**KDramaCal** (*"Never miss an episode."*) is a dedicated **Korean drama discovery, seasonal chart, and episode-release calendar platform** consisting of:
1. A responsive **Next.js website** (including a protected `/admin` management area).
2. A native **React Native (Expo) mobile application** for Android and iOS.
3. One shared **Node.js / NestJS backend API**, **PostgreSQL database (Prisma)**, and **hybrid ingestion service**.

KDramaCal is **NOT** a video streaming site, piracy index, or generic media dump. Never build video hosting, unauthorized stream embeds, or unverified scraped schedules presented as confirmed.

---

## 2. Non-Negotiable Rules (Never Change Without Explicit User Approval)

1. **Two First-Class Apps, One Backend:** Both web and mobile must consume the same `services/api` REST contracts, `packages/types`, `packages/validation`, and `packages/api-client`. Never duplicate backend logic or maintain a second copy of the drama database on mobile.
2. **Seasonal Charts ≠ Episode Release Calendar:** Seasonal classification (`seasons` / `drama_seasons`) and episode release timestamps (`episodes` / `episode_releases`) are separate domain concepts and must stay decoupled in schema, API, and UI.
3. **Never Assume 1 Episode Per Week:** Support multi-episode-per-week broadcasts (e.g., Mon–Tue, Wed–Thu, Fri–Sat, Sat–Sun), full-season streaming drops, split-part releases, special episodes, delays, cancellations, and unannounced (`TBA`) dates/times.
4. **Canonical UTC + Preserved Original Timezone:** Store confirmed exact release instants in UTC, preserve original IANA timezone and announced local date/time, and support date-only releases when no time is announced. Never fabricate missing release times.
5. **No Fabricated Data:** Never invent drama release dates, episode counts, actors, ratings, view counts, or popularity metrics. Every ranking must have a transparent, documented calculation.
6. **Hybrid Ingestion & Selective Publishing:** External APIs never write blindly to canonical tables. All raw payloads are stored in `external_records`. New dramas, episodes, premiere/release schedule changes, delays, cancellations, and admin-overridden fields require manual review in `review_queue`.
7. **Manual Override Protection:** Once an administrator edits or verifies a field, automated ingestion must never silently overwrite it.
8. **Anonymous-First Usage:** Core user flows (Today, Calendar, Seasons, Upcoming, Trending, Browse, Drama Detail, My List) must work without mandatory login via local persistence. Keep the schema ready for optional future account sync.
9. **No Secrets or Provider Keys in Frontend/Repo:** Never expose metadata API keys in web or mobile bundles. Never commit `.env` or production credentials.
10. **Visual & Artwork Integrity:** Never use AI to alter actors' faces or fabricate promotional artwork. Respect image licensing and attribution rules.

---

## 3. Technology Stack & Repository Conventions

- **Package Manager / Monorepo:** `pnpm` workspaces + `turborepo` (pending final approval of pnpm vs npm; see `docs/DECISIONS.md`).
- **Website (`apps/web`):** Next.js (App Router), React, TypeScript, Tailwind CSS.
- **Mobile (`apps/mobile`):** React Native, Expo, Expo Router, TypeScript.
- **Backend (`services/api`):** NestJS, TypeScript, Prisma ORM, PostgreSQL, Swagger/OpenAPI.
- **Ingestion (`services/ingestion`):** TypeScript worker service sharing Prisma schema and domain rules with `services/api`.
- **Shared Packages (`packages/*`):**
  - `packages/types` — Canonical domain types and API DTOs.
  - `packages/validation` — Zod validation schemas.
  - `packages/api-client` — Platform-agnostic typed fetch client.
  - `packages/design-tokens` — Shared color, typography, spacing, border, radius, shadow, and breakpoint tokens.
  - `packages/shared` — Pure utilities (timezone formatting, schedule grouping, slug helpers).

---

## 4. Code Quality & UI Integrity Expectations

- Inspect existing files before creating or modifying anything.
- Work in small, testable phases following `docs/ROADMAP.md`.
- Build reusable UI components; do not duplicate screen-specific variants of cards, badges, filters, or calendar cells.
- Avoid generic AI dashboard aesthetics, excessive gradients, emoji navigation, nonfunctional buttons, fake links, or placeholder actions in completed features.
- Keep functions small, well-typed, and free of duplicated logic.
- Clearly separate development fixture/seed data from production API data.

---

## 5. Testing Requirements

Every implemented phase must include automated tests covering the relevant logic before being marked complete:
- **Date & Timezone Logic:** UTC conversion, DST transitions, Asia/Seoul (`KST`) to user local timezone, date-only (`TBA` time) handling.
- **Release Patterns:** Multi-episode-per-week schedules, full-season drops, split parts, delays, cancellations.
- **Ingestion & Policy Engine:** Idempotent re-syncs (no duplicate dramas/episodes/releases), field-level trust, conflict detection, manual override protection, partial approvals, rejected-proposal suppression.
- **API & Auth:** Zod/DTO validation, pagination, error shapes, admin RBAC enforcement.
- **Client Persistence:** Anonymous highlight persistence (web storage & mobile local storage).

Never report a test suite or check as passing unless you ran it after your final edit and observed it pass.

---

## 6. Documentation Update Rules

The `docs/` folder and root status files are the project's living source of truth:
- Update `PROJECT_STATUS.md` at the end of every meaningful work milestone.
- Update `CHANGELOG.md` whenever features, schemas, endpoints, or architecture change.
- Update `docs/DECISIONS.md` when any architectural or product decision is made or revised.
- Keep `docs/API_CONTRACTS.md`, `docs/DATABASE_SCHEMA.md`, `docs/FRONTEND_SPEC.md`, and `docs/MOBILE_SPEC.md` synchronized with actual code.
- Never silently change architecture without documenting the reason.
