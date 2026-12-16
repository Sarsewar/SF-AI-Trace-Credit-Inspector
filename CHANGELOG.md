# Changelog

## 1.0.1 — Maintenance update

Based on the original published v1.0.0, not the experimental strict-metering branch.

- Added live Flex Credit and Data Services Credit balance cards for supported Production connections, with consumed, entitled, remaining and utilization percentage. Filtered period consumption remains separate from live account balances.
- Preserved the original System Overview and six-category metering model, including separately identified unverified estimated metered exposure.
- Org-default timezone reporting, manual timezone override, calendar-day query boundaries, expanded date ranges and reporting-date audit fields.
- Expanded org multiplier field and unit handling, effective-date filtering and conflict selection; improved SQL response metadata mapping.
- Session Explorer now includes attributable background requests; added a Background Calls user filter and improved structured response rendering and raw copy.
- Compact header and Inspector version display sourced from the extension manifest.
- Added scope and sandbox-lag guidance. No licensing/SKU optimization calculator or new license discovery.

**Validation:** Maintainer reported a Production Digital Wallet reconciliation match for the tested org. This is not a cross-org billing accuracy certification. The original duplicate Usage DMO ID, manual sandbox overlap, nonpositive TEUE credits, and non-Flex-only TEUE edge cases remain documented in the README.


## 1.0.0 — Initial release candidate

- Independent product title, original icon set and six themes.
- Read-only Salesforce-compatible live query workspace and offline CSV/TSV analysis for authorized developers and administrators.
- Coworker pilot analytics, user-role prompt inspection and exports, estimated metered/unmetered credits, Daily Burn, calculation logs, consumption, feedback, guardrails and sessionless requests.
- Three interactive architecture diagrams; routed relationships, selection, pan/zoom, and native full-screen mode with in-tab fallback.
- Dedicated Rates & Multipliers register, local contract rate, price per 100,000 FC, and source-labelled estimates. One-time rate confirmation before the first dashboard, session-page or connected-sandbox fetch in a workspace; later fetches reuse the active rate. Cancel prevents the first fetch.
- Explicit authorization before cookie discovery and workspace acknowledgement; existing broker, isolation, pagination, cap warnings, retry and export fixes.
- Correct handling of missing session endings, absent error sentinels and measured action durations in the existing trace views.
- Optional semantic/moment/RAG research-derived intelligence module is deferred; it is not present in this distribution.
- Public documentation and support portal migrated to `Sarsewar/SF-AI-Trace-Credit-Inspector`; MIT grant retained. Real-org and independent legal/security validation remain outstanding.

- Added official Employee Agent ID and planner metadata guidance to the existing ERD; clarified local, rule-based log analysis (no model invocation).

### Final prepublication refinements
- Structured six-category metering ledger, explicit final metering flag, conservative observed-code mappings, coverage parity in audit exports.
- Per-request live hydration, retryable incomplete queries and separate payload availability.
- Readable nested JSON response view, expandable raw JSON and exact raw-response copy.
- Asynchronous drawer discovery, modal shortcut protection and Rates & Multipliers contextual controls.
