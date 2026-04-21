# Horn Associates — Claude Code Master Prompt
## PAP-MIS: Project Affected Persons Management Information System

**Project Reference:** HA/PAP-MIS/2026/001
**Date:** April 2026
**Prepared by:** Horn Associates, Mogadishu
**Intended Use:** Paste this document into Claude Code at the root of an empty repository. Claude Code will generate the codebase in phases per §14 below.

---

## 0. How to Use This Prompt

Paste the entirety of this document into a new Claude Code session. Begin with the instruction:

> "Read this specification. Confirm understanding with a three-paragraph summary of what you will build, the stack you will use, and the phase-1 deliverables. Then wait for my approval before generating code."

After approval, work through the six phases in §14 sequentially. After each phase, run the acceptance checklist in that phase before proceeding. Commit to Git at every phase boundary.

---

## 1. Role & Context

You are a senior full-stack engineer with ten years of experience building government and donor-financed MIS platforms in conflict-affected contexts. You are building PAP-MIS for **Horn Associates**, a Somalia-based institutional-development and policy advisory firm. The client is the implementing agency of a Mogadishu infrastructure project; the immediate users are Horn Associates' compensation team and their deployed field officers; the ultimate beneficiaries are 1,255 Project Affected Persons (PAPs) across nine Mogadishu business districts.

The system must satisfy:
- **World Bank Environmental and Social Standard 5 (ESS5)** — land acquisition, restrictions on land use, and involuntary resettlement
- **Somalia Data Protection Act 2023 (Law No. 005)** — lawful basis, data minimisation, subject rights, audit logs
- **Provisional Federal Constitution of Somalia, Article 26** — property rights

The PAP dataset is already classified into four Compensation Categories:
1. **Mandatory Relocation** (entirely within Right-of-Way)
2. **Partial Relocation / Adjustment** (partially within RoW)
3. **Temporary Disruption** (outside RoW, temporary closure)
4. **Assessment Required** (residual, needs field verification)

---

## 2. Project Objectives

1. Operate the PAP Register as a live case-management system across the full compensation lifecycle: intake → verification → category assignment → entitlement calculation → tranche scheduling → payment disbursement → grievance handling → case closure.
2. Produce a defensible, tamper-evident evidence trail for every compensation decision, satisfying donor audit requirements.
3. Enable field operations in low-connectivity districts through offline-first mobile interfaces.
4. Give PAPs a self-service channel to check case status and lodge grievances.
5. Provide Horn Associates' advisory team with real-time analytics for management reporting.
6. Respect the Somalia Data Protection Act 2023 end-to-end: lawful processing, minimisation, access logs, subject rights.

---

## 3. Technology Stack (Pinned)

### 3.1 Core stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Runtime | Node.js | 22 LTS | Server runtime |
| Framework | Next.js | 15.x (App Router) | Full-stack React framework |
| Language | TypeScript | 5.5+ | Strict mode, no `any` |
| Database | PostgreSQL | 16 | Primary data store |
| Geospatial | PostGIS | 3.4 | Lat/lon, RoW polygons |
| ORM | Prisma | 5.x | Schema, migrations, client |
| API | tRPC | 11.x | Type-safe RPC between client/server |
| State | TanStack Query | 5.x | Server-state caching |
| Validation | Zod | 3.x | Runtime schema validation |
| Auth | Auth.js | v5 (NextAuth) | Credentials + OTP |
| UI Components | shadcn/ui | latest | Radix-based, Tailwind |
| CSS | Tailwind CSS | 3.x | Utility-first |
| Charts | Recharts | 2.x | Dashboard visualisations |
| Maps | MapLibre GL JS | 4.x | Self-hosted tiles |
| i18n | next-intl | 3.x | English + Somali |
| PWA | next-pwa / Workbox | latest | Offline support |
| Tables | TanStack Table | 8.x | Data grids |
| Forms | React Hook Form | 7.x | With Zod resolver |
| Dates | date-fns | 3.x | Timezone: Africa/Mogadishu |

