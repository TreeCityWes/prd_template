# Database Reference

> Load this file when working on: schema design, migrations, queries, ORM usage, data modeling.

---

## Database Technology

<!-- e.g., PostgreSQL, SQLite, MongoDB, Redis — define what is used and why -->

---

## ORM / Query Layer

<!-- e.g., Prisma, SQLAlchemy, raw SQL, Drizzle -->

---

## Schema Overview

| Table / Collection | Purpose | Key Fields |
|--------------------|---------|------------|
|                    |         |            |

---

## Migration Strategy

- Tool:
- Convention for naming migrations:
- How to run migrations:
- How to rollback:

---

## Indexing Strategy

| Table | Indexed Columns | Reason |
|-------|-----------------|--------|
|       |                 |        |

---

## Data Retention & Archival

- Retention policy:
- Soft delete or hard delete:
- Archival strategy:

---

## Sensitive Data Handling

- Encrypted fields:
- PII fields:
- Audit trail requirements:

---

## Performance Checklist

- [ ] Indexes on all foreign keys
- [ ] Indexes on all frequently filtered/sorted columns
- [ ] No unbounded queries (always paginated or limited)
- [ ] Connection pooling configured
- [ ] Slow query logging enabled
- [ ] Read replicas considered for read-heavy workloads

---

## Known Risks / Edge Cases

<!-- Cascade behaviors, large table concerns, migration lock risks, etc. -->
