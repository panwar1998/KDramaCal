# DATA_INGESTION.md — Hybrid Ingestion & Selective Publishing

KDramaCal owns its canonical database. External APIs and feeds act only as **candidate data sources** processed through an idempotent, auditable pipeline.

---

## 1. Ingestion Pipeline

```text
External Provider / Official Feed
  -> Fetch Service (rate-limited, retry with backoff, job lock)
  -> Raw Storage (`external_records` with SHA-256 `payload_hash`)
  -> Normalization (UTC timestamps, IANA timezone, Hangul/title trimming, status mapping)
  -> Deduplication (exact `external_id_mappings` -> title/Hangul + premiere year fuzzy match)
  -> Validation (Zod schema + temporal sanity checks)
  -> Selective Publishing Policy Engine (`publishing_rules` + `field_sources`)
  ├── Eligible & Safe -> Auto-Publish to canonical DB + `change_logs` (`INGESTION_AUTO`)
  └── Restricted / Conflict / Override -> Insert into `review_queue`
```

---

## 2. Provider Licensing & Verification Checklist (Mandatory Before Integration)

No external provider may be integrated until verified against:
1. Korean drama & Korean broadcast/OTT metadata coverage.
2. Commercial-use licensing terms (if KDramaCal monetizes via ads/partnerships).
3. Rate limits and caching/storage rules.
4. Mandatory attribution text/logo requirements.
5. Image/poster hotlinking vs caching permissions.

**Candidate Providers to Evaluate in Phase 4:**
- **TMDB (The Movie Database):** Strong poster artwork, cast, genres, Hangul titles; requires commercial license review if monetized and explicit attribution; episode airtimes are frequently date-only or inaccurate for Korean broadcast times.
- **TVMaze / KOBIS / Official Korean Broadcaster & OTT Feeds (tvN, JTBC, KBS, SBS, MBC, Netflix Tudum/Press):** Official broadcaster announcements take precedence for exact `Asia/Seoul` release schedules.

---

## 3. Selective Publishing Policy Matrix

| Change Type | Default Policy | Conditions |
| :--- | :--- | :--- |
| Whitespace / casing / punctuation cleanup | `AUTO_PUBLISH` | Source enabled, field trusted, no manual override |
| Alternative / romanized title additions | `AUTO_PUBLISH` | Source enabled, valid UTF-8, no conflict |
| Synopsis update (on unverified/non-overridden field) | `AUTO_PUBLISH` | Trusted metadata source, non-empty, length bounds |
| Confidently matched cast addition | `AUTO_PUBLISH` | Exact `actor` external ID mapping exists |
| Safe genre tag addition | `AUTO_PUBLISH` | Mapped to canonical genre taxonomy |
| **New drama creation** | `MANUAL_REVIEW` | Always queued for duplicate & K-drama eligibility check |
| **New episodes & release schedules** | `MANUAL_REVIEW` | Never auto-publish unverified schedules |
| **Premiere date or release time changes** | `MANUAL_REVIEW` | High impact on user calendars |
| **Delays and cancellations** | `MANUAL_REVIEW` | High-priority alert in review queue |
| **Network / OTT platform changes** | `MANUAL_REVIEW` | Requires verification |
| **Poster / artwork replacement** | `MANUAL_REVIEW` | Prevent unwanted cover art churn |
| **Uncertain actor / duplicate drama match** | `MANUAL_REVIEW` | Queued with candidate merge suggestions |
| **Any field marked `is_manual_override = true`** | `MANUAL_REVIEW` | Never silently overwritten by automation |

---

## 4. Idempotency, Rejection Suppression & Operational Safety

1. **Idempotency:** Every fetched payload is hashed (`payload_hash`). Unchanged payloads skip reprocessing. Upserts key strictly on `(data_source_id, entity_type, external_id)` — repeated runs never duplicate dramas, episodes, or releases.
2. **Job Locking:** Uses PostgreSQL advisory lock (`pg_try_advisory_lock`) keyed by `data_source_id` so overlapping cron runs abort cleanly.
3. **Rejection Suppression:** When an admin rejects a `review_queue` proposal, its `proposal_fingerprint` (hash of entity + proposed field values) is preserved. Future syncs proposing the exact same rejected values are ignored unless the external source presents a materially different value.
4. **Partial Approval:** Admins can approve safe fields (e.g., synopsis) while rejecting or manually editing risky fields (e.g., premiere date) in the same review item.
