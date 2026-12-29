# How AI Trace & Credit Inspector calculates and reconciles usage (v1.0.13)

This guide describes the **local implementation in v1.0.13**, which preserves the existing v1.0.7 billing formulas and classification rules; surrounding UI, telemetry ingestion and query integration have evolved. It is an educational explanation, not Salesforce billing documentation, a purchase recommendation, a license optimizer, or a guarantee of charges. Use only approved data and compare material results to the official Digital Wallet, current contract and invoices.

## 1. Start with the correct number

| Screen | Source | Scope |
|---|---|---|
| System Overview — live balances | Recognized consumption cards returned by the Production Wallet API | Account balance, not the selected date or user |
| Flex Credits & Cost Hub → Digital Wallet (Prod + Sandbox) | Processed hourly THEC preferred; TEUE fallback; otherwise labeled local estimate | Loaded date range, contract/org reporting scopes, not individual-user allocation |
| Flex Credits & Cost Hub → Cost & Metering Split | AI Usage DMO rows or gateway-only estimates | Loaded telemetry for the connected workspace; selected filters |
| Burn & Analytics | Loaded credit or token ledger; source-specific dimensions in Consumption Breakdown | Selected reporting dates and dimensions; detailed TEUE may not equal hourly aggregate |

These views are not numbers to add together. Data Services Credits and storage are different measures and are not added to the Flex Credit total.

## 2. Follow the calculation pipeline

```mermaid
flowchart TD
    A[Load authorized data / import approved extracts] --> B{AI Usage DMO present?}
    B -->|Yes| C[Check identified duplicates and conflicts]
    C --> D[Read final metering flag and skip reason]
    C --> E[Resolve rate and usage quantity]
    D --> F[Assign one metering category]
    E --> G[Units times multiplier]
    F --> H[Category totals and audit]
    G --> H
    B -->|No| I[Gateway-derived estimate if available]
    I --> H
    H --> J[Local USD equivalent at selected rate]
    A --> K[Wallet sources in separate reconciliation]
    K --> L{Valid processed THEC with observed coverage?}
    L -->|Yes| M[Recorded processed hourly credits]
    L -->|No| N[TEUE or separate local estimates]
```

### Event identity and quantities

- Identified Usage DMO records are keyed by the available `Id__c`, `KQ_Id__c` and `DataSourceId__c` combination. Exact repeated records are removed; conflicting records for an identified key are excluded with a warning. Anonymous rows cannot safely be deduplicated.
- A numeric, nonnegative `UsageQuantity__c` (including an explicit zero) takes precedence. This represents the usage unit, not necessarily tokens or Flex Credits.
- For a supported prompt tier without quantity, use row-local total or input/output token fields and round up to 2,000-token blocks. If DMO token evidence is absent, an exactly linked gateway request may supply fallback billable tokens only where the request ID maps uniquely to a usage row. The code handles available cache fields for certain Coworker/Vibes gateway paths; this is not a universal cache policy.
- For supported flat Agentforce/Voice action types with missing quantity, the historical estimate assumes one action. It is labeled **assumed single action**, not a reported event count. Other unsupported missing quantities produce zero calculated units; this does not establish zero real consumption.
- Multiple rows sharing a session must not each inherit the entire session token count. An association with a gateway or session is not itself proof of an identical billed event.

### Rate selection

The local register prioritizes loaded org multiplier matches: supplied multiplier ID, usage type and subtype with environment, usage type with environment, then tier/environment (with applicable generic-environment fallbacks). Where usage dates are present, it checks effective periods; otherwise the current available register is used. If no org record matches, an unknown type can use labeled model/feature inference, or the configurable tier fallback applies.

| Tier | Bundled Production example | Bundled Sandbox example | Unit |
|---|---:|---:|---|
| Starter/basic prompt | 2 | 2 | 2k block |
| Standard prompt | 4 | 4 | 2k block |
| Advanced prompt | 16 | 16 | 2k block |
| Agentforce action | 20 | 16 | action |
| Voice action | 30 | 24 | action |
| Help/employee resolution | 400 | 0 | resolution |
| Slackbot standard action | 40 | 40 | action |
| Slackbot advanced action | 200 | 200 | action |
| Unclassified default | 0 | 0 | unknown units |

