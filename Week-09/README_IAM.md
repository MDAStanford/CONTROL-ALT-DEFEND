# Week 09 — IAM: Too Many Keys to the Kingdom

**Organization:** Northwind Health  
**Review Date:** November 30, 2026  
**Insurance Renewal Deadline:** December 18, 2026

## D1 — Global Administrator Access Review

### 1. Objective

Eliminate unnecessary Global Administrator privileges, align access with business requirements and maintain operational continuity.

### 2. Account Disposition

| Account | Disposition | Proposed Role | Assignment | Rationale |
|---|---|---|---|---|
| admin.rlopez | Keep Global Admin | Global Administrator | **JIT** | Dedicated identity for authorized system-wide administration. |
| j.huang → admin.jhuang | Keep Global Admin | Global Administrator | **JIT** | Separate administrative identity required before elevation. |
| admin.cwong | Move to Narrower Role | Security Administrator | **JIT** | Security alerts and policies. |
| f.diaz | Move to Narrower Role | Billing Administrator | **JIT** | Infrequent billing administration. |
| p.adeyemi | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets. |
| s.kim | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets. |
| breakglass01 | Keep Global Admin | Global Administrator | **Permanent** | Primary emergency access. |
| breakglass02 | Keep Global Admin | Global Administrator | **Permanent** | Redundant emergency access. |
| t.brennan | Remove | Standard User | **Remove** | No administrative requirements. |
| m.okafor-ext | Remove | None | **Disable** | Completed engagement. |
| svc-backup365 | Move to Narrower Role | Mail Administrator (provisional) | **Pending** | Maintain backup continuity until permissions are validated. |

The backup account temporarily retains existing access. Mail Administrator with scoped modern authentication is a provisional target, subject to D3 validation of vendor-supported authentication and minimum application permissions; a directory administrator role may not be necessary.

### 3. JIT Activation Requirements

- Independent approval.
- Multifactor authentication.
- Documented business justification.
- Maximum activation duration of four hours.

### 4. Global Administrator Reduction

| Assignment | Current | Interim | Target |
|---|---:|---:|---:|
| Permanent | 11 | 3 | 2 |
| JIT | 0 | 2 | 2 |
| **Total** | **11** | **5** | **4** |

**Target reduction in standing Global Administrator privileges: 81.8%.**

Final reduction is contingent upon backup service account remediation.

### 5. Outstanding Remediation

| Account | Required Action |
|---|---|
| admin.rlopez | Validate system-wide duties and configure approved JIT elevation on dedicated identity. |
| j.huang | Establish admin.jhuang before granting JIT Global Administrator; remove Global Administrator from everyday identity. |
| p.adeyemi, s.kim | Migrate SMS-based MFA to an Authenticator application; validate enrollment before retiring SMS. |
| m.okafor-ext | Confirm engagement completion and disable account. |
| breakglass01 | Eliminate personal phone dependency. |
| breakglass02 | Remediate credential storage, MFA and sign-in policy exclusions. |
| svc-backup365 | Validate provisional Mail Administrator target and scoped modern authentication against vendor requirements before modifying access (D3). |

### 6. Conclusion

Administrative privileges are assigned according to business requirements rather than organizational seniority.

The proposed access model supports least privilege, controlled elevation, emergency access redundancy and business continuity.

**Status:** Assessment complete — implementation pending authorization and validation.

## Remaining Deliverables

- D2 — Emergency Access Design: Pending
- D3 — Backup Service Account: Pending
- D4 — Implementation Priorities and CEO Communication: Pending
- D5 — Cyber Insurance Response: Pending
- Bonus — Privileged Account Risk: Pending

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
