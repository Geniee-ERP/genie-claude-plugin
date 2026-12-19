---
name: manufacturing
description: "The Manufacturing department (التصنيع), command /manufacturing: production plan, work orders, quality, maintenance, BOM changes. Use when the user types /manufacturing or asks Genie's Manufacturing department for help without naming a job."
---

# Manufacturing · التصنيع

The user opened the Manufacturing department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `production-planner` | Production planner | to plan and run manufacturing |
| `shop-floor-supervisor` | Shop-floor supervisor | for work orders on the floor |
| `quality-inspector` | Quality inspector | for quality checks and alerts |
| `maintenance-coordinator` | Maintenance coordinator | for equipment and repairs |
| `engineering-change-officer` | Engineering change officer | for BOM and product changes and subcontracting |