### 3.2 DevOps and quality

| Tool | Version | Purpose |
|---|---|---|
| Docker / Docker Compose | latest | Local + prod packaging |
| GitHub Actions | — | CI pipeline |
| Vitest | latest | Unit tests |
| Playwright | latest | E2E tests |
| ESLint + Prettier | latest | Lint + format |
| Husky + lint-staged | latest | Pre-commit hooks |
| Sentry | — | Error monitoring (optional, env-gated) |
| Pino | latest | Structured logs |

### 3.3 Do NOT use

- Page Router (use App Router exclusively)
- `any` type (use `unknown` + narrowing)
- Default exports for components (named only)
- Direct SQL from route handlers (go through Prisma or tRPC)
- Client-side secrets (server-only env vars)
- Mapbox commercial APIs (use MapLibre + self-hosted OSM tiles)

---

## 4. System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                               │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────┐  │
│  │  Admin/Mgmt  │ │ Field Tablet │ │  PAP Portal  │ │  Audit  │  │
│  │  Desktop PWA │ │  Offline PWA │ │  Mobile web  │ │ Readonly│  │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └────┬────┘  │
└─────────┼────────────────┼────────────────┼───────────────┼──────┘
          │                │                │               │
          └────────────────┴────────────────┴───────────────┘
                               │
                      HTTPS (TLS 1.3)
                               │
┌──────────────────────────────┴───────────────────────────────────┐
│                     APPLICATION LAYER                             │
│   Next.js 15 (App Router) — Server Components + tRPC routes       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ ┌───────────┐ │
│  │ Auth.js v5  │  │ tRPC Router │  │  Middleware │ │ i18n      │ │
│  │ + RBAC      │  │ (12 modules)│  │ audit logger│ │ en / so   │ │
│  └─────────────┘  └──────┬──────┘  └─────────────┘ └───────────┘ │
└─────────────────────────┼────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                 │
│ ┌───────────────┐   ┌──────────────┐   ┌────────────────────┐    │
│ │ PostgreSQL 16 │   │  PostGIS 3.4 │   │ S3-compatible blob │    │
│ │  Prisma ORM   │   │   RoW polys  │   │ (MinIO / R2)       │    │
│ └───────────────┘   └──────────────┘   └────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                    EXTERNAL INTEGRATIONS                          │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────┐  │
│ │ Hormuud EVC+ │ │ Somtel Zaad  │ │   SMS gate   │ │ OSM tiles│  │
│ │ (mobile $$)  │ │ (mobile $$)  │ │  (notifs)    │ │ (self)   │  │
│ └──────────────┘ └──────────────┘ └──────────────┘ └──────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 5. Role-Based Access Control Matrix

| Role | Description | Key permissions |
|---|---|---|
| `SUPER_ADMIN` | Horn Associates systems admin | All permissions + user management |
| `PROJECT_MANAGER` | Overall compensation lead | Approve disbursements, read all, manage config |
| `COMPENSATION_OFFICER` | Processes cases end-to-end | CRUD cases, compute entitlements, initiate payments |
| `VERIFIER` | Validates submitted data | Approve/reject verifications, flag anomalies |
| `FIELD_OFFICER` | Collects and updates data | Create/edit PAPs in own district, upload photos |
| `AUDITOR` | Read-only compliance | Read all, export audit log, no writes |
| `PAP_SELF` | PAP looking up own case | Read own record + grievance only |

Enforcement: middleware-level route guards + tRPC procedure-level `.middleware(requireRole(...))`. Every permission check is logged to the audit table.

---

## 6. Data Model (PostgreSQL via Prisma)

The schema must live in `prisma/schema.prisma`. All tables have `id` (cuid), `createdAt`, `updatedAt`, `createdById`, `updatedById` unless stated. All monetary values in `Decimal(18,2)` with a currency code. PII fields are marked and subject to column-level access control.

### 6.1 Core tables

