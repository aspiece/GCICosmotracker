---
name: cosmo-tracker-privacy-review
description: Review Cosmo Tracker changes that touch school sign-in, roles, student records, Sheet access, or release. Produce a pass/fail checklist with synthetic evidence only.
---

Read the [project guide](../../../README.md) and [data model](../../../docs/data-model.md). Review every browser-callable operation, including report endpoints, not just the on-screen controls. Use school-approved test accounts and fictional records only.

- Signed out, personal account, blank identity, and unlisted/inactive account: no records returned and no changes written. A school email alone is not a role.
- Student A can read and submit for Student A only; Student B gets no other student's entries, totals, or names. A student cannot approve, change roles, access the Sheet directly, or set a reviewed status.
- An instructor can review only assigned classes. An unassigned teacher or removed account gets no private data. Review actions are bound to the verified reviewer, entry, and version.
- Check that responses contain only needed fields. Use safe text rendering and strict server-side validation; if text fields are later added, use [literal Sheet writes](https://developers.google.com/workspace/sheets/api/guides/values) rather than formula parsing. Do not store student data in local storage, public HTML, logs, URLs, or analytics.
- Duplicate submissions do not double-credit. Invalid or failed saves do not report success. Pending/returned entries never count in approved totals. Check concurrency and audit history rather than trusting a UI button.
- Confirm the public Projects entry and the repo contain only public design and fictional examples. Check screen navigation, forms, and stale states on a school device. On switching accounts or leaving a session, old records must not stay visible.
- Report each item as Passed, Failed, or Not tested with synthetic evidence. Missing identity, permissions, approved ownership, or unverified controls block real-data use. Leave deployment to authorized staff.
