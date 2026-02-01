# Database & Migrations

## Database Rules
- Postgres only
- UUID primary keys
- `timestamptz` everywhere
- Never edit production DB manually

---

## Migration Naming

YYYYMMDDHHMM__short_description.sql

example: 20260201_001__create_patients.sql


---

## Schema Principles
- Prefer explicit columns
- Use JSONB only for extensibility
- Index foreign keys and time-based queries

---

## MVP Discipline
- Start with MVP tables
- Add columns/tables incrementally
- Never design for hypothetical use cases
