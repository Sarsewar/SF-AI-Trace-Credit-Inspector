# Release validation — AI Trace & Credit Inspector v1.0.7

**Date:** 21 December 2026.  
**Base:** AI_Trace_Credit_Inspector_v1.0.6_Rebased.zip.  
**Status:** Local regression and packaging checks passed; live org and installed Chrome visual smoke test outstanding.

## Automated checks

- 89 tests passed / 0 failed / 0 skipped (Node.js v24.24.0).
- 76 migrated regression tests + 13 additional targeted tests (12 quality tests and one Core/Tooling pagination test).
- All 13 JavaScript files parsed successfully using `node --check`.
- HTML: unique IDs, local script/style/image references present, no inline scripts/event handlers; dependency and ZIP integrity checks passed.
- Manifest V3; the only manifest change from v1.0.6 is version 1.0.7. Existing cookie/tab permissions, host rules and CSP retained.
- No new network services, code dependencies, or data collection.
- Tests use mock Salesforce REST/Data Cloud responses and synthetic CSV/TSV fixtures, not customer data.

### Financial regression results

| Synthetic fixture | v1.0.6 metered estimate | v1.0.7 metered estimate | Seat-unmetered equivalent, both |
|---|---:|---:|---:|
| Store demonstration | 2,548 FC | 2,548 FC | 586 FC |
| Earlier demonstration | 2,474 FC | 2,474 FC | 586 FC |

A separate baseline comparison tested both environment settings and found that metered, unmetered and seat amounts, USD costs, the six metering categories, daily/weekly/monthly buckets are identical for both established fixtures. The fixtures include explicit rate records, so changing the environment does not itself change their totals. A separate fallback-rate test confirms recognized 40 FC metered / 30 FC seat-equivalent in production become 32 / 24 in sandbox, with the same configured legacy multiplier behavior. Rates are assumptions, not current quotes.

Other tests cover reported Wallet amounts including zero and negative adjustments, accounting categories, authoritative quantity vs token-block fallback, historical and custom rates, missing final metering flags, duplicate IDs, attribution and reconciliation, THEC eligibility, manual sandbox separation, mixed Wallet units, data-cloud pagination, row caps and secure offline launches. The new tests also exercise the actual file-upload event handler using mocked browser primitives (streaming TSV/CSV, recognition counts, replacement, acknowledgement and rollback), explicit/inferred trace distinction, Coworker deduplication, current assignment caveats and financial-ledger immutability.

### Legacy suite migration and intentional changes

The unmodified historic suite had nine failures against the v1.0.6 baseline, including expectations targeting retired UI/internal methods and older category rules. The QA companion contains the migrated tests; expectations were updated to validate the current labelled accounting semantics and actual code paths. The suite is not a claim that the original tests passed unchanged.

Deliberate fixes that can change previously misleading counts:
- Unsupported generic unknown usage types are unpriced instead of defaulting to Standard Prompt. Recognized tiers retain their normal rates.
- Unresolved equally ranked historical multiplier conflicts are unpriced instead of choosing by import order.
- Explicitly non-Flex Wallet units no longer enter Flex totals; duplicates with explicit identities are deduplicated and conflicts excluded. Data Services Credits and Einstein Requests are separate units. Historical TEUE without a card may still yield a labelled legacy estimate using recognized AI types; incomplete source data cannot establish official consumption.
- Linkage coverage is weighted over explicit session references, not an average of percentages including absent layers.

These changes are safeguards against false charges or attribution. An unpriced event is not proof that it was free.

## Manual acceptance checklist (must be done in authorized test orgs)

The local environment did not have a usable Chromium installation or authorized Salesforce session. No claims are made about installed browser rendering or live Salesforce APIs, organization-specific schema, contract entitlement, billing correctness, or security certification.

1. Extract package, enable Chrome Developer mode, Load unpacked at the directory containing manifest.json. Verify version, popup, original light/dark themes, collapsed navigation, all tabs, modals, graph edges, fullscreen, keyboard controls.
2. Disconnect network or use a clean offline tab: accept terms, import synthetic fixtures from QA archive (one batch at a time), verify Diagnostics linkage coverage and file statuses, review tables, switch timezone/rate, export permitted results; reset and import another dataset. Confirm no Salesforce API calls in DevTools.
3. In an authorized Production org, start with a narrow date range, choose Data Space and contract rate, fetch selected layers, inspect Query Log and coverage, verify Current Wallet balances separately from the loaded reporting period; compare same-scope THEC/TEUE and official Wallet. Expand a session, open response inspector, verify exports, background and Coworker views.
4. In an authorized Sandbox/SDO/trial with telemetry, verify environment and rate assumptions; no entitlement claim when Digital Wallet is unavailable. Confirm lazy hydration and optional sandbox retrieval only in connected mode.
5. Verify current Coworker assignments with administrators. Check explicit vs inferred hand-offs, same-org exact request/session references, and that child estimates never alter parent totals. Confirm repeated-query preview stays hidden unless enabled.
6. Simulate session expiry, declined terms, inaccessible source, caps, partial responses, empty/bad files and offline reset. Check no stale data and honest coverage warnings. Test Store upload separately if desired.

**Known limits:** Browser/API schemas can change, telemetry/Wallet can be partial or delayed, loaded trace links are not end-to-end completeness, and scenario figures are not confirmed contractual charges. Offline live checks, current licensing review, live balances, sandbox pulls, and lazy retrieval are unsupported. Read [OFFLINE_SUPPORT.md](OFFLINE_SUPPORT.md), [CALCULATION_GUIDE.md](CALCULATION_GUIDE.md), [COWORKER_GUIDE.md](COWORKER_GUIDE.md), [PRIVACY.md](PRIVACY.md), and [TERMS.md](TERMS.md). This package is not an independently audited production guarantee or a published Store update.
