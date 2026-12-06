# Week 09 — IAM: Too Many Keys to the Kingdom

**Organization:** Northwind Health  
**Review Date:** December 5, 2026  
**Insurance Renewal Deadline:** December 18, 2026

## D1 — Global Administrator Access Review

### 1. Objective

Eliminate unnecessary Global Administrator privileges, align access with business requirements and maintain operational continuity.

### 2. Account Disposition

| Account | Proposed Role | Assignment | Rationale |
|---|---|---|---|
| admin.rlopez | User Administrator | **JIT** | Limited administrative responsibilities. |
| j.huang | Global Administrator | **JIT** | System-wide administration. |
| admin.cwong | Security Administrator | **JIT** | Security alerts and policies. |
| f.diaz | Billing Administrator | **JIT** | Infrequent billing administration. |
| p.adeyemi | Helpdesk Administrator | **Permanent** | Routine password resets. |
| s.kim | Helpdesk Administrator | **Permanent** | Routine password resets. |
| breakglass01 | Global Administrator | **Permanent** | Primary emergency access. |
| breakglass02 | Global Administrator | **Permanent** | Redundant emergency access. |
| t.brennan | Standard User | **Remove** | No administrative requirements. |
| m.okafor-ext | None | **Disable** | Completed engagement. |
| svc-backup365 | TBD | **Pending** | Maintain backup continuity. |

### 3. JIT Activation Requirements

- Independent approval.
- Multifactor authentication.
- Documented business justification.
- Maximum activation duration of four hours.

### 4. Global Administrator Reduction

| Assignment | Current | Interim | Target |
|---|---:|---:|---:|
| Permanent | 11 | 3 | 2 |
| JIT | 0 | 1 | 1 |
| **Total** | **11** | **4** | **3** |

**Target reduction in standing Global Administrator privileges: 81.8%.**

Final reduction is contingent upon backup service account remediation.

### 5. Outstanding Remediation

| Account | Required Action |
|---|---|
| j.huang | Establish separate administrative identity. |
| m.okafor-ext | Confirm engagement completion and disable account. |
| breakglass01 | Eliminate personal phone dependency. |
| breakglass02 | Remediate credential storage, MFA and sign-in policy exclusions. |
| svc-backup365 | Determine minimum required permissions before modifying access. |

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
