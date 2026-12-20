# DATABASE_SCHEMA.md — PostgreSQL Canonical Schema

**ORM:** Prisma (`services/api/prisma/schema.prisma`)  
**Engine:** PostgreSQL 16+

---

## 1. Core Domain Distinctions

1. **`dramas` vs `episodes` vs `episode_releases`:**
   - A `drama` holds series-level identity and metadata.
   - An `episode` belongs to a `drama` (including regular episodes, `part` grouping, or `SPECIAL` episodes).
   - An `episode_release` represents a scheduled/actual release event for an episode (supporting delays, reschedules, cancellations, date-only announcements, and split-part schedules).
2. **`seasons` vs `drama_seasons` vs `episode_releases`:**
   - `seasons` (`year`, `season`: `WINTER | SPRING | SUMMER | AUTUMN`) classifies seasonal discovery charts via `drama_seasons` (`PREMIERE | CONTINUING | PART_2`).
   - Seasonal membership never implies episode airtime; episode timing lives exclusively on `episode_releases`.

---

## 2. Canonical Entities & Relationships

### Catalog & Taxonomy
- **`dramas`**
  - `id` (UUID PK), `slug` (unique), `primary_title`, `korean_title` (nullable), `alternative_titles` (`TEXT[]`), `synopsis`, `status` (`ANNOUNCED | UPCOMING | AIRING | COMPLETED | HIATUS | CANCELLED`), `schedule_pattern` (`WEEKLY | MULTI_WEEKLY | FULL_SEASON_DROP | SPLIT_PART | IRREGULAR | UNKNOWN`), `schedule_verification` (`VERIFIED | ESTIMATED | TBA`), `premiere_date` (`DATE`, nullable), `episode_count` (`INT`, nullable), `poster_url`, `backdrop_url`, `trailer_url`, `is_archived` (`BOOLEAN`), `highlight_count` (`INT` cached counter), `created_at`, `updated_at`.
- **`seasons`**
  - `id` (UUID PK), `year` (`INT`), `season` (`WINTER | SPRING | SUMMER | AUTUMN`), unique `(year, season)`.
- **`drama_seasons`**
  - `id` (UUID PK), `drama_id` (FK -> `dramas`), `season_id` (FK -> `seasons`), `classification` (`PREMIERE | CONTINUING | SPECIAL`), unique `(drama_id, season_id)`.
- **`episodes`**
  - `id` (UUID PK), `drama_id` (FK -> `dramas`), `episode_number` (`INT`), `part_number` (`INT`, nullable), `episode_type` (`REGULAR | SPECIAL | RECAP`), `title`, `korean_title`, `synopsis`, `duration_minutes` (`INT`, nullable), unique `(drama_id, episode_type, part_number, episode_number)`.
- **`episode_releases`**
  - `id` (UUID PK), `episode_id` (FK -> `episodes`), `drama_id` (FK -> `dramas`, denormalized for fast calendar queries), `network_id` (FK -> `networks`, nullable), `release_at_utc` (`TIMESTAMPTZ`, nullable), `announced_date` (`DATE`, nullable), `announced_time` (`VARCHAR(8)`, nullable), `original_timezone` (`VARCHAR(64)`, default `'Asia/Seoul'`), `has_exact_time` (`BOOLEAN`), `status` (`CONFIRMED | ESTIMATED | DELAYED | CANCELLED | RELEASED | TBA`), `verification_status` (`VERIFIED | UNVERIFIED`), `delay_reason` (nullable), `source_url` (nullable), `is_primary_release` (`BOOLEAN`), `created_at`, `updated_at`.
- **`actors`**
  - `id` (UUID PK), `slug` (unique), `name`, `korean_name`, `profile_image_url`, `bio`, `created_at`, `updated_at`.
- **`drama_cast`**
  - `id` (UUID PK), `drama_id` (FK), `actor_id` (FK), `character_name`, `role_type` (`MAIN | SUPPORTING | GUEST`), `billing_order` (`INT`), unique `(drama_id, actor_id, character_name)`.
- **`genres`** & **`drama_genres`**
  - `genres`: `id`, `slug` (unique), `name`.
  - `drama_genres`: `(drama_id, genre_id)` composite unique.
- **`networks`** & **`drama_networks`**
  - `networks`: `id`, `slug` (unique), `name`, `network_type` (`BROADCAST | OTT | CABLE`), `country` (`KR`, etc.), `logo_url`, `official_url`.
  - `drama_networks`: `(drama_id, network_id, is_primary)`.

### Hybrid Ingestion, Governance & Audit
- **`data_sources`**
  - `id`, `key` (unique, e.g. `tmdb`, `official_tvn`), `name`, `source_type` (`API | OFFICIAL_FEED | MANUAL`), `is_enabled`, `base_url`, `rate_limit_per_min`, `sync_cron`, `last_sync_at`, `next_sync_at`, `last_error`.