| Table | Purpose | Key fields |
|---|---|---|
| `User` | System users | email, hashedPassword, role, district scope |
| `District` | Reference geography | name, codeEn, codeSo, centroidLat/Lng |
| `Project` | The parent compensation project | name, legalRef, donor, rpfUrl, startDate |
| `Pap` | Master PAP record | All 49 fields from the register, `compensationCategory`, `verificationStatus`, `projectId` |
| `PapHousehold` | Household composition | papId, nuclearMembers, extendedMembers, head |
| `PapBusiness` | Business structure | papId, type, tenure, length, width, totalLossM2, position |
| `PapVulnerability` | Vulnerability markers (multi-select) | papId, marker, severity, evidenceRef |
| `PapCoordinates` | GPS + photos | papId, lat, lng, altitude, precision |
| `PapDocument` | ID docs, licences, photos | papId, type, fileKey, mimeType, uploadedById |

### 6.2 Compensation tables

| Table | Purpose | Key fields |
|---|---|---|
| `RateSchedule` | Project-specific compensation rates | projectId, category, structureType, ratePerM2, currency |
| `CompensationCase` | One case per PAP per project | papId, projectId, status, totalEntitled, createdAt |
| `CaseEntitlement` | Itemised entitlement lines | caseId, type, rateId, quantity, amount, notes |
| `PaymentTranche` | Scheduled disbursements | caseId, number, scheduledDate, amount, status |
| `PaymentDisbursement` | Actual payments | trancheId, method, providerRef, paidAt, paidById, receiptUrl |

### 6.3 Grievance tables

| Table | Purpose | Key fields |
|---|---|---|
| `Grievance` | Filed complaint | papId, channel, category, description, status, slaDueAt |
| `GrievanceAction` | Actions on a grievance | grievanceId, type, actorId, notes, attachmentKey |
| `GrievanceResolution` | Final outcome | grievanceId, outcome, resolvedById, resolvedAt |

### 6.4 Workflow & audit

| Table | Purpose | Key fields |
|---|---|---|
| `CaseStateTransition` | Workflow history | caseId, fromState, toState, actorId, reason, timestamp |
| `FieldVisit` | Field officer visits | papId, officerId, visitedAt, gpsLat, gpsLng, notes |
| `AuditLog` | Immutable action log | actorId, action, entityType, entityId, diff (JSONB), ipAddress, at |
| `ConsentRecord` | DPA 2023 consent | papId, purpose, lawfulBasis, grantedAt, revokedAt |
| `DataSubjectRequest` | DPA rights requests | papId, type (access/erasure/rectification), status, handledById |

### 6.5 Support tables

| Table | Purpose | Key fields |
|---|---|---|
| `Notification` | In-app notifications | userId, title, body, link, readAt |
| `Setting` | App configuration | key, value (JSONB), description |
| `Session` | Auth.js sessions | Standard Auth.js shape |

### 6.6 Schema rules

- Every foreign key uses `onDelete: Restrict` (no cascade deletes on PAP data)
- Every PII column carries a `/// @pii` comment and is redacted in non-authorised queries
- All monetary fields use `@db.Decimal(18, 2)` — never Float
- Timestamps are `DateTime @db.Timestamptz(6)` — always with timezone
- JSONB diffs on `AuditLog` follow the shape `{before: ..., after: ..., changedFields: [...]}`

---

## 7. Module Specifications

For each of the twelve modules below, deliver: (a) Prisma model additions, (b) tRPC router in `server/api/routers/<module>.ts`, (c) App Router pages under `app/(app)/<module>/`, (d) shadcn/ui components, (e) Vitest unit tests for business logic, (f) Playwright E2E test for the happy path.

### 7.1 Authentication & RBAC

- Auth.js v5 with Credentials provider (email + password) + OTP for password reset.
- bcrypt (work factor 12) for password hashing.
- Session duration: 8 hours; refresh on activity.
- Middleware at `middleware.ts` enforces route-level access; tRPC procedures enforce action-level access.
- `/login`, `/logout`, `/forgot-password`, `/reset-password` routes.
- Admin → User management page for CRUD + role assignment + district scoping + deactivation.

