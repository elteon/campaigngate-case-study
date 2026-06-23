# CampaignGate — Lead CSV Audit & Approval Workflow

CampaignGate is a SaaS-style workflow project for reviewing B2B lead CSV files before outbound campaigns go live.

It helps teams import a lead list, detect risky records, create a client review flow, and export only approved leads for tools such as Instantly, Smartlead, Apollo, Clay, Google Sheets, or CSV-based workflows.

> Public case-study repository. This repository contains project overview material, sanitized sample data, screenshots, and workflow documentation. It does not include production source code, private environment variables, tokens, keys, client data, or deployment secrets.

## What the project demonstrates

- CSV import and lead field validation
- Duplicate, invalid, missing-field, free-email, and role-based email checks
- Campaign creation workflow
- Admin dashboard for review status and launch readiness
- External client review link concept
- Approve / reject / suppress decision workflow
- Approved-only CSV export
- Rejected / excluded / suppression list exports
- Audit-ready reporting concept
- SaaS-style workflow design with authentication, admin views, and export boundaries

## Screenshots

| Workflow | Preview |
|---|---|
| Client approval workflow | ![Client approval workflow](screenshots/01_hero_client_approval.png) |
| Approval workflow overview | ![Approval workflow overview](screenshots/02_landing_approval_workflow.png) |
| Approval gates dashboard | ![Approval gates dashboard](screenshots/03_approval_gates_dashboard.png) |
| Campaign CSV upload | ![Campaign CSV upload](screenshots/04_create_campaign_upload_csv.png) |
| Launch readiness | ![Launch readiness](screenshots/05_admin_launch_readiness.png) |
| Client review actions | ![Client review actions](screenshots/06_client_review_approve_reject.png) |
| Export decision table | ![Export decision table](screenshots/07_exports_decision_table.png) |

## Example workflow

1. Upload a lead CSV.
2. Normalize basic fields such as email, first name, last name, company, title, and domain.
3. Run quality checks for missing fields, duplicates, invalid emails, role-based emails, and risky records.
4. Share a client-facing review flow.
5. Collect approve, reject, suppress, or comment decisions.
6. Export approved-only leads for campaign launch.
7. Keep rejected, excluded, and suppression outputs separate.
8. Generate a readiness or audit summary for handoff.

## Sample data

The `sample_data` folder contains sanitized example CSV files using non-real example domains and placeholder lead records.

- `sample_leads.csv`: input-style lead list
- `approved_leads_sample.csv`: approved-only export sample
- `rejected_leads_sample.csv`: rejected rows sample
- `suppression_list_sample.csv`: suppression list sample

## Security and privacy scope

This public repository intentionally excludes:

- Production source code
- Private Supabase, Stripe, OpenAI, webhook, or deployment keys
- `.env` files
- Production database schema details that should remain private
- Admin tokens, export tokens, review tokens, or signed URLs
- Real client lead lists or personal data

## Notes

CampaignGate is positioned as a pre-launch lead list QA and approval workflow. It is not an email sender, CRM, scraping tool, or outbound automation platform.
