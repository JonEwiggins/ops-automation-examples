# B-1 Trip Tracker — days-in-country tally, alerts, intake, and query

**Problem.** Visiting Chinese engineers on B-1 visas are limited to 180 days in the US per calendar year, often across several trips. Tracking this by hand meant re-counting trips in a spreadsheet and no early warning when someone was running low — which matters for planning which skillsets are available on site.

**What I built** (Google Sheets + self-hosted n8n, Dec 2026):

| Workflow | Does |
|---|---|
| A — Daily tally | Reads Trips/Employees/Config, clips each trip to the calendar year, sums days per employee, writes a Summary tab (days used/left, in-country status, projected exhaustion date) |
| B — Alerts | Emails a digest for anyone under the configurable threshold (30 days) |
| C — Intake form | Web form to log a trip without opening the sheet |
| D — Query | Chat interface (AI Agent + Sheets tool) answering "how many days does X have left?" and "which skillsets are available?" from Summary only |

Plus a capacity pivot grouping Summary by skillset. A–C share one n8n canvas; D is separate. For production I'd split A–C into their own workflows.

![Workflows A–C canvas](screenshots/Canvas-ABC.png)

![Workflow D query layer](screenshots/Canvas-D.png)

![Chat query test](screenshots/Chat-Query.png)

*Chat query layer. I deliberately asked for a skillset that isn't in the Summary tab, to confirm the agent calls the sheet and says "not found" rather than inventing an answer.*

**Verification.** A formula-driven sandbox tab (`Summary_check`) computes the same figures independently; a ✓/✗ column compares every workflow-written field. First run surfaced a one-day timezone offset in the Code node, fixed; all rows now match. For the query layer, I deliberately asked for a skillset that isn't in the Summary tab, to confirm the agent calls the sheet and reports "not found" rather than inventing an answer.

![Summary_check all green](screenshots/Summary-Check.png)

![Successful run of Workflow A](screenshots/Execution-A-Green.png)

![Capacity pivot](screenshots/Capacity-Pivot.png)

![Alert email](screenshots/Alert-Email.png)

**Status.** Proof of concept, presented to Noark Electric on December 7, 2026. I will be granted full access to manage these stays and liaise with our partners to ensure we have the staff on-hand that we need without wasting time resources

**Design notes.** Employee IDs rather than names as keys (names drift across romanizations); limit and year live in a Config tab, not in code; Summary is write-only by the workflow so humans can't corrupt it.

**What I'd do differently.** Google OAuth in Testing mode expires weekly — SMTP app passwords are simpler for a small team. Gemini model availability changed mid-build; the query layer should pin a model or fall back to a deterministic Code node. Run n8n in Docker rather than npm for a stable install.

**Files.** `screenshots/` (canvases, execution, Summary, verification, alert email, capacity pivot, chat query); `workflows/` (n8n JSON exports, credentials and real names removed).
