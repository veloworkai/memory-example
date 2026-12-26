# Notes

* [Code review requirements](/policies/code-review-requirements.md) - Every PR to main needs one approval from a human on the code-review-roster for the area it touches.
* [Customer data access](/policies/customer-data-access.md) - Production customer data is read only for a named support ticket or incident, through the read replica, and the query is logged.
* [Deploy freeze](/policies/deploy-freeze.md) - No production deploys from 2026-11-26 to 2026-11-30 (Black Friday) or from 2026-12-23 to 2027-01-02.
* [Incident severity levels](/policies/incident-severity-levels.md) - SEV1: checkout, login or the API is down for many customers; page on-call immediately.
* [Database migration approval](/policies/migration-approval.md) - A migration must be reversible or idempotent, and must not drop a column in the same release that stops writing it. yossi-m approves every migration PR.
* [Secrets handling](/policies/secrets-handling.md) - Secrets live in the vault, never in code, tickets, Slack or this vault.
* [UI copy conventions](/policies/ui-copy-conventions.md) - Each settings row's (i) tooltip is capped at 16 words, about two lines a person reads without stopping, and the settings copy is kept short.
