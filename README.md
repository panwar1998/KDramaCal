# KDramaCal

**Tagline:** *Never miss an episode.*

KDramaCal is a dedicated Korean drama discovery, seasonal chart, and episode-release calendar platform built for international K-drama fans. It provides a responsive **Next.js website** (including a protected `/admin` portal) and a native **React Native (Expo) Android & iOS mobile application**, backed by **one shared TypeScript backend, REST API, and PostgreSQL database**.

> **Current Status:** Phase 0 — Repository Audit, Architecture & Documentation Complete (awaiting Phase 1 approval). No application code has been scaffolded yet.

---

## Product Pillars

1. **Calendar-First Discovery:** Today's releases, Daily / Weekly (Mon–Sun) / Monthly views, automatic local timezone conversion, and honest `TBA` handling when broadcast times are unannounced.
2. **Seasonal Charts (AniChart-Inspired):** Year + season navigation (`Winter`, `Spring`, `Summer`, `Autumn`) with Grid and List views, high-density poster cards, filtering, sorting, and shareable URLs — strictly separated from episode release dates.
3. **K-Drama Schedule Fidelity:** Native support for multi-episode-per-week broadcasts (e.g., Mon–Tue, Wed–Thu, Fri–Sat, Sat–Sun), full-season streaming drops, split-part releases (`Part 1` / `Part 2`), special episodes, delays, and cancellations.
4. **Anonymous-First Personal Tracking:** Highlight dramas as `Interested` via local persistence (browser storage on web, native storage on mobile) with zero mandatory login wall, designed for future cloud account sync.
5. **Hybrid Ingestion & Selective Publishing:** External provider data is stored raw, normalized, deduplicated, and routed through field-level publishing rules. Sensitive changes (new dramas, premiere shifts, release times, delays, cancellations) and admin-verified fields always require manual review.

KDramaCal is **not** a streaming website and never hosts video or unauthorized streams.

---

## Planned Repository Structure

```text
kdramacal/
├── apps/
│   ├── web/                  # Next.js (App Router, TypeScript, Tailwind CSS) + protected /admin routes
│   └── mobile/               # React Native + Expo (TypeScript, Expo Router, Android & iOS)
├── services/
│   ├── api/                  # NestJS + Prisma REST API (OpenAPI/Swagger) + admin endpoints
│   └── ingestion/            # Scheduled ingestion worker, provider adapters, normalization & policy engine
├── packages/
│   ├── types/                # Canonical domain TypeScript types & DTO interfaces
│   ├── validation/           # Shared Zod schemas for API requests, responses, and forms
│   ├── api-client/           # Typed REST client shared by web and mobile
│   ├── design-tokens/        # Colors, typography, spacing, radii, shadows, breakpoints
│   └── shared/               # Timezone conversion, date formatting, schedule utilities
├── docs/                     # Maintained project specifications (source of truth)
├── scripts/                  # Database seeding, verification, and dev tooling scripts
├── AGENTS.md                 # Persistent instructions for AI coding agents
├── PROJECT_STATUS.md         # Current phase, completed work, blockers, next steps
├── CHANGELOG.md              # Meaningful development changes
└── .env.example              # Environment variable template (placeholders only)
```

---

## Target Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Monorepo** | pnpm workspaces + Turborepo *(pending pnpm installation / confirmation)* |
| **Website & Admin** | Next.js (App Router), React, TypeScript, Tailwind CSS |
| **Mobile App** | React Native, Expo, Expo Router, TypeScript |
| **Backend API** | Node.js, NestJS, TypeScript, OpenAPI (Swagger) |
| **Database & ORM** | PostgreSQL, Prisma ORM |
| **Ingestion** | TypeScript worker service (node-cron / scheduled jobs + PostgreSQL advisory/job locks) |
| **Validation & Types** | Zod + shared TypeScript packages |
| **Testing** | Vitest / Jest (unit & integration), Supertest (API), Playwright (web E2E) |

---

## Prerequisites (Target Development Environment)

- **Node.js:** v20+ LTS or current (workspace machine currently runs `v26.8.2`)
- **Package Manager:** `pnpm` v9+ (or `npm` if pnpm is not adopted)
- **PostgreSQL:** v16+ (local instance, Docker, or managed dev database)
- **Git:** v2.40+
- **Mobile Tooling:** Expo CLI / EAS CLI, Android Studio (emulator), Xcode (macOS for iOS builds)

---

## Setup (Planned for Phase 1)

Once Phase 1 foundation is scaffolded:

```bash
# 1. Install dependencies
pnpm install

# 2. Configure environment variables (never commit .env)
cp .env.example .env

# 3. Run PostgreSQL migrations & development seed
pnpm db:migrate
pnpm db:seed

# 4. Start shared backend, web, and mobile dev servers
pnpm dev
```

---

## Documentation Index

All architectural and product specifications live in `docs/` and are the canonical reference before and during implementation:

- [PRODUCT_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/PRODUCT_SPEC.md) — Product requirements, user journeys, navigation, ranking transparency
- [DESIGN_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/DESIGN_SPEC.md) — AniChart UX study, visual direction, theme tokens, typography & color proposals
- [FRONTEND_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/FRONTEND_SPEC.md) — Web routes, component library, state management, SEO & responsive rules
- [MOBILE_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/MOBILE_SPEC.md) — Expo architecture, native navigation, screens, local storage, push readiness
- [BACKEND_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/BACKEND_SPEC.md) — NestJS modular monolith, services, auth, rate limiting, timezone rules
- [DATABASE_SCHEMA.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/DATABASE_SCHEMA.md) — Canonical PostgreSQL entities, relations, constraints, and indexes
- [API_CONTRACTS.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/API_CONTRACTS.md) — Public and Admin REST API v1 endpoints, payloads, errors, OpenAPI
- [DATA_INGESTION.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/DATA_INGESTION.md) — Provider evaluation, pipeline stages, deduplication, selective publishing
- [ADMIN_SPEC.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/ADMIN_SPEC.md) — Admin portal, RBAC, review queue, manual override protection, audit logs
- [DEPLOYMENT.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/DEPLOYMENT.md) — Hosting, environments, migrations, backups, secrets management
- [DECISIONS.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/DECISIONS.md) — Architecture Decision Records (ADRs) and open decisions
- [ROADMAP.md](file:///c:/Users/haris/OneDrive/Desktop/KDramaCal/docs/ROADMAP.md) — Phased implementation plan and acceptance criteria
