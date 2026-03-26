# TurnQuest FMS — Report Catalogue

---

## Cash Book Reports

| Report | Module | Parameters |
|--------|--------|-----------|
| Custodian Report (FCBRT021) | CB-Receipts | Date From/To, System Code, Branch Code, Org Code |
| CB Vouchers Listing | CB-Inquiries | |
| Cheque Requisitions | CB-Inquiries | |
| Cash Book WorkFlow Inquiry | CB-Inquiries | |
| Audit Trail | CB-Inquiries | |
| Payment Reports | CB-Payments | |
| Petty Cash Reports | CB-Petty Cash | |
| Receipts Reports | CB-Receipts | |

---

## Debtors Reports

| Report | Description |
|--------|-------------|
| Outstanding Balances | Total amounts currently owed by debtors |
| Aged Analysis Report | Balances by age bucket (30/60/90/120+ days) |
| Account Analysis | Transaction history per account |
| Statements | Debtor statements for dispatch |
| Debtors Invoice Report | Invoice listing |
| Reprint Debtors Invoice Report | Reprint capability |
| Credit Note Report | Credit notes issued |

**Report Parameters:** Select Debtor, Report Type, Date From/To, Select Invoice, Select Credit Note, Select Group, Output Format

---

## Creditors Reports

| Report | Description |
|--------|-------------|
| Creditors Analysis Report | Creditor balance analysis |

**Report Parameters:** Select Creditor, Report Type (dropdown), Date From/To, Consolidate Branches, Output Format

---

## General Ledger Reports

| Report | Description |
|--------|-------------|
| Vouchers Report | Listing of all GL vouchers |
| Transactions without Cost Centres | Compliance check report |
| GL Listing Report | Full general ledger listing |
| Transaction Listing Report | Filtered transaction listing |
| Expense Reports | Expense analysis by account/department |
| Transaction Tracking Report | Lifecycle tracking per transaction |
| Reports Apportionment | Cost/income allocation report |
| Changes in Equity | IFRS Statement of Changes in Equity |
| Statutory Reports | Regulatory financial statements |
| Group Report Formats | Consolidated group reporting |

---

## Report Output Formats

- Output Format dropdown present on all report screens
- Formats likely include: PDF, Excel, RTF, HTML (Oracle BI Publisher standard)

---

## Report Engine

**Oracle BI Publisher (XML Publisher)**
- Report definitions: XML data templates
- Presentation templates: RTF (Microsoft Word-based)
- Data source: Oracle DB stored procedures (`fms_everest_reps_pkg`)

### FCBRT021 — Custodian Receipt Report

**Purpose:** Lists receipts processed by a custodian (cashier/receipting officer), including exception-authorized receipts.

**Source File:** `source-artifacts/reports/FCBRT021_CUSTODIAN.xml`

**Key Columns:**
- Receipt Number, Receipt Date, Document Date, Capture Date
- Amount (× Currency Rate)
- Include Commission flag
- Payment Mode
- Paid By
- Bank Account Name & Number
- Received From (customer name)
- Description
- Branch Receipt Code, Manual Reference
- Captured By (user)
- Branch Name
- Reference Number (from details)
- Auth Status
- Exception Auth Date
- Remarks
- Bank Branch Name, Bank Name
- Product (from LMS)

**Grouping:** By Branch (SumRCT_AMOUNTPerBRANCH, SumRCT_AMOUNTPerReport)
