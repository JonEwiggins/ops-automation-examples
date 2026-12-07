# Job-Search Tracker — form intake + stale-item flagger

**Problem.** Tracking 30+ applications across orgs, deadlines, and follow-ups in a spreadsheet meant hand-entering rows and forgetting which ones had gone quiet.

**What I built** (Google Sheets + self-hosted n8n, Nov–Dec 2026):

| Workflow | Does |
|---|---|
| Intake form | n8n web form (Organization, Role, Date Applied, Status, Last Updated, Notes) → Append Row to the sheet |
| Stale-item flagger | Scheduled run that reads the sheet and flags applications with no update past a set number of days |

**What I learned.** Form field labels must match sheet headers character-for-character, or n8n creates duplicate columns; mapping columns manually (not "map automatically") stops form metadata (`submittedAt`, `formMode`) leaking into the sheet. This was the pattern the [B-1 Trip Tracker](../trip-tracker/) was built on.

![Workflow canvas](screenshots/application-tracker-canvas.png)
![Intake form](screenshots/job-search-form.png)

**Files.** `screenshots/`; `workflows/` (n8n JSON export, credentials removed).
