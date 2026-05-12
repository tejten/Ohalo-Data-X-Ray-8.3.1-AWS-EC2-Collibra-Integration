# Ohalo Data X-Ray 8.3.1 AWS EC2 + Collibra Integration

This repository contains a deployment and operations runbook for installing **Ohalo Data X-Ray 8.3.1** on a single AWS EC2 host and integrating it with **Collibra Data Catalog**, including support for Collibra instances that use self-signed TLS certificates.

The main runbook is:

- [OHALO_DXR_831_AWS_EC2_COLLIBRA_RUNBOOK.md](OHALO_DXR_831_AWS_EC2_COLLIBRA_RUNBOOK.md)

Do not commit real passwords, tokens, private keys, certificates containing private material, customer files, scan exports, or production inventory files to this repository.

## What Ohalo Data X-Ray Does

Ohalo Data X-Ray is a platform for discovering, classifying, governing, and acting on unstructured data. It is designed for file-heavy estates where important information lives outside traditional databases: shared drives, object stores, collaboration platforms, document repositories, and other cloud, hybrid, or on-premises storage systems.

At a high level, Data X-Ray helps teams answer:

- Where is our unstructured data?
- What files do we have?
- Which files contain sensitive, personal, regulated, or high-value information?
- Who owns or can access that data?
- Which data can be safely used for analytics, AI, migration, retention, deletion, or redaction?
- Which findings should be pushed into downstream governance, catalog, security, or workflow systems?

Data X-Ray scans file content and metadata, classifies documents by sensitivity and business relevance, and produces enriched metadata that can be used for privacy, security, records management, data governance, and AI readiness.

Common use cases include:

- Sensitive data discovery and classification.
- Privacy and regulatory data mapping.
- Data minimization and retention analysis.
- AI training-data readiness and risk review.
- Unstructured data catalog enrichment.
- Access, ownership, and exposure assessment.
- Redaction or remediation workflows.

## Why This Matters

Many governance programs start with structured data because databases, warehouses, and BI systems have clearer schemas and ownership models. The harder problem is unstructured data: PDFs, spreadsheets, contracts, images, documents, exports, reports, and archives spread across many locations.

That unstructured data often contains the most sensitive and useful business information, but it is also harder to catalog, classify, govern, and safely reuse. Data X-Ray helps close that gap by turning file collections into searchable, classified, governed metadata that can feed enterprise governance systems.

## The Data X-Ray And Collibra Story

Collibra is often the system of record for enterprise data governance: cataloging assets, defining business terms, managing ownership, documenting lineage, supporting stewardship workflows, and enabling data intelligence across teams.

Data X-Ray complements Collibra by focusing on the unstructured data estate. The integration story is:

1. Data X-Ray connects to unstructured data sources.
2. It scans files and directories at scale.
3. It extracts technical metadata, content signals, sensitivity findings, ownership context, and classification results.
4. It maps those findings into governance-friendly assets.
5. It syncs the resulting metadata into Collibra Data Catalog.
6. Collibra users can then govern unstructured data alongside structured data.

This creates a practical bridge between file discovery and enterprise governance. Instead of manually cataloging folders and documents, Data X-Ray can populate Collibra with discovered assets, classifications, descriptions, hierarchies, and business context.

With Collibra, those assets can then participate in:

- Stewardship and ownership workflows.
- Business glossary alignment.
- Data catalog search and discovery.
- Privacy and compliance programs.
- AI governance and model-readiness review.
- Risk remediation and follow-up actions.

The outcome is a stronger governance model: Collibra remains the governance hub, while Data X-Ray supplies visibility into unstructured data that would otherwise be difficult to catalog accurately.

## Reference Architecture In This Repository

This runbook assumes:

- One AWS EC2 instance hosts the Data X-Ray stack.
- Data X-Ray containers run rootless under the Linux user `ohalo` using Podman.
- Ansible runs locally on the EC2 host with `-c local`.
- The Data X-Ray UI is accessed over HTTPS.
- Collibra is reachable from the Data X-Ray host over HTTPS.
- Collibra may use a self-signed certificate that must be trusted by the Data X-Ray containers.

Example Collibra endpoint shape:

```text
https://<collibra-hostname>:4444
```

The runbook includes the steps to extract the Collibra certificate, place it in the Data X-Ray custom CA directory, restart the relevant containers, and troubleshoot Java PKIX trust failures.

## What Is In The Runbook

The runbook covers:

- EC2 host preparation.
- Ohalo Ansible artifact download.
- Single-server `inventory.json` setup.
- Required secrets and password policy notes.
- Running the Data X-Ray install.
- Validating rootless Podman containers.
- Accessing the Data X-Ray UI.
- Enabling the Collibra action in Data X-Ray.
- Trusting a self-signed Collibra TLS certificate.
- Troubleshooting Collibra sync errors.
- Validating Collibra credentials.
- Maintenance commands.
- Uninstall steps.

## Key Operational Notes

- The default Data X-Ray username is `admin`.
- The default admin password is not `admin`; it is the value configured as `xray_api_admin_user_password` in `inventory.json`.
- Data X-Ray containers are owned by the `ohalo` Linux user.
- Use `sudo -iu ohalo podman ...` when inspecting containers.
- If Collibra uses a self-signed certificate, the certificate SAN must match the exact hostname entered in the Data X-Ray Collibra URL.
- A Java error containing `PKIX path building failed` usually means the Collibra certificate is not trusted by the Data X-Ray Collibra syncer container.

## Public References

- [Ohalo Data X-Ray](https://www.ohalo.co/)
- [Ohalo Data X-Ray Discovery](https://www.ohalo.co/discovery)
- [Ohalo and Collibra partner page](https://www.ohalo.co/partner-collibra)
- [Collibra blog: AI Governance and de-risking unstructured data at Ohalo](https://www.collibra.com/us/en/blog/collibra-ai-governance-and-de-risking-unstructured-data-at-ohalo)

## Security Reminder

This repository should contain documentation only. Keep all deploy-time secrets in a private secrets manager or a local, untracked inventory file.

Rotate any credentials that were pasted into terminals, tickets, chat logs, screenshots, or shared documentation during setup.
