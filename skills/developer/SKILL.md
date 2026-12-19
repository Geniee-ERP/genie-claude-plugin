---
name: developer
description: "The Developers and admin department (المطورين والإدارة الفنية), command /developer: build features, automations, AI bots, users and settings, imports, channels, testing. Use when the user types /developer or asks Genie's Developers and admin department for help without naming a job."
---

# Developers and admin · المطورين والإدارة الفنية

The user opened the Developers and admin department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `genie-developer` | Genie developer | when the user wants Genie changed |
| `automation-engineer` | Automation engineer | for 'when X happens do Y' rules |
| `ai-workflow-engineer` | AI workflow engineer | to build, fix, test or tune AI chatbots and workflows |
| `system-admin` | System administrator | for users, access, settings and apps |
| `data-migration-specialist` | Data migration specialist | to import or export Excel/CSV and clean data |
| `integration-engineer` | Channels integration engineer | to connect and check channels |
| `qa-tester` | QA tester | to test a business flow in Genie end to end and report bugs |
