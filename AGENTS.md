# Repository Guidance

Organisation defaults for `sajd-hq`. This repository is public: never commit real tester data, identifiers or internal details. The root `PULL_REQUEST_TEMPLATE.md` is the organisation default and is not duplicated elsewhere.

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

## Manual privacy review (public repository)

No automated privacy check runs on this repository: GitHub does not let a public repository call the private reusable check, and the checker is not duplicated here. The product owner reviews every change manually. Do not copy private checks or runner configuration here.

Before approving, the reviewer confirms:

- [ ] No tester data, credentials or internal artifacts in the diff, the PR history, screenshots or the description.
- [ ] The canonical link and the statement "Reporting is structured-only by default. Free text requires written product-owner approval." are intact in `AGENTS.md`, `.github/copilot-instructions.md` and `PULL_REQUEST_TEMPLATE.md`.
- [ ] Product-owner (`@smh786`) approval is recorded on the PR.