- **`external_id_mappings`**
  - `id`, `data_source_id` (FK), `entity_type` (`DRAMA | ACTOR | NETWORK | EPISODE`), `entity_id` (UUID), `external_id` (`VARCHAR`), unique `(data_source_id, entity_type, external_id)`.
- **`external_records`**
  - `id`, `data_source_id` (FK), `entity_type`, `external_id`, `raw_payload` (`JSONB`), `payload_hash` (`VARCHAR(64)`), `fetched_at`, `processed_at`, `status` (`FETCHED | NORMALIZED | APPLIED | QUEUED | FAILED`).
- **`field_sources`** (Tracks provenance & manual override protection per entity field)
  - `id`, `entity_type`, `entity_id`, `field_name`, `current_source_id` (FK nullable), `is_manual_override` (`BOOLEAN`, default `false`), `verified_by_admin_id` (FK nullable), `verified_at`, `updated_at`, unique `(entity_type, entity_id, field_name)`.
- **`publishing_rules`**
  - `id`, `data_source_id` (FK), `entity_type`, `field_name`, `policy` (`AUTO_PUBLISH | MANUAL_REVIEW | IGNORE`), `require_no_conflict` (`BOOLEAN`), unique `(data_source_id, entity_type, field_name)`.
- **`review_queue`**
  - `id`, `entity_type`, `entity_id` (nullable for new drama proposals), `data_source_id` (FK), `external_record_id` (FK), `action_type` (`CREATE | UPDATE | MERGE | DELAY_CANCEL`), `priority` (`HIGH | MEDIUM | LOW`), `proposed_fields` (`JSONB`), `current_fields` (`JSONB`), `proposal_fingerprint` (`VARCHAR(64)`), `status` (`PENDING | APPROVED | PARTIALLY_APPROVED | REJECTED`), `reviewed_by_admin_id` (FK nullable), `reviewed_at`, `review_notes`, `created_at`.
- **`ingestion_jobs`** & **`ingestion_logs`**
  - Job runs (`job_name`, `data_source_id`, `status`, `started_at`, `finished_at`, `fetched_count`, `created_count`, `updated_count`, `skipped_count`, `queued_count`, `failed_count`, `error_summary`) + structured line logs.
- **`change_logs`** (Immutable Audit Trail)
  - `id`, `actor_type` (`ADMIN | INGESTION_AUTO | SYSTEM`), `admin_user_id` (nullable), `entity_type`, `entity_id`, `field_name`, `old_value` (`JSONB`), `new_value` (`JSONB`), `reason`, `source_record_id` (nullable), `created_at`.

### Users, Personal Highlights & Preferences
- **`users`** (Future-ready; unused for public access in MVP, also stores admin accounts or separate `admin_users` + `users` role column)
  - `id` (UUID PK), `email` (unique), `password_hash`, `role` (`USER | REVIEWER | EDITOR | SUPER_ADMIN`), `display_name`, `is_active`, `created_at`, `updated_at`.
- **`user_highlights`**
  - `id` (UUID PK), `client_id` (`UUID`, nullable — anonymous browser/mobile ID), `user_id` (`UUID`, nullable FK -> `users`), `drama_id` (FK -> `dramas`), `status` (`INTERESTED`), `created_at`, unique `(client_id, drama_id)`, unique `(user_id, drama_id)`.
- **`user_preferences`**
  - `id` (UUID PK), `client_id` (`UUID`, unique nullable), `user_id` (`UUID`, unique nullable), `timezone` (`VARCHAR(64)`), `theme` (`DARK | LIGHT | SYSTEM`), `updated_at`.

---

## 3. Critical Indexes

- `episode_releases(release_at_utc)` — Fast UTC range calendar queries.
- `episode_releases(announced_date, has_exact_time)` — Fast date-only (`TBA`) calendar inclusion.
- `episode_releases(drama_id, status)` — Drama schedule page lookups.
- `dramas(status, premiere_date)` — Upcoming and Currently Airing queries.
- `dramas(slug)` — Unique lookup for `/drama/[slug]`.
- `dramas` GIN trigram index (`pg_trgm`) on `primary_title`, `korean_title`, and `alternative_titles` — Fast bilingual search.
- `drama_seasons(season_id, drama_id)` — Seasonal chart queries.
- `review_queue(status, priority, created_at)` — Admin triage queue sorting.
- `review_queue(proposal_fingerprint, status)` — Suppressing re-queuing of previously rejected identical values.
- `change_logs(entity_type, entity_id, created_at DESC)` — Field history inspection.
