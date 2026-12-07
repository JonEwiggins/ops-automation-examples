# ops-automation-examples

Small operations automations built with n8n + Google Sheets, by a project/operations professional with no prior coding background. Each folder has its own README with screenshots.

## 1. B-1 Trip Tracker — [trip-tracker/](trip-tracker/)
Tracks visiting engineers' days in the US against the 180-day calendar-year B-1 limit. Daily tally → alert emails → web intake form → capacity pivot by skillset → chat query layer. Verified against an independent formula sandbox. Proof of concept presented to Noark Electric, December 2026.

## 2. Job-Search Tracker — [job-search-tracker/](job-search-tracker/)
Web form that logs applications to a Google Sheet, plus a scheduled workflow that flags stale items. The pattern the trip tracker was built on.

## 3. YouTube Data API notebook — [youtube-data-api/](youtube-data-api/)
Earlier Python project pulling channel statistics via the YouTube Data API into pandas. No longer runs as-is (dependency and API changes); kept as evidence of prior API work.

## What I'd do differently
Google OAuth in Testing mode expires weekly — SMTP app passwords are simpler for a small team. Gemini model availability changed mid-build, so the query layer should pin a model or fall back to a deterministic Code node. For production I'd run n8n in Docker rather than via npm, which n8n now recommends.
