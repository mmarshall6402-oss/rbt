# FieldTrack

A fieldwork tracker for BCBA trainees and their supervisors. It logs supervised hours, checks them against BACB rules, and produces the signed monthly and final verification forms the board requires.

## What it does
- **BACB rules engine** (`packages/rules`): monthly min/max hours, supervision and observation percentages, the 1.33 rule for mixed fieldwork types, the adjustment table when a month misses a requirement, signing deadlines, and the five-year fieldwork window
- **Forms:** prefilled Monthly and Final Fieldwork Verification PDFs with in-app e-signatures (attestation plus typed-name intent)
- **Planning:** finish-month forecast from recent pace, a hours-per-week planner, and monthly progress toward the cap
- **Supervisor workflow:** invite links, entry review comments, and deadline reminder emails
- Import and export CSV, printable hours log, and Stripe billing

## Architecture
| Layer | Tech |
|---|---|
| Web | React + Vite (TypeScript), Playwright e2e, axe WCAG 2.1 AA checks |
| API | Fastify + Kysely + Zod (TypeScript), Vitest |
| Database | PostgreSQL 16 with row-level security and versioned SQL migrations |
| Infra | Terraform for AWS: ECS Fargate, ALB, RDS (KMS, PITR, Multi-AZ in prod), CloudFront + S3, WAF, Cognito (MFA), SES, S3 Object Lock for signed records. See [`infra/README.md`](infra/README.md) |
| CI/CD | GitHub Actions with OIDC deploy roles, CodeQL, Trivy image scan, OWASP ZAP baseline, pinned actions. One image is built once and promoted staging → prod |

## Run locally
```bash
pnpm install
pnpm db:up && pnpm db:migrate
pnpm dev:api      # in one terminal
pnpm dev:web      # in another
pnpm test
```
Copy `.env.example` to `.env` first. A free single-service test deploy (Render + Neon) is described in [`deploy/render`](deploy/render).
