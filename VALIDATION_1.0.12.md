# v1.0.12 — Release candidate validation (`RC2`)

**Date:** December 29, 2026.  
**Scope:** Standalone Chrome Manifest V3 extension package (`AI_Trace_Credit_Inspector_v1.0.12_RC2.zip`, 37 runtime files, `manifest.json` at root). Documentation `.md` files are maintained in this GitHub repository and distributed separately from the lean Web Store runtime ZIP.

## Changes verified in v1.0.12 RC2

- **Performance & lazy rendering:** Deferred hidden-dashboard rendering (`dirtyViews`) with explicit `flushDirtyViews()` before Executive PDF printing (`globalDash`, `billingDash`), `exportAllDataJSON()`, `exportCoworkerInsightsCSV()`, `exportCoworkerFeedbackCSV()`, and `runCustomExport()`. Precomputed session timestamps, debounced Explorer search (`150ms`), 100-row lazy pagination on `#tblOrphanRequests` (full exports preserved), and removal of `main.workspace` `subtree: true` `MutationObserver`.
- **Coworker Intelligence cache & provenance fixes:** Replaced count-only cache keying with global `_afDataRevision` (`bumpDataRevision()`) + local `_localRevision` + hydrated-session and step-payload length digest, plus explicit `coworkerIntelligence.invalidateCache()`. Added `canLinkToConnectedOrg(sessionId)` provenance check so clickable Salesforce Record ID links only activate for live-fetched connected-org sessions (never offline CSV imports or local Builder traces). Added default-on **Hide SOQL / read-only queries** filter, 3-character standard ID object inference, and plain-English helper notes.
- **Trace readability & session state accuracy:** Added balanced-brace `SourceTypeMessage` parser/drawer, Auto-Title LLM request tagging/exclusion, Turn STDM Actions ↔ LLM Request linkage with pretty JSON / JSON Tree viewer, and 3-state `getSessionLoadState(s)` (`full` `✓`, `partial` `◐`, `unloaded`) updated strictly after `s._hydrated = !gatewayStageFailed`.
- **Query control, estimates & security hardening:** Added Data Layer Presets and opt-in 30-minute billing reuse inside `#popDataLayers`, in-flight Data Cloud query dedup (`pendingDc`) with `structuredClone` isolation, consistent `~` prefixes on local estimates, expanded MV3 CSP (`img-src`, `frame-src 'none'`, `font-src`), single-read SQL comment/separator rejection (`isSingleRead`), path-encoding/duplicate-param validation, `referrerPolicy: 'no-referrer'`, synchronized mandatory update persistence (`updatePersistPromise`), and `UPDATE_REQUIRED` handling in `sfFetch()`.
- **UI & theme integrity:** Preserved the v1.0.11 2-row compact header, fixed the 6-theme CSS cascade (`Daylight`, `Arctic`, `Sandstone`, `Cobalt`, `Obsidian`, `Evergreen`), removed `#v109ViewCrumb` to keep `#liveOrgPill` visible, restored creator attribution, added the Home Accuracy Warning card, and fixed `#brLoad` (`Choose data layers`) event propagation.

## Static & automated regression summary

- **Archive & manifest:** 37 files (18 JS, 12 CSS, 2 HTML, 3 PNG icons at 16/48/128 px, `manifest.json`, `LICENSE.txt`); ZIP CRC passed. Manifest V3, version `1.0.12`, permissions unchanged (`["cookies", "tabs"]`), 7 Salesforce `host_permissions`.
- **HTML & DOM integrity:** `inspector.html` has **625 unique IDs** and `popup.html` has **12 unique IDs**; 0 duplicate IDs, 0 inline JS event handlers, 0 inline `<script>` tags, 0 buttons missing `type="button"`, 0 missing static DOM IDs or local asset references, and 0 unreferenced JS/CSS files.
- **Security & CSS static scan:** Across all 18 JS files: 0 uses of `localStorage`, `sessionStorage`, `chrome.storage`, `indexedDB`, `eval(`, `new Function`, `document.write`, or inline HTML event handlers. Across all 12 CSS files: balanced braces and 0 remote `@import` or `https://` `url()` rules.
- **Baseline regressions passed (prior RC1 + targeted RC2 fixes):**
  - Canonical credit calculation regression: passed.
  - Offline CSV analysis (synthetic dataset: 562 skill invocations, 160 agent delegations, 124 CRM action candidates — 74 updates, 50 creates): passed.
  - Query cache & in-flight deduplication tests: passed.
  - RC2 targeted fixes applied for the two RC1 regressions (lazy-loaded Skill Intelligence stale cache & mandatory update persistence timing) plus deferred export flushing, partial-hydration indicator accuracy, and record-link org provenance.

## Remaining acceptance before Chrome Web Store publication

1. Re-run the automated regression suite against `AI_Trace_Credit_Inspector_v1.0.12_RC2.zip` to confirm both previously failing tests (lazy-loaded Skill Intelligence cache invalidation and mandatory update persistence timing) now pass.
2. Load the unpacked extension in Chrome (`chrome://extensions/` → Developer mode → **Load unpacked**) and verify MV3 service worker startup, popup discovery, closed Shadow-DOM launcher, all 6 themes, `Choose data layers` button, Learn Mode, and Guided Tour.
3. Run live-org acceptance in an authorized Salesforce sandbox/production org: 30-day fetch responsiveness, Coworker bulk scans vs. lazy session loading, `SourceTypeMessage` and Auto-Title rendering, SOQL toggle, live Record ID links vs. offline plain IDs, and Digital Wallet reconciliation.
4. Confirm Chrome Web Store Privacy Practices declarations and public HTTPS accessibility of `PRIVACY.md`.

No independent security certification, billing certification, or Chrome Web Store approval is claimed. See [Calculation Guide](CALCULATION_GUIDE.md), [Coworker Guide](COWORKER_GUIDE.md), [Offline Support](OFFLINE_SUPPORT.md), [Privacy](PRIVACY.md), and [historical v1.0.10 validation](VALIDATION_1.0.10.md).
