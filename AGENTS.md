# Working on the Cosmo Tracker

Read [README.md](README.md) for design references, checkpoints, and the release gate. Read [the data model](docs/data-model.md) before changing fields, totals, or review status.

- Use [cosmo-tracker-build](.agents/skills/cosmo-tracker-build/SKILL.md) when starting or continuing a build session.
- Use [cosmo-tracker-privacy-review](.agents/skills/cosmo-tracker-privacy-review/SKILL.md) when changing identity, roles, persistence, data display, integrations, or deployment.
- This is a student-led build. Explain one decision and one test in plain language. Keep changes small and preserve the student's decisions.
- Use only synthetic data. Never ask for a real roster or worksheet export, add production configuration to this public repo, or connect/deploy a live service without separate staff authorization. If a requirement is uncertain, document it and make progress in the mock app.
