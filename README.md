# Genie Office for Claude

Ready-made jobs for [Genie ERP](https://www.genie-erp.com): a sales follow-up rep, an accountant, a media buyer, a
warehouse keeper, a Genie developer and many more. Each one is a Claude skill with a job, a routine and a report.
They work inside **your own Genie system** through the Genie connector, with your own account and permissions, and
they leave documents as drafts until you say confirm, post or send.

## Setup
1. Install the plugin in Claude (claude.ai, Claude desktop or Claude Code). In Claude Code:
   `/plugin install genie-erp --marketplace Geniee-ERP/genie-claude-plugin`
2. Connect your Genie system: Claude Settings → Connectors → add `https://<your-genie-domain>/mcp` and sign in with
   your Genie account. In Claude Code: `claude mcp add --transport http genie https://<your-genie-domain>/mcp`.
3. Open a department with its command, or just ask in Arabic or English:
   `/hr مين أجازة النهارده؟`, `/accounting who owes us money?`, «اعمل كوبون خصم ١٠٪».

An employee only works with the Genie apps your company has installed and you may use.

## Departments
| Command | Department | Jobs |
|---|---|---|
| `/sales` | Sales · المبيعات | Sales follow-up rep, Lead qualifier, Quotation writer, Sales manager reporter |
| `/support` | Customer service · خدمة العملاء | Customer inbox agent, Support ticket agent, Appointment coordinator, WhatsApp broadcast sender, Complaint analyst |
| `/marketing` | Marketing · التسويق | Content strategist, Social media manager, Media buyer, Email marketer, Blog writer, SEO specialist, Web designer, Loyalty and offers manager |
| `/accounting` | Accounting · الحسابات | Accountant, Collections officer, Accounts payable clerk, Month-end closer, Financial reporter (CFO assistant), Egyptian e-invoice officer, Online payments monitor |
| `/stock` | Purchasing and stock · المشتريات والمخزون | Buyer (purchasing), Reorder planner, Warehouse keeper, Stock auditor, Product catalog manager |
| `/pos` | Point of sale · نقاط البيع | Store manager (POS), Restaurant manager (restaurants and cafés) |
| `/hr` | HR · شؤون الموظفين | HR officer, Payroll specialist, Contracts and e-signature clerk |
| `/projects` | Projects · المشاريع | Project manager |
| `/manufacturing` | Manufacturing · التصنيع | Production planner, Shop-floor supervisor, Quality inspector, Maintenance coordinator, Engineering change officer |
| `/manager` | Management · الإدارة | Executive assistant (daily briefing), KPI dashboard builder, Data analyst |
| `/developer` | Developers and admin · المطورين والإدارة الفنية | Genie developer, Automation engineer, AI workflow engineer, System administrator, Data migration specialist, Channels integration engineer, QA tester |
| `/industry` | Industry teams · فرق القطاعات | Travel sales agent (travel agencies), Clinic receptionist (clinics), Real estate sales agent |

## How it works
Claude reads only each skill's one-line description until a job is asked for. It then loads that skill, loads the
Genie app skills it names (`load_skill`) and does the work with the Genie connector tools.

Privacy: https://www.genie-erp.com/privacy
