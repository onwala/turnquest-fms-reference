# TurnQuest FMS — Workflow & Business Rules

---

## 1. BPM Authorization Framework

The system uses a **multi-level role-based authorization workflow** visible on the Home screen as a "Tickets Available" queue.

### Ticket Structure

```
Ticket ID | Process Name | Process Area | Performer | Payee | Date Created | User/Role | State | Reassign
```

### Ticket Naming Pattern

```
Authorization Level-{N}-{TYPE}{REF}/{YY}
```

Where:
- `N` = Authorization level (1, 2, etc. — multi-level approval possible)
- `TYPE` = Transaction type code (SUR=Surcharge, BT=Bank Transfer, CV=Cash Voucher, OT=Other)
- `REF` = Transaction reference number
- `YY` = 2-digit year

### Process Areas

| Process Area | Description |
|-------------|-------------|
| `Cheque Authorization` | Cheques pending sign-off |
| `VOUCHERS_AUTH` | General vouchers (bank transfer, cash) awaiting authorization |
| `Receipt Authorization` | Receipts pending authorization |

### States

| State | Meaning |
|-------|---------|
| `CURRENT` | Ticket is active and awaiting action |

### Actions

- **Re-Assign** — Reassign ticket to another user/role

---

## 2. Receipt Authorization Workflow

```
[Capture Receipt]
      │
      ▼
RCT_AUTH_STATUS = NULL / "CAPTURED"
      │
      ▼
[Authorize Receipt]  ──────────────────────────────► RCT_AUTH_STATUS = "AUTHORIZED"
      │                                                        │
      │ (exception raised: RCT_RAISE_EXCEPTION = 'Y')         ▼
      ▼                                               [Post to Finance]
[Exception Queue]                                    RCT_AUTH_STATUS = "CAPTURED IN FINANCE"
      │
      ▼
[Exception Approved] → RCT_EXCEPTION_AUTH_DT = SYSDATE, RCT_AUTH_STATUS = "AUTHORIZED"
      │
[Rejected] ─────────────────────────────────────► RCT_AUTH_STATUS = "REJECTED"
                                                   RCT_REMARKS = rejection reason
```

### Receipt Fields Used in Workflow

| Field | Role in Workflow |
|-------|----------------|
| `RCT_AUTH_STATUS` | Current state: AUTHORIZED / REJECTED / CAPTURED IN FINANCE |
| `RCT_RAISE_EXCEPTION` | Y/N — triggers exception approval sub-flow |
| `RCT_EXCEPTION_AUTH_DT` | Timestamp when exception was approved |
| `RCT_REMARKS` | Rejection reason or exception notes |
| `RCT_CAPTURED_BY` | Audit — who entered the receipt |
| `RCT_CANCELLED` | Y/N — cancellation flag (separate from rejection) |

---

## 3. Cheque Payment Workflow

```
[CB-Payments: Setup Cheque Numbers]
      │
      ▼
[CB-Requisitions: Create Requisition]
      │
      ▼
[CB-Payments: Consolidate Requisitions]
      │
      ▼
[CB-Payments: Authorise]
      │
      ▼
[CB-Payments: Print]
      │
      ▼
[CB-Payments: Update Printed Payments]
      │
      ├──► [Dispatch Cheques] → cheque physically sent
      │
      ├──► [Stale Payments] → cheque expired
      │
      └──► [Cancel Payments] → cancelled
                │
                ▼
         [Authorize Cancelled Cheques]
```

**PD (Post-Dated) Cheques:** Handled separately via `Update PD Cheques`

---

## 4. EFT / File Transfer Workflow

```
[Requisition Created]
      │
      ▼
[Authorise File Transfer Payments]
      │
      ▼
[File Transfer Download] — generates bank file
      │
      ▼
[File Transfer Statuses] — track submission
      │
      ▼
[Update File Transfer Status] — mark as processed
      │
      ▼
[H2H Statuses] — Host-to-Host bank confirmation
      │
      └──► [Authorize Cancelled EFTs] (if cancelled)
```

---

## 5. Voucher Authorization Workflow

Voucher types requiring authorization:
- Payment Vouchers
- Bank Transfer Vouchers
- Receipt Vouchers
- Cash Book Vouchers

```
[Capture Voucher]
      │
      ▼
[CB-Transactions: Authorise Vouchers]
      │
      ▼
[CB-Transactions: Post Transactions]
      │
      ▼
[CB-Transactions: CB Audit Vouchers]
      │
      ▼
[CB-Transactions: Post CB Audit Transactions]
```

**Reverse:** `CB-Transactions: Reverse Vouchers`

---

## 6. Petty Cash Workflow

```
[CB-Petty Cash: Settings] — configure petty cash float
      │
      ▼
[Capture] — record expenditure
      │
      ▼
[Authorise / Approve]
      │
      ▼
[Issue]
      │
      ▼
[Capture Returns] — return of unused cash
      │
      ▼
[Replenish] — top up float
```

**Transfers:** `Authorise Petty Cash Transfer`
**Reversals:** `Reverse Issuance`, `Reverse Returns`

---

## 7. Debtor Invoice Workflow

```
[Invoices/CR Notes: Invoices Sent to Debtors] — raise invoice
      │
      ▼
[Invoices/CR Notes: Authorize Invoices Sent to Debtors]
      │
      ▼
[Inquiries: View Invoices to Debtors] — monitor
      │
      ▼
[Inquiries: View Receipts From Debtors] — match receipts
```

**Uploads:** `Debtor Invoices Upload` — bulk invoice import
**Credits:** `Credit Notes Sent to Debtors`
**Reversals:** `Reverse Transactions`

---

## 8. Bank Reconciliation Workflow

```
[CB-Receipts: Bank Statement Upload] — import bank statement
      │
      ▼
[CB-Reconciliation: Previous Unreconciled Reconciliation] — view unmatched
      │
      ▼
[CB-Receipts: Allocations] — match receipts to bank lines
      │
      ▼
[CB-Receipts: Clear Receipts] — mark as cleared
      │
      ▼
[CB-Reconciliation: Post Bank Rec.] — finalise reconciliation
      │
      ▼
[CB-Reconciliation: Recon Enquiry] — review
```

---

## 9. Multi-tenancy Rules

- **Organization** — top-level entity (e.g., FBN Insurance Limited)
- **Branch** — child of organization (e.g., HEAD OFFICE, LAGOS, ABUJA branches)
- **Financial Year + Period** — all transactions scoped to year/period context
- **`RCT_APP`** — system code allowing one FMS instance to serve multiple TQ modules

Branch filtering in SQL uses `FMS_GEN_PKG.GET_ORG(RCT_BRH_CODE) = :UP_ORG_CODE` to enforce org-level data isolation.
