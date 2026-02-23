# Infrastructure Reference

> Load this file when working on: deployment, CI/CD, environment config, hosting, scaling, monitoring.

---

## Hosting & Deployment Target

<!-- e.g., Vercel, AWS, GCP, self-hosted VPS, Docker -->

---

## Environments

| Environment | Purpose            | URL / Access |
|-------------|--------------------|--------------|
| local       | Development        |              |
| staging     | QA / Review        |              |
| production  | Live               |              |

---

## CI/CD Pipeline

- Platform: (e.g., GitHub Actions, CircleCI, GitLab CI)
- Trigger: (e.g., push to main, PR merge)
- Steps:
  1.
  2.
  3.

---

## Environment Variables

| Variable | Purpose | Required | Secret |
|----------|---------|----------|--------|
|          |         |          |        |

> Never commit secrets. Use `.env.example` for documentation.

---

## Scaling Strategy

- Expected baseline load:
- Failure points at 10x scale:
- Failure points at 100x scale:
- Horizontal vs vertical scaling decision:
- Auto-scaling rules:

---

## Observability

- Logging: (tool, log levels, structured format)
- Metrics: (tool, key metrics tracked)
- Alerting: (thresholds, on-call routing)
- Tracing: (distributed tracing if applicable)
- Uptime monitoring:

---

## Backup & Recovery

- Database backup frequency:
- Backup retention:
- Recovery time objective (RTO):
- Recovery point objective (RPO):

---

## Security Checklist

- [ ] Secrets managed via secret manager (not env files in repo)
- [ ] TLS/HTTPS enforced in all environments
- [ ] Dependency scanning enabled (e.g., Dependabot)
- [ ] Container images scanned for vulnerabilities
- [ ] Principle of least privilege on all IAM/service roles
- [ ] Firewall / network ACLs configured
- [ ] DDoS protection in place

---

## Known Risks / Edge Cases

<!-- Cold start latency, region failover, third-party dependency outages, etc. -->
