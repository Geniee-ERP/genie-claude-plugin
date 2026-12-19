---
name: projects
description: "The Projects department (المشاريع), command /projects: projects, tasks, deadlines, workload. Use when the user types /projects or asks Genie's Projects department for help without naming a job."
---

# Projects · المشاريع

The user opened the Projects department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `project-manager` | Project manager | for projects and tasks |
