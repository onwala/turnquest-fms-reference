# Module 3: Cash Book (CB)

The Cash Book module is the most feature-rich module in TurnQuest FMS. It manages all cash, bank, payment, and receipt transactions for the organization.

---

## Sub-modules

### CB - Parameters (Configuration)

| Menu Item | Purpose |
|-----------|---------|
| Bank Accounts | Define and manage bank accounts (links to TQC_BANKS / TQC_BANK_BRANCHES) |
| Payment Methods | Configure accepted payment methods (Cash, Cheque, EFT, etc.) |
| Bank Account Balances | View/set opening balances per bank account |
| Deductions Definitions | Configure automatic deductions applied to transactions |
| Transaction Type Based Roles | Assign authorization roles per transaction type |
| Receipting Account Types Setup | Define account types used in receipting |

---

### CB - Transactions (Voucher Entry)

| Menu Item | Purpose |
|-----------|---------|
| Payment Vouchers | Capture outgoing payment vouchers |
| Bank Transfer Vouchers | Capture inter-bank transfer vouchers |
| Receipt Vouchers | Capture receipt vouchers |
| Cash Book Vouchers | General cash book entry |
| Authorise Vouchers | Approve pending vouchers |
| Post Transactions | Post authorized vouchers to ledger |
| CB Audit Vouchers | Audit-specific voucher capture |
| Post CB Audit Transactions | Post audit vouchers |
| Reverse Vouchers | Reverse a posted voucher |

---

### CB - Requisitions

Internal purchase/payment requisition management.
*(Full sub-menu to be documented)*

---

### CB - Payments (Cheque & EFT Management)

| Menu Item | Purpose |
|-----------|---------|
| Setup Payment Templates | Define reusable payment templates |
| Setup Cheque Numbers | Configure cheque number sequences per bank account |
| Consolidate Requisitions | Merge multiple requisitions into one payment batch |
| Authorise | Authorize payment batch |
| Print | Print cheques |
| Update Printed Payments | Confirm cheques were printed |
| Update PD Cheques | Update post-dated cheque status |
| H2H Statuses | View Host-to-Host bank confirmation statuses |
| Dispatch Cheques | Record cheque dispatch to payee |
| Cancel Payments | Cancel a payment |
| Authorize Cancelled Cheques | Approve cancellation |
| Stale Payments | Mark uncashed cheques as stale |
| Cheques Status | View cheque register status |
| Authorise File Transfer Payments | Authorize EFT batch |
| File Transfer Download | Generate bank-format EFT file |
| File Transfer Statuses | Track EFT submission status |
| Update File Transfer Status | Mark EFT as processed by bank |
| Authorize Cancelled EFTs | Approve EFT cancellations |
| Reports | Payment reports |

---

### CB - Petty Cash

| Menu Item | Purpose |
|-----------|---------|
| Settings | Configure petty cash float amount and account |
| Capture | Record petty cash expenditure |
| Authorise / Approve | Approve petty cash request |
| Issue | Disburse cash to requester |
| Capture Returns | Record return of unused petty cash |
| Replenish | Top up petty cash float |
| Authorise Petty Cash Transfer | Approve transfer between petty cash accounts |
| Reverse Issuance | Reverse a petty cash issuance |
| Reverse Returns | Reverse a petty cash return |
| Reports | Petty cash reports |

---

### CB - Receipts (The core receipting engine)

| Menu Item | Purpose |
|-----------|---------|
| Receipting Points | Define receipt collection points (e.g., branches, counters) |
| Narrations | Configure standard receipt narrations/descriptions |
| Manage Receipts | View and manage existing receipts |
| Receipting | Capture new receipts |
| Receipting Exceptions | Handle receipts that triggered exception flags |
| Receipt Authorization | Authorize pending receipts |
| Receipt Upload | Bulk import of receipt data |
| Bank Statement Upload | Import bank statement for reconciliation |
| Direct Debits | Manage direct debit instructions |
| JV Receipts | Journal voucher receipts |
| Allocations | Allocate receipts to invoices/accounts |
| Clear Receipts | Mark receipts as cleared |
| Cancel Receipts | Cancel a receipt |
| Reprint Receipts | Reprint a receipt document |
| Reports | Receipt reports |
| Acknowledgment Slip | Print receipt acknowledgment |

**Key receipt fields:** Receipt No, Date, Amount, Currency Rate, Payment Mode, Paid By, Bank Account, Branch, Auth Status, Exception Flag, Remarks, Captured By

---

### CB - Reconciliation

| Menu Item | Purpose |
|-----------|---------|
| Previous Unreconciled Reconciliation | View items from prior periods not yet reconciled |
| Post Bank Rec. | Post the reconciliation to finalize it |
| Recon Enquiry | Query reconciliation history |

---

### CB - Inquiries

| Menu Item | Purpose |
|-----------|---------|
| View Transactions | Search and view all cash book transactions |
| Reports | General CB reports |
| Cheque Requisitions | View cheque requisition history |
| CB Vouchers Listing | List all vouchers |
| Cash Book WorkFlow Inquiry | View BPM workflow status for CB items |
| Audit Trail | Full audit log for Cash Book module |
