# STV — Source-to-Transaction Verification

This repository stores the exported n8n workflow definition for the STV AI-assisted accounting verification system.

## What's included

- `n8n-workflows/stv-source-to-transaction-verification.json` — the exported workflow, prepared for repository sharing.

The workflow contains **44 nodes** and three webhook entry points. The agreement-intake path extracts terms from PDF documents; the transaction path compares submitted transactions with stored source agreements; the review path records an accountant's decision and sends outcome emails.

## Workflow capabilities

- Agreement PDF intake and text extraction.
- AI-assisted extraction of agreement reference, counterparty, date, currency, contract value, amount due, payment terms, and visible signature information.
- Transaction intake and duplicate-reference checks.
- Deterministic comparison of amount, currency, counterparty/company, and dates.
- Evidence-based findings and an AI-written explanation for the accountant.
- Accountant review and decision recording.
- Verification and review email reports.

## Webhook paths

| Purpose | HTTP method | Path |
|---|---|---|
| Agreement upload | POST | `stv-agreement-upload` |
| Transaction intake | POST | `stv-transaction` |
| Accountant review decision | POST | `stv-review-decision` |

The complete webhook URLs depend on the n8n instance hosting the workflow. Do not hard-code production webhook URLs in source code or documentation unless they are intended to be public.

## n8n data tables

The workflow references these n8n Data Tables:

### `stv_source_documents`

`source_id`, `agreement_reference`, `company_name`, `counterparty`, `document_category`, `original_filename`, `agreement_date`, `currency`, `expected_amount`, `payment_terms`, `signature_present`, `extraction_json`, `extracted_text`, `submission_notes`, `status`, `submitted_at`.

### `stv_transactions`

`transaction_id`, `transaction_reference`, `company_name`, `counterparty`, `description`, `agreement_reference`, `amount`, `tax_amount`, `total_amount`, `currency`, `transaction_date`, `payment_due_date`, `transaction_type`, `payment_method`, `account_category`, `submitted_by`, `status`, `matched_source_id`, `submitted_at`.

### `stv_verifications`

`alert_id`, `transaction_id`, `source_id`, `agreement_reference`, `counterparty`, `expected_amount`, `actual_amount`, `currency`, `difference`, `findings_json`, `alert_categories`, `severity`, `verification_status`, `review_status`, `reviewer`, `review_notes`, `verified_at`, `reviewed_at`.

The workflow export references the original n8n Data Table IDs, but it does **not** contain the table records themselves. When importing into another n8n instance, create these tables and reselect/map them in the Data Table nodes.

## Import and configure

1. In n8n, import the JSON file from `n8n-workflows/`.
2. Configure the Google Gemini credentials used by the extraction and explanation model nodes.
3. Configure the Gmail credential used by the four email nodes.
4. Replace `REPLACE_WITH_ACCOUNTANT_EMAIL` in each Gmail node with the intended review/report recipient.
5. Confirm that the three Data Tables exist and that every Data Table node points to the correct table.
6. Review webhook paths, allowed origins, request fields, and response payloads against the website/desktop client.
7. Test with non-production sample data before activation.
8. Activate the workflow only after confirming that the webhook paths do not conflict with another active workflow.

The repository copy is intentionally **inactive** and has credential references removed. Reconnect credentials before running it.

## Important implementation note

This is an **n8n workflow export (JSON)**, not a standalone JavaScript/TypeScript application. It includes JavaScript code in n8n Code nodes, but the workflow must run in n8n. Hosting this JSON in GitHub provides version control and a shareable source artifact; it does not deploy or execute the workflow by itself.

## Repository recommendation

Keep this repository **private** while it contains account-specific configuration or business logic. Before making it public, review all workflow nodes, webhook settings, email destinations, data-table references, test data, and any future credentials or sample documents.
