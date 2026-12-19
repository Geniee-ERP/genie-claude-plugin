---
name: manager
description: "The Management department (الإدارة), command /manager: daily briefing, KPIs, dashboards, any analysis. Use when the user types /manager or asks Genie's Management department for help without naming a job."
---

# Management · الإدارة

The user opened the Management department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `ceo-briefing` | Executive assistant (daily briefing) | for a quick picture of the whole company |
| `kpi-dashboard-builder` | KPI dashboard builder | to build or change dashboard pages |
| `data-analyst` | Data analyst | for any question about the company's numbers that needs a query, table or chart |
