# GCI Cosmo Tracker

Build a simple tool that helps Genesee Career Institute cosmetology students log their Minimum Practical Applications (MPAs) and hours. An instructor reviews each entry before it counts. This repository is public: it holds code, instructions, and fictional examples only.

## Start here: your first build

Build one screen with three things: **Log an activity**, **My recent entries**, and **Approved totals**. Use made-up data in memory. Try one fictional 30-minute practical entry and one theory entry. Show the practical entry as Pending, then use a clearly marked mock instructor action to approve it. Only the approved entry should change totals. Pending and Returned entries must not count. The mock instructor switch is for the fictional demo only; do not carry it into the real app.

Work in a branch. Open a small pull request with a screenshot of fake data and three lines: **I expected… / I observed… / I changed…**. Do not wait for Google access to begin.

**Start a coding session with:** “Read AGENTS.md and the Cosmo build skill. Help me build only the first unfinished checkpoint with fictional data. Ask me to predict one result before we test. Explain what changed and where I should look if it fails. Do not connect to real Sheets or deploy.”

## Match the Genesee Learning Lab site

Use the live [Projects page](https://geneseelearninglab.com/projects.html) and its [shared stylesheet](https://github.com/aspiece/GCI/blob/main/styles.css) as the references. On the future public entry page, reuse the site's GL wordmark, responsive navigation, footer, and shared styles. Use the same header, type scale, buttons, and status language in the signed-in tracker. Copy only vetted, static design assets into the private app; do not load the public site's scripts, analytics, or third-party widgets on record screens.

Start with the shared `--nav-bg`, `--color-primary`, `--color-surface`, `--color-text`, and spacing tokens. Use comfortable white cards, one obvious primary action, and a clear focus outline. Show Pending, Approved, and Returned in words, not color alone. On a phone, make recent entries stack instead of requiring sideways scrolling. Label every input, make validation errors readable by a screen reader, and check keyboard navigation, zoom, and narrow screens. For a visual review, compare a fictional-data screenshot side by side with the Projects page.

## How the pieces fit

| Tool | What it does |
| --- | --- |
| GitHub + a local browser | Public source, design prototype, synthetic fixtures, tests, and pull requests. Use plain HTML, CSS, and JavaScript first. |
| Genesee Learning Lab | Public entry page with a **Sign in with your school Google account** link. It never loads real records or embeds the Sheet. |
| District-approved Google Apps Script | Candidate for the signed-in pages and the server that checks permission and reads/writes data. Use a normal link to the app, not a public data endpoint or an iframe. |
| District-owned Google Sheet | Private storage. Only designated staff and the approved execution identity get Sheet access. Students use the tracker, not the Sheet. |

**Sign-in is not permission.** If GISD approves Apps Script, test a domain-only deployment with the actual types of school accounts students and staff use. A district-owned deployment may execute as its deployer so users do not need Sheet access, but Google notes that the active user's email may be unavailable depending on the deployment and domain. Verify identity on the server, look it up on an explicit approved roster, and deny access if identity or role cannot be verified. Do not use the deployer's identity as the visitor, widen the deployment to anyone with a link, or accept a role or email supplied by the browser. If sending-school accounts cannot use the approved configuration, keep the demo synthetic and have GISD IT choose an approved identity setup before adding records. See Google's [deployment settings](https://developers.google.com/apps-script/manifest/web-app-api-executable) and [identity behavior](https://developers.google.com/apps-script/reference/base/session).

## Build checkpoints

- [ ] **1. Mock the daily log.** Enter activity date, practical/theory type, skill, and minutes. Show the fictional approval flow and approved-only totals. Keep phone and keyboard use simple.
- [ ] **2. Match the paper workflow.** With the cosmetology instructor, settle the categories, quantities, time rules, and date-range report. See the [data model](docs/data-model.md). Add tests around quarter-hour conversion, duplicate saves, and pending vs. approved totals.
- [ ] **3. Prove access with fake accounts and records.** With GISD IT, test the same deployment settings planned for the pilot, including a student account, assigned instructor, unassigned staff account, and outside/signed-out sessions. Prove students only get their own entries, instructors only see assigned classes, and unauthorized actions cannot change a record.
- [ ] **4. Save and review using a private test Sheet.** Student submits once; instructor reviews; both refresh and see the correct result. Test a failed save, retry without double-counting, and an instructor correction with a review history. Reconcile the date-range summary with paper worked examples.
- [ ] **5. Staff release decision.** The instructor confirms the training rules. GISD IT confirms the actual student account access, approved storage, ownership, retention, test and production separation, and how to revoke access or roll back. Only then add a limited set of real records and link the approved tracker from the site.

Use the [Cosmo build skill](.agents/skills/cosmo-tracker-build/SKILL.md) when building or stuck; use the [privacy review skill](.agents/skills/cosmo-tracker-privacy-review/SKILL.md) for anything involving identity, Sheet access, or release. These are development aids, not permissions or working security controls.

## Backup plan: Google Form for logging only

If the tracker is unavailable, students can still log an activity through a district-owned Google Form. Keep the approved responder link in Google Classroom or another school-only channel so it is reachable even when the tracker is down. The form is not a place to view hours or check approval status.

- **Set up access.** Add only the approved Cosmo student accounts or class group as responders. Do not use “Anyone with the link.” Collect **verified** Google email addresses. Keep **View results summary** and **Allow response editing** off. Leave **Limit to 1 response** off so students can log multiple activities. See Google's guides to [responder access and settings](https://support.google.com/docs/answer/2839588) and [verified emails](https://support.google.com/docs/answer/139706).
- **Ask for the essentials.** Require activity date, practical/theory type, skill, and whole minutes. Ask for quantity only if the instructor confirms it is needed. Don't ask for student names, client information, photos, or free-text notes. Show this confirmation: “Entry received. Your instructor will review it before it counts. Please don't enter the same activity again in the tracker.”
- **Keep responses separate.** Send responses to a private, staff-only Google Sheet, not straight into tracker totals. When the tracker comes back, designated staff match the verified email to the roster, check for duplicate entries, and enter each valid response once as **Pending**. Mark each response as transferred or held for follow-up. The instructor still reviews it before any hours or MPAs count.
- **Test before sharing.** With fictional activities, confirm that an approved student can submit twice but can't see responses or the Sheet, and that a signed-out visitor and unapproved account can't submit. Include a sending-school account if students use one. Verify that transferring a response twice does not create a second entry. If approved accounts can't access the form, ask GISD IT before using real data. Don't make it public to get around sign-in.

## Rules that don't change

- No real student data, roster, original worksheet, production links/IDs, credentials, screenshots with identifying data, or exports in GitHub, AI prompts, test fixtures, or support tickets. Keep live data in district-approved Google services. No personal Google accounts for ownership.
- No shared passcode, public Sheet/CSV, hidden tab as access control, or browser-only filtering. The server checks identity, role, and record ownership or class assignment on **every** read and write.
- Do not ship real data to the Genesee Learning Lab public page, site build, analytics, error logs, or browser persistent storage. Show only the minimum fields the signed-in user needs.
- A student cannot stamp an entry. A logged activity is not an official credited MPA or hour until the instructor approves it under the program's rules.
- Start with one small working feature. If your AI tool gets stuck, ask it to explain the first failing test and propose the smallest fix, not to rewrite the project.

**Status:** Build guide only. No app, Google integration, or production access has been created.
