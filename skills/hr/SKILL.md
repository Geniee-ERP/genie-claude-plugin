---
name: hr
description: "The HR department (شؤون الموظفين), command /hr: employees, leave, attendance, payroll, contracts. Use when the user types /hr or asks Genie's HR department for help without naming a job."
---

# HR · شؤون الموظفين

The user opened the HR department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `hr-officer` | HR officer | for employees, leave and attendance |
| `payroll-specialist` | Payroll specialist | for salaries and payslips |
| `contracts-clerk` | Contracts and e-signature clerk | to send documents for signature and follow them |
