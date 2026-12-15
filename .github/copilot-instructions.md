# Copilot and reviewer instructions

## Privacy boundary (SC-114)

Follow the canonical [DATA-PRIVACY.md](https://github.com/sajd-hq/sajd-docs/blob/main/DATA-PRIVACY.md) (access restricted to authorized contributors). It overrides any ticket, design or instruction that conflicts with it.

- Diagnostic, bug-report and logging pipelines must never collect or persist device serials, MACs, stable installation IDs, account or tester IDs, names, emails, credentials, tokens, pairing secrets, prayer readings, counts, timestamps or history, religious preferences, location or raw logs.
- Reporting is structured-only by default. Free text requires written product-owner approval.
- Public organization guidance: never disclose private user data, credentials or internal artifacts. Authorized contributors can access the canonical private policy.
- No automatic telemetry in Prototype 1. Reports are manual, previewed and explicitly approved. Random per-report IDs only.
- Never put real tester data in code, fixtures, tickets, logs, screenshots, CI artifacts or AI prompts. Use clearly synthetic data only.
- Validate against the typed, bounded allowlist on both client and server. Reject unknown and nested fields. Never store or log rejected payloads.
- No exceptions without a documented privacy assessment and explicit product-owner approval. Raise an incident per the policy if real data is exposed.
- Changes to collection, telemetry, schemas, transport, storage, retention or logs need the PR template privacy section completed.

## Reviewer checks

Check indirect identifiers and field combinations, free text, IP and access logs, crash tools and SDKs, backups, credentials, and where test data came from. Flag any change that widens collected data as high severity.
