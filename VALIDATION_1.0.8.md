# v1.0.8 — Corrected release candidate validation

**Review date:** 23 December 2026  
**Baseline:** supplied complete archive `AI Trace Credit Inspector V1.0.8.zip`.  
**Scope:** updated-files-only patch applied over that archive; not a standalone installation package.

## Resolved release issues

1. **Session Architecture playback credits:** excluded/unverified gateway estimates are now separate from metered estimates and unmetered equivalents. The running subtotal includes only ledger rows uniquely linked to timed request events. Unlinked rows are disclosed, not assumed to be zero. Event detail, badges, sparklines and review filters use the same presentation rules. The canonical ledger is unchanged.
2. **Action Cost Estimator:** the existing bundled estimator script and CSS are now connected to the inspector's Contract Rate & Multiplier Register. The estimator works before loading any data and offline, and optionally reads billing evidence from the current loaded session. Its scenario calculations do not write to the canonical ledger or initiate queries. Evidence selections reset when the dataset is cleared or replaced.

## Current checks — passed

| Check | Result |
| --- | --- |
| JavaScript syntax | All 15 files passed `node --check`. |
| HTML and local assets | Inspector: 551 unique IDs; popup: 12 unique IDs. No duplicate IDs, missing local assets, inline scripts or inline event handlers detected. |
| Manifest and calculation engine | Manifest, including version 1.0.8, permissions and CSP, is byte-identical to the supplied archive. Core files `inspector.js`, `live-sync.js`, `sf-client.js`, `credit-overview.js`, `coworker-execution.js` and `background.js` are byte-identical. |
| Offline data and navigation | Chromium file-page test with synthetic CSV data and network blocked: all three Session Inspector views and all four Architecture sub-tabs loaded; playback, filters, event details and reset worked. |
| Canonical calculation regression | Original and corrected v1.0.8 produced identical serialized statistics, canonical session ledger entries, totals, calculation log and Wallet credits for the same fixture. |
| Exclusion regression | Fixture with an additional 123-FC unverified gateway entry: playback showed 20 metered estimated FC, 8 linked unmetered equivalent FC and 123 excluded FC separately, with two ledger rows lacking unique timed links disclosed. Mixed credit detail and review filtering passed. |
| Estimator | Empty input, production/sandbox scenarios, applicable 10K comparison, retry rounding, copying workspace rates, missing/loaded session evidence and dataset reset passed. No changes to ledger values. |
| Simulated connected mode | Existing connected-session refresh path and expiry behavior exercised with a mocked authorized connection and stubbed hydration; dataset reset and evidence refresh passed. |
| Runtime observations | No unexpected page exceptions or external HTTP(S) requests during the scoped fixture checks. |

Fixture summary before injected exclusion: 8.24-second trace, 12,540 gateway tokens, 20 metered estimated FC and 28 non-metered equivalent FC (8 seat-based, 20 platform-excluded). The playback-linked subtotal is intentionally narrower than the canonical session summary. All figures are synthetic, not customer or invoice figures.

## Remaining release acceptance

- Extract these replacements over the supplied complete v1.0.8 package, retaining all other files. Load the complete folder unpacked in Chrome and check the popup, launcher, CSP, both themes, keyboard/navigation, fullscreen, masking, raw-copy and exports.
- Repeat with large and incomplete offline datasets; verify dataset replacement and user-controlled exports.
- Test the installed extension against an authorized live Salesforce test org, including real authentication, queries, lazy loading, refresh, expiry, reconnection and Wallet reconciliation at matching scope/time zone.
- Confirm release screenshots, listing claims, contract assumptions and applicable action rates before publication.

The browser checks above used a local file page, not an installed MV3 extension. Simulated connected mode is not a live Salesforce API verification. Historical v1.0.7 and earlier candidate v1.0.8 test-suite counts have not been rerun for this combined patch. These focused checks establish the two reported fixes and fixture-level ledger parity, not exhaustive feature coverage, billing certification or legal clearance.

See [Calculation Guide](CALCULATION_GUIDE.md), [Offline Support](OFFLINE_SUPPORT.md), [Pricing Audit](PRICING_AUDIT_1.0.8.md), [Privacy](PRIVACY.md), [Terms](TERMS.md) and [historical v1.0.7 validation](VALIDATION_1.0.7.md).
