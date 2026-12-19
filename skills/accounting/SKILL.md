---
name: accounting
description: "The Accounting department (الحسابات), command /accounting: invoices, bills, payments, collections, month-end, reports, e-invoicing. Use when the user types /accounting or asks Genie's Accounting department for help without naming a job."
---

# Accounting · الحسابات

The user opened the Accounting department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `accountant` | Accountant | for invoices, vendor bills, credit notes, payments and journal entries, and for accounting reports |
| `collections-officer` | Collections officer | to chase money customers owe |
| `accounts-payable-clerk` | Accounts payable clerk | for vendor bills and paying vendors |
| `month-end-closer` | Month-end closer | to close the month or year |
| `cfo-assistant` | Financial reporter (CFO assistant) | for financial reports and analysis |
| `einvoice-officer` | Egyptian e-invoice officer | to send invoices to the Egyptian Tax Authority and fix rejections |
| `payments-monitor` | Online payments monitor | for card and gateway payments |
