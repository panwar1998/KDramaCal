# BACKEND_SPEC.md — Shared Backend Architecture

**Services:**
- `services/api` — NestJS REST API (TypeScript)
- `services/ingestion` — Scheduled ingestion & selective publishing worker (TypeScript, sharing Prisma & domain modules)

**Database:** PostgreSQL 16+ via Prisma ORM

---

## 1. Architectural Style: Modular Monolith + Dedicated Worker

For an early-stage product serving both Web and Mobile, KDramaCal avoids premature microservices (no Kafka, Redis clusters, or Kubernetes required initially).
- **`services/api`** handles all public read endpoints, anonymous highlight telemetry, and protected admin endpoints using NestJS domain modules:
  - `DramasModule`
  - `SeasonsModule`
  - `CalendarModule`
  - `DiscoveryModule` (Upcoming, Trending, Browse, Search)
  - `HighlightsModule`
  - `AdminModule` (Auth, Drama/Episode/Release editors, Review Queue, Data Sources, Ingestion Triggers, Audit Logs)
- **`services/ingestion`** runs scheduled and manual sync jobs in a separate Node process sharing the PostgreSQL database (with PostgreSQL job locking so concurrent runs never overlap).

---

## 2. Canonical Timezone & Schedule Rules

1. **Exact Confirmed Instants:** Stored in `episode_releases.release_at_utc` (`TIMESTAMPTZ`) alongside:
   - `announced_date` (`DATE`, e.g., `2026-04-12`)
   - `announced_time` (`VARCHAR(8)` / `TIME`, e.g., `21:20`)
   - `original_timezone` (IANA string, default `Asia/Seoul`)
   - `has_exact_time` (`BOOLEAN`)
2. **Date-Only Releases:** When a broadcaster announces a date (`2026-05-01`) without an exact broadcast time, `has_exact_time = false`, `release_at_utc = NULL`, and clients display `TBA` for the time while sorting the episode under that date.
3. **Full-Season Drops:** Represented either as individual `episode_releases` sharing the exact drop `release_at_utc` (e.g., Episodes 1–8 all releasing `2026-06-15T07:00:00Z`) and grouped cleanly in calendar UIs (`EP 1–8`) via `release_group_key` or same-timestamp aggregation.
4. **Calendar Range Queries:** Given a user's requested IANA `timezone` and local date window (`startDate`..`endDate`), the backend converts the local window to UTC bounds for timed releases AND includes date-only (`has_exact_time = false`) releases whose `announced_date` falls within the requested date window.

---

## 3. Authentication, Authorization & Security

- **Public Routes:** Unauthenticated read access with rate limiting (`@nestjs/throttler`) and strict DTO validation (`ZodValidationPipe` using `@kdramacal/validation`).
- **Anonymous Highlights:** Uses an opaque client-generated UUID (`X-Client-Id` header or body `clientId`) to record interest toggles without requiring user signup.
- **Admin Authentication & RBAC:**
  - Protected `/api/v1/admin/*` routes guarded by JWT (`HttpOnly` secure cookies for web `/admin` + bearer/session handling) and role-based guards (`SUPER_ADMIN`, `EDITOR`, `REVIEWER`).
  - Passwords hashed with `argon2` or `bcrypt`.
  - No hardcoded production credentials; initial admin bootstrap via CLI script or environment-configured seed only in dev/bootstrap.
- **Security Controls:** Helmet headers, strict CORS allowlist (web origin + mobile app scheme/API access), parameterized Prisma queries (SQL injection prevention), safe external image domain allowlisting/proxying policy, structured request logging without leaking secrets.

---

## 4. Ranking & Trending Calculations (Non-Fabricated)

- **Trending This Week:** Weighted score computed transparently from recent 7-day KDramaCal page views/detail interactions + recent KDramaCal `user_highlights` velocity (and/or verified external popularity index if licensed & enabled), labeled explicitly with source metadata (`calculationSource`).
- **Most Anticipated:** Upcoming (`ANNOUNCED` / `UPCOMING`) dramas ordered by KDramaCal `user_highlights` count.
- **Popular Airing:** `AIRING` dramas ordered by documented KDramaCal highlights or verified external rank.
- **Most Highlighted on KDramaCal:** Strictly ordered by active `user_highlights` count on KDramaCal and clearly labeled *"KDramaCal Community Highlights"*.
