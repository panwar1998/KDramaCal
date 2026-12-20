# DECISIONS.md — Architecture Decision Records & Open Approvals

---

## Part A: Recommended Architecture Decisions (Proposed in Phase 0)

### ADR-001: Monorepo with Shared Backend Contracts
- **Decision:** Organize the repository as a workspace monorepo containing `apps/web`, `apps/mobile`, `services/api`, `services/ingestion`, and shared `packages/*` (`types`, `validation`, `api-client`, `design-tokens`, `shared`).
- **Reason:** Prevents duplicated validation, API DTO drift, or inconsistent timezone/schedule logic between Web and Mobile.
- **Alternative Considered:** Separate repos for web, mobile, and API — rejected due to slow contract synchronization and type duplication.

### ADR-002: Protected `/admin` Route Group Inside `apps/web`
- **Decision:** Host the Admin Dashboard as a protected `/admin` section within `apps/web` rather than deploying a third standalone frontend application (`apps/admin`).
- **Reason:** Eliminates duplicate build pipelines, component styling setup, and hosting overhead while keeping admin routes isolated behind RBAC APIs and `noindex` headers. Can be split into `apps/admin` later if team size warrants it.
- **Alternative Considered:** Standalone `apps/admin` Vite/Next app — heavier maintenance for an early-stage product.

### ADR-003: Modular Monolith (`services/api`) + Separate Worker Process (`services/ingestion`)
- **Decision:** Use NestJS + Prisma in `services/api` and run scheduled ingestion in `services/ingestion` sharing the same database and domain rules.
- **Reason:** Isolates potentially slow external HTTP sync jobs from user-facing API latency without introducing Kafka or microservice sprawl.

### ADR-004: Strict Decoupling of `drama_seasons` and `episode_releases`
- **Decision:** Model seasonal chart placement (`seasons` / `drama_seasons`) independently from `episodes` and `episode_releases`.
- **Reason:** A drama premiering in Spring can continue airing into Summer (`continuing`), split into Part 1 / Part 2 across seasons, or drop all episodes in one day while still appearing on the seasonal chart.

### ADR-005: Selective Publishing & Manual Override Protection
- **Decision:** Store raw payloads in `external_records`, enforce field-level trust via `publishing_rules`, and protect admin-edited fields via `field_sources.is_manual_override`.
- **Reason:** Metadata APIs frequently have inaccurate or missing Korean broadcast airtimes; protecting admin-curated schedules prevents automated overwrites.

---

## Part B: Unresolved Decisions Requiring User Approval Before Phase 1

1. **Brand Visual Identity (`DESIGN_SPEC.md`):**
   - Select **Candidate A (*Seoul Ink & Celadon*)** vs **Candidate B (*Midnight Slate & Cobalt*)** vs custom color palette, and confirm typography pairing (`Plus Jakarta Sans` + `Noto Sans KR`/`Pretendard` + `JetBrains Mono`).
2. **Package Manager & Local Windows Tooling:**
   - Local environment currently has `node v26.8.2`, `npm 11.19.1` (`npm.cmd`), and `git 2.41.0`, while `pnpm` and `docker` are not installed (and `.ps1` scripts are restricted by PowerShell ExecutionPolicy).
   - **Choice:** Install `pnpm` globally (`npm.cmd install -g pnpm` + use `pnpm.cmd` or adjust local ExecutionPolicy) **OR** use `npm` workspaces with Turborepo. *(Recommended: `pnpm` + Turborepo as suggested in the brief.)*
3. **Local PostgreSQL Setup for Development:**
   - **Choice:** Install Docker Desktop (for reproducible local Postgres container), install local PostgreSQL for Windows, or use a free managed dev Postgres instance (e.g., Neon/Supabase).
4. **External Metadata Provider Priority (Phase 4 Planning):**
   - Which external provider(s) should we target first after verifying commercial-use terms (e.g., **TMDB** for base metadata/posters + official Korean broadcaster/OTT feeds for verified schedules)?
5. **Initial Hosting Preferences (`DEPLOYMENT.md`):**
   - Confirm whether **Vercel (Web)** + **Railway/Render/Fly.io (API + Ingestion + Managed Postgres)** + **EAS (Mobile)** fits budget and workflow.
