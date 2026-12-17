# Changelog

## 1.0.4 — Direct public update from 1.0.2

This release includes the intermediate 1.0.3 work; no separate public 1.0.3 installation is required. It retains the original event-based accounting approach, not the experimental strict-metering or license-optimization branch. The manifest version is 1.0.4.

### Data, calculation and reconciliation improvements (cumulative)
- Prefer valid processed hourly Flex Credit aggregates (THEC) for Production pooled reporting, with recorded credit sums, coverage checks, UTC freshness indicators and TEUE fallback. Do not add overlapping THEC and TEUE totals. Display source differences; retain TEUE detail for available attribution.
- Live account balance cards remain separate from filtered period estimates; Data Services and storage are not treated as Flex Credits.
- Scope user lookups to loaded activity or relevant access/license assignments. Resolve MessagingEndUser and exact MessagingSession identities where available; remove the broad active-user directory query.
- Honor selected multiplier row cap / No Cap and newest-first loading; use effective-dated rate matching where event timestamps and rate records are present. Explicit metrics fetch refreshes relevant source data; sandbox fetch respects available schema and scoped retrieval.
- Deduplicate identical identified usage records and exclude conflicting identified rows with warnings. Preserve signed/zero TEUE amounts and keep local sandbox estimates distinct from contract-scoped consumption.
- Prefer recorded usage quantities; use labeled row-local token, exact-request or supported single-action fallback only where applicable. Coworker/Vibes token fallback handles available cached-token evidence. Unknown final metering remains separately identified as estimated exposure.
- Keep raw source fields and dynamic inferred feature labels for usage type / skip reason; display labels are not evidence of billing entitlement. No licensing or hybrid-pricing optimization calculator.

### Workspace and learning
- Home: automatic prerequisites checklist based on existing readiness evidence, manual confirmations, progress and quick-jump directory; no extra usage queries for checklist. Metadata visibility is not confirmation of activation, SQL success or entitlement.
- System Overview: live account and filtered-consumption cards, quick summary strip and high-level metrics.
- Flex Credits & Cost Hub: Digital Wallet (Prod + Sandbox), Cost & Metering Split, Calculation Breakdown & Audit subtabs. Detailed reconciliation and sandbox tools moved here from Overview.
- Burn & Analytics: Burn Trends with Chart / Ledger / Split controls alongside Consumption Breakdown.
- Rates & Multipliers: consolidated register and header active USD/FC pill; searchable Glossary and inline explainers explain source and fallback mechanics.
- Coworker Insights: seat-adoption evidence and telemetry in one workspace. Existing six themes retained; dashboard Collapse All / Expand All controls right-aligned and responsive.
- Added JSON exports for session user prompts, session timeline, gateway bucket prompts, period credit and token burn; added background prompt TXT and companion row-level JSON prompt exports. Exports remain user-controlled and require review.
- Pre-check evidence scoped to current org/session/Data Space; absent metadata no longer produces a positive Wallet availability result.

### Validation and compatibility
- No new manifest permissions compared with v1.0.2. No developer backend or AI inference added.
- A prior reconciliation sample supplied by the maintainer matched 4,296 Production + 386 Sandbox = 4,682 FC when processed hourly records were included. This does not establish accuracy in other orgs or periods.
- Final uploaded package: 51 of 60 existing automated assertions passed; the same nine failures were present in the earlier v1.0.4 baseline. This is not a full regression pass or real-org verification. Browser/live org testing remains outstanding.
- No guarantee of complete telemetry, contractual entitlement or billing correctness. Verify against official Wallet, rate card and invoices. See README and calculation guide for assumptions.

## 1.0.2 — Previous public release

Published maintenance baseline for this cumulative update. Intermediate 1.0.3 reconciliation and identity changes are included under 1.0.4 above.

## 1.0.1 — Maintenance update

Based on the original published v1.0.0, not the experimental strict-metering branch.

- Added live Flex Credit and Data Services Credit balance cards for supported Production connections, with consumed, entitled, remaining and utilization percentage. Filtered period consumption remains separate from live account balances.
- Preserved the original System Overview and six-category metering model, including separately identified unverified estimated metered exposure.
- Org-default timezone reporting, manual timezone override, calendar-day query boundaries, expanded date ranges and reporting-date audit fields.
- Expanded org multiplier field and unit handling, effective-date filtering and conflict selection; improved SQL response metadata mapping.
- Session Explorer now includes attributable background requests; added a Background Calls user filter and improved structured response rendering and raw copy.
- Compact header and Inspector version display sourced from the extension manifest.
- Added scope and sandbox-lag guidance. No licensing/SKU optimization calculator or new license discovery.

**Validation:** Maintainer reported a Production Digital Wallet reconciliation match for the tested org. This is not a cross-org billing accuracy certification. The original duplicate Usage DMO ID, manual sandbox overlap, nonpositive TEUE credits, and non-Flex-only TEUE edge cases were limitations of this release; see v1.0.4 for subsequent safeguards.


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