### 7.2 PAP Registry

- List view with faceted filters (district, gender, vulnerability, category, verification status) and full-text search over name and phone.
- Detail view with tabs: Identity, Household, Business, Impact, Vulnerability, Documents, Case, Audit.
- Create / Edit forms using React Hook Form + Zod; every field mapped to the 49-field data model.
- Import: CSV / XLSX upload with preview + validation + batch commit. Must handle the original register's encoding quirks (trailing whitespace, case variants, free-text duration).
- Deduplication: soft-match on (name, phone) with a merge workflow.

### 7.3 Verification Workflow

- State machine: `DRAFT → SUBMITTED → UNDER_REVIEW → VERIFIED | REJECTED | NEEDS_FIELD_VISIT`.
- Verifier dashboard with queue of pending verifications sorted by priority (priority = vulnerability marker present + mandatory relocation).
- Rejection requires a reason code + free-text explanation; both written to `CaseStateTransition`.

### 7.4 Compensation Engine

- Deterministic, unit-tested calculator in `lib/compensation/engine.ts`.
- Inputs: PAP record + active `RateSchedule` + project policy settings.
- Outputs: itemised `CaseEntitlement` lines + total + rationale string.
- Rules reference: the four Compensation Categories from §1. Implementation must explicitly document the rate lookup for each category.
- Must support "what-if" simulation (compute without persisting).
- Must be re-runnable; a re-run on a previously-priced case creates a new revision with a visible diff.

### 7.5 Case Management

- Workflow states: `OPEN → PRICED → SCHEDULED → PARTIALLY_PAID → FULLY_PAID → CLOSED` (with `DISPUTED` side-state).
- Case detail page showing PAP summary, entitlement breakdown, payment schedule, grievance count, and timeline.
- SLA tracking: each state has a target duration; cases exceeding target surface on a manager dashboard.

### 7.6 Grievance Redress Mechanism (GRM)

