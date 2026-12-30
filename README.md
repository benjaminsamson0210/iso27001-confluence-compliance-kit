# ISO 27001 & SOC 2 Confluence Cloud Compliance Kit

Practical, audit-ready templates and checklists for engineering, IT, and GRC teams running their **Information Security Management System (ISMS)** or **QMS** inside **Atlassian Confluence Cloud**.

## What's Included

1. **[ISO 27001 Clause 7.5 Confluence Governance Checklist](checklists/iso27001-clause-7-5-checklist.md)** — Exact controls auditors test for Documented Information (version-pinned approvals, edit invalidation, periodic review cycles, and staff acknowledgement proof).
2. **[Confluence Label & Space Taxonomy](templates/confluence-isms-taxonomy.md)** — Copy-paste label schema (`iso-27001`, `soc2`, `mandatory-read`, `annual-review`) so bulk read-confirmation campaigns target the right policies without page-by-page setup.
3. **[RFC-4180 Audit Evidence CSV Schema](templates/audit-evidence-schema.csv)** — Standard auditor export columns with formula-injection safety.
4. **[Atlassian Connect EOS (Jan 31, 2027) Migration Checklist](checklists/connect-eos-2027-checklist.md)** — How to audit legacy Confluence Connect apps and move to zero-egress **Runs on Atlassian** Forge apps.

## Automate Approvals + Bulk Read Confirmations in One Forge App

Native Confluence Cloud does not record version-pinned read confirmations or automatically invalidate stale approvals on edit. Instead of paying for two separate legacy apps, **[CairnDocs](https://cairndocs.vercel.app/iso-27001-confluence-guide.html)** runs 100% inside Atlassian Cloud (**Runs on Atlassian** — zero external egress):

- 1-click page approvals (`Draft → In Review → Approved → Expired`) with auto-reset on edit
- 4-click **bulk read-confirmation campaigns** by Confluence label & group
- Scheduled 365-day policy review expiry + automated overdue reminders
- 1-click RFC-4180 CSV audit evidence exports
- **Free forever for up to 10 users** on the Atlassian Marketplace: https://marketplace.atlassian.com/apps/1885693492

## License

MIT
