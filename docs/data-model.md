# Draft data model

Use this as a starter, not as the program's official reporting specification. The instructor validates the mappings and rules before any real data is accepted. Do not copy the original forms or any completed student sheets into the repository.

## What the paper tracker asks for

- Daily log: date, type, skill, time, and instructor stamp.
- Reporting period: practical application quantity, practical time, and theory time by category.
- Progress: earned practical applications compared with program requirements. Sanitation A–E has subcategories. Practical service-duration examples differ from the general time conversion table. Confirm whether the number of repetitions is always one per row, when to apply a service-time estimate, which rules apply by cohort, and which categories map together. Don't infer official requirements or add estimated service time to actual time by default.

## Proposed Sheet tabs (private)

| Tab | Proposed columns | Purpose |
| --- | --- | --- |
| Roster | school email, opaque person ID, role, class ID, active | Maps verified identity to authorized classes. Store name only if required and approved. Students cannot edit this tab. |
| Skills | skill ID, category, label, allowed entry types, optional verified service minutes, rules version, active | Instructor-approved catalog. Put effective-dated requirements in a separate Rules tab only when needed. |
| Entries | entry ID, request ID, student ID, class ID, activity date, type, skill ID, practical quantity, minutes, status, created at, revision | One row per activity. Status starts as Pending. No client names, photos, or service notes in the first version. |
| Review history | event ID, entry ID, revision, reviewer ID, action, timestamp, optional structured return reason | Server-written record of approve/return/correct actions. Restrict raw history to authorized staff. |

Use stable IDs, not row numbers. Store time as whole minutes; display decimal hours only for reporting (15 min = 0.25 hr; 30 min = 0.50 hr). Sum minutes before rounding. Use a district-approved time zone for reporting dates. Derive identity, role, class assignment, entry status, and timestamps on the server. Recheck eligibility and assignment when reading an entry or reviewing it. Validate allowed skills, type, dates, quantities, and minutes with instructor-approved bounds. Do not let a browser set totals or stamps.

**Proposed flow:** A student submits a Pending entry. An assigned instructor approves or returns it. A returned entry may be corrected and resubmitted as Pending. An approved entry is not silently edited or deleted; staff corrections preserve history and don't double-count. If a save is repeated or two reviews happen near each other, validate the revision and use stable request IDs and a server-side lock for the check-and-write. Display confirmed success only after storage succeeds. If writing an entry and history in separate operations, explicitly handle partial failure and reconciliation rather than assuming the Sheet gives you a transaction.

**First fictional check:** Student A logs 30 practical minutes with quantity 1. While Pending, approved minutes and quantity stay at zero. After an assigned instructor approves it, the approved totals show 0.50 hour and 1 MPA. Student B never receives that entry. Confirm a second example with the cosmetology instructor, including an activity that earns time but no MPA.
