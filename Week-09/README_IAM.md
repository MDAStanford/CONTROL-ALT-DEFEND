# Week 09 — IAM: Too Many Keys to the Kingdom

**Organization:** Northwind Health  
**Review Date:** November 30, 2026  
**Insurance Renewal Deadline:** December 18, 2026

**Status:** Scenario-based recommendations only; no remediation or insurance-renewal outcome is documented. The December 18, 2026 renewal deadline has passed. D5 is an illustrative response conditional on successful remediation, not a reported result.

## D1 — Global Administrator Access Review

Cut standing human Global Admins to zero (keeping two cloud-only break-glass accounts and two JIT-eligible admin accounts), move daily operations to least-privilege roles, and migrate the backup service account off legacy password authentication.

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

**JIT:** Independent approval, phishing-resistant MFA, ticket justification and a maximum activation duration of four hours.

## D2 — Break-Glass Design

| Control | Decision |
|---|---|
| Emergency accounts | Two cloud-only accounts |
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

Hi Ms. Brennan,

Ahead of our December 18 cyber insurance renewal, we audited all 11 Global Administrator accounts and found full tenant-wide admin rights still attached to your account from a 2024 purchase approval.

Since Global Admin gives attackers a high-value target without helping your day-to-day work, we'd like to strip that admin role while leaving your email, files, and normal purchase approvals untouched.

Confirming this helps us reach zero standing human Global Admins for our renewal form while keeping day-to-day operations uninterrupted.

## D5 — Cyber Insurance Renewal

**Response upon successful remediation**

Zero human accounts hold standing Global Administrator rights: two dedicated admin accounts require just-in-time (JIT) activation (independent approval, phishing-resistant MFA, ticket justification, four-hour maximum), and two cloud-only break-glass accounts hold permanent access for emergencies. Both break-glass accounts are protected by separate FIDO2 hardware keys in physical safes, carefully scoped Conditional Access exclusions, real-time sign-in notifications, and quarterly access drills.

## Bonus — Privileged Account Security

J. Huang reads email, clicks links, and opens chat attachments using an account with active Global Admin rights—a successful adversary-in-the-middle (AiTM) phishing attack or stolen authenticated session could bypass MFA protections and give an attacker tenant-wide access. R. Lopez isolates admin work to a dedicated account, and putting that account behind JIT caps each approved activation at four hours.

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