These are bundled fallback values, not verified current rates. A zero fallback means no supported rate was applied, not confirmed free usage. Review the active rate pill and Rates & Multipliers register. An example value of $0.005/FC corresponds to $500/100,000 FC; enter the actual contract assumption if approved. Rate changes are local only.

### Metering classification

| Local category | Rule |
|---|---|
| `metered_confirmed` | Explicit true final metering flag on Usage DMO |
| `metered_estimated` | Metered exposure estimated from gateway-only telemetry |
| `metered_unverified` | DMO flag missing/unrecognized; assumed metered for estimated exposure only |
| `seat_saved` | Explicit false plus recognized seat-related skip code |
| `platform_excluded` | Explicit false plus recognized platform skip code |
| `unclassified_unmetered` | Explicit false; missing or unrecognized exemption reason |

`IsMeteredIndicator__c` is decisive for classification when recognized. `IsBillableIndicator__c` describes intended billability and does not independently establish the final decision. Recognized local seat code examples: `PUPM_WITH_HUMAN_USE`, `SEAT_BASED`, `UNMETERED_USER_AI`. Recognized platform codes: `AGENTFORCE_USAGE_WITH_FLEX_CREDITS`, `FEATURE_ID_BASED_ACTION_UNMETERING`. A code's name alone does not establish metering. These lists are implementation mappings, not a complete Salesforce dictionary.

```text
FC equivalent     = resolved quantity × selected multiplier
USD equivalent    = FC equivalent × local USD/FC rate
Metered exposure  = metered_confirmed + metered_estimated + metered_unverified
Non-metered equiv = seat_saved + platform_excluded + unclassified_unmetered
Gross equivalent  = metered exposure + non-metered equivalent
```

Only the official billing sources establish actual booked consumption and contractual treatment. Hypothetical equivalents are not realized savings. Hybrid orgs can contain both metered and unmetered events; the core ledger classifies events rather than estimating contract seat costs. The separate v1.0.6 scenario model uses manually entered price and scope assumptions and does not change the ledger. Current assignment evidence is not proof of contractual or historical eligibility.

### Feature and user attribution

Reported DMO feature, exact-request gateway feature where present, then available agent/action/template evidence are preferred for feature reporting. Otherwise the breakdown may show a labeled inference if supported contextual evidence exists, or Unknown Feature. A new skip reason alone does not establish an attribution or exemption. Display labels are not rate or entitlement evidence. Raw feature and inferred attribution are separate audit fields.

Identity lookups are scoped to known activity or relevant Coworker assignments; supported User, Contact, MessagingEndUser and exact MessagingSession relations are resolved where permissions permit. Unknown/ambiguous IDs or incomplete joins can remain unattributed; inspect source fields and avoid attributing anonymous activity to a person without evidence.

## 3. Worked examples (illustrative only)

| Input | Result | Interpretation |
|---|---:|---|
| Standard prompt, quantity 2, multiplier 4, final flag true | 8 FC | DMO metered estimate |
| Standard prompt, missing quantity, 2,001 eligible tokens, rate 4, final flag true | 8 FC | 2 token blocks; quantity inferred |
| Action, quantity 3, Production fallback 20, explicit false plus known platform code | 60 FC equivalent | Platform-excluded; not a booked charge |
| Standard prompt, quantity 1, multiplier 4, missing metering flag | 4 FC estimated exposure | Unverified, not confirmed billed |
| Reported quantity 0, valid rate 4 | 0 FC calculated | Explicit zero retained |

At a hypothetical $0.005/FC, 8 FC corresponds to $0.04; the unmetered 60 FC equivalent corresponds to a hypothetical $0.30, not a $0.30 invoice or guaranteed savings. Note whether the displayed category is metered, unmetered or unverified.

## 4. Wallet reconciliation: THEC vs TEUE

THEC (`TenantHourlyEntitlementConsumption__dll`, or exposed `__dlm` variant) is queried in Production when the Wallet layer is enabled. The grouped query selects processed FlexCredits records and sums the reported `unitsconsumed__c`, alongside `usageconsumed__c`, row counts and latest hour. It does not multiply credits again.

