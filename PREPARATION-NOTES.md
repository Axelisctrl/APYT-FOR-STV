# Preparation changes to the repository copy

The original uploaded export was not modified. The repository copy in `n8n-workflows/` was prepared by:

1. Setting the exported workflow to inactive.
2. Removing credential reference objects from nodes (Google Gemini and Gmail credentials must be reconnected in the target n8n instance).
3. Replacing the hard-coded email recipient in Gmail nodes with `REPLACE_WITH_ACCOUNTANT_EMAIL`.
4. Removing the n8n instance ID from metadata and marking credential setup incomplete.

The node logic, workflow connections, Code node source, webhook paths, and Data Table references were retained.
