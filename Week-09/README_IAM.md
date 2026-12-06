# Week 09 — IAM: Too Many Keys to the Kingdom

**Organization:** Northwind Health  
**Review Date:** November 30, 2026  
**Insurance Renewal Deadline:** December 18, 2026

## D1 — Global Administrator Access Review

### Objective

Eliminate unnecessary Global Administrator privileges, align access with business requirements and maintain operational continuity.

| Name / Function | Disposition | Proposed Role | Assignment | Rationale |
|---|---|---|---|---|
| R. Lopez — IT Manager | Keep Global Admin | Global Administrator | **JIT** | Dedicated identity for system-wide administration. |
| J. Huang — Systems Administrator | Keep Global Admin | Global Administrator | **JIT** | Require dedicated admin identity before elevation; remove admin rights from everyday account. |
| breakglass01 | Keep Global Admin | Global Administrator | **Permanent** | Primary emergency access. |
| breakglass02 | Keep Global Admin | Global Administrator | **Permanent** | Redundant emergency access. |
| C. Wong — Security Engineer | Move to Narrower Role | Security Administrator | **JIT** | Security alerts and policies. |
| F. Diaz — Finance | Move to Narrower Role | Billing Administrator | **JIT** | Infrequent billing administration. |
| P. Adeyemi — Help Desk | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| S. Kim — Help Desk | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| svc-backup365 | Move to Narrower Role | Mail Administrator (provisional) | **Pending** | Retain existing access until D3 validates minimum permissions and scoped modern authentication. |
| T. Brennan — CEO | Remove | Standard User | **Remove** | No administrative requirements. |
| M. Okafor — External Consultant | Remove | None | **Disable** | Completed engagement; confirm no active engagement before disabling. |

**JIT:** Independent approval, MFA, documented justification and a maximum activation duration of four hours.

## D2 — Break-Glass Design

| Control | Decision |
|---|---|
| Emergency accounts | Two |
| Role assignment | Permanent active Global Administrator |
| breakglass01 | Replace personal-phone MFA with FIDO2 security key. |
| breakglass02 | Certificate-based authentication, subject to existing PKI and MFA configuration; rotate exposed password and remove spreadsheet storage. |
| Credential storage | Enterprise vault plus secure physical safe storage; ensure independent retrieval. |
| Authorized personnel | R. Lopez (IT Manager), J. Huang (Systems Administrator), C. Wong (Security Engineer). |
| Sign-in policies | Validate exclusions from policies that restrict emergency sign-in. |
| Monitoring | Immediate notification to Security for every sign-in; review business justification. |
| Escalation | Suspicious or unauthorized activity triggers an alert and investigation. |
| Testing | Both accounts at least every 90 days. |

Aligned with [Microsoft Entra emergency access account recommendations](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access). Physical storage guidance specifies separate, secure, fireproof locations.

## D3 — Backup Service Account

**Questions**

1. What are the minimum permissions required to perform nightly mailbox backups?
2. Who owns and manages the service account, and does the backup application support more secure authentication?

**Recommendation:** Replace Global Administrator with Mail Administrator or narrower permissions, subject to vendor validation. Migrate to secure application-based authentication if supported and verify backup functionality before removing existing privileges.

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
