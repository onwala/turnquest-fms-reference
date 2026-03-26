# TurnQuest FMS — Reference Repository

**Product:** TurnQuest Financial Management System (FMS)
**Suite:** TurnQuest Everest Insurance Suite
**Client (reference):** FBN Insurance Limited, Nigeria
**Assessed:** March 2026

---

## What This Repository Is

This is a **reference and re-engineering documentation repository** for the TurnQuest FMS — a financial management system used in the African insurance industry. The original system is a Java EE / Oracle ADF monolith (~2006–2015 era). This repo contains:

- All readable source artifacts extracted from the deployment package
- Comprehensive module-by-module documentation
- Complete navigation map (from live system screenshots)
- Data model documentation
- Business rules extracted from SQL and UI analysis
- Technical assessment and modernization roadmap

**This repo is the foundation for rebuilding FMS as a modern SaaS platform.**

---

## Repository Structure

```
turnquest-fms-reference/
│
├── README.md                          ← You are here
│
├── docs/
│   ├── navigation/
│   │   └── complete-navigation-map.md ← Full menu structure from live system
│   ├── modules/
│   │   ├── 01-core-setup.md
│   │   ├── 02-general-ledger.md
│   │   ├── 03-cash-book.md
│   │   ├── 04-debtors.md
│   │   └── 05-creditors.md
│   ├── data-model/
│   │   └── entity-relationship.md     ← Tables, columns, relationships
│   ├── business-rules/
│   │   └── workflow-and-approvals.md  ← BPM, authorization flows
│   └── reports/
│       └── report-catalogue.md        ← All known reports
│
├── source-artifacts/
│   ├── ui/
│   │   └── createRequisition.jspx     ← Original JSPX UI page
│   └── reports/
│       ├── FCBRT021_CUSTODIAN.xml     ← Custodian report data template (Oracle BI Publisher)
│       ├── FCBRT021_CUSTODIAN.rtf     ← Custodian report RTF template (v1)
│       └── FCBRT021_CUSTODIAN_v2.rtf  ← Custodian report RTF template (v2/updated)
│
└── assessment/
    ├── technical-assessment.md        ← Full technical findings
    └── modernization-roadmap.md       ← Re-engineering plan
```

---

## System Overview

| Attribute | Value |
|-----------|-------|
| **Original Stack** | Java 1.6, Oracle ADF, JSF 2.1, Oracle DB, Oracle BI Publisher |
| **Deployment** | WAR file on Oracle Application Server |
| **Database** | Oracle Database with PL/SQL packages |
| **Users** | Finance teams at African insurance companies |
| **Context** | Multi-branch, multi-organization, multi-currency |
| **Integration** | TurnQuest LMS (Loan Management), H2H banking, EFT |

## Top-Level Modules

| # | Module | Purpose |
|---|--------|---------|
| 1 | Core Setup | Organizations, branches, users, financial years, system parameters |
| 2 | General Ledger | Chart of accounts, journal entries, cost centres, financial reporting |
| 3 | Cash Book | Bank accounts, vouchers, receipts, payments, petty cash, reconciliation |
| 4 | Debtors | Debtor accounts, invoices, credit notes, aged analysis |
| 5 | Creditors | Creditor accounts, invoices, debit notes, payments |

---

## Quick Links

- [Complete Navigation Map](docs/navigation/complete-navigation-map.md)
- [Data Model](docs/data-model/entity-relationship.md)
- [Authorization Workflow](docs/business-rules/workflow-and-approvals.md)
- [Technical Assessment](assessment/technical-assessment.md)
- [Modernization Roadmap](assessment/modernization-roadmap.md)
