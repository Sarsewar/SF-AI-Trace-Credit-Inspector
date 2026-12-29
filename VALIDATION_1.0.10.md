# v1.0.10 — Historical maintenance release validation

> Historical record of v1.0.10. For the current v1.0.12 release candidate, see [current validation](VALIDATION_1.0.12.md).

**Date:** December 28, 2026.  
**Scope:** Complete standalone Chrome extension package based on the supplied V1.0.9 updated.zip. The v1.0.9 interface is retained. The unused ui-v110.js and ui-v110.css prototype assets are excluded.

## Changes verified

- Retains the validated Skill, CRM-action and delegation logic-only update; detects Coworker evidence in unopened loaded session headers, filters explicit action evidence, reuses complete scans and deduplicates observations by stable session/step identity. Missing telemetry or unidentified headers may undercount. The scan uses full associated session history of loaded headers and is not a CRM write audit.
- Corrected Session Explorer Learn Mode Step 3 to point to Session Architecture. Batched timeline observer work using requestAnimationFrame; debounced architecture resize rendering by 100 ms. Empty Coworker badge spans are hidden. Native controls follow the existing dark/forest and light canvas themes.
- Manifest version and visible release labels updated to 1.0.10. The permission list, host permissions, CSP and service-worker code are unchanged.
- Financial calculation, ingestion and the three v1.0.9 logic-only files are byte-identical to the validated baseline. No new backend, external AI inference, persistent storage or tracking was introduced.

## Validation completed

- Archive contains 52 files, including 17 JavaScript files and 11 CSS stylesheets, historical documentation and this maintenance record; manifest.json is at the root. All JavaScript passed Node syntax checking. Local script and stylesheet references resolve. Inspector HTML has 595 unique IDs and popup HTML has 12; no duplicate IDs or inline JS event handlers were found. ZIP CRC verified.
- Static checks and mocked service-worker API allowlist tests passed, including rejection of foreign origins, record writes, non-SELECT and stacked SQL, offline and mismatched workspace requests.
- Focused browser regressions passed: empty startup, Learn Mode checkpoints (including Session Explorer Step 3), all six theme canvas schemes, collapsed guides, exact reasoning/timeline navigation, schema-aware payload fetch and camelCase skill detection.
- Offline and mocked connected-mode evidence regressions passed: CRM/action envelope and nested outcome classification, delegation, stable-ID deduplication, completed lazy-cache reuse, partial scans and retries, local refresh without SQL, reset/expiry, and canonical financial parity.
- Offline synthetic CSV scenario passed with 936 session headers, 562 observed skill invocations, 124 CRM action candidates and 160 delegations; existing confirmed metered Flex Credit ledger total remained 26,724. Synthetic results are not a production billing reconciliation.

## Remaining acceptance checks

- Actual installation: an unpacked MV3 smoke test was attempted, but the available browser did not start an extension service worker before the test timeout. Installed Chrome testing remains pending. The offline browser and mocked connected tests above are not a substitute for installed-extension validation.
- Authenticated Salesforce org tests, real Data 360 credit impact, native billing reconciliation and Web Store review remain unverified. Test with organizational approval. Do not infer committed CRM changes solely from tool invocation or trace-reported success.
- The full ZIP is the upload artifact. No separate overlay is required. Prior validation Markdown files are historical records.
