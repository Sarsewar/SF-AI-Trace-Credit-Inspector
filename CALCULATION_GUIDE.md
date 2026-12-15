# Under the hood: AI usage, Flex Credits & trace analytics

**AI Trace & Credit Inspector · Developer calculation handbook · v1.0.0**  
Source baseline: final v1.0.0 release package with the response-rendering and reporting-timezone hotfixes. Reviewed 15 December 2026.

[Project & installation](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector) · [Chrome Web Store](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip) · [Report an issue](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues)

> [!NOTE]
> This is an independent, read-only, local analytics utility. This tutorial explains the **extension's calculations**, not a replacement for Salesforce billing rules. All examples use fictional data. The actual contract, usage records, entitlements and Digital Wallet are the authorities for financial reconciliation.

## Start here

| I want to understand… | Jump to |
|---|---|
| Where the numbers come from | [1. Data pipeline](#1-data-pipeline) |
| How tokens become credits | [2. Units and multipliers](#2-units-and-multipliers) |
| Why unmetered FC can be nonzero | [3. Metered and unmetered](#3-metered-and-unmetered) |
| Whether agent actions are counted correctly | [4. Session and action accounting](#4-session-and-action-accounting) |
| How costs and totals reconcile | [5. Cost and reconciliation](#5-cost-and-reconciliation) |
| Why daily values differ from Digital Wallet | [6. Dates and timezones](#6-dates-and-timezones) |
| How Digital Wallet is used | [7. Digital Wallet comparison](#7-digital-wallet-comparison) |
| How adoption, prompts and feedback are measured | [8. Coworker and user analytics](#8-coworker-and-user-analytics) |
| How errors, latency and trace health are measured | [9. Observability and diagnostics](#9-observability-and-diagnostics) |
| How raw responses and exports work | [10. Payloads and exports](#10-payloads-and-exports) |
| How to reproduce the numbers | [11. Hands-on lab](#11-hands-on-lab) |
| Why results may differ and how to debug | [12. Troubleshooting](#12-troubleshooting) |
| Official documentation | [13. References](#13-references) |

## 1. Data pipeline

Think of the workspace as two related systems: a **consumption ledger** and a **trace explorer**. A trace shows what happened; the ledger estimates what that recorded usage represents in credits. A trace step is not automatically a charge.

```mermaid
flowchart TD
    A[Authorized live queries or offline CSV / TSV] --> B[Normalize fields and IDs]
    B --> C[AI Usage DMO events]
    B --> D[Gateway and STDM traces]
    B --> E[Wallet and Coworker telemetry]
    C --> F{Usage events available?}
    D --> F
    F -->|Yes| G[Usage DMO calculation ledger]
    F -->|No| H[Gateway estimate ledger]
    G --> I[Rate and metering classification]
    H --> I
    I --> J[Cost Hub, session credits, user and feature totals, period chart, audit export]
    D --> K[Session timeline, prompts, latency and quality]
    E --> L[Wallet comparison and adoption insights]
    J -. Compare, do not add .-> L
```

### Main sources

| Source | Grain / purpose | Important fields or joins |
|---|---|---|
| `AiAgentGenerativeAiUsage_std__dlm` | Usage event; preferred accounting source | `UsageQuantity__c`, `UsageTypeCode__c`, `IsMeteredIndicator__c`, `MeteringSkipReasonCode__c`, `RequestIdentifier__c`, `AiAgentSessionId__c` |
| `TenantUsageTypeMultiplier__dll` | Optional organization multiplier records | Usage type, subtype, environment, multiplier and record ID |
| `TenantEnrichedUsageEvent__dll` (TEUE) | Optional Wallet-side usage records | Reporting org, card, usage type, units, credits, event time and resource identifiers |
| `GenAIGatewayRequest__dlm` | LLM request metadata and prompt | `gatewayRequestId__c`, `sessionId__c`, `timestamp__c`, `model__c`, token counts, `CreatedById` where available |
| `GenAIGatewayResponse__dlm` | Response envelope and usage parameters | `generationRequestId__c` → request; `generationResponseId__c` |
| `GenAIGeneration__dlm` | Individual generated payload | `generationResponseId__c` → response; `generationId__c`, response text |
| `ssot__AiAgentSession__dlm`, Participant, Interaction, InteractionMessage and InteractionStep DMOs | Conversation and execution history (STDM) | Session → interactions → messages/steps; participant and owner user IDs |
| `GenAIFeedback__dlm`, `GenAIContentQuality__dlm` | Recorded feedback and Trust Layer signals | Generation ID associations |
| `afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, `afcw_ResultInteractionEvent__dlm` | Coworker queries, results and engagement | Query ID → result's agent session ID; user ID; interaction type |
| Core `User`, `Organization` and permission assignments | Names, reporting timezone, licensing diagnostics | User ID, `TimeZoneSidKey`, permission assignment user IDs |

Object names and columns vary by organization, API release and Data Space. Live mode discovers available fields; offline mode recognizes known headers, including standard and `std__` variants. Blank or sentinel values such as `NOT_SET` are treated as absent in relevant joins.

> **Important:** when any Usage DMO billing events are available, the canonical credit ledger uses those loaded events, not the sum of DMO credits and gateway estimates. Partial DMO coverage can therefore undercount actual usage. An unavailable source does not establish zero consumption.

## 2. Units and multipliers

### 2.1 One formula, different units

```text
Calculated FC = usage units × applicable FC multiplier
USD equivalent = calculated FC × local contract USD per FC
```

The unit is the key. Prompt units are not action counts. A quantity of 3 can mean 3 prompt units, 3 actions or another business unit, depending on the usage type.

| Quantity state in the Usage DMO | v1.0.0 calculation |
|---|---|
| Present, finite and non-negative (including zero) | Use `UsageQuantity__c` as provided. No extra rounding to 2,000 tokens. |
| Missing/invalid quantity, token-based tier | `ceil(total tokens / 2000)` when tokens are positive; otherwise 0. |
| Missing/invalid quantity, flat-rate tier | Assume 1 unit (an estimate, which can overcount). |

For example, a Standard Prompt with 3,201 tokens and no quantity produces 2 estimated blocks × 4 = **8 FC**. If the same record explicitly reports quantity 1, the result is **4 FC**. The recorded quantity wins.

```mermaid
flowchart LR
    A[Usage record] --> B{Valid quantity?}
    B -->|Yes| C[Use recorded units, even zero]
    B -->|No| D{Flat-rate tier?}
    D -->|Yes| E[Assume one unit]
    D -->|No| F[Round positive tokens up to 2k blocks]
    C --> G[Multiply by resolved rate]
    E --> G
    F --> G
    G --> H[FC equivalent]
```

<details>
<summary><b>Developer detail: token extraction and cache handling</b></summary>

**Usage DMO:** prefer positive `PromptTotalTokenCount__c`, else input + completion counts. If total is zero, the local code attempts a linked request, then an available session total, then `UsageQuantity__c × 2000`. The last two fallbacks are approximate. In particular, **a flat action with quantity 2 and no token data can display 4,000 synthetic tokens**; do not interpret these as measured LLM tokens. Recorded action FC still uses quantity × action rate.

**Gateway:** prefer reported request counters. Where unavailable, parse response `parameters__c.usage` (including JSON-encoded usage), recognizing common input/output/total/cache field aliases. For multiple responses, it takes the maximum observed value for each counter rather than summing potentially duplicated usage metadata. It uses a narrow regex fallback for malformed parameters. Separate cache-read/write fields can be added when the reported total does not already exceed input + output. Cached tokens already included in input are not intentionally added again.

Linked usage events can replace gateway token and unit estimates in a request detail. Gateway cache counters are telemetry, not a separately charged credit bucket. Provider metadata conventions and feature-specific billing rules differ; a local 2k-block estimate is not a universal rate-card calculation. See the official [billable usage types](https://help.salesforce.com/s/articleView?id=ai.usage_flex_credits.htm&language=en_US&type=5).

Example: request input 2,600, output 601, total 3,201 → 2 blocks. If reported quantity is missing and a Standard Prompt rate is 4 FC/block, the fallback is 8 FC. Do not round a month's combined tokens into blocks: two separate 1-token requests can each round to one block in the fallback.

</details>

### 2.2 How the multiplier is selected

| Priority | Match rule |
|---|---|
| 1 | Usage event multiplier ID matched to a loaded organization record, if present. |
| 2 | Normalized usage type + subtype, selected environment, then environment-neutral record. |
| 3 | Usage type, selected environment, then environment-neutral record. |
| 4 | Recognized tier, selected environment, then environment-neutral record. |
| 5 | If the usage type is unrecognized, infer a tier from model/feature if metadata exists; try the inferred tier's organization multiplier. |
| 6 | User-entered tier override, otherwise bundled legacy estimate for the resolved tier. |

The classifier checks usage-type strings for action/voice, Slackbot, resolution and prompt tiers. The gateway-only model fallback uses feature names (for example action/flow/voice/resolution), model-name hints (mini/haiku/flash → Basic; opus/advanced → Advanced) and Standard otherwise. These are heuristic classifications, not authoritative model-to-tier mappings.

**Rates & Multipliers** displays the local rate assumptions. An ID match or type-specific record may override the displayed tier rate. If duplicate organization rows share a lookup key, the current in-memory map retains the last row for that key; it does not resolve full historical effective-date schedules. Live Usage DMO queries do not explicitly select multiplier IDs, so exact ID matches depend on available input (for example offline exports).

### 2.3 Bundled fallback rates

The table below documents **application defaults**, not an offer or a universal billing schedule. The prompt/action values shown agree with the corresponding Agentforce entries in the [30 Nov 2026 rate card](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/assets/pdf/agentforce/Flex-Credits-Rate-Card-11.30.26.pdf); independently verify other usage types, contract terms, eligibility and current versions.

| Tier | Local unit interpretation | Production | Sandbox |
|---|---|---:|---:|
| Starter / Basic Prompt | 2k blocks (fallback) | 2 | 2 |
| Standard Prompt | 2k blocks (fallback) | 4 | 4 |
| Advanced Prompt | 2k blocks (fallback) | 16 | 16 |
| Standard / Custom Action | action | 20 | 16 |
| Voice Action | action | 30 | 24 |
| Help / Employee Resolution | resolution | 400 | 0 |
| Slackbot Standard / Advanced | action | 40 / 200 | 40 / 200 |
| Unclassified, without inference or matched rate | units | 0 | 0 |

The last three rows are local assumptions or unknowns, not independently certified rate-card values. A zero multiplier for unknown usage is **not evidence that the usage is free**. Rate-card tier thresholds, product-specific units, reimbursements and other credit types are not comprehensively modeled.

## 3. Metered and unmetered

### 3.1 Why are there unmetered Flex Credits?

A usage event may describe work performed even when that AI usage is not metered. The extension applies the same quantity × rate arithmetic to both metered and non-metered records. For a non-metered event, the result is a **hypothetical FC equivalent**: how many credits the same units would represent at the selected rate. It is not an extra deduction from Digital Wallet, a refund, or guaranteed money saved.

Example: 3 recorded Standard Prompt units at 4 FC/unit, with `IsMeteredIndicator__c = false`:

| Result | Calculation | Value |
|---|---|---:|
| Unmetered equivalent | 3 × 4 | 12 FC |
| Contribution to estimated metered exposure | excluded | 0 FC |
| Hypothetical USD equivalent at $0.005/FC | 12 × 0.005 | $0.06 |

Unmetered does not mean the entire business operation is free: downstream Data 360 services or other billable usage may still consume credits.

### 3.2 The six categories

`IsMeteredIndicator__c` describes the final metering decision. `IsBillableIndicator__c` is retained as intended billability, not a substitute for the final flag. See the [official data model and metering guidance](#13-references).

```mermaid
flowchart TD
    A[Usage DMO event] --> B{Final metering flag?}
    B -->|true| C[metered_confirmed]
    B -->|missing or unknown| D[metered_unverified]
    B -->|false| E{Recognized skip reason?}
    E -->|Seat code| F[seat_saved]
    E -->|Platform code| G[platform_excluded]
    E -->|Other or blank| H[unclassified_unmetered]
    I[Gateway-only estimate] --> J[metered_estimated]
    C --> K[Metered exposure]
    D --> K
    J --> K
    F --> L[Unmetered equivalent]
    G --> L
    H --> L
```

| Category | Evidence in this release | How to interpret |
|---|---|---|
| `metered_confirmed` | Usage DMO flag explicitly true | Metering decision known; FC amount still calculated. |
| `metered_estimated` | Metered gateway fallback when no DMO events are loaded | Model/feature and tokens estimate; no invoice evidence. |
| `metered_unverified` | Final flag absent or not recognized in Usage DMO | Conservative estimated exposure; not a confirmed charge. |
| `seat_saved` | Final flag false + exact seat-related code | Hypothetical equivalent of recorded seat-related exclusion. |
| `platform_excluded` | Final flag false + exact platform-related code | Hypothetical equivalent of a platform exclusion, not seat ROI. |
| `unclassified_unmetered` | Final flag false + unknown or blank reason | Non-metering known; cause unknown. |

The DMO flag parser recognizes booleans, `1/0`, `true/false`, `yes/no`, `y/n` (case-insensitive). A gateway fallback can inherit a non-metered indication from linked trace/session context; without a DMO record that remains an inferred non-metered estimate, not independent exemption evidence.

### 3.3 Skip-reason mapping: why license assignment is not enough

The extension uses the following **local, exact-match code sets** (trimmed and uppercased). They are observed-code interpretations, not a complete Salesforce enum or eligibility engine.

| Category | Recognized codes |
|---|---|
| Seat-related | `PUPM_WITH_HUMAN_USE`, `SEAT_BASED`, `UNMETERED_USER_AI` |
| Platform-related | `AGENTFORCE_USAGE_WITH_FLEX_CREDITS`, `FEATURE_ID_BASED_ACTION_UNMETERING` |
| Unclassified | Anything else, including empty, `NOT_SKIPPED`, or a new code |

| Final metered flag | Intended billable flag | Skip reason | Result |
|---|---|---|---|
| true | false | `SEAT_BASED` | `metered_confirmed` — final flag wins |
| false | true | `PUPM_WITH_HUMAN_USE` | `seat_saved` |
| false | false | `FEATURE_ID_BASED_ACTION_UNMETERING` | `platform_excluded` |
| false | false | blank | `unclassified_unmetered` |
| missing | false | `SEAT_BASED` | `metered_unverified` — no proof of exemption |

Salesforce's global and product-specific unmetering conditions depend on user type, entitlements, permissions and the actual execution context. An interactive current-user request can qualify while a background process under a different identity does not. Some features have distinct exclusions. The extension observes the final usage flags instead of deciding that every request from a licensed user is unmetered.

<details>
<summary><b>Try it: a seat entitlement is present, but the record is metered</b></summary>

A user has an unmetered permission assignment. An automated action executes with another identity. The usage DMO reports final metering `true`, quantity 2, action rate 20. The ledger reports 40 metered FC, not 40 saved FC. Inspect the execution user and skip reason before inferring an entitlement or configuration problem.

</details>

## 4. Session and action accounting

### 4.1 Connecting the trace graph

```mermaid
flowchart LR
    S[STDM session] --> I[Interactions]
    I --> M[Messages]
    I --> T[Steps / tools]
    S --> R[Gateway request]
    R --> P[Gateway response]
    P --> G[Generation]
    G --> Q[Feedback and quality]
    U[AI Usage DMO] -->|Session ID| S
    U -->|Request identifier| R
    T -. Generation request ID .-> R
```

The session ledger assigns each loaded usage event to its known session ID, or to a session resolved from a matching request ID. Request details use `RequestIdentifier__c` matched against gateway request ID or its `Id` alias. Unique request aliases are used in the final ledger; ambiguous aliases cannot establish a reliable request owner. Trace linkage also has recovery heuristics:

- STDM step generation-request linkage.
- Matching usage timestamp within ±3 seconds and input/output token counts.
- Session start within ±2.5 seconds when earlier methods fail.

The request-level fallback can also attach a first unmatched usage row by session ID. These recovery joins are useful for troubleshooting but are not reliable billing keys. Missing user IDs may be backfilled from request creator or session ownership. Verify IDs in ambiguous or concurrent traces. Unlinked usage can remain in the global ledger without belonging to a visible session.

### 4.2 Worked agent session: actions and LLM calls together

Assume the following are **separate DMO usage events** from one session. Quantities are recorded, and the bundled example multipliers apply.

| Event | Units | Metered? | Prod FC | Sandbox FC |
|---|---:|---|---:|---:|
| Standard actions | 2 | Yes | 40 | 32 |
| Custom action | 1 | Yes | 20 | 16 |
| Voice action | 1 | Yes | 30 | 24 |
| Custom action, seat exclusion | 1 | No | 20 | 16 |
| Standard Prompt, platform exclusion | 2 | No | 8 | 8 |
| **Metered exposure** | | | **90** | **72** |
| **Unmetered equivalent** | | | **28** | **24** |
| **Gross equivalent** | | | **118** | **96** |

Production estimated metered cost = 90 × $0.005 = **$0.45**. Unmetered equivalent = $0.14, not charged in the local metered estimate.

A planning step, tool trace and LLM response may all describe the same execution. **Never calculate FC by multiplying the number of STDM steps by 20.** Use recorded action units and the applicable multiplier. When DMO events are available, unmatched gateway estimates can appear separately in the session waterfall as excluded/unverified estimates; they do not increase the reconciled session total.

<details>
<summary><b>Edge cases: action unit and token accuracy</b></summary>

- Action quantity 0 is preserved as 0; a missing action quantity assumes 1. Validate missing quantities before financial reporting.
- LLM usage can itself be metered or non-metered. Never assume that all LLM calls within an action are bundled; read each event's final flag.
- The waterfall shows unit/tier/metring and model, not a complete per-action invoice. Use Consumption Analytics (Agent Action) and the underlying `AiAgentToolName__c` to investigate action attribution.
- The live session Usage DMO query has a 2,000-row limit. Request-ID fallback has separate 500-row batches and is conditional on no usage already linked to the session. Missing records can remain missing.
- In this build, action token fallback can inflate token and context-growth metrics even though action FC arithmetic is correct.

</details>

## 5. Cost and reconciliation

### 5.1 Contract price and categories

The default local price is illustrative: $500 / 100,000 FC = **$0.005 per FC**. Enter your negotiated price in Rates & Multipliers. In live mode, confirm once before the first fetch per workspace; subsequent fetches reuse that price. Changing it changes USD equivalents, not the quantity or metering classification. Rate overrides and environment changes can change credit estimates. No change is written back to Salesforce.

```text
M = metered_confirmed + metered_estimated + metered_unverified
U = seat_saved + platform_excluded + unclassified_unmetered
Gross calculated FC = M + U
Estimated metered USD = M × contract USD/FC
Hypothetical non-metered USD = U × contract USD/FC
```

Here is the production example used in the [hands-on lab](#11-hands-on-lab).

| Category | FC | USD at $0.005 |
|---|---:|---:|
| DMO metered | 48 | $0.24 |
| Gateway-estimated metered | 0 | $0.00 |
| Unverified assumed metered | 4 | $0.02 |
| Seat-based unmetered | 12 | $0.06 |
| Platform-excluded | 16 | $0.08 |
| Unclassified unmetered | 4 | $0.02 |
| **Metered exposure** | **52** | **$0.26** |
| **Unmetered equivalent** | **32** | **$0.16** |
| **Gross** | **84** | **$0.42** |

```mermaid
pie showData
    title 84 FC gross calculated equivalents (synthetic)
    "DMO metered" : 48
    "Unverified assumed metered" : 4
    "Seat-based unmetered" : 12
    "Platform-excluded" : 16
    "Unclassified unmetered" : 4
```

The donut percentage is each category's FC divided by the gross FC total. Do not interpret the gross amount as spend. Unverified exposure is already included in M; do not add it a second time. Some older display labels and export properties contain `saved` or `billed` for compatibility; interpret using the structured category, not the label alone.

### 5.2 Grouping by user, feature, model and source

The Cost Hub aggregates the same event ledger by user and feature; totals should sum back to the ledger when all groups, including unknown/system users, are included. Model/feature counts in DMO mode count usage events, not necessarily one LLM call each. Session counts are distinct attributed session IDs; a mixed session can count in both metered and unmetered sets. Do not sum those sets to infer unique sessions.

Consumption Analytics groups by usage type, feature, agent, tool/action and source. Source fallback order for DMO events is prompt template → agent (type + name where available) → tool → feature. For each group it sums credits and units, counts events and sorts by credits. Top charts show up to 12 groups; share = group FC / all groups' FC for that dimension, not just visible bars. Blank agent/action groups can be excluded. The second-half trend compares the sums over the latter vs former halves of **active dates**, not necessarily equal calendar durations. For 4 active days with totals 10, 20, 30, 40, trend = (70 − 30) / 30 × 100 = 133.3%. This is a descriptive signal, not a forecast.

**Background calls:** exact, unambiguous request IDs link Usage DMO records to sessionless requests. Known metered and known non-metered amounts are separate. Unknown flags or absent DMO links yield a separately displayed estimated amount. An unmatched background estimate may therefore be visible but absent from the DMO Cost Hub total. Filtered charts and Wallet-backed views may use a different population (see §7).

## 6. Dates and timezones

Daily FC are grouped by **reporting calendar day**, not the viewer's display time. The reporting-timezone hotfix uses this precedence:

1. Explicit reporting override.
2. Organization default from `SELECT TimeZoneSidKey FROM Organization LIMIT 1`.
3. UTC if unavailable (shown in the control).

The date bucket prefers a usage record's timestamp, then event datetime, usage date and finally the session start when available. Date-only values retain their recorded calendar date; offset-less ISO date-times are interpreted as UTC. Unusable dates go into `Undated`. Weekly buckets use ISO weeks (Monday start); monthly buckets use `YYYY-MM`.

```mermaid
flowchart LR
    A[14 Dec 2026 18:45 UTC] --> B[UTC day: 14 Dec]
    A --> C[Asia/Kolkata: 15 Dec 00:15]
    B --> D[40 FC on 14 Dec]
    C --> E[40 FC on 15 Dec]
```

| Record | UTC day | Asia/Kolkata day | FC |
|---|---|---|---:|
| `2026-12-14T18:00:00Z` | Dec 14 | Dec 14 | 8 |
| `2026-12-14T18:45:00Z` | Dec 14 | Dec 15 | 40 |
| **Total** | **48** | **48** | **48** |

This explains why daily totals can differ even when the period grand total matches. Live date ranges are converted from reporting-zone midnight through **exclusive next-day midnight** into UTC instants, accommodating DST days of 23 or 25 hours. Change the reporting timezone in Burn & Analytics and refetch live metrics to align the query range; re-bucketing loaded records alone cannot recover excluded records. Note that the hotfix addresses FC period groupings, date bounds and relevant credit exports, not every timestamp display, token chart or weekly adoption view. Presets count back N calendar days and include today; check actual boundaries before comparing reports.

## 7. Digital Wallet comparison

The extension keeps DMO accounting and optional TEUE reporting separate. TEUE can provide Wallet-side consumption and production/sandbox attribution where available. In the normalization logic:

```text
TEUE FC = positive recorded consumed credits, if available
          otherwise usage value × (recorded multiplier or matched/local rate)
Production variance = TEUE production FC − local DMO metered exposure
```

If production TEUE is 1,050 FC and the local DMO estimate is 1,000 FC, the production variance is **+50 FC**. If separate sandbox TEUE is 200 FC, the displayed combined TEUE total is 1,250 FC. This is a comparison, not a 2,250 FC bill.

In Consumption Analytics, the metered scope prefers available Flex Credit TEUE rows (including unnamed cards), and the all scope may combine TEUE metered records with DMO non-metered equivalents. The Coworker headline also prefers matching TEUE records when loaded; per-user rankings are Usage DMO-derived. These views can legitimately differ from the Cost Hub. The variance widget sums loaded TEUE records; ensure the input is scoped to the relevant credit type and organization before interpreting it.

> [!WARNING]
> TEUE normalization in this version prefers strictly positive explicit credits/multipliers and can fall back on zero or negative inputs. Credits/reimbursements, historical rates and card-specific units are not fully modeled. The production variance assumes a comparable production DMO dataset; a sandbox-only or mixed input is not an apples-to-apples comparison.

Always compare matching date range/timezone, organization, environment, card, usage types, filters, contract and refresh timing. Do not add overlapping DMO and TEUE credit totals. Non-Flex service credits must be evaluated using their own units.

## 8. Coworker and user analytics

### 8.1 Coworker usage and engagement

Query records measure user-facing adoption; billing records measure usage units. One query can trigger many internal requests or no billable event. The extension bridges query ID to agent session through `afcw_ResultEvent__dlm`, and uses the first available link when multiple results exist. Interaction type and surface detection use text-pattern matching; review unfamiliar codes.

| Metric | Calculation / example |
|---|---|
| Active users | Distinct known canonical query user IDs. Unattributed queries remain in the query total. |
| Total queries | Number of loaded Coworker query rows, all surfaces. |
| Average queries/user | Queries / distinct known active users; 120 / 20 = 6. |
| Ask-mode median length | Median whitespace-delimited word count for surfaces/origins matching Ask or Conversational; falls back to all query lengths. Lengths 3, 7, 12, 20 → 9.5 words. |
| Positive feedback rate | Up / (up + down + neutral) × 100; 8 up, 2 down, 2 neutral → 66.7%. Not feedback submissions/query count. No ratings → N/A. |
| Engagement | Counts click/open/view, citation/source/ref and copy/clipboard patterns; one interaction can match multiple engagement types. Type share = type rows / all interaction rows. |
| Coworker consumption | Matching Wallet headline if available, otherwise metered DMO equivalents. DMO user ranking sorts by metered FC, then tokens, then queries. |

The feature/source filters recognize strings such as `AgentforceCoworker`, `AiSearch__SearchAgent` and Coworker variants. Missing DMO user IDs can be backfilled from the first recognized gateway creator/user for a session. User attribution is best-effort; check shared/automated identities. Surface-level distinct counts are not additive across surfaces. Native Coworker Insights also provides adoption and usage analytics; this extension complements it with trace inspection and local export workflows.

### 8.2 Licensing, adoption and usage patterns

| Metric | Calculation |
|---|---|
| Licensed adoption card | Distinct active session users among users assigned the Coworker access group / loaded access-group assignment count × 100 (rounded). The displayed overall licensed count uses the larger of access and unmetered assignment set sizes, not their union. |
| Potential license gap | Metered-credit users with access group but no loaded unmetered assignment (when that assignment data exists). A diagnostic lead, not proof of misconfiguration. |
| Weekly adoption | Sessions grouped by user and session-start ISO week; turns and tokens aggregated as auxiliary metrics. |
| Session trend | `(target sessions − prior active week sessions) / prior sessions × 100`. 15 vs 10 = +50%. No prior data is different from zero activity; the UI labels a new positive week after zero as 100% increase, a convention rather than a mathematically defined ratio. |

### 8.3 Prompt sophistication and power-user cohorts

These scores are deterministic heuristics for prompt-review and training discovery. They do not judge an employee's capability, job performance, productivity or business value. A short effective prompt may score low; a verbose ineffective one may score high.

<details>
<summary><b>Expand the actual scoring rubric (0–100)</b></summary>

| Dimension | Rule-based points |
|---|---|
| Context, max 30 | 8–19 words: 10; 20–39: 20; 40+: 30; otherwise 0. |
| Structure, max 25 | List/bullets +10; delimiters +5; JSON/code-like structure +10. |
| Instructions, max 25 | Role phrase +10; explicit constraints +10; examples +5. |
| Reasoning, max 20 | Multi-step/reasoning phrase +10; conditional phrase +10. |

Prompt tier: Basic <30, Intermediate 30–59, Advanced ≥60. Average user sophistication is the rounded mean of extracted prompt scores.

```text
Consistency = active weeks / largest active-week count in dataset × 100
Volume      = sessions / largest session count in dataset × 100
Power score = round(0.40 × Consistency + 0.30 × Volume + 0.30 × average prompt score)
```

Example: 3 of 4 max weeks, 8 of 20 max sessions, average prompt score 60 → `round(30 + 12 + 18) = 60`.

Power User: score ≥65 OR ≥3 active weeks and ≥15 sessions. Otherwise Core User: score ≥35 OR ≥5 sessions. Otherwise Casual / Explorer. Example above → Core User. Scores change when the selected population or available history changes.

</details>

The user-only prompt export first reads STDM messages identified as USER, then extracts recognized user-role blocks from gateway prompts (JSON, tags or conversational markers). It deduplicates case-insensitive text within each session and supports user/cohort/week filters. Repeated identical real asks can collapse; system or sensitive text may still leak through ambiguous formats. Review before sharing. PII masking is best-effort; there is no AI model classifying the prompts.

## 9. Observability and diagnostics

| Metric | Implementation and example |
|---|---|
| System session count | Distinct loaded session objects; not total gateway requests. |
| Session turns | USER messages in the timeline; if none, count attached interactions. The STDM turns KPI separately counts interactions explicitly typed `TURN`. |
| Session duration | Last minus first visible timeline event, floored to whole minutes in the header; not necessarily full wall-clock session duration. |
| Model latency | First gateway response timestamp minus request timestamp; average valid samples >0 and <120 seconds, displayed in seconds. 800 and 1,200 ms → 1.00 s. Not time to first token. |
| Token waterfall | Per-entry input/output/total, difference from prior positive entry and corresponding units/credits. Missing and inferred token counts limit accuracy. |
| Context growth | Peak positive entry tokens / first positive entry tokens; warning when ≥3× or peak ≥25,000 tokens, and positive-entry delta >4,000 is highlighted. Entry order is the assembled ledger order, not guaranteed chronological or a pure model context-window measurement. |
| Topic distribution | Counts loaded topic interactions, associated distinct sessions and errors. |
| Action failures | Error-bearing step runs / counted runs × 100. 2/20 = 10%. Errors use meaningful nonempty messages; sentinel strings are excluded. |
| Average action duration | Sum of valid action durations / measured runs, converted to seconds; missing duration is not treated as zero. |
| Guardrails and quality | Displays recorded guardrail steps, feedback and content-quality metadata, associated with trace/generation; not an independent toxicity model or new evaluation. |
| Abandonment | Sessions with end type containing `abandon` / sessions with known meaningful end type × 100. 5 abandoned, 45 other known, 10 unknown → 10%, not 8.3%. Unknown end types excluded; no known types → N/A. |
| Request / message link rates | Linked counts / raw ingested request/message counts × 100. Health ring is the mean of the two rates. Example: 90%, 80% → 85%. This is relational coverage, not an uptime or quality score. |

Token metrics can use different populations: system totals prefer Usage DMO tokens if loaded, session token totals use linked gateway traces (with DMO overrides where matched), and Daily Token Burn uses the trace time series. Thus token totals need not match across every view. Financial reconciliation should use the FC ledger rather than token charts.

## 10. Payloads and exports

### 10.1 Lazy-loading and readable LLM responses

The live workspace fetches metadata and loads prompt/generation text on demand. Requests, responses and generations are joined by IDs. A successful query is different from an available payload.

```mermaid
flowchart TD
    A[Request selected] --> B[Fetch prompt, responses and generations]
    B --> C{Required queries completed for this request?}
    C -->|No| D[Incomplete, keep retryable]
    C -->|Yes| E{Recorded payload?}
    E -->|Both| F[Complete]
    E -->|Only one| G[Prompt-only or response-only]
    E -->|None| H[Metadata-only or empty]
    F --> I[Render readable text or structured JSON]
    G --> I
    I --> J[Copy Raw Response preserves recorded payload]
```

The response renderer parses complete JSON first, extracts recognized answer fields and displays custom JSON as nested readable fields. Malformed/incomplete JSON is not treated as a fully parsed answer. Plain text and Markdown are rendered locally, with tool details where recognized. Multiple generations remain distinct for display; raw-copy concatenates original payloads with two newlines. Masked copying uses the recorded masked payload, not the original. The formatter does not call an LLM.

Per-request completion tracking prevents a successful empty response from triggering endless retries. Failed/partial requests stay retryable and coverage warnings remain meaningful. The user controls exports; no external inference or developer-operated analytics backend is involved.

### 10.2 Which export to use?

| Need | Export or view |
|---|---|
| Reproduce a number row by row | Calculation Audit CSV/JSON: category, quantity source, multiplier source, units, FC, USD equivalent, formula, timestamps and reporting zone, coverage warnings. |
| Document rate assumptions | Rate Register CSV (selected environment, overrides, org multiplier rows). |
| Verify totals by reporting date | Daily/weekly/monthly FC export and period chart. |
| Review user/feature consumption | Financial CSV and calculation breakdown. |
| Investigate session/background traces | Session/background CSV, JSON or TXT where supported; distinguish raw vs masked and incomplete vs missing payloads. |
| Study pilot adoption | Coworker, adoption, user prompt and feedback exports. |

Audit `costUSD` is the row's FC equivalent × price even on unmetered rows. Sum **metered categories only** for estimated metered USD. JSON and CSV include structured categories and coverage warnings. Unknown future category values are separated in the audit reconciliation instead of silently becoming platform exclusions. CSV cells are escaped and formula-like strings are neutralized where the common exporter is used; treat all exported data as sensitive.

## 11. Hands-on lab

Try these six fictional Usage DMO records in Offline CSV/TSV Mode. This deliberately tests a token fallback, a recorded action quantity, all three unmetered causes and a missing final metering flag. No org login or live query is necessary. Do not use the sample as a billing statement.

1. Copy the following into a UTF-8 file called `usage-demo.csv` (include the header). Import once into a clean offline workspace, select Production, use $0.005/FC and reset custom rate overrides. Do not load org multipliers for this lab.
2. Open Flex Credits & Cost, Calculation Audit and Burn & Analytics. Compare the expected values below. The sample contains only usage events; load session and trace CSVs separately if you want a full Session Explorer timeline.

```csv
UsageTypeCode__c,UsageQuantity__c,PromptTotalTokenCount__c,IsMeteredIndicator__c,IsBillableIndicator__c,MeteringSkipReasonCode__c,UserId__c,AiAgentSessionId__c,RequestIdentifier__c,GenAiGatewayFeatureName__c,AiAgentToolName__c,Timestamp__c
StandardPrompt,,3201,true,true,,DEMO_USER,DEMO_SESSION,R1,DemoFeature,,2026-12-14T18:00:00Z
StandardAction,2,0,true,true,,DEMO_USER,DEMO_SESSION,R2,DemoFeature,DemoAction,2026-12-14T18:45:00Z
StandardPrompt,3,5800,false,true,PUPM_WITH_HUMAN_USE,DEMO_USER,DEMO_SESSION,R3,DemoFeature,,2026-12-14T18:50:00Z
AdvancedPrompt,1,1500,false,false,FEATURE_ID_BASED_ACTION_UNMETERING,DEMO_USER,DEMO_SESSION,R4,DemoFeature,,2026-12-14T18:55:00Z
BasicPrompt,2,3000,false,false,UNKNOWN_REASON,DEMO_USER,DEMO_SESSION,R5,DemoFeature,,2026-12-14T19:00:00Z
StandardPrompt,1,1200,,false,SEAT_BASED,DEMO_USER,DEMO_SESSION,R6,DemoFeature,,2026-12-14T19:05:00Z
```

<details>
<summary><b>Check your answer: six records → 84 FC gross</b></summary>

| Request | Quantity source | Units × rate | Category | FC |
|---|---|---|---|---:|
| R1 | Token fallback | 2 × 4 | `metered_confirmed` | 8 |
| R2 | Recorded action quantity | 2 × 20 | `metered_confirmed` | 40 |
| R3 | Recorded | 3 × 4 | `seat_saved` | 12 |
| R4 | Recorded | 1 × 16 | `platform_excluded` | 16 |
| R5 | Recorded | 2 × 2 | `unclassified_unmetered` | 4 |
| R6 | Recorded | 1 × 4 | `metered_unverified` | 4 |

**Expected:** M = 52 FC, U = 32 FC, gross = 84 FC; estimated metered cost $0.26. DMO-confirmed subset = 48 FC. The unknown flag on R6 is not confirmed metering, and the seat reason on that record does not change that.

Change environment to Sandbox with no loaded org multipliers: R2 becomes 32 FC, M = 44, U = 32, gross = 76. Return to Production and set rate to $0.01: M and U remain unchanged; estimated metered cost becomes $0.52.

Reporting timezone experiment in Production: UTC has 84 FC on Dec 14. `Asia/Kolkata` has 8 FC on Dec 14 and 76 FC on Dec 15 (44 metered + 32 unmetered on Dec 15). Both total 84. These assertions were checked against the patched JavaScript calculation functions using the synthetic rows, without a live org or full browser import test for this specific tutorial dataset.

</details>

<details>
<summary><b>Optional: reproduce from authorized DMO data with a bounded query</b></summary>

The following is an illustrative read-only Data 360 SQL query. Replace dates and verify columns and data access in your own Data Space; some orgs require `std__` prefixes. Select fewer fields if necessary. The limit is intentionally bounded and therefore may not yield complete totals. API/query services can themselves consume credits.

```sql
SELECT
    Id__c,
    Timestamp__c,
    AiAgentSessionId__c,
    RequestIdentifier__c,
    UserId__c,
    UsageTypeCode__c,
    ModelClassType__c,
    UsageQuantity__c,
    PromptTotalTokenCount__c,
    IsMeteredIndicator__c,
    IsBillableIndicator__c,
    MeteringSkipReasonCode__c,
    AiAgentToolName__c
FROM AiAgentGenerativeAiUsage_std__dlm
WHERE Timestamp__c >= '2026-12-14T00:00:00Z'
  AND Timestamp__c <  '2026-12-15T00:00:00Z'
ORDER BY Timestamp__c DESC
LIMIT 200
```

Export approved results to CSV. Avoid repeated imports of overlapping extracts: the offline usage loader appends rows, and the canonical event list does not guarantee primary-key deduplication across duplicate usage records. For a Wallet comparison, use organization-local midnight boundaries rather than the sample UTC boundaries if appropriate.

</details>

## 12. Troubleshooting

| Symptom | Check first |
|---|---|
| Metered total correct, daily FC slightly different | Reporting timezone, actual date bounds, date-only records and Wallet rollup timing. Refetch after changing zone. |
| Unmetered FC seems high | Check final flag, recognized skip codes, quantities and fallback multipliers in Calculation Audit. Unmetered equivalents are not amounts consumed or money saved. |
| Unclassified unmetered is nonzero | Missing or new skip code. Do not force into seat or platform category. |
| Session action FC seems low/high | Action usage type and quantity, rate source, environment, session joins, cap warnings and unmatched usage. Do not use STDM step count as a billable action count. |
| Credits correct but tokens look inflated | Flat-rate synthetic token fallback or session-total fallback; gateway/DMO populations may differ. |
| Cost differs but FC matches | Contract USD/FC, negotiated entitlements/commitments, currency, tax, other services and invoice adjustments. |
| Metered scope differs between dashboards | Wallet-backed scope vs DMO ledger, unverified exposure, row caps and missing data. |
| No response shown | Query completion vs payload status, logging configuration, access, schema, retention and masked/raw availability. |
| Too few sessions or missing rows | Selected Data Space, time filter, source availability, default 5,000-row live cap, per-query limits and pagination warnings. No Cap does not bypass platform or memory limits. |

### Reconciliation checklist

- [ ] Record the installed version, local rate, selected environment and reporting timezone.
- [ ] Ensure dates, org, Data Space, credit type and selected sources match the comparison report.
- [ ] Check coverage warnings, optional source failures, duplicate rows and unknown metering flags.
- [ ] Export the Calculation Audit and Rate Register. Recompute units × multiplier per row; use `meteringCategory` to group credits.
- [ ] Check `metered + unmetered = gross` and compare period sums including `Undated`. Do not add unmatched estimates or TEUE totals to the same DMO ledger.
- [ ] Verify representative usage events and their action/session identifiers against original records and the applicable contract.
- [ ] Compare with official Digital Wallet and invoices before sharing financial results.

For developer orientation, the corresponding implementation areas are `buildBillingEventsFromUsage`, `resolveUsageTier`, `calculateRequestTokens`, `classifyUnmeteredCategory`, `recalculateFinancials`, `rebuildSessionCreditLedger`, `rebuildBillingPeriods`, `parseTeueRowNormalized`, `buildCoworkerInsightsDash`, `evaluatePromptSophistication` and `hydrateRequestsByObjectsLive`. Function names are provided for troubleshooting installed copies; this public tutorial does not publish the implementation code.

Report discrepancies via [GitHub Issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues) using sanitized examples only. Never attach session cookies, authentication data, actual prompts/responses, private user identifiers or confidential billing exports. The tutorial is based on an inspected local release package plus the supplied hotfixes; it does not certify that a particular installed store package contains those exact bytes or establish correctness across live orgs.

## 13. References

**Official platform documentation** — consult the version and terms applicable to your organization.

- [AI Agent Generative AI Usage DMO and field mapping](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentgenerativeaiusagedmo-dmo.html)
- [AI Agent Generative AI Usage Data Model: metering and billability](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_data_model.htm&language=en_US&type=5)
- [Agentforce and Generative AI Usage and Billing](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage.htm)
- [Metering for Agentforce and Generative AI Usage](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_metering_logic.htm&language=en_US&type=5)
- [Flex Credits billable usage types](https://help.salesforce.com/s/articleView?id=ai.usage_flex_credits.htm&language=en_US&type=5)
- [Pricing and current rate-card entry point](https://www.salesforce.com/agentforce/pricing/) · [Rate card dated 30 Nov 2026](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/assets/pdf/agentforce/Flex-Credits-Rate-Card-11.30.26.pdf)
- [About Digital Wallet](https://help.salesforce.com/s/articleView?id=sf.wallet_about.htm&language=en_US&type=5)
- [Coworker data and architecture](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html) · [Query usage and adoption data](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html) · [Native Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-insights-home.html)
- [Data 360 Query API](https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/data-cloud-query-api-reference/c360a-api-queryservices-overview.html)
- [GitHub Markdown diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

See the project's [README](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector), privacy and responsible-use documentation for setup, permissions and operational scope. This independent, vibe-coded developer project uses deterministic local rules; it is not affiliated with or endorsed by Salesforce. All product names identify the relevant platform or data source.
