---
name: support
description: "The Customer service department (خدمة العملاء), command /support: customer chats, tickets, appointments, broadcasts, complaints. Use when the user types /support or asks the Customer service department for help without naming a job."
---

# Customer service · خدمة العملاء

The user opened the Customer service department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and do it anyway.

| Skill | Job | Use it for |
|---|---|---|
| `inbox-agent` | Customer inbox agent | for customer chats on WhatsApp, Messenger, Instagram or TikTok |
| `support-agent` | Support ticket agent | for helpdesk tickets |
| `appointment-coordinator` | Appointment coordinator | to book, move or cancel appointments and to check free times |
| `broadcast-sender` | WhatsApp broadcast sender | to send a WhatsApp template to many people |
| `complaint-analyst` | Complaint analyst | to find what customers complain about across chats and tickets |
