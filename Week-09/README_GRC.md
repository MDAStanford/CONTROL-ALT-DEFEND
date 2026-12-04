# GRC: The Smart Reminders Launch

**Status:** In progress — D1 complete.

**Objective:** Review the privacy and security risks of an AI-powered appointment reminder feature and establish a defensible path to launch.

**Target launch:** January 15, 2027  
**Scope:** 400 clinics; approximately 1.2 million patients.

## D1: Data review

**Assignment:** Evaluate every export field for necessity and identify additional information that could improve prediction.

| Data element | Decision | Justification |
| --- | --- | --- |
| Patient name | REMOVE | Direct patient identification is unnecessary for prediction. |
| Date of birth | REMOVE | Predictive necessity has not been established. |
| Mobile number | REMOVE | Required for SMS delivery, not prediction. |
| Appointment date | KEEP | Supports calendar-based attendance analysis; reduce to derived attributes if sufficient. |
| Appointment time | REDUCE | General time windows preserve potential predictive value. |
| Clinic | REDUCE | Pseudonymous clinic IDs support location-specific attendance analysis. |
| Appointment type | REDUCE | Generalized categories reduce exposure of sensitive medical information. |
| Free-text clinical notes | REMOVE | No established predictive necessity. |

### Additional predictive data

| Data element | Justification |
| --- | --- |
| Historical no-show rate | Identifies previous attendance patterns. |
| Cancellation history | Distinguishes cancellations from missed appointments. |
| Pseudonymous provider ID | Identifies provider-specific attendance patterns. |
| Booking lead time | Identifies correlations between scheduling intervals and no-shows. |

A pseudonymous appointment ID is required to match returned scores to internal appointment records, rather than as a predictive variable.

All retained and proposed predictive variables are subject to demonstrated necessity and predictive value. Pseudonymization alone does not establish HIPAA-compliant de-identification.

## D2: Top five risks

*Pending.*

## D3: Launch conditions

*Pending.*

## D4: Vendor evidence requests

*Pending.*

## D5: Note to the Head of Product

*Pending.*

## Bonus: Secondary commercial use

*Pending.*

---

*Fictional training scenario; not a production assessment. This is an independent scenario response, not a reproduction of the original challenge.*
