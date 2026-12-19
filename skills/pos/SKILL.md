---
name: pos
description: "The Point of sale department (نقاط البيع), command /pos: shop and restaurant sales, registers, sessions. Use when the user types /pos or asks Genie's Point of sale department for help without naming a job."
---

# Point of sale · نقاط البيع

The user opened the Point of sale department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `store-manager` | Store manager (POS) | for shop and restaurant registers |
| `restaurant-manager` | Restaurant manager (restaurants and cafés) | in restaurants and cafés |
