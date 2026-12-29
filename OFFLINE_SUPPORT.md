# Online and offline support — v1.0.13

The extension runs the same local analytics engine in both modes. Offline does not require a Salesforce login, API access, an internet connection, a developer backend or an AI model. **Offline can analyze only what you have already loaded.** An empty or missing extract is not evidence of zero usage.

| Capability | Online mode | Offline CSV/TSV mode |
|---|---|---|
| Usage estimates, six-way metering split, rate register, cost, daily/weekly/monthly burn and audit | Fetch permitted data | Same calculations with corresponding CSV/TSV; set the correct environment, reporting timezone and contract rate |
| Session explorer, user/agent attribution, prompt and response extraction, background calls, topic flow, STDM trace charts | Fetch permitted headers/steps/payloads; lazy-load details | Analyze only supplied session, user, message, step, gateway and generation extracts; no missing-payload hydration |
| Interactive Session Architecture (component map, timed playback, step list, waterfall, prompt architecture and variables sub-tabs) | Loaded trace plus authorized refresh | Same local view using loaded data; no refresh or missing-payload retrieval; no timestamped events when unavailable |
| Action Cost Estimator (manual planning assumptions) and session action billing evidence | Fully local; uses manually entered assumptions and loaded session evidence; no added queries | Available without a network or imported data; optional evidence requires the relevant imported ledger/trace |
| Coworker query, result, interaction, feedback and execution scorecard | Optional telemetry layer | SQL Pack 3–5 plus relevant Usage and STDM extracts |
| Skill review, repeated-query opportunities and direct-usage cost scenario | With sufficient telemetry | Same local analysis; repeated exact normalized text, not AI topic clustering; no seat assignment claims |
| Delegation evidence | Explicit references or conservative inferred matches among loaded sessions | Same with sufficient loaded sessions and payloads; cannot fetch child sessions |
| Wallet consumption and Data Services Credit analytics | Production with accessible Wallet source(s) | Import approved TEUE and/or valid grouped processed THEC; Data Services detail requires appropriate TEUE |
| Processed hourly (THEC) Flex Credit reconciliation | Permitted grouped query | SQL Pack 6 grouped extract only; raw hourly records are not accepted |
| Builder Trace Analyzer | Local pasted/uploaded plan JSON | Fully local, identical |
| Local exports (CSV/JSON/TXT where offered) | Loaded records; optional explicitly approved hydration | Loaded records only; no retrieval |
| Live account entitlement, live Wallet balances, entitlement/permission precheck | Requires authorized connected org and source access | **Not supported** |
| Current Coworker access and unmetered permission checks, current assignment-based adoption/review candidates | Authorized current Core SOQL snapshot | **Not supported**; observed telemetry adoption is available, not seat/assignment adoption |
| Data Space discovery, org discovery, API queries, refresh, pull from open sandbox tabs | Authorized connected mode | **Not supported** |
| Automatic historical license/trial detection, definitive leakage flags, Einstein Requests pricing, exact child-cost attribution without reference evidence | **Not supported** | **Not supported** |

The redesigned Architecture view is a loaded snapshot. Untimed events are excluded from playback; exact request-linked rows do not necessarily cover every ledger row. Excluded gateway amounts remain separate from both playback subtotals; not every ledger row has a unique timed request link. Use the canonical ledger for session estimates. See [v1.0.8 validation](VALIDATION_1.0.8.md).

## Quick start

1. Open the extension menu → **Offline CSV Mode** and accept the workspace terms.
2. If extracts are not already available, open **SQL Pack** (12 SOQL + 6 SQL queries). Run applicable queries separately from the extension using an authorized export tool in the correct org and Data Space. Those *external* queries may incur charges.
3. Use one consistent org/workspace and date range for telemetry. Keep the approved cross-org Wallet reporting scope explicit and use the same UTC half-open date bounds for TEUE and grouped THEC. Edit the SQL 6 placeholders before executing. Do not cap or truncate the grouped THEC results.
4. Select all related CSV/TSV extracts together from **Upload CSV / TSV**. A successful batch replaces the prior dataset; prior names, assignments and manually entered sandbox usage do not carry over. Unsupported or empty extracts are reported. If no recognized rows load or processing fails, the prior data is retained.
5. Set Rates & Multipliers (contract USD/FC, environment and reporting timezone). Use the same time zone as official reporting before comparing daily buckets.
6. Check Diagnostics → Session Trace Linkage Coverage and per-file recognition counts; inspect coverage warnings and missing layers. Open a loaded session → Session Architecture → Step Inspector & Event List or Token & Credit Waterfall to investigate. Export only authorized results.

The extension cannot establish that a CSV covers the complete reporting period, Data Space, or entitlement scope. A recognized file or valid row does not certify validity of all fields. THEC and TEUE are independent sources; do not add them. Processed hourly groups are preferred only when they pass validation/observed coverage checks. Do not upload overlapping extracts with inconsistent identifiers or date ranges.

**When an online session expires:** already-loaded records can still be analyzed and exported locally; fetching and live checks require reconnecting. Use a separate offline workspace for new imports. The extension keeps analytical data in browser-tab memory; closing/reloading the tab clears it. Save authorized exports if needed.

See [Calculation Guide](CALCULATION_GUIDE.md), [Coworker Guide](COWORKER_GUIDE.md), [Privacy](PRIVACY.md) and [Terms](TERMS.md).

## Coworker Intelligence (v1.0.9)

Import matching STDM session headers, interactions, participants and step records, including structured InputValueText and OutputValueText, plus existing usage/user information when available. The redesigned Skills, CRM actions and Agent delegation dashboards, date-range trends and CSV reports work offline. **Refresh local** rebuilds the insights from loaded memory without an API query. **Get all skill insights**, **Get all action insights**, **Fetch missing payloads** and the optional AiSkill/permission catalogue lookup require a valid connected live session; they do not operate offline. The catalogue is not required for skill usage reporting. In online mode, targeted scans reuse complete lazy-loaded sessions and completed scans within the current workspace; they do not guarantee full coverage or zero query charges. The refreshed Studio navigation, density, themes, tool badges and Timeline/Architecture jumps work on available loaded data. Current access assignment evidence is available only when loaded by the existing authorized online lookup. Missing or unsupported payloads and incomplete coverage remain unknown. No file attachments are retrieved and no CRM actions are executed. See [Coworker guide](COWORKER_GUIDE.md).

## v1.0.12 offline & performance notes

- **Deferred rendering & complete exports:** Hidden dashboards render on demand when opened to keep 30-day datasets responsive. Executive PDF printing and JSON/CSV/Custom exports automatically flush any required deferred views first so exports are never incomplete.
- **Background Calls lazy pagination:** Large Background / Sessionless Calls tables render in 100-row chunks on screen while CSV/JSON/TXT exports include all matching rows.
- **Record ID provenance in offline mode:** Because offline extracts may originate from a different org than any browser tab, Coworker CRM Record IDs render as plain monospace codes in offline mode rather than clickable links. Loaded offline sessions show a `✓ Loaded (Offline)` indicator.
