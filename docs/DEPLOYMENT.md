# DEPLOYMENT.md — Infrastructure, Environments & Operations

KDramaCal separates deployment concerns cleanly while keeping operational complexity low for an early-stage product.

---

## 1. Component Deployment Architecture

| Component | Recommended Target | Notes |
| :--- | :--- | :--- |
| **Website + Admin (`/admin`)** (`apps/web`) | Vercel (or Node/Docker container on Fly.io / Railway / Render) | Next.js SSR + edge/CDN caching for public pages; `/admin` protected via API auth cookies |
| **Mobile App** (`apps/mobile`) | Expo Application Services (EAS Build & Submit) -> Google Play & Apple App Store | OTA JS updates via EAS Update; native binaries for store releases |
| **Shared Backend API** (`services/api`) | Railway / Render / Fly.io (managed Node.js container) | Single containerized NestJS service connected to PostgreSQL |
| **Ingestion Worker** (`services/ingestion`) | Separate worker process / scheduled container on same host platform | Shares PostgreSQL DB; runs cron schedules + advisory locks |
| **Database** | Managed PostgreSQL 16+ (Neon, Supabase Postgres, RDS, or Railway Postgres) | Automated daily snapshots + Point-in-Time Recovery (PITR) |

*Avoid unnecessary infrastructure (Kubernetes, Kafka, standalone Elasticsearch, Redis clusters) unless traffic/load metrics demonstrate a concrete bottleneck.*

---

## 2. Environments

1. **Development (Local):** Local PostgreSQL (or cloud dev branch), `.env` loaded from `.env.example`, realistic seed fixtures strictly tagged as dev-only, Expo Go / local emulator + `localhost` web/API.
2. **Staging:** Isolated staging database, staging API URL, preview web deployment, Expo preview/internal distribution build (`EAS preview` profile), safe dry-run ingestion tests.
3. **Production:** Dedicated production PostgreSQL with PITR enabled, automated pre-deploy `prisma migrate deploy` step, strict CORS & rate limiting, error monitoring (e.g., Sentry), and structured JSON logging.

---

## 3. Database Migration & Backup Strategy

- **Migrations:** Managed strictly through Prisma Migrate (`prisma migrate dev` in local development, `prisma migrate deploy` in CI/CD before rolling out new API containers). Never run destructive schema drops without explicit backup verification.
- **Backups:**
  - Automated daily full PostgreSQL backups retained for at least 30 days.
  - Pre-migration snapshot before any schema alteration in production.
  - Quarterly restore drill to verify backup integrity.

---

## 4. Secrets & Environment Configuration

- Secrets are **never** committed to Git. `.env.example` contains placeholder keys only.
- Mobile (`EXPO_PUBLIC_*`) and Web (`NEXT_PUBLIC_*`) public env vars may **only** contain non-sensitive values such as `PUBLIC_API_BASE_URL` and `PUBLIC_SITE_URL`.
- Database URLs, JWT secrets, admin bootstrap credentials, and external metadata provider API keys live exclusively in server-side secret managers (`services/api` and `services/ingestion`).