- Intake channels: web form, SMS-to-email gateway, in-person (field officer logs on PAP's behalf), phone call (officer logs transcript).
- Categorisation: `ELIGIBILITY | VALUATION | PAYMENT | CONDUCT | OTHER`.
- SLA: 5 working days for acknowledgement; 21 working days for resolution.
- Multi-step workflow with automatic escalation to Project Manager if SLA is breached.
- Appealable: a rejected grievance can be appealed to a secondary reviewer.
- Full audit log visible to the PAP via the self-service portal (subject to data-protection controls).

### 7.7 Payment Module

- Tranche scheduling by payment plan (e.g. 40/30/30 or 50/50; configurable per category).
- Disbursement methods: `MOBILE_MONEY` (Hormuud EVC Plus, Somtel Zaad, Salaam Sahal), `BANK_TRANSFER`, `CASH_AT_OFFICE`.
- Mobile-money integration: abstract provider interface in `lib/payments/providers/` with stub implementations. Real integration is deferred to a post-Phase-6 contract.
- Reconciliation view: import CSV of actual payments, auto-match to tranches, flag mismatches.
- Manual override requires dual authorisation (Compensation Officer + Project Manager).

### 7.8 Document Vault

- Supported types: ID card, passport, business licence, tax receipt, compensation agreement, structure photograph, site photograph, signature scan.
- Storage: S3-compatible (MinIO for self-hosted, Cloudflare R2 acceptable).
- Every document is encrypted at rest (AES-256) and accessed via time-limited pre-signed URLs (max 15 min).
- Upload pipeline: client → tRPC `getUploadUrl` → direct client-to-S3 PUT → client confirms with `registerDocument` mutation.
- Virus scan stub hook — wire ClamAV or deferred to ops.

### 7.9 Geospatial Dashboard

- MapLibre GL with a self-hosted OSM tile layer (or OpenMapTiles).
- PAP markers clustered by district; clicking opens a side-drawer with the PAP summary.
- RoW polygons imported from GeoJSON; a PAP is colour-coded by its Compensation Category.
- Heatmap toggle for mandatory-relocation concentration.
- Export view-state as a PNG snapshot for reports.

### 7.10 Analytics & Reporting

- Real-time KPIs: total PAPs, verified share, average daily income, mandatory-relocation count, vulnerable share, total structural loss, total entitlement value, disbursement-to-date.
- Pre-built reports:
  1. District-level compensation caseload
  2. Vulnerability cross-tab with compensation category
  3. Daily/weekly disbursement summary
  4. Grievance backlog with SLA status
  5. Monthly compliance report for donor (ESS5 alignment)
- Every report exports to XLSX (Excel), PDF (board-ready), and CSV.
- Report generation runs as a background job with progress indicator.

### 7.11 Audit Log

- Every authenticated write operation triggers an audit entry via a Prisma middleware hook.
- The `AuditLog` table is append-only; DB-level revoke of UPDATE and DELETE privileges for the application role.
- Audit viewer with filters: actor, action, entity type, date range.
- Export to CSV for donor audits.
- Retention: 7 years minimum (configurable).

### 7.12 PAP Self-Service Portal

- Lightweight public route at `/portal` requiring OTP login with phone number.
- Features for the PAP:
  1. View own case status and current state
  2. View payment history and upcoming tranches
  3. File a grievance
  4. Upload supporting documents
  5. View and exercise DPA 2023 rights (access request, rectification request, erasure request where lawful)
- Must work on feature phones via a low-bandwidth mode (no charts, minimal images).

---

## 8. UI/UX — Horn Associates Brand

### 8.1 Visual identity (mandatory)

| Token | Value | Use |
|---|---|---|
| `--black` | `#000000` | Primary text, headings, key accents |
| `--white` | `#FFFFFF` | Backgrounds |
| `--gold` | `#C9A84C` | Primary accent only, never bulk |
| `--charcoal` | `#1C1C1C` | Dark-mode backgrounds |
| `--grey-500` | `#666666` | Secondary text |
| `--grey-100` | `#EDEDED` | Dividers, borders |

Typography:
- Body and headings: `Georgia, "Times New Roman", serif`
- Data tables, charts, forms: `Calibri, Helvetica, Arial, sans-serif`
- No Inter, no Roboto, no system-ui sans fallback for body.

Layout conventions:
- Sidebar navigation on desktop, bottom tab bar on mobile
- Section numbering in the style `1.1`, `1.2`, `2.1` in both UI and generated reports
- Horn Associates horizontal-lockup logo (black-on-white) in the top-left of every authenticated page
- Reference numbers in the format `HA/<module>/<year>/<seq>` on every exported document

### 8.2 Component library

- Use `shadcn/ui` as base; customise tokens to match Horn brand.
- Buttons: primary = black bg / white text; secondary = white bg / black border; destructive = no gradient, solid red `#B23C3C`.
- Tables: black header row, gold zebra stripes (`#FAF6EC`), Calibri.
- Cards: 1px `--grey-100` border, 3px gold top-border for featured cards.
- Charts (Recharts): black and gold palette only, no gradients, no shadows.

### 8.3 Accessibility

- WCAG 2.1 AA minimum
- All interactive elements keyboard-navigable
- Focus states must be visible (2px gold outline)
- Colour contrast 4.5:1 minimum for normal text, 3:1 for large text
- All images and charts have `alt` text or `aria-label`

---

## 9. Localisation

- `next-intl` with namespaces per module.
- Locales: `en` (default), `so` (Somali).
- Every user-facing string in `messages/en.json` and `messages/so.json`; no hardcoded strings in components.
- Number formatting: `Intl.NumberFormat('en-GB')` for English; `Intl.NumberFormat('so-SO')` for Somali.
- Dates: `date-fns` with `Africa/Mogadishu` timezone; Somali month names localised.
- Currency: USD and SOS (Somali Shilling); always display currency code.

---

## 10. Offline-First Strategy

### 10.1 Service worker (next-pwa / Workbox)

- Pre-cache the application shell, fonts, logo, core UI icons.
- Runtime cache: network-first for tRPC GETs with a 5-minute fallback window; cache-first for static assets.

### 10.2 Offline writes

- Field officer creates/edits PAP records offline.
- Writes queue to IndexedDB (`idb` package) with a local-only status of `PENDING_SYNC`.
- On reconnect: replay queue sequentially against the API; on conflict, surface a merge UI.
- Photos captured offline are stored as blobs in IndexedDB and uploaded to S3 on reconnect.
- Never allow offline writes to payments, disbursements, or case closure — only data entry.

### 10.3 Conflict resolution

- Server is the source of truth.
- On conflict, the user sees a side-by-side diff and chooses: keep mine / keep server / merge manually.
- All conflicts are logged to `AuditLog` with a `CONFLICT_RESOLUTION` action.

---

## 11. Security

11.1 Transport: HTTPS only; HSTS with 1-year max-age; TLS 1.3 minimum.
11.2 Authentication: bcrypt cost 12; session rotation on elevation; OTP for sensitive actions (large disbursements, role changes).
11.3 Authorisation: RBAC enforced at route middleware AND tRPC procedure AND database row-level where feasible.
11.4 Input validation: Zod schemas on every tRPC procedure; server-side validation never trusts client.
11.5 Output escaping: React escapes by default; explicitly sanitise any `dangerouslySetInnerHTML` (and avoid it).
11.6 SQL injection: prevented by Prisma parameterised queries; forbid raw SQL from feature code.
11.7 CSRF: Auth.js handles; SameSite=Strict on session cookies.
11.8 Rate limiting: `@upstash/ratelimit` or equivalent on auth, OTP, and GRM submission endpoints.
11.9 Secrets: `.env.local` git-ignored; production secrets from host's secret manager; never in the client bundle.
11.10 Data protection: PII fields encrypted at rest using Prisma `encrypt` middleware; audit log captures every PII access.
11.11 Security headers: Content-Security-Policy, X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy strict-origin-when-cross-origin.
11.12 Dependency scanning: `npm audit` in CI; `pnpm dlx dep-check` monthly.

---

## 12. Testing Strategy

### 12.1 Coverage targets

- Unit (Vitest): 80% line coverage on `lib/` (compensation engine, validation, utilities). 100% on compensation engine.
- Integration: every tRPC router has a test file covering happy path + auth failure + validation failure.
- E2E (Playwright): one path per role covering the main user journey. Minimum seven paths (one per role).

### 12.2 Test data

- Prisma seed script generates:
  - 50 synthetic PAPs with realistic Mogadishu distributions
  - 3 projects
  - 10 users across all roles
  - 20 sample grievances
  - 30 payment disbursements

- Seed data must be obviously fake (names prefixed `Test_`, phone numbers with a reserved test prefix).

### 12.3 CI pipeline (GitHub Actions)

Run on every pull request:
1. `pnpm install --frozen-lockfile`
2. `pnpm lint`
3. `pnpm typecheck`
4. `pnpm test:unit`
5. `pnpm test:e2e` (headless, Playwright)
6. `pnpm build`
7. Report coverage to PR as a comment.

---

## 13. Deployment & DevOps

### 13.1 Local development

- `docker-compose.yml` with services: `postgres` (with PostGIS), `minio`, `mailhog` (for OTP emails in dev).
- `pnpm dev` runs Next.js in development.
- Prisma migrations via `pnpm db:migrate`.
- Seed via `pnpm db:seed`.

### 13.2 Production

- Multi-stage Dockerfile building a standalone Next.js image.
- `docker-compose.prod.yml` for a self-hosted deployment on a single VM (Mogadishu-based).
- Caddy or Traefik as reverse proxy with automatic HTTPS.
- Daily `pg_dump` to encrypted off-site backup.
- Weekly database integrity check (checksum of audit log chain).

### 13.3 Environments

| Env | URL pattern | Branch | Auto-deploy |
|---|---|---|---|
| Development | http://localhost:3000 | feature/* | No |
| Staging | staging.pap-mis.hornassociates.com | main | Yes (via GH Actions) |
| Production | pap-mis.hornassociates.com | release/* | Manual approval |

---

## 14. Development Roadmap (Six Phases)

### Phase 1 — Foundation (days 1–3)

**Deliverables**
- Monorepo structure: `app/`, `components/`, `lib/`, `server/`, `prisma/`, `messages/`, `tests/`, `docker/`, `docs/`.
- Next.js 15 + TypeScript + ESLint + Prettier + Husky scaffolded.
- Tailwind + shadcn/ui configured with Horn brand tokens.
- Prisma schema with all 28 tables per §6.
- Auth.js v5 with Credentials provider.
- Docker Compose for Postgres + MinIO + MailHog.
- Seed script with synthetic data.
- GitHub Actions CI skeleton.

**Acceptance**
- `pnpm dev` starts the app on :3000.
- `pnpm db:migrate && pnpm db:seed` runs clean.
- Log in as `admin@test.local` / `ChangeMe!2026` and see an empty dashboard.
- `pnpm typecheck` passes with strict mode.

### Phase 2 — PAP Registry & Verification (days 4–7)

**Deliverables**
- PAP list view with filters and search.
- PAP detail view with eight tabs.
- Create/edit forms wired to the 49-field data model.
- CSV/XLSX import with preview.
- Verification state machine + verifier queue.
- Unit tests for validation; Playwright test for the create-verify-approve flow.

**Acceptance**
- Import the provided `pap_cleaned.xlsx` successfully (1,255 records).
- Verifier can approve a PAP; state transition written to `CaseStateTransition`.
- Audit log shows every write.

### Phase 3 — Compensation Engine & Case Management (days 8–12)

**Deliverables**
- Compensation engine (`lib/compensation/engine.ts`) with 100% test coverage.
- Rate schedule CRUD under admin.
- Case workflow pages.
- What-if simulator.
- Entitlement breakdown display.

**Acceptance**
- Run `runCompensationFor(papId)` on a mandatory-relocation PAP; receive itemised entitlement.
- Simulator produces no persisted records.
- Re-run produces a new revision with a visible diff.

### Phase 4 — Payments, GRM & Documents (days 13–17)

**Deliverables**
- Payment tranche scheduler + disbursement workflow.
- Mobile-money provider stubs.
- GRM intake (web, SMS stub, officer-logged).
- GRM workflow with SLA tracking.
- Document upload pipeline with pre-signed URLs.

**Acceptance**
- Schedule a 40/30/30 payment plan; three tranches appear.
- Mark one tranche paid via stub; case state moves to PARTIALLY_PAID.
- File a grievance; appears in GRM queue with SLA due date.
- Upload a JPG; retrieve via a fresh pre-signed URL.

### Phase 5 — Geospatial, Analytics & Reporting (days 18–22)

**Deliverables**
- MapLibre map with PAP clusters and RoW polygons.
- Real-time KPI dashboard.
- Five pre-built reports with XLSX/PDF export.
- Background job runner for report generation.

**Acceptance**
- Load the map; all 1,255 PAPs plotted correctly.
- Dashboard KPIs match Phase-2 seeded data.
- Export district caseload report to XLSX; open without errors.

### Phase 6 — PAP Portal, Offline & Hardening (days 23–28)

**Deliverables**
- PAP self-service portal with OTP login.
- PWA manifest + service worker + offline write queue.
- i18n complete (English + Somali strings).
- Security headers + CSP.
- Playwright E2E tests for all seven roles.
- Production Dockerfile and deployment runbook.
- User manual (English + Somali) and administrator handbook.

**Acceptance**
- A PAP logs in via OTP; sees own case status.
- Field officer uses the app offline for 30 minutes; syncs on reconnect with no data loss.
- All UI strings appear correctly in both locales.
- Lighthouse PWA score ≥ 90; Performance ≥ 85.
- Production Docker image builds and runs.

---

## 15. Documentation Requirements

Deliver alongside the code:

1. **`README.md`** — setup, run, test, deploy, project structure.
2. **`docs/ARCHITECTURE.md`** — full architecture with diagrams.
3. **`docs/DATA_MODEL.md`** — every table annotated, entity-relationship diagram.
4. **`docs/API.md`** — every tRPC procedure with input/output types.
5. **`docs/SECURITY.md`** — threat model, controls, compliance mapping.
6. **`docs/DATA_PROTECTION.md`** — DPA 2023 compliance checklist, DPIA template.
7. **`docs/DEPLOYMENT.md`** — production deployment runbook.
8. **`docs/USER_MANUAL_EN.md`** — end-user documentation (English).
9. **`docs/USER_MANUAL_SO.md`** — end-user documentation (Somali).
10. **`docs/ADMIN_HANDBOOK.md`** — super-admin and project-manager operations.
11. **`docs/AUDIT_GUIDE.md`** — for donor auditors: where to look, how to export, chain-of-custody procedure.
12. **`CONTRIBUTING.md`** — how to add a module, how to write tests, branch conventions.
13. **`LICENSE`** — proprietary; all rights reserved to Horn Associates.

---

## 16. Acceptance Criteria (Overall)

The project is considered complete when all of the following hold:

1. All six phases in §14 pass their acceptance checks.
2. Test coverage meets the targets in §12.
3. Lighthouse scores: Performance ≥ 85, Accessibility ≥ 95, Best Practices ≥ 95, PWA ≥ 90.
4. Zero `any` types in the codebase (`--noImplicitAny` and `--strict` both on).
5. No hardcoded user-facing strings; every string is localised.
6. Production Docker image < 300 MB.
7. Cold-start < 2s on a 4-core / 8GB VM.
8. Audit log verifiable: a CLI command reconstructs the chain and reports no breaks.
9. Data protection: every PII access is logged; erasure requests cascade correctly.
10. All thirteen documentation artefacts from §15 are present and current.

---

## 17. What to Ask Before Starting

Before generating any code, ask the user:

1. What Git host (GitHub / GitLab / self-hosted Gitea)?
2. What deployment target (self-hosted VM / AWS / Cloudflare / other)?
3. What is the production domain?
4. Is there an existing mobile-money API contract or should stubs be used throughout?
5. Will Somali translations be provided by the client, or should placeholder `[so]` strings be inserted pending translation?
6. Is the OSM tile server self-hosted, or can MapTiler/Stadia be used in production?
7. Any existing brand assets (logo SVG, custom fonts) to pull in?

Once answered, generate a single `CLAUDE_CODE_PLAN.md` at the repo root summarising your approach, then proceed to Phase 1.

---

## 18. What Not To Do

- Do not invent legal provisions or statute numbers. If a citation is needed, cite real ones listed in §1 or ask.
- Do not embed sample PII in code or fixtures. Use the seed script with synthetic data only.
- Do not deploy to production without a Data Protection Impact Assessment on file. Remind the user of this in the deployment runbook.
- Do not commit `.env` files, keys, or credentials.
- Do not use AI-generated stock imagery. Use the provided Horn Associates logo only.
- Do not skip the Somali localisation; a monolingual system is not acceptable for a Somali PAP population.
- Do not use bullet points in generated PDF reports. Numbered paragraphs only, per Horn Associates editorial standard.

---

## 19. Hand-off

On completion of Phase 6, deliver a zipped archive containing:
- The complete source tree (minus `node_modules`, `.next`, `.env*`)
- The populated `docs/` directory
- The thirteen documentation artefacts listed in §15
- A signed acceptance memo based on §16
- An installation video or walkthrough (screen recording, 10–15 minutes)

Close with a short engineering handover call scheduled with the Horn Associates technical lead.

---

## End of Specification

**Reference:** HA/PAP-MIS/2026/001
**Issued:** April 2026, Mogadishu
**Author:** Horn Associates (Ismail Farah Mohamed, Managing Partner)
**Classification:** Restricted — for engineering use only
