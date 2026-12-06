# Week 09 — IAM: Too Many Keys to the Kingdom

**Organization:** Northwind Health  
**Review Date:** November 30, 2026  
**Insurance Renewal Deadline:** December 18, 2026

## D1 — Global Administrator Access Review

### Objective

Eliminate unnecessary Global Administrator privileges, align access with business requirements and maintain operational continuity.

| Account | Disposition | Proposed Role | Assignment | Rationale |
|---|---|---|---|---|
| admin.rlopez | Keep Global Admin | Global Administrator | **JIT** | Dedicated identity for system-wide administration. |
| j.huang → admin.jhuang | Keep Global Admin | Global Administrator | **JIT** | Require dedicated admin identity before elevation; remove admin rights from everyday account. |
| admin.cwong | Move to Narrower Role | Security Administrator | **JIT** | Security alerts and policies. |
| f.diaz | Move to Narrower Role | Billing Administrator | **JIT** | Infrequent billing administration. |
| p.adeyemi | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| s.kim | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| breakglass01 | Keep Global Admin | Global Administrator | **Permanent** | Primary emergency access. |
| breakglass02 | Keep Global Admin | Global Administrator | **Permanent** | Redundant emergency access. |
| t.brennan | Remove | Standard User | **Remove** | No administrative requirements. |
| m.okafor-ext | Remove | None | **Disable** | Completed engagement; confirm no active engagement before disabling. |
| svc-backup365 | Move to Narrower Role | Mail Administrator (provisional) | **Pending** | Retain existing access until D3 validates minimum permissions and scoped modern authentication. |

**JIT:** Independent approval, MFA, documented justification and a maximum activation duration of four hours.

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
