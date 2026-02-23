# Auth Reference

> Load this file when working on: authentication, authorization, sessions, tokens, permissions, roles.

---

## Auth Strategy

<!-- e.g., JWT, OAuth2, session-based, API keys — define the chosen approach -->

---

## Token / Session Lifecycle

- Issuance:
- Expiry:
- Refresh:
- Revocation:

---

## Roles & Permissions

| Role | Permissions | Notes |
|------|-------------|-------|
|      |             |       |

---

## Protected Routes / Endpoints

| Route/Endpoint | Required Role | Notes |
|----------------|---------------|-------|
|                |               |       |

---

## Sensitive Data Boundaries

- What data is considered sensitive:
- Where it is stored:
- How it is encrypted:
- Who can access it:

---

## Trust Boundaries

- Trusted callers:
- Untrusted inputs:
- Validation rules at boundary:

---

## Security Checklist

- [ ] Passwords hashed with bcrypt/argon2
- [ ] Tokens signed and verified
- [ ] Short-lived access tokens with refresh rotation
- [ ] Rate limiting on auth endpoints
- [ ] Brute-force protection
- [ ] Secure cookie flags (HttpOnly, Secure, SameSite)
- [ ] CSRF protection where applicable
- [ ] Audit logging for auth events

---

## Known Risks / Edge Cases

<!-- Document known attack vectors and mitigations -->