- Accept only valid, complete query results with required aggregate fields and unique groups.
- If a nonzero Flex Credit org/environment observed in loaded TEUE is missing in THEC, fall back to TEUE.
- When THEC is accepted, TEUE Flex Credit rows are not added to it. TEUE remains useful for available detailed dimensions and other card types.
- TEUE uses explicit finite consumed-credit amounts (including 0 and negative adjustments) when available, otherwise usage value × selected multiplier. Non-Flex credit cards are separate. If only non-Flex rows were loaded, a zero Flex total is not proof that no Flex usage occurred.
- With neither Wallet source available, the app uses connected-workspace estimates and may include explicitly supplied sandbox estimates. Avoid duplicate manual entries and overlapping pulls.
- THEC and TEUE source freshness, cap, schema, coverage and platform rollups can differ. The grouped query uses no selected row cap; it remains subject to service limits and completeness checks. The offline query pack contains TEUE and multiplier exports, not automatic live THEC reconciliation.

### Reconciliation example

Previously supplied worked data, for one date window only:

| Environment | TEUE | Processed THEC | Difference |
|---|---:|---:|---:|
| Production | 4,258 | 4,296 | +38 |
| Sandbox | 304 | 386 | +82 |
| Total | 4,562 | 4,682 | +120 |

The reported official Wallet total in that example was 4,682 FC. The processed hourly source matched the sample. The difference alone does not identify why the two sources differ; timestamps and source coverage must be inspected.

### Account balances

For recognized live cards with numeric consumption and positive entitlement:

```text
Remaining = max(entitled − consumed, 0)
Used %    = consumed / entitled × 100
Overage   = max(consumed − entitled, 0)
```

For example, 9,634 / 300,000 gives 3.21% used and 290,366 remaining. These account values need not equal a selected seven-day interval. Multiple returned cards remain separate.

## 5. Investigate unexpected numbers

1. Confirm connected org, Data Space, date bounds, reporting timezone, user scope and credit card type. THEC is grouped over all users; the Cost Hub can be user-filtered. Live Wallet balances are independent of both.
2. In Home, read readiness and checklist evidence. A visible object is not proof of access, data ingestion or license entitlement. Review metadata and authorized setup if incomplete.
3. Inspect Query Log for actual source, query completeness, row cap, source timestamps and cache status. Explicit Fetch Metrics bypasses relevant local cached results; upstream Salesforce source delay is not controlled by the extension. Queries may incur Data 360 credits.
4. Check the reconciliation pane for THEC/TEUE selection and variance; compare the same scope with official Digital Wallet. Do not sum the two sources.
5. Open Calculation Breakdown & Audit and export CSV/JSON. Inspect `meteringCategory`, `meteredFlag`, `billableFlag`, `skipReason`, `rawUsageQuantity`, `quantitySource`, `multiplierSource`, `featureSource`, `featureAttribution`, `eventId`, and the formula. Missing flags can include blank/unsupported rows with zero calculated credits.
6. In sandbox, SDO or trial orgs without Wallet records, use available telemetry and clearly labeled local estimates. If no telemetry is recorded, no conclusion about charges can be made from an empty dashboard.
7. For reporting: disclose source, date range, environment, filters, estimated vs reported values, configuration and coverage. Export only authorized data and redact confidential information before sharing.

## 6. Coworker execution and Data 360 (v1.0.7)

See the [Coworker guide](COWORKER_GUIDE.md) for assignment pathways, illustrative pilot scenarios and the evidence states used for delegation. Linked child session estimates stay separate from the parent ledger; a potential match never increases the parent billed estimate.

The dedicated Data Cloud Features view includes only recognized Data Services Credit cards with a reported finite amount or recorded usage × recorded non-negative multiplier. It excludes storage, legacy Einstein Requests, Flex Credit and unknown cards from this chart. A Data 360 query may be charged via other cards under certain contracts, so this is not a total of all Data 360 costs. In Unified Timeline, a Data 360 Wallet row must match a known session or request reference and reporting organization; a matching timestamp or feature is insufficient. No exact rows means no attribution evidence, not necessarily zero credit consumption.

The daily spike flag compares loaded dated Data Services Credit day totals to 1.5 times their average. A missing calendar day is not assumed zero. It is a heuristic alert, not a charge forecast or a health certification.

## 7. Session Trace Linkage Coverage

This is a reference-resolution measure of the loaded trace, not a billing accuracy, response quality, topology or security score.

