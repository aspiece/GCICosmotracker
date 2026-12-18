---
name: cosmo-tracker-build
description: Help the GCI student build or debug one Cosmo Tracker checkpoint using fictional data, the paper tracker workflow, and Genesee Learning Lab design references.
---

1. Read [the project guide](../../../README.md) and pick the first unfinished checkpoint with the student. Read [the data model](../../../docs/data-model.md) for fields, totals, or approval rules. Don't guess unresolved cosmetology rules; record the question and keep the mock independent of that rule.
2. Define one observable result and ask the student to predict it. Make the smallest useful change. Run the relevant local check using synthetic data and show the result. For UI changes, compare the site styles and test phone layout and keyboard controls.
3. Record the student's prediction, actual result, and one revision or next step in the pull request. If blocked, isolate the failing step and continue using a mock rather than bypassing sign-in, changing Sheet sharing, or requesting a real record.
4. For access, Sheet, or deployment changes, also run the [privacy review skill](../cosmo-tracker-privacy-review/SKILL.md). Never claim a prototype check proves production access.
