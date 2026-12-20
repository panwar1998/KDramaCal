# API_CONTRACTS.md — REST API v1 Specification

**Base URL:** `/api/v1`  
**Format:** JSON (`application/json`), OpenAPI 3.1 documented at `/api/docs` (Swagger UI in non-prod / protected in prod).  
**Shared Contract Package:** `@kdramacal/types` + `@kdramacal/validation`

---

## 1. Standard Response & Error Envelopes

### Paginated Response
```json
{
  "data": [],
  "meta": {
    "page": 1,
    "pageSize": 24,
    "totalItems": 120,
    "totalPages": 5
  }
}
```

### Standard Error Response
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid season parameter. Expected winter, spring, summer, or autumn.",
    "details": [
      { "field": "season", "message": "Invalid enum value" }
    ],
    "requestId": "req_01J..."
  }
}
```

---

## 2. Public Endpoints (Website & Mobile)

| Method & Path | Query / Body Params | Purpose |
| :--- | :--- | :--- |
| `GET /api/v1/health` | — | Service & DB readiness check |
| `GET /api/v1/calendar/today` | `tz` (IANA, default `UTC`), `interestedIds` (optional CSV), `genre`, `network` | Today's releases + upcoming premieres + popular airing + recently added |
| `GET /api/v1/calendar/week` | `startDate` (`YYYY-MM-DD`), `tz`, `interestedIds`, `airingOnly`, `genre`, `network` | Monday–Sunday episode releases grouped by local day |
| `GET /api/v1/calendar/month` | `year`, `month` (`1..12`), `tz`, `interestedIds`, `airingOnly`, `genre` | Daily release summaries & counts for month grid |
| `GET /api/v1/seasons` | — | Available years and seasons with drama counts |
| `GET /api/v1/seasons/:year/:season` | `genre`, `status`, `network`, `sort`, `page`, `pageSize` | Seasonal chart dramas (`winter\|spring\|summer\|autumn`) |
| `GET /api/v1/upcoming` | `window` (`month\|quarter\|year\|tba`), `genre`, `network`, `verifiedOnly`, `page` | Upcoming dramas with verification status |
| `GET /api/v1/trending` | — | Trending this week, Most anticipated, Popular airing, Most highlighted (with explicit `methodology` metadata per list) |
| `GET /api/v1/dramas` | `q`, `genre`, `actor`, `year`, `status`, `network`, `sort`, `page`, `pageSize` | Browse & filter catalog |
| `GET /api/v1/dramas/batch` | `ids` (CSV UUIDs) | Hydrate `My List` dramas from local IDs |
| `GET /api/v1/dramas/:slug` | — | Full drama detail, cast, seasons, all episodes & release schedule |
| `GET /api/v1/genres` | — | All genres with drama counts |
| `GET /api/v1/networks` | — | Verified networks & OTT platforms |
| `GET /api/v1/actors` | `q`, `page`, `pageSize` | Browse/search actors |
| `GET /api/v1/actors/:slug` | — | Actor profile & drama filmography |
| `GET /api/v1/search` | `q` (English, Romanized, or Hangul), `limit` | Unified fast search across dramas & actors |
| `POST /api/v1/highlights` | `{ clientId, dramaId, interested: boolean }` | Optional anonymous highlight sync for KDramaCal interest counts |
| `GET /api/v1/highlights` | `clientId` | Fetch highlights associated with an anonymous `clientId` |

---

## 3. Admin Endpoints (`/api/v1/admin/*`, RBAC Protected)

| Method & Path | Role Required | Purpose |
| :--- | :--- | :--- |
| `POST /api/v1/admin/auth/login` | Public | Admin login (returns secure cookie / session token) |
| `POST /api/v1/admin/auth/logout` | Authenticated | Invalidate admin session |
| `GET /api/v1/admin/auth/me` | Authenticated | Current admin profile & role |
| `GET /api/v1/admin/dashboard` | `REVIEWER+` | KPI counts (total, airing, upcoming, pending reviews, failed jobs, conflicts) |
| `GET /api/v1/admin/dramas` | `REVIEWER+` | Admin drama search including archived/drafts |
| `POST /api/v1/admin/dramas` | `EDITOR+` | Create drama manually (marks fields as `is_manual_override = true`) |
| `PATCH /api/v1/admin/dramas/:id` | `EDITOR+` | Update drama fields + record `change_logs` + lock overridden fields |
| `POST /api/v1/admin/dramas/:id/archive` | `EDITOR+` | Archive/unarchive drama |
| `GET /api/v1/admin/dramas/:id/duplicates` | `REVIEWER+` | Potential duplicate candidates |
| `POST /api/v1/admin/episodes` | `EDITOR+` | Create episode(s) |
| `PATCH /api/v1/admin/episodes/:id` | `EDITOR+` | Edit episode metadata |
| `POST /api/v1/admin/releases` | `EDITOR+` | Create single or bulk episode release schedules |
| `PATCH /api/v1/admin/releases/:id` | `EDITOR+` | Update date/time/timezone/status (`DELAYED`, `CANCELLED`, `CONFIRMED`) |
| `GET /api/v1/admin/review-queue` | `REVIEWER+` | List pending/resolved review items with filters |
| `POST /api/v1/admin/review-queue/:id/decision` | `REVIEWER+` | Approve all, reject all, or **partially approve** per field with optional manual edits |
| `GET /api/v1/admin/sources` | `EDITOR+` | List configured providers, status, rate limits |
| `PATCH /api/v1/admin/sources/:id` | `SUPER_ADMIN` | Enable/disable source, update field-level `publishing_rules` |
| `GET /api/v1/admin/ingestion-jobs` | `REVIEWER+` | View job execution history & counts |
| `POST /api/v1/admin/ingestion-jobs/trigger` | `EDITOR+` | Trigger manual sync for a specific provider |
| `GET /api/v1/admin/audit-logs` | `REVIEWER+` | Query `change_logs` by entity, admin, or date |
