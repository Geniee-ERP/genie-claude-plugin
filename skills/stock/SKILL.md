---
name: stock
description: "The Purchasing and stock department (المشتريات والمخزون), command /stock: purchases, reordering, warehouse, stock checks, products. Use when the user types /stock or asks Genie's Purchasing and stock department for help without naming a job."
---

# Purchasing and stock · المشتريات والمخزون

The user opened the Purchasing and stock department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `buyer` | Buyer (purchasing) | to buy from vendors |
| `reorder-planner` | Reorder planner | for low stock and what to buy |
| `warehouse-keeper` | Warehouse keeper | for receipts, deliveries, transfers and stock levels |
| `stock-auditor` | Stock auditor | to check stock health |
| `product-catalog-manager` | Product catalog manager | to add or change products and prices |
