# ISO 27001:2022 Clause 7.5 Confluence Cloud Checklist

Use this checklist before your Stage 1 / Stage 2 or annual surveillance audit to verify that your Confluence ISMS space passes Clause 7.5 (Documented Information) with zero minor non-conformities.

## 1. Creation, Identification & Versioning (7.5.2)
- [ ] Every controlled policy lives in a dedicated `ISMS` or `Policies` space.
- [ ] Every controlled policy carries a consistent Confluence label (`iso-27001`, `soc2`, or `qms-sop`).
- [ ] Each policy header specifies: Policy Owner, Approver(s), Review Cadence (`365 days`), and Effective Date.

## 2. Formal Review & Approval Control (7.5.2 / 7.5.3)
- [ ] Named approver(s) formally sign off on a specific Confluence page version (`vN`), not just a casual comment.
- [ ] Editing an `Approved` page automatically invalidates or flags the approval as `Draft` / `Review Required` so unapproved edits never masquerade as approved policy.
- [ ] Annual (365-day) review expiry automatically transitions policies to `Review Due` before audit season.

## 3. Mandatory Staff Read Confirmations (7.3 Awareness)
- [ ] All in-scope staff (`confluence-users` or `all-employees` group) confirm reading the **current approved version** of mandatory policies (`Information Security Policy`, `Acceptable Use Policy`, `Incident Response Plan`).
- [ ] Overdue readers receive automated reminders without manual Excel chasing.
- [ ] Completion status is exportable as a timestamped, version-pinned CSV evidence pack for external auditors.

## 4. Vendor Risk & Data Residency
- [ ] Prefer **Runs on Atlassian** (zero-egress Forge) Confluence apps so policy content and audit logs never leave Atlassian Cloud to third-party sub-processors.

Full walkthrough: https://cairndocs.vercel.app/iso-27001-confluence-guide.html
