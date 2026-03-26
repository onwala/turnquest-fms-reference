# TurnQuest FMS — Modernization Roadmap

---

## Vision

Rebuild TurnQuest FMS as a **modern, cloud-native, multi-tenant SaaS platform** for African insurance companies — preserving all domain knowledge and business rules while replacing the entire technical stack.

---

## Proposed Modern Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Tailwind CSS |
| Backend API | Node.js (Express) or Spring Boot 3 (Java 21) |
| Database | PostgreSQL (replaces Oracle) |
| ORM | Prisma (Node) or JPA/Hibernate (Java) |
| Auth | Firebase Auth or Keycloak (RBAC) |
| Reports | React-PDF + server-side PDF generation |
| Background Jobs | BullMQ or pg-boss |
| Cache | Redis |
| Deployment | Docker + Render / Railway / AWS |
| CI/CD | GitHub Actions |

---

## Phase 1 — Foundation (Months 1–3)

**Goal:** Working core with auth, org/branch setup, and GL chart of accounts

- [ ] Project scaffolding (monorepo: frontend + backend)
- [ ] Authentication (login, logout, session, roles)
- [ ] Core Setup module: Organizations, Branches, Financial Years, Periods
- [ ] User management: Users, Roles, Permissions
- [ ] General Ledger: Chart of Accounts, Cost Centres
- [ ] Database schema (PostgreSQL — replicate FMS entities)
- [ ] Navigation shell (sidebar matching FMS structure)

**Deliverable:** Admin can log in, set up org/branch structure, define chart of accounts

---

## Phase 2 — Cash Book Core (Months 3–5)

**Goal:** Fully functional Cash Book — the highest-usage module

- [ ] Bank account management
- [ ] Receipt capture (all payment modes: Cash, Cheque, Bank Transfer, EFT)
- [ ] Receipt authorization workflow (multi-level BPM)
- [ ] Exception handling flow
- [ ] Voucher entry (Payment, Bank Transfer, Receipt, Cash Book)
- [ ] Voucher authorization and posting
- [ ] Petty cash (capture, issue, replenish)
- [ ] Audit trail for all CB transactions

**Deliverable:** Finance team can capture, authorize, and post all daily cash book transactions

---

## Phase 3 — Payments & Reconciliation (Months 5–7)

**Goal:** Cheque management, EFT, and bank reconciliation

- [ ] Cheque number sequences
- [ ] Cheque lifecycle (create → authorize → print → dispatch → stale/cancel)
- [ ] Post-dated cheque handling
- [ ] EFT file generation (bank format)
- [ ] File transfer workflow (authorize → download → track → confirm)
- [ ] Bank statement upload (CSV/XLSX)
- [ ] Reconciliation engine (match bank lines to system transactions)
- [ ] Reconciliation posting and enquiry

**Deliverable:** Complete payment processing and monthly bank reconciliation

---

## Phase 4 — Debtors & Creditors (Months 7–9)

**Goal:** AR and AP management

- [ ] Debtor account groups and accounts
- [ ] Branch account assignment
- [ ] Invoice creation and authorization
- [ ] Credit notes
- [ ] Receipt allocation to invoices
- [ ] Aged analysis calculation engine
- [ ] Creditor accounts and invoices
- [ ] Debit notes
- [ ] Opening balances (annual)
- [ ] Account terms configuration

**Deliverable:** Full AR/AP with aged analysis and statement generation

---

## Phase 5 — General Ledger & Reporting (Months 9–12)

**Goal:** Complete GL, closing, and financial reports

- [ ] Journal entry (manual and auto-posting from sub-ledgers)
- [ ] Cost centre accounting
- [ ] Budget entry and tracking
- [ ] Period close / year-end rollover
- [ ] GL reports: Trial Balance, P&L, Balance Sheet
- [ ] Statutory reports (NAICOM/regulatory formats for Nigeria)
- [ ] Changes in Equity (IFRS)
- [ ] Group/consolidated reporting
- [ ] Report builder (configurable formats)

**Deliverable:** Full financial close capability, audit-ready reports

---

## Phase 6 — Advanced Features (Month 12+)

- [ ] H2H (Host-to-Host) bank integration
- [ ] Mobile-responsive UI
- [ ] Multi-currency with live exchange rates
- [ ] Document attachment (DMS)
- [ ] Bulk upload tools (invoices, receipts)
- [ ] Dashboard with KPIs and charts
- [ ] Email notifications for workflow steps
- [ ] API for integration with Policy/Claims systems

---

## Database Migration Strategy

1. Keep Oracle as **read-only source** during transition
2. Write ETL scripts to migrate master data to PostgreSQL
3. Run parallel for 1 month (both systems receive same transactions)
4. Cutover when parallel run confirms parity
5. Archive Oracle instance

---

## Key Design Decisions

### Multi-tenancy
- Row-level tenancy (org_id + branch_id on every table)
- Financial year/period scoped on every transaction
- Role-based data access enforced at API layer

### Authorization Workflow (BPM)
- Replace Oracle BPEL with a simple state machine
- States: `DRAFT → PENDING_AUTH → AUTHORIZED → POSTED → REVERSED`
- Configurable approval levels per transaction type
- Email/notification for pending approvals

### Audit Trail
- Every write operation logs: user, timestamp, before/after values
- Immutable audit log (append-only)

### Reporting
- Server-side PDF generation (replaces Oracle BI Publisher)
- Excel export for all data grids
- Configurable report parameters matching current system
