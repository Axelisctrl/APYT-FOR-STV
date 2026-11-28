# Security and sharing notes

- Never commit API keys, OAuth tokens, passwords, `.env` files, service-account files, or exported n8n credential backups.
- This repository version removes credential references and replaces the configured email recipient with `REPLACE_WITH_ACCOUNTANT_EMAIL`.
- The workflow is exported inactive to avoid accidentally activating a duplicate.
- Review all hard-coded email destinations and environment-specific IDs before public release.
- Do not commit real agreements, invoices, transactions, customer data, or execution logs.
- A private GitHub repository is recommended until a deliberate public-release review is complete.
