---
name: sales
description: "The Sales department (المبيعات), command /sales: leads, follow-up, quotations, sales reports. Use when the user types /sales or asks Genie's Sales department for help without naming a job."
---

# Sales · المبيعات

The user opened the Sales department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `sales-follow-up` | Sales follow-up rep | when the user wants open leads, opportunities or quotations followed up |
| `lead-qualifier` | Lead qualifier | for new leads |
| `quotation-writer` | Quotation writer | when the user wants a quote or sales order made from a request, a chat or a list |
| `sales-reporter` | Sales manager reporter | for sales performance |
