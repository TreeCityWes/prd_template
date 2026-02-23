# API Reference

> Load this file when working on: API routes, request/response contracts, versioning, error handling, rate limiting.

---

## API Style

<!-- e.g., REST, GraphQL, tRPC, gRPC — define the chosen approach -->

---

## Base URL & Versioning

- Base URL:
- Versioning strategy: (e.g., `/v1/`, header-based, none)

---

## Endpoint Inventory

| Method | Path | Auth Required | Description |
|--------|------|---------------|-------------|
|        |      |               |             |

---

## Request / Response Standards

- Content-Type: `application/json`
- Date format:
- Pagination style: (e.g., cursor, offset/limit)
- Null handling:

---

## Standard Error Response Shape

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {}
  }
}
```

---

## Error Code Registry

| Code | HTTP Status | Meaning |
|------|-------------|---------|
|      |             |         |

---

## Rate Limiting

- Strategy:
- Limits per tier:
- Headers returned:

---

## Performance Checklist

- [ ] Endpoints respond < 200ms p99 under expected load
- [ ] Pagination enforced on all list endpoints
- [ ] N+1 queries eliminated
- [ ] Caching strategy defined for read-heavy routes
- [ ] Payload size limits enforced

---

## Known Risks / Edge Cases

<!-- Timeout behavior, partial failures, idempotency concerns, etc. -->
