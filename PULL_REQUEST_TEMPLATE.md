## What does this PR do?

<!-- Briefly explain the change and why it is needed. -->

## Related work

<!-- Link the relevant Jira ticket, GitHub issue, OpenSpec change, or other context. -->
<!-- Example: SC-78 -->

## How was this tested?

<!-- Describe how you verified the change. Include automated and/or manual testing where relevant. -->

## Data-flow and privacy impact

Policy: [DATA-PRIVACY.md](https://github.com/sajd-hq/sajd-docs/blob/main/DATA-PRIVACY.md) (access restricted to authorized contributors). Diagnostics must not collect or persist identifiers, prayer data, location, raw logs, credentials or free-text personal data. No automatic telemetry in Prototype 1. Public organization guidance: never disclose private user data, credentials or internal artifacts. Authorized contributors can access the canonical private policy.

- [ ] This PR does **not** change data collection, telemetry, diagnostics, schemas, transport, storage, retention, logging or crash tooling.
- [ ] This PR **does** change one of those. Complete the rest of this section.

If it does:

- **Data flow** (what data, from where, to where, why it is necessary):
- **Fields added or changed** (typed and bounded, in the allowlist schema):
- **Transport, storage and retention** (including backups and deletion):
- **Logging** (request bodies, rejected payloads, IP and access logs):
- **Evidence** (links to tests using synthetic data only, and to the privacy assessment and product-owner approval if this is an exception):

## Checklist

- [ ] The change is limited to the intended scope.
- [ ] Tests have been added or updated where appropriate.
- [ ] Existing tests and checks pass.
- [ ] Documentation has been updated where the change affects documented behaviour.
- [ ] No secrets, credentials, temporary debug code, or generated junk files have been committed.
- [ ] No real tester data, device identifiers or tokens in code, fixtures, screenshots, logs, CI artifacts or this description.
- [ ] Reviewed indirect identifiers and field combinations, including timestamps.
- [ ] Reporting is structured-only by default. Free text requires written product-owner approval. Link the approval. Filtering and preview alone are not enough.
- [ ] Reviewed IP and access logs, crash tools and SDKs, and backups.
- [ ] No upload before explicit user approval of a previewed payload, and rejected payloads are neither stored nor logged.
- [ ] Privacy-critical paths (see CODEOWNERS) have product-owner approval.

## Additional context

<!-- Screenshots, hardware notes, known limitations, follow-up work, or anything useful to the reviewer. Delete if not applicable. -->
