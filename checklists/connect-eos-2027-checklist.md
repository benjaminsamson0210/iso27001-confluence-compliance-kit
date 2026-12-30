# Atlassian Connect End-of-Support (Jan 31, 2027) Confluence Governance Checklist

Atlassian Connect reaches End-of-Support on **January 31, 2027**. Compliance and IT admins running Confluence Cloud should audit legacy Connect apps now to avoid broken workflows during 2027 audits.

## Audit Steps
1. **Inventory Installed Apps:** In Confluence Settings → Manage Apps, list every compliance, approval, and read-receipt add-on and check whether it carries the **Runs on Atlassian** badge.
2. **Check External Egress & Sub-Processors:** Legacy Connect apps host your metadata on vendor AWS/Azure servers, adding sub-processors to your GDPR/SOC 2 vendor register. Zero-egress Forge apps store everything in Atlassian Forge Storage / Forge SQL.
3. **Eliminate Two-App Tax:** Consolidate split Approval + Read-Confirmation stacks into a single Forge-native app to cut admin overhead and licensing spend by ~35%.
4. **Export Historical Evidence Before Cutover:** Export timestamped CSVs of prior-year approvals and read receipts and archive them in your audit evidence folder before uninstalling legacy Connect apps.

Detailed guide: https://cairndocs.vercel.app/connect-eos-forge-governance-guide.html