```text
Eligible gateway = unique loaded gateway requests with explicit session references
Eligible messages = unique loaded messages with a session or interaction reference
Resolved = a unique explicit session reference resolves to a loaded session header
Coverage % = 100 × (resolved gateway + resolved messages)
                   / (eligible gateway + eligible messages)
```

Missing session headers or zero eligible references produce **N/A**; an available layer is not averaged with an absent layer. Background/sessionless, records without a session anchor, usage-only synthetic gateway rows, and heuristic-only associations do not inflate the denominator. Conflicting references are unresolved; an explicit reference to an unloaded session remains a gap. Example: 2/4 gateway references and 1/2 message references yield 3/6 = 50%. A high score is not proof of complete retrieval. Consult source counts, coverage warnings, query caps, and scope. Topic Flow Graph diagnostics remain a distinct topology metric.

## 8. Session Architecture in v1.0.8

Open **Session Explorer → Session Architecture → Token & Credit Waterfall** to inspect the existing canonical session ledger and Visual Credit Journey. The four-stat overview shows session-level values from the existing data model. The visual map's step count describes observed telemetry, not billable action quantities. Session duration in this view is the span between the earliest and latest loaded timestamped events. Untimed records are not replayed.

The map's credit badges, sparklines and running ticker describe exact timed request-linked events, not all session ledger rows. Standalone action or usage rows may lack a unique request link. Excluded gateway estimates are shown separately and omitted from both metered and unmetered playback subtotals. Unpriced evidence is labelled; the canonical Waterfall remains the source for session ledger totals. The ticker reports the number of rows without a unique timed request link.

Open **Rates & Multipliers → Action Cost Estimator** to compare manual flat and applicable 10K text-action scenarios. The existing calculator uses monthly executions plus rounded-up additional retries; flat units equal executions including retries, while the alternative scenario uses max(1, ceil(eligible tokens per execution / 10,000)) units per execution. Multiply by the assumed FC/unit and USD/FC. For one execution with 20,001 eligible tokens, no retries and an illustrative 20 FC/unit, flat = 20 FC and alternative = 60 FC. This is not a universal rule or invoice calculation. Use the optional session action evidence to inspect recorded and estimated quantities; observed steps are not billing units. No estimator input changes the canonical recorded-quantity, assumed-single-action or 2K prompt rules. See [Pricing research](PRICING_AUDIT_1.0.8.md).

## 9. Data quality changes and verification

Known metering tiers, quantity precedence, contracted price, environment-specific assumptions and historical rates remain supported. Unsupported generic usage is unpriced; conflicting equally ranked effective DLO rates are not resolved by row order. Explicit zero and signed Wallet adjustments are preserved; repeated identical event IDs are deduplicated and conflicting IDs are excluded. Derived amounts from incomplete legacy Wallet exports are estimates, not invoice values. Different Wallet units are never summed as Flex Credits.

The v1.0.7 fixture checks preserve 2,548 metered estimated FC and 586 seat-equivalent FC in the store fixture, plus 2,474 and 586 respectively in the demo fixture. The migrated regression suite and additional targeted tests pass; see [validation](VALIDATION_1.0.7.md) for test scope and remaining live verification. See [offline support](OFFLINE_SUPPORT.md) for the grouped THEC extract and offline limitations.

Coworker Intelligence scans, local evidence caches, tool identifiers and skill/CRM/delegation dashboards are observability features. Observed invocations, candidate record actions, output record IDs and trace-reported outcomes are not billing units, confirmed CRM transactions or additive child-session costs. The final merged regression suites compared unchanged canonical financial state under identical synthetic inputs. Estimated Flex Credit and USD figures derived from telemetry, multipliers, or rate assumptions are prefixed with `~` in the UI, whereas directly reported Digital Wallet (THEC/TEUE) values appear unmarked. For the current build, see [v1.0.13 validation](VALIDATION_1.0.13.md). See [README](README.md), [References](REFERENCES.md), [Privacy](PRIVACY.md), [Terms](TERMS.md). Use current official billing documentation for contract and pricing decisions.

Coworker Intelligence counts observed trace steps and structured record references independently; these are neither billed action units nor confirmed record writes. No credit classification or rate formula is changed.
