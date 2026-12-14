# Privacy Policy

**Effective Date:** December 14, 2026

This Privacy Policy explains how our restaurant invoice validation and QuickBooks Online integration service ("Service") collects, uses, and protects information when connected to a QuickBooks Online company.

## 1. Information Accessed and Processed
When you authorize the Service via QuickBooks Online OAuth 2.0, the Service may access and process:
- **QuickBooks Online Accounting Data:** Vendor records, Chart of Accounts details, and `Bill` or `VendorCredit` transactions created or referenced by the Service.
- **Invoice & Line-Item Data:** Vendor names, invoice numbers, dates, subtotals, tax, freight, totals, and line-item SKUs, descriptions, quantities, and unit prices extracted from invoices.
- **Connection & Audit Metadata:** QuickBooks company ID (`realmId`), OAuth tokens, invoice deduplication hashes, SKU-to-GL mappings, and posting logs.

## 2. How We Use Information
We use this information solely to:
- Validate invoice data, flag exceptions (such as unmapped SKUs, handwritten marks, or potential duplicates), and map items to expense or liability accounts.
- Create or update authorized `Bill` and `VendorCredit` records in your QuickBooks Online company.
- Maintain audit trails, troubleshoot errors, and support your account.

We do **not** sell, rent, or trade your QuickBooks Online or invoice data to third parties or data brokers.

## 3. Data Storage and Security
- QuickBooks Online authentication uses OAuth 2.0 tokens; we do not ask for or store your Intuit account password.
- Client credentials, SKU maps, and batch logs are stored with restricted file permissions in isolated per-client directories.

## 4. Data Retention and Revocation
- You may disconnect the Service at any time from your QuickBooks Online app settings or by removing your client configuration and token files.
- Disconnecting revokes API access for future syncs; previously posted QuickBooks transactions remain in your QuickBooks Online company unless you remove them there.

## 5. Contact
For privacy questions or data deletion requests, contact: [Your Name / Business Name] at [Your Contact Email].
