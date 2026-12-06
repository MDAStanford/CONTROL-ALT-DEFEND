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

## D4 — Order of Work and CEO Message

**First week: November 30 – December 4, 2026**

| Priority | Action | Business rationale |
|---|---|---|
| 1 | Secure and test both emergency accounts. | Prevent administrative lockout. |
| 2 | Remove unnecessary CEO privileges and disable former consultant access after confirming no active engagement. | Eliminate unjustified privileges. |
| 3 | Implement dedicated administrative accounts and JIT access. | Protect privileged access while maintaining IT operations. |
| 4 | Assign narrower roles and validate functionality. | Reduce excessive privileges without disrupting business operations. |
| 5 | Validate backup requirements with the vendor before modifying access. | Maintain uninterrupted mailbox backups. |

### CEO Message

**Subject: Update to Your Account Permissions Ahead of Cyber Insurance Renewal**

Hi T. Brennan,

As part of our December 18 cyber insurance renewal, we reviewed all 11 Global Administrator accounts and identified unnecessary administrative privileges that increase our security exposure.

We recommend removing the administrative permissions added to your account in 2024, while preserving your standard access, email and purchase approval workflows.

Upon successful implementation, our broader remediation plan will reduce permanent Global Administrator assignments by 82%, retain two protected emergency accounts and align remaining administrative privileges with business requirements while maintaining operational continuity.

## D5 — Cyber Insurance Renewal

**Response upon successful remediation**

Four accounts retain Global Administrator access or eligibility: two dedicated accounts eligible for JIT activation and two permanently assigned emergency accounts. JIT access requires independent approval, MFA, documented justification and a four-hour maximum activation period, while emergency accounts use distinct phishing-resistant authentication methods (FIDO2 and certificate-based authentication), secure credential storage, restricted authorized use, sign-in monitoring and quarterly testing.

## Bonus — Privileged Account Security

J. Huang's everyday account has a larger attack surface because email, messaging, links and attachments expose it to phishing and account or session compromise. Although MFA provides additional protection, compromise of an active Global Administrator account could expose the entire identity environment. R. Lopez's dedicated administrative identity reduces exposure, while the proposed JIT controls limit the duration of elevated access.

*Fictional Northwind Health cybersecurity case study. Not a production assessment.*
