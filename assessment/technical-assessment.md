# TurnQuest FMS — Technical Assessment

**Date:** March 2026
**Scope:** Full system analysis — compiled artifacts, JSPX pages, SQL, and live screenshots

---

## Summary

| Category | Rating | Notes |
|----------|--------|-------|
| Technology Stack | CRITICAL | Java 1.6 (EOL 2013), Oracle ADF (declining), JSF 2.1 |
| Security | HIGH RISK | Unpatched platform, potential XSS, no visible CSRF tokens |
| Maintainability | HIGH RISK | Source code unavailable — only compiled bytecode |
| Scalability | MEDIUM | Monolith, Oracle-dependent, no caching visible |
| Performance | MEDIUM | Complex UNIONs, N+1 risk, heavy framework overhead |
| Data Model | LOW RISK | Well-normalized, clear prefix conventions |
| Business Logic | LOW RISK | Mature, domain-rich, insurance-specific |

---

## Technology Stack

| Layer | Current | Age |
|-------|---------|-----|
| Language | Java 1.6 | ~2006 |
| Framework | Oracle ADF + JSF 2.1 | ~2010 era |
| Database | Oracle DB + PL/SQL | Legacy |
| UI Rendering | JSPX (server-side) | Legacy |
| Reports | Oracle BI Publisher | Legacy |
| Client PDF | PDF.js | Current |
| Deployment | WAR on Oracle App Server | Legacy |

---

## Architecture

**Pattern:** Monolithic Java EE Web Application

**Layer Structure:**
```
[Browser] ← JSPX + ADF Rich Components
    ↕
[ADF Binding Layer / JSF]
    ↕
[Java Backing Beans + Manipulation Classes]
    ↕
[DAO Layer + JDBC]
    ↕
[Oracle Database + PL/SQL Packages]
```

**Module Count:** 28 feature domains across 5 top-level navigation areas

---

## Security Findings

| Issue | Severity | Detail |
|-------|----------|--------|
| Java 1.6 platform | CRITICAL | No security patches since 2013 |
| Unescaped HTML output | HIGH | `escape="false"` in outputText → XSS risk |
| No visible CSRF protection | HIGH | No token pattern visible in JSPX pages |
| Oracle legacy join syntax | LOW | `(+)` outer joins — not a security issue but indicates age |
| Parameterized SQL | MITIGATED | Bind variables used (`:UP_DATE_FROM` etc.) — SQL injection protected |
| Audit trail present | MITIGATED | `RCT_CAPTURED_BY`, auth status, timestamps all logged |

---

## Performance Concerns

1. **UNION queries** in reports — two separate SELECT statements merged
2. **Correlated subquery** for bank account name on every row
3. **PL/SQL function calls per row** — `getCustomerName()`, `getlmsproductname()`, `rcd_ref_no()`
4. **No visible caching** — every request hits Oracle
5. **Server-side session state** — ADF stores view state server-side, limits horizontal scaling
6. **47MB WAR file** — heavy framework overhead

---

## Technical Debt

### Critical
- Java 1.6 bytecode — 18 years out of date, no security updates
- **Source code not available** — only compiled `.class` files and WAR archives
- No unit tests, no integration tests
- No CI/CD pipeline

### High
- Oracle Database lock-in (expensive licensing, complex ops)
- Business logic split between Java and PL/SQL packages
- Manual WAR deployment with ad-hoc backup directories
- No dependency management (no pom.xml / build.gradle)

### Medium
- ADF framework declining — smaller talent pool, no modern features
- JSPX pages — server-rendered, poor mobile experience
- No API layer — tightly coupled presentation to data
- No structured logging (no SLF4J/Logback)
- Oracle legacy SQL syntax (`(+)` outer joins)

### Low
- Help system bundled in application
- Multiple copies of WAR files across MASTER COMMIT, FMS-UPDATED, FMSTEST1

---

## What Works Well (Preserve in Rebuild)

- **Domain model is mature** — receipt workflow, multi-branch, multi-currency all well-designed
- **Authorization workflow** — multi-level BPM approval is production-tested
- **Audit trail** — comprehensive user/timestamp tracking
- **Report definitions** — XML-based report templates are reusable
- **Multi-tenancy** — org/branch/year/period context baked in from the start
- **Insurance-specific account groups** — Reinsurance Recoverable, Policy Loans etc.
- **H2H and EFT support** — real banking integration already designed
