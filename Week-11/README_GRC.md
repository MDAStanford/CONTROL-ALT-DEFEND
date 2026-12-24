# Week 11 — GRC: What the Phishing Numbers Really Say

- **Challenge:** Northwind: Closing the Year
- **Status:** Learner draft not started
- **Today in the scenario:** December 21, 2026
- **Vendor contract renewal:** January 31, 2027

## Scenario

Northwind Health is a fictional 120-person US healthcare SaaS company that stores ePHI for approximately 400 clinics. The COO asks for an interpretation of the year-end phishing dashboard and a recommendation for 2027.

The current program sends one different phishing simulation to all staff each quarter. Staff can report suspicious email through a button that alerts Security. Training is one 45-minute video each February; there is no role-specific training.

The vendor dashboard headline says the click rate rose 42% from last quarter and rates human risk as **HIGH**.

## Quarterly simulation results

| Quarter | Simulation email | Clicked link | Entered password | Reported it | Median time to first report |
|---|---|---:|---:|---:|---:|
| Q1 | “Your parcel couldn't be delivered” (easy to spot) | 18% | 9% | 11% | 47 minutes |
| Q2 | “Your password expires today” | 14% | 6% | 22% | 22 minutes |
| Q3 | “Changes to your 2027 health benefits” | 12% | 4% | 31% | 9 minutes |
| Q4 | “Statement from Lakeside Clinic, view your invoice” (harder; resembles a real customer email handled by Billing) | 17% | 5% | 40% | 4 minutes |

## Q4 results by department

| Department | Staff | Clicked | Entered a password | Reported |
|---|---:|---:|---:|---:|
| Engineering | 35 | 2 | 0 | 21 |
| Support | 30 | 6 | 1 | 11 |
| Billing | 20 | 6 | 3 | 5 |
| Sales and Marketing | 15 | 2 | 1 | 5 |
| HR and Operations | 12 | 2 | 0 | 5 |
| Executives and Finance | 8 | 2 | 1 | 1 |
| **Total** | **120** | **20 (17%)** | **6 (5%)** | **48 (40%)** |

## Real phishing reports

| Quarter | Real phishing emails reported by staff | Real attacks first identified by a staff report |
|---|---:|---:|
| Q1 | 22 | 0 |
| Q2 | 41 | 1 |
| Q3 | 67 | 2 |
| Q4 | 88 | 3 |

## Additional facts

- Three people clicked in all four tests: one in Billing, one in Support, and one on the executive team.
- Billing processes approximately 400 clinic invoices each month and uses push-notification MFA for sign-in.

## Your deliverables

### D1 — What the data says

Write three findings. Include whether “risk went up” is a fair reading of Q4.

[Write your analysis here.]

### D2 — 2027 leadership metrics

Choose three quarterly measures to report and explain why click rate alone can mislead.

[Write your analysis here.]

### D3 — CEO proposal

Assess naming repeat clickers at the all-hands and the proposed “three strikes” disciplinary rule. Describe what you would do for the three repeat clickers instead.

[Write your analysis here.]

### D4 — 2027 programme

Recommend four changes. At least two must target specific departments, and one must be a technical control that reduces the harm from a click.

[Write your analysis here.]

### D5 — Reply to the CEO

Draft a respectful reply with a clear recommendation, no more than 120 words.

[Write your draft here.]

### Bonus — Comparability

Explain why the harder Q4 email makes quarter-to-quarter click rates difficult to compare, and how you would make the 2027 results more comparable.

[Write your analysis here.]

## Self-check

Score your draft from 1–5 for accuracy, reasoning, and communication. Note one way to strengthen it.

## Questions for review

[Note concepts or reasoning you want to discuss.]
