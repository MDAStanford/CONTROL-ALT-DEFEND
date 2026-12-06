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
| J. Huang — Systems Administrator | Keep Global Admin | Global Administrator | **JIT** | Remove admin rights from everyday account on Day 1; establish dedicated admin.jhuang identity for JIT elevation. |
| breakglass01 | Keep Global Admin | Global Administrator | **Permanent** | Primary emergency access. |
| breakglass02 | Keep Global Admin | Global Administrator | **Permanent** | Redundant emergency access. |
| C. Wong — Security Engineer | Move to Narrower Role | Security Administrator | **JIT** | Security alerts and policies. |
| F. Diaz — Finance | Move to Narrower Role | Billing Administrator | **JIT** | Infrequent billing administration. |
| P. Adeyemi — Help Desk | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| S. Kim — Help Desk | Move to Narrower Role | Helpdesk Administrator | **Permanent** | Routine password resets; migrate SMS MFA to Authenticator. |
| svc-backup365 | Move to Narrower Role | Entra application identity (provisional) | **Pending** | Validate vendor-supported application permissions and backup functionality before disabling legacy account. |
| T. Brennan — CEO | Remove | Standard User | **Remove** | No administrative requirements. |
| M. Okafor — External Consultant | Remove | None | **Disable** | Completed engagement; confirm no active engagement before disabling. |

**JIT:** Independent approval, MFA, documented justification and a maximum activation duration of four hours.

## D2 — Break-Glass Design

| Control | Decision |
|---|---|
| Emergency accounts | Two |
| Role assignment | Permanent active Global Administrator |
| breakglass01 | Replace personal-phone MFA with FIDO2 security key. |
| breakglass02 | Separate FIDO2 security key; rotate exposed password and remove spreadsheet credential storage. |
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

**Recommendation:** Migrate to an Entra app registration with least-privilege application permissions, subject to vendor support and validation. Verify a full nightly backup run before disabling the legacy service account.

## D4 — Order of Work and CEO Message

**First week: November 30 – December 4, 2026**

| Priority | Action | Business rationale |
|---|---|---|
| 1 | **Immediate containment:** Disable `m.okafor-ext` after confirming no active engagement and remove Global Administrator from `j.huang`'s daily email/chat account. Confirm remaining authorized administrative access before changes. | Reduce immediate exposure from an external administrator without MFA and a privileged everyday account. |
| 2 | **Break-glass hardening:** Secure and test both emergency accounts using separate FIDO2 keys; rotate exposed credentials, remove `Passwords.xlsx` credential storage and verify Conditional Access exclusions. | Verify emergency recovery before changing remaining administrative roles. |
| 3 | **Role right-sizing and JIT rollout:** Move Lopez and `admin.jhuang` to JIT Global Administrator; assign Wong, Diaz, Adeyemi and Kim narrower roles, upgrade Help Desk MFA and validate functionality. | Transition to least privilege while maintaining operations. |
| 4 | **Executive alignment:** Send the three-sentence CEO message to `t.brennan` and remove Global Administrator upon confirmation. | Communicate the change before revoking executive privileges. |
| 5 | **Workload identity migration:** Confirm vendor application permissions, migrate `svc-backup365` to an Entra app registration if supported, validate a full nightly backup run, then disable the legacy account. | Preserve backup continuity through vendor coordination and verification. |

### CEO Message

**Subject: Update to Your Account Permissions Ahead of Cyber Insurance Renewal**

Hi T. Brennan,

As part of our December 18 cyber insurance renewal, we reviewed all 11 Global Administrator accounts and identified unnecessary administrative privileges that increase our security exposure.

We recommend removing the administrative permissions added to your account in 2024, while preserving your standard access, email and purchase approval workflows.

Upon successful implementation, our broader remediation plan will reduce permanent Global Administrator assignments by 82%, retain two protected emergency accounts and align remaining administrative privileges with business requirements while maintaining operational continuity.

## D5 — Cyber Insurance Renewal

**Response upon successful remediation**

Four accounts retain Global Administrator access or eligibility: two dedicated accounts eligible for JIT activation and two permanently assigned emergency accounts. JIT access requires independent approval, MFA, documented justification and a four-hour maximum activation period, while emergency accounts use separate phishing-resistant FIDO2 security keys, secure credential storage, restricted authorized use, sign-in monitoring and quarterly testing.

## Bonus — Privileged Account Security

J. Huang's everyday account has a larger attack surface because email, messaging, links and attachments expose it to phishing and account or session compromise. Although MFA provides additional protection, compromise of an active Global Administrator account could expose the entire identity environment. R. Lopez's dedicated administrative identity reduces exposure, while the proposed JIT controls limit the duration of elevated access.

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
