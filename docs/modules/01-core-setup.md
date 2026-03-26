# Module 1: Core Setup

The Core Setup module contains all system-wide configuration. It is the foundation that all other modules depend on.

---

## Expected Configuration Areas

*(Full sub-menu not captured from screenshots — inferred from system behavior)*

### Organization & Branch Management
- Organizations (multi-org support)
- Branches (multi-branch per organization)
- Branch hierarchy configuration

### User & Security Management
- User accounts
- Role definitions
- Role-to-user assignment
- Transaction Type Based Roles (also accessible from CB-Parameters)
- Module-level access control

### Financial Calendar
- Financial year definitions
- Period setup (monthly periods)
- Period open/close management
- Year-end rollover

### System Parameters
- Currency setup
- Exchange rates
- System codes (RCT_APP application codes)
- Narration/description templates

### Integration Settings
- LMS (Loan Management System) connection parameters
- H2H (Host-to-Host) banking configuration
- EFT file format settings

---

## Key Relationships

- Every transaction is scoped to: **Organization → Branch → Financial Year → Period**
- The persistent header bar (`Organization | Branch | Year | Period`) reflects the current working context
- `[Default]` link allows resetting to user's default context
