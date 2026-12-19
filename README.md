# Genie Office for Claude

Ready-made jobs for [Genie ERP](https://www.genie-erp.com): a sales follow-up rep, an accountant, a media buyer, a
warehouse keeper, a Genie developer and many more. Each one is a Claude skill with a job, a routine and a report.
They work inside **your own Genie system** through the Genie connector, with your own account and permissions, and
they leave documents as drafts until you say confirm, post or send.

## Setup
1. Install the plugin in Claude (claude.ai, Claude desktop or Claude Code). In Claude Code:
   `/plugin install genie-erp --marketplace Geniee-ERP/genie-claude-plugin`
2. Connect your own Genie system, which your company hosts: in Claude, open Settings → Connectors → Add custom
   connector, type your Genie system's whole address (the address you open Genie at, followed by `/mcp`), then sign
   in with your Genie account.
   The jobs use the Genie connector tools listed below.
3. Open a department with its command, or just ask in Arabic or English:
   `/hr مين أجازة النهارده؟`, `/accounting who owes us money?`, «اعمل كوبون خصم ١٠٪».

An employee only works with the Genie apps your company has installed and you may use.

## Departments
| Command | Department | Jobs |
|---|---|---|
| `/sales` | Sales · المبيعات | Sales follow-up rep, Lead qualifier, Quotation writer, Sales manager reporter |
| `/support` | Customer service · خدمة العملاء | Customer inbox agent, Support ticket agent, Appointment coordinator, Complaint analyst |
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

## Genie connector tools
The connector is your company's own Genie system at `https://<your Genie address>/mcp` (remote, OAuth sign-in with
your Genie account; every tool runs with your own Genie permissions). Its tools:

- Learn the system: `list_modules`, `find_screen`, `list_models`, `describe_model`, `find_records`
- Read and show: `query_records`, `combine_queries`, `render_chart`, `render_table`, `open_in_app`, `read_sheet`, `export_records`
- Work with records: `get_form`, `run_onchange`, `save_record`, `duplicate_record`, `archive_records`, `delete_records`,
  `list_actions`, `run_action`, `submit_action_form`
- Settings and apps (admins): `get_settings`, `set_settings`, `list_groups`, `set_user_groups`, `list_available_apps`,
  `install_app`, `uninstall_app`, `read_server_logs`
- Memory and reminders: `remember`, `recall`, `forget`, `schedule_task`, `list_scheduled_tasks`, `cancel_scheduled_task`,
  `notify_user`
- The connector also offers `list_skills`, `load_skill`, `run_skill_read` and `run_skill_action` (your Genie system's own
  app guides and tools). The skills in this plugin do not call them or depend on them.

## How it works
Claude reads only each skill's one-line description until a job is asked for. It then reads that skill, which holds
the whole procedure, and does the work with the Genie connector tools. The skills fetch no instructions from anywhere.

## Examples
- `/sales which quotations are still waiting for an answer?`
- `/accounting who owes us money, and how late are they?`
- `/stock which products are below their minimum? Draft the purchase orders.`

Privacy: https://www.genie-erp.com/privacy
