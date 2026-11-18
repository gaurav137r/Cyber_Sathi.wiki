# Database & Storage

## Current local design

The API uses **PostgreSQL 16** with **Prisma 6**. Evidence binaries live in object storage (MinIO locally, Supabase Storage in production) with metadata rows in Postgres. Redis 7 supports cache and BullMQ queue infrastructure.

## Prisma models

| Model | Purpose | Retention |
|---|---|---|
| `User` | Account holder for a case (auth identity fields arrive via Supabase) | Until account deletion or last case purge |
| `Case` | Private case record: status, category, transcript, structured fields, entities, tracking number | Active until `ARCHIVED`; archived cases kept 24 months, then eligible for purge |
| `EvidenceItem` | Evidence metadata (type, storage key, extracted text/entities); binaries in object storage | Same window as parent case |
| `ReportVersion` | `INTERNAL` full snapshot or `PUBLIC_REDACTED` derivative | Same as case; public redacted kept while a post is live |
| `Conversation` | Bland AI voice conversation session linked to a case | Same window as parent case |
| `Message` | Single voice/chat message within a conversation | Same window as parent conversation |
| `SocialPost` | Stage 5 social post generation (caption, hashtags, platform, image URL) | Same as case; deleted when case is archived |
| `GeneratedImage` | AI background / composed poster job metadata | Same as parent case; files cleaned up on purge |
| `Profile` | Extended public user profile (contact, identity, KYC-adjacent fields stored encrypted) | Until user deletion |
| `AuditLogEntry` | Append-only confirmation/action log for irreversible actions | 36 months, then eligible for purge |

## Case lifecycle

The implemented Prisma `CaseStatus` values are:

```text
DRAFT -> PROCESSING -> CLASSIFIED -> REVIEWED -> FILED -> RESOLVED
```

`ARCHIVED` can be reached from most states. Invalid transitions (e.g. `DRAFT -> FILED`) return HTTP 400/422.

## Data boundaries

- Structured case metadata belongs in the relational store.
- Evidence binaries belong in object storage, with metadata associated to the case.
- Audit history records important changes and must not be treated as user-editable content.
- Public content must be a separate redacted report version (`PUBLIC_REDACTED`).

## Retention

The documented target is **24 months** for archived cases and **36 months** for audit records. A purge job remains planned.

`[TO BE DEFINED]` Production schema migration history, backup/restore procedure, deletion verification, and field-level encryption implementation.

See [System Architecture](System-Architecture) and [Data & Resources](Data-and-Resources).