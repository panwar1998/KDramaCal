# ADMIN_SPEC.md — Administration Dashboard Specification

**Route:** `/admin` (Protected route group inside `apps/web`, `robots: noindex, nofollow`)  
**API Prefix:** `/api/v1/admin/*`

---

## 1. Access Control & Roles

- **Authentication:** Email + password login (hashed via `argon2`), short-lived signed session token in `HttpOnly`, `SameSite=Lax`, `Secure` cookie.
- **Roles (RBAC):**
  - `SUPER_ADMIN`: Full access including `data_sources`, `publishing_rules`, and admin user management.
  - `EDITOR`: Create/edit/archive dramas, episodes, release schedules, trigger manual ingestion syncs, resolve review queue items.
  - `REVIEWER`: View dashboard, inspect sources/audit logs, approve/reject/partially approve review queue items.
- **Zero Hardcoded Credentials:** Production admin accounts are provisioned via secure CLI/seed bootstrap using environment variables or interactive prompts.

---

## 2. Admin Sections

### 1. Dashboard Overview (`/admin`)
- Summary cards: Total Dramas, Currently Airing, Upcoming Premieres, Pending Review Queue items, Auto-Published Changes (24h), Failed Ingestion Jobs, Conflicting Source Records, Recently Updated Records.

### 2. Drama Management (`/admin/dramas`)
- Search & filter (status, season, network, verification status, archived).
- Create & edit canonical drama fields, genres, networks, seasons, and cast.
- Archive / unarchive action (soft hide without destructive data loss).
- Preview public `/drama/[slug]` representation before publishing.
- Duplicate detection drawer (shows potential title/Hangul matches).
- Source record inspector (raw JSON from `external_records` + `field_sources` provenance + manual override lock indicator).
- Field history timeline (`change_logs`).

### 3. Episode & Schedule Management (`/admin/schedules`)
- Drama selector with quick jump to schedule editor.
- Bulk episode generator (e.g., generate Episodes 1–16 with Mon–Tue `20:50 Asia/Seoul`, or Full-Season Drop on a single UTC instant, or Split-Part Part 1/Part 2).
- Per-episode release editor: announced date, time (or `TBA`), IANA timezone selector, `CONFIRMED` / `ESTIMATED` / `DELAYED` / `CANCELLED` status, delay reason, authoritative source URL.
- Interactive weekly calendar preview showing how the schedule renders in KST and UTC.

### 4. Review Queue (`/admin/review-queue`)
- Filterable by Priority (`HIGH` for delays/cancellations/dates), Source, Entity Type, Status (`PENDING`, `APPROVED`, `PARTIALLY_APPROVED`, `REJECTED`).
- Side-by-side **Old vs. Proposed Value** diff view with direct link to original source URL.
- Actions per proposal:
  - **Approve All**
  - **Reject All** (stores `proposal_fingerprint` to suppress identical re-proposals)
  - **Partial Approval:** Per-field checkboxes (`Approve`, `Reject`, or `Edit & Approve` inline)
- Visible review history and reviewer notes.

### 5. Data Sources (`/admin/sources`)
- List all configured providers (`TMDB`, official broadcaster feeds, etc.).
- Toggle enabled/disabled state, inspect rate-limit quota/usage, last sync, next scheduled sync, error message, and edit field-level `publishing_rules` (`AUTO_PUBLISH` vs `MANUAL_REVIEW` vs `IGNORE`).

### 6. Ingestion Jobs (`/admin/ingestion`)
- Execution table: Job name, source, start/end timestamps, duration, counts (`fetched`, `created`, `updated`, `skipped`, `queued`, `failed`), and expandable error logs.
- **Trigger Manual Sync** button for authorized `EDITOR` / `SUPER_ADMIN` users.

### 7. Audit Logs (`/admin/audit-logs`)
- Immutable log table filtering by entity, field, admin user, decision type (`ADMIN` vs `INGESTION_AUTO`), and date range showing `old_value`, `new_value`, timestamp, and reason.
