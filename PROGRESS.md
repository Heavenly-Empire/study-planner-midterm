# Study Planner progress

Updated 30 November 2026. For local setup, start with the [README](README.md). Use [AGENTS.md](AGENTS.md) for project rules and the [API contract](docs/API.md) when changing a route or its response.

## Weeks 14–15 capstone handoff

[Web app](https://study-planner-midterm.vercel.app) · [Render API health](https://study-planner-week13-api.onrender.com/api/health) · [Expo Go setup](mobile-app/README.md)

The web app and API health endpoint both returned HTTP 200 on 30 November. The capstone evidence covers commit `1b1607a`, which includes Hifa’s web cleanup and Marcello’s iPhone retest report. Vercel marked the web cleanup build `e0fb99e` Ready, and the lecturer dashboard loaded on that build.

### Who did what

- **Hifa Nur Fathan ([Heavenly-Empire](https://github.com/Heavenly-Empire))** set up Render and Vercel, improved mobile sign-in and completion, and verified that Android 16 and the web stayed in sync. During Naraga’s Turso review, Hifa fixed hosted URL validation, Windows database paths, and errors when an activity was deleted during a request. Hifa also added the preview, consent and zero-price safeguards to Nurullah’s AI feature, fixed the iPhone header overlap in [PR #6](https://github.com/Heavenly-Empire/study-planner-midterm/pull/6), and simplified the web form and activity handlers in [PR #10](https://github.com/Heavenly-Empire/study-planner-midterm/pull/10). For the demo, Hifa shows Android sync and explains deployment. Hifa also assembles the team’s video.
- **Naraga Aji Anubhawa ([RenSatoru](https://github.com/RenSatoru))** converted the database layer to libSQL and Turso and ran the initial database checks in [PR #2](https://github.com/Heavenly-Empire/study-planner-midterm/pull/2). Naraga explains the schema and why saved data survives a restart.
- **Nurullah Adi Sutrisno Rabani ([N3can](https://github.com/N3can))** built the original AI study-plan generator and prepared backend startup for Render. Nurullah shows the AI workflow and explains how the server starts. [AI handoff](docs/HANDOFF_RECORD.md) · [PR #5](https://github.com/Heavenly-Empire/study-planner-midterm/pull/5)
- **Marcello Immanuel Litano ([ello1137-code](https://github.com/ello1137-code))** tested the web app and Expo Go on an iPhone over Wi-Fi. Marcello reported the header overlap and added screenshots of the activity list and details after the fix. Marcello demonstrates the web flow and presents the iPhone retest. [PR #9](https://github.com/Heavenly-Empire/study-planner-midterm/pull/9) · [QA report](evidence/marcello/qa-report.pdf)

### What we checked

| Area | Result |
| --- | --- |
| Hosted API and database | The 29 November check exercised all 14 documented routes, including sign-in, activity changes, completion and AI. Registration returned the expected 409 for an existing account. Requests without a token returned 401. A student calling the lecturer’s progress route received 403, and asking for another student’s personal activity returned 404. The earlier Render restart confirmed that Turso kept the saved data. |
| Web | Lecturer and student sign-in and activity loading worked on Vercel. The evidence shows loading, an empty local dashboard, a missing hosted activity, a network error and recovery. Hifa reviewed the Codex-assisted cleanup in PR #10. Local verification passed 39 backend tests, 18 web tests, web lint and the production build. The local browser checks used simulated API responses. |
| Android and iPhone | A class activity created on Vercel appeared in Expo Go. Student A completed it on Android 16 over 4G+. The web showed the change after a refresh, and it was still saved after Render restarted. Student B could see the class activity with their own completion status and could not see Student A’s private activity. Marcello’s physical iPhone comparison and post-fix retest were on Wi-Fi. |
| AI study plan | On 29 November a student previewed the selected activity details and generated a plan. The web labels the result **Your AI study plan**. An earlier OpenRouter log records a $0.00 generation. Local tests covered provider rejection and timeouts. |
| Submission documents | The final Design Document has eight sections, including API examples in §5, web and phone screenshots in §7, and individual responsibilities in §8. The self-assessed rubric and the document with A1–E3 evidence are part of the submission pack. |

### Decisions and known limits

- The web and phone apps use the same Render API and Turso database. Local development uses SQLite. Study Planner stores activity text, dates and completion, so the file-upload requirements do not apply.
- The web shows activity details on the dashboard card and loads saved values into the edit form. The phone has separate list, detail and completion screens.
- The team has evidence for Android on cellular and iPhone on Wi-Fi. The iPhone header overlap was fixed and Marcello retested the layout. The iPhone archive covers that Wi-Fi workflow.
- Apply future schema changes with a reviewed additive migration so current Turso data is preserved. Keep signing keys, database tokens and the provider key in private backend settings.

### Before the final presentation

1. Use the recording sheets already shared with the team. Each member records their assigned segments independently, and Hifa joins them into one 30-minute video. The five-minute live demo has its own run sheet and backup recordings.
2. Keep the timed rehearsal and each member’s code and design answers available. E1 and E3 are provisional until the timing and individual answers can be assessed.
3. Before presenting, open Render health and check Vercel sign-in and Expo Go. Keep the backup recording and screenshots ready if the live service is unavailable.

## Week 13 deployment record

Updated by Hifa on 18 November 2026. Test results below were recorded on 16–17 November.

| Task | Contribution | Status | PR |
| --- | --- | --- | --- |
| Turso conversion and hosted database | [Naraga (RenSatoru)](https://github.com/RenSatoru) implemented the migration. Hifa validated hosted database URLs, fixed Windows database paths and handled activities deleted during a request. Hifa also provisioned the team's demo database and verified hosted reads and writes. | Merged. Database setup and verification completed. | [#2](https://github.com/Heavenly-Empire/study-planner-midterm/pull/2) |
| Render API deployment | [Nurullah (N3can)](https://github.com/N3can) prepared backend startup. Hifa reviewed it, configured Render and completed the hosted API, CORS and restart checks. | Merged. API is deployed and the recorded checks passed. | [#5](https://github.com/Heavenly-Empire/study-planner-midterm/pull/5) |
| Mobile UX, Android and Vercel | [Hifa (Heavenly-Empire)](https://github.com/Heavenly-Empire) implemented session and form improvements, verified Android 16 over 4G+, deployed Vercel and checked shared data. | Merged. Android and web integration checks passed. | [#3](https://github.com/Heavenly-Empire/study-planner-midterm/pull/3) |
| Local web QA | Marcello supplied initial local checks. Hifa reran them, fixed navigation overflow and published the work on GitHub. | Merged. Desktop and narrow-screen checks passed. | [#4](https://github.com/Heavenly-Empire/study-planner-midterm/pull/4) |
| iPhone walkthrough and header fix | Marcello supplied the Expo Go Wi-Fi walkthrough. Hifa fixed the reported navigation header overlap. | Wi-Fi account checks recorded. Header fix merged. | [#6](https://github.com/Heavenly-Empire/study-planner-midterm/pull/6) |
| Hosted OpenRouter flow | Hifa configured the backend and verified a student generation, zero-cost provider log and lecturer access denial. | Passed with Nemotron 3.5 Lightning (free), $0.00. | Included in hosted verification |
| Design Document and evidence | Hifa collected the screenshots, deployment revisions, API results and contributor records. | [Markdown design update](docs/WEEK13_DESIGN_UPDATE.md) recorded; PDF and screenshots are kept locally with Hifa. | This documentation update |

### Deployed application

- Web application — [study-planner-midterm.vercel.app](https://study-planner-midterm.vercel.app)
- API health — [study-planner-week13-api.onrender.com/api/health](https://study-planner-week13-api.onrender.com/api/health)
- Architecture, API examples and evidence — [Week 13 design update](docs/WEEK13_DESIGN_UPDATE.md)

The production captures identify `main` at `458e620` for both Vercel and Render. The mobile header fix subsequently merged into `main` as `1ed86d4`. The deployment revisions describe the captured runs.

### Hosted checks on 17 November

| Check | Recorded result |
| --- | --- |
| Public API | `GET /api/health` returned `200` with `{"status":"ok"}`. |
| Hosted data | Student login and `GET /api/activities` returned `200` with the seeded rows. The activities endpoint returned `401` without a token. |
| Vercel integration | Browser login and activity loading returned `200`. The API allowed the production Vercel origin. |
| Android and web sync | Hifa created class activity **4**, **Week 13 deployment check**, on Vercel. Student A completed it on Android 16 over 4G+ at 13:39 WIB, and Vercel showed the saved completion. |
| Student privacy | Student B saw activity 4 as incomplete and could not see Student A's **Private review practice**. The lecturer progress endpoint reported **1 of 2 students completed** activity 4. |
| Persistence | Render recorded a restart at 13:45 WIB. Android still showed activity 4 completed at 13:49 WIB, and Vercel retained the same saved status. |
| OpenRouter | The student preview and confirmation flow generated three daily sessions. OpenRouter logged Nemotron 3.5 Lightning (free) at **$0.00**. Both AI endpoints returned `403` for a lecturer. |

### iPhone evidence

Marcello's Expo Go report shows the two student views over Wi-Fi. Student A sees their personal task and activity 4 as complete. Student B sees only the class activities and activity 4 as incomplete. Hifa addressed the reported header overlap in `9f2a514`, merged as `1ed86d4`.

This Week 13 capture records Wi-Fi only. The post-fix iPhone screenshots are linked in the capstone handoff above.

### Verification history

Naraga reported 34 passing backend tests for the initial database conversion. Hifa's follow-up passed 38 backend tests covering production configuration, Windows database paths, persistence and activity deletion during a request. A copy of the existing local demo database retained its users, activities and completion after two seed runs.

On 16 November at 23:39 WIB, Hifa verified PR #2 at `78fc720` against the dedicated Singapore Turso database. A repeated seed preserved existing rows. Both demo students could sign in. Re-registering the second username returned `409`. Repeated completion for class activity 1 kept one progress row. Student B received `404` for Student A's personal activity 3, and deleting that test activity removed its progress row.

Hifa verified PR #5 with 39 passing backend tests. Web QA at `2415bbb` passed 18 web tests, lint and the production build. These counts belong to their recorded revisions.
