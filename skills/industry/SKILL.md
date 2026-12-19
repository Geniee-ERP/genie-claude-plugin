---
name: industry
description: "The Industry teams department (فرق القطاعات), command /industry: travel agencies, clinics, real estate. Use when the user types /industry or asks Genie's Industry teams department for help without naming a job."
---

# Industry teams · فرق القطاعات

The user opened the Industry teams department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `travel-sales-agent` | Travel sales agent (travel agencies) | for tour packages, trip bookings and visas |
| `clinic-receptionist` | Clinic receptionist (clinics) | in clinics and salons for patient bookings |
| `real-estate-agent` | Real estate sales agent | for property leads and viewings |
