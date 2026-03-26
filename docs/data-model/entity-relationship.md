# TurnQuest FMS — Data Model

> Extracted from Oracle BI Publisher report SQL (`FCBRT021_CUSTODIAN.xml`) and module analysis.
> Database: Oracle. Table prefix conventions: `FMS_` (FMS-owned), `TQC_` (TurnQuest Core shared).

---

## Entity Relationship Overview

```
FMS_RECEIPTS (1) ──────────────< (M) FMS_RCPT_DTLS
      │
      ├──(FK: RCT_BCT_CODE)──> FMS_BNK_ACCTS
      ├──(FK: RCT_BRH_CODE)──> [Branch Master]
      └──(FK: RCT_APP)──────> [System/Application Master]

FMS_BNK_ACCTS (M) ──(FK: BCT_BBR_CODE)──> TQC_BANK_BRANCHES
TQC_BANK_BRANCHES (M) ──(FK: BBR_BNK_CODE)──> TQC_BANKS
```

---

## Tables

### FMS_RECEIPTS — Receipt Master

| Column | Type | Description |
|--------|------|-------------|
| RCT_NO | NUMBER (PK) | Receipt number |
| RCT_DATE | DATE | Transaction date |
| RCT_DOC_DATE | DATE | Document date |
| RCT_CAPTURE_DATE | DATE | System entry date/time |
| RCT_AMOUNT | NUMBER | Receipt amount |
| RCT_CURRATE | NUMBER | Currency exchange rate (amount × rate = base currency) |
| RCT_PAYMT_MODE | VARCHAR2 | Payment mode: Cash, Cheque, Bank Transfer, EFT, etc. |
| RCT_PAID_BY | VARCHAR2 | Name of payer |
| RCT_RECEIVED_FROM | VARCHAR2 | Receiving party (nullable — resolved via `FMS_RCTS_PKG.getCustomerName`) |
| RCT_BCT_CODE | NUMBER (FK) | Bank account code → FMS_BNK_ACCTS |
| RCT_BRH_CODE | NUMBER (FK) | Branch code |
| RCT_DESC | VARCHAR2 | Description/narration |
| RCT_BRH_RCT_CODE | VARCHAR2 | Branch-level receipt reference |
| RCT_MANUAL_REF | VARCHAR2 | Manual/external reference |
| RCT_CAPTURED_BY | VARCHAR2 | User ID of data entry person |
| RCT_AUTH_STATUS | VARCHAR2 | Workflow status: `AUTHORIZED`, `REJECTED`, `CAPTURED IN FINANCE` |
| RCT_EXCEPTION_AUTH_DT | DATE | Date exception was approved |
| RCT_REMARKS | VARCHAR2 | Exception/rejection remarks |
| RCT_CANCELLED | VARCHAR2 | `Y`/`N` — cancellation flag |
| RCT_RAISE_EXCEPTION | VARCHAR2 | `Y`/`N` — whether exception was raised |
| RCT_APP | NUMBER (FK) | Application/system code (multi-system support) |

---

### FMS_RCPT_DTLS — Receipt Detail Lines

| Column | Type | Description |
|--------|------|-------------|
| RCD_RCT_NO | NUMBER (FK) | → FMS_RECEIPTS |
| RCD_DRCR | VARCHAR2 | Debit/Credit indicator (`C` = Credit) |
| RCD_INC_COMM | VARCHAR2 | Include commission flag |
| RCD_REF_NO | VARCHAR2 | Line-level reference number |

---

### FMS_BNK_ACCTS — Bank Accounts

| Column | Type | Description |
|--------|------|-------------|
| BCT_CODE | NUMBER (PK) | Account code |
| BCT_NAME | VARCHAR2 | Account name/description |
| BCT_NO | VARCHAR2 | Actual bank account number |
| BCT_BBR_CODE | NUMBER (FK) | → TQC_BANK_BRANCHES |

---

### TQC_BANK_BRANCHES — Bank Branches

| Column | Type | Description |
|--------|------|-------------|
| BBR_CODE | NUMBER (PK) | Branch code |
| BBR_BRANCH_NAME | VARCHAR2 | Branch name |
| BBR_BNK_CODE | NUMBER (FK) | → TQC_BANKS |

---

### TQC_BANKS — Bank Master

| Column | Type | Description |
|--------|------|-------------|
| BNK_CODE | NUMBER (PK) | Bank code |
| BNK_BANK_NAME | VARCHAR2 | Bank name |

---

## Oracle PL/SQL Packages (Business Logic)

### FMS_RCTS_PKG — Receipts Package

| Function | Returns | Description |
|----------|---------|-------------|
| `getCustomerName(RCT_NO)` | VARCHAR2 | Resolves customer name from receipt |
| `getlmsproductname(RCT_NO)` | VARCHAR2 | Gets product name from LMS (Loan Management System) |
| `rcd_ref_no(RCT_NO)` | VARCHAR2 | Gets detail line reference number |

### FMS_GEN_PKG — General Utilities Package

| Function | Returns | Description |
|----------|---------|-------------|
| `GET_USERNAME(user_id)` | VARCHAR2 | Resolves user ID to display name |
| `BRH_NAME(brh_code)` | VARCHAR2 | Gets branch name from code |
| `GET_ORG(brh_code)` | NUMBER | Gets organization code for a branch |

---

## Known Debtor Account Groups

From live system data (FBN Insurance, 2022):

| Group Name |
|-----------|
| ALL |
| Staff Mortgage Loan |
| Staff Car Loan |
| Staff Personal Loan |
| Petty Cash |
| Cash Advance |
| Agency Car Loan |
| Sundry Debtors |
| Policy Loan |
| Reinsurance Recoverable - Paid Claims |

---

## Inferred Additional Tables (not yet confirmed)

> These tables almost certainly exist based on module analysis — to be confirmed via schema dump.

- `FMS_GL_ACCOUNTS` / `FMS_COA` — Chart of Accounts
- `FMS_JOURNALS` / `FMS_VOUCHERS` — GL Journal entries
- `FMS_COST_CENTRES` — Cost centre definitions
- `FMS_BUDGETS` — Budget entries
- `FMS_CHEQUES` — Cheque register
- `FMS_PAYMENTS` — Payment master
- `FMS_PETTY_CASH` — Petty cash transactions
- `FMS_RECONCILIATION` — Bank reconciliation records
- `FMS_DEBTORS` — Debtor master
- `FMS_CREDITORS` — Creditor master
- `FMS_INVOICES` — Invoice records (debtors & creditors)
- `TQC_ORGANIZATIONS` — Organization master
- `TQC_BRANCHES` — Branch master
- `TQC_USERS` — User master
- `TQC_ROLES` — Role definitions
- `TQC_FIN_YEARS` — Financial year periods
