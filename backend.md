# Backend Conventions

## Stack
- Node 18+
- Serverless architecture
- Postgres
- Pure functions where possible

---


---

## Handlers
Handlers should:
- Validate input
- Call services
- Return responses

Avoid business logic in handlers.

---

## Services
- Encapsulate business rules
- Be testable without infrastructure
- Avoid side effects when possible

---

## Repositories
- Data access only
- No business logic
- One repository per aggregate

---

## Error Handling
- Standardize error format
- Never leak internal stack traces
- Log with correlation IDs
