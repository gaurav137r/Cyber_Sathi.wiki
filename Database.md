# Database & Storage

## Current local design

The API scaffold uses PostgreSQL 16 with Prisma. The documented models include `User`, `Case`, `EvidenceItem`, `ReportVersion`, and `AuditLogEntry`.

MinIO provides S3-compatible object-storage plumbing for evidence binaries. Redis supports cache and BullMQ queue infrastructure.

## Case lifecycle

The implemented Prisma status values are:

```text
DRAFT -> PROCESSING -> CLASSIFIED -> REVIEWED -> FILED -> RESOLVED
```

`ARCHIVED` can be reached from most states according to the case state machine.

## Data boundaries

- Structured case metadata belongs in the relational store.
- Evidence binaries belong in object storage, with metadata associated to the case.
- Audit history records important changes and must not be treated as user-editable content.
- Public content must be a separate redacted report version.

## Retention

The documented target is 24 months for archived cases and 36 months for audit records. A purge job remains planned.

`[TO BE DEFINED]` Production schema migration history, backup/restore procedure, deletion verification, and field-level encryption implementation.

See [System Architecture](System-Architecture) and [Data & Resources](Data-and-Resources).
