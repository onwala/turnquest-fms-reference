# TurnQuest FMS — Complete Navigation Map

> Extracted from live system screenshots (FBN Insurance Limited, Feb 2022)
> System context bar (persistent on all screens): Organization | Branch | Year | Period

---

## Persistent Header Bar

```
Logged In As: [USERNAME]    Last Login: [DATE]    [Log Out]
Organization: [ORG NAME]    Branch: [BRANCH]    Year: [YYYY]    Period: [MMM]    [Default]
```

---

## 1. Home

- **Tickets Available** (BPM workflow task queue — default landing page)
  - Columns: Ticket ID, Process Name, Process Area, Performer, Payee, Date Created, User/Role, State, Reassign Role
  - Actions: Re-Assign

---

## 2. Core Setup

*(Full sub-menu not captured — to be documented)*

---

## 3. General Ledger

### GL - Parameters
*(Sub-menu items to be documented)*

### GL - Transactions
*(Sub-menu items to be documented)*

### GL - Inquiries
- View Transactions
- Audit Trail
- Voucher Inquiries
- Budget Trail
- View Account Balances (Year)
- Vouchers Report
- Transactions without Cost Centres
- GL Listing Report
- Transaction Listing Report
- Expense Reports
- DMS Documents
- Transaction Tracking Report

### GL - Final Reports
- Formats
- Reports Apportionment
- Changes in Equity
- Setups
- Group Report Formats
- Statutory Reports
- Reports

---

## 4. Cash Book

### CB - Parameters
- Bank Accounts
- Payment Methods
- Bank Account Balances
- Deductions Definitions
- Transaction Type Based Roles
- Receipting Account Types Setup

### CB - Transactions
- Payment Vouchers
- Bank Transfer Vouchers
- Receipt Vouchers
- Cash Book Vouchers
- Authorise Vouchers
- Post Transactions
- CB Audit Vouchers
- Post CB Audit Transactions
- Reverse Vouchers

### CB - Requisitions
*(Sub-menu items to be documented)*

### CB - Payments
- Setup Payment Templates
- Setup Cheque Numbers
- Consolidate Requisitions
- Authorise
- Print
- Update Printed Payments
- Update PD Cheques
- H2H Statuses
- Dispatch Cheques
- Cancel Payments
- Authorize Cancelled Cheques
- Stale Payments
- Cheques Status
- Authorise File Transfer Payments
- File Transfer Download
- File Transfer Statuses
- Update File Transfer Status
- Authorize Cancelled EFTs
- Reports

### CB - Petty Cash
- Settings
- Capture
- Authorise / Approve
- Issue
- Capture Returns
- Replenish
- Authorise Petty Cash Transfer
- Reverse Issuance
- Reverse Returns
- Reports

### CB - Receipts
- Receipting Points
- Narrations
- Manage Receipts
- Receipting
- Receipting Exceptions
- Receipt Authorization
- Receipt Upload
- Bank Statement Upload
- Direct Debits
- JV Receipts
- Allocations
- Clear Receipts
- Cancel Receipts
- Reprint Receipts
- Reports
- Acknowledgment Slip

### CB - Reconciliation
- Previous Unreconciled Reconciliation
- Post Bank Rec.
- Recon Enquiry

### CB - Inquiries
- View Transactions
- Reports
- Cheque Requisitions
- CB Vouchers Listing
- Cash Book WorkFlow Inquiry
- Audit Trail

---

## 5. Debtors

### Parameters
- Debtors Accounts
  - Account Groups: ALL, Staff Mortgage Loan, Staff Car Loan, Staff Personal Loan, Petty Cash, Cash Advance, Agency Car Loan, Sundry Debtors, Policy Loan, Reinsurance Recoverable - Paid Claims
- Branch Accounts Setup
- Account Terms
- Opening Balances
  - Screen: Annual Balances (Name | Opening Balance | Current Balance)

### Transactions
*(Sub-menu items to be documented)*

### Invoices / CR Notes
- Invoices Sent to Debtors
- Authorize Invoices Sent to Debtors
- Debtor Invoices Upload
- Credit Notes Sent to Debtors
- Reverse Transactions

### Inquiries
- View Invoices to Debtors
- View Receipts From Debtors
- Account Balances
- Audit Trail
- Reports
  - Outstanding Balances
  - Aged Analysis Report
  - Account Analysis
  - Statements
  - Debtors Invoice Report
  - Reprint Debtors Invoice Report
  - Credit Note Report

**Report Parameters:** Select Debtor, Select Report, Date From, Date To, Select Invoice, Select Credit Note, Select Group, Output Format

---

## 6. Creditors

### Parameters
*(Sub-menu items to be documented)*

### Transactions
*(Sub-menu items to be documented)*

### Invoices / DR Notes
- Credit Notes from Creditors
- Post Credit Notes
- Contract Details
- Invoices From Creditors
- Reverse Transactions

### Inquiries
- Account Balances
- Audit Trail
- Reports
  - Creditors Analysis Report
    - Parameters: Select Creditor, Select Report (dropdown), Date From, Date To, Consolidate Branches (checkbox), Output Format

---

## BPM Workflow — Ticket Naming Convention

```
Authorization Level-{LEVEL}-{TYPE}{REF}/{YY}
```

Examples:
- `Authorization Level-1-SUR/296272/22` — Surcharge authorization
- `Authorization Level-1-BT21122077` — Bank Transfer authorization
- `Authorization Level-1-OT-HO-DEF-2022-1790` — Other transaction
- `Authorization Level-1-CV21122075` — Cash Voucher authorization

**Process Areas observed:**
- `Cheque Authorization`
- `VOUCHERS_AUTH`
- `Receipt Authorization`
