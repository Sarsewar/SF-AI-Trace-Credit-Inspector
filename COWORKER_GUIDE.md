# Agentforce Coworker: execution, licensing and pilot guide

**For v1.0.8 (retaining v1.0.7 Coworker logic).** Use this guide for authorized pilot evaluation, not to certify billing or employee performance.

In v1.0.8, open a loaded session in Session Explorer, then **Session Architecture** for the component topology, chronological map, Step Inspector & Event List, and nested Token & Credit Waterfall / Prompt Architecture & Background / Variables Payload views. Unified Timeline and Topic Flow & Playback remain separate. No new entitlement or child-cost attribution rules are introduced. A tool step is not a billed action. Use the canonical ledger for cost context. The playback subtotal is exact request-linked only, with excluded gateway amounts separate. The Rates & Multipliers action-cost estimator is an independent manual text-action scenario; it does not change Coworker prompt metering, entitlement or delegated-session accounting.

## 1. Follow a request

```mermaid
flowchart TD
    A["User request"] --> B["Search Agent"]
    B --> C["Enterprise search"]
    B --> D["Skill run"]
    B --> E["Agent hand-off"]
    E --> F["Child session"]
    C --> G["Direct response"]
    D --> G
    F --> H["Specialist response"]
```

In Coworker Insights select the execution scorecard; open a session to hydrate recorded steps. The extension recognizes the step names below when available.

| Recorded STDM step | Investigation |
|---|---|
| `enterprise_search` | Search operation and available payload |
| `use_skill` | Skill execution, available name, duration and error |
| `delegate_to_agent` | Target agent, available payload and possible related child session |

This is evidence reconstructed from Salesforce records, not a recording of every internal model reasoning event. Skill definitions and sharing assignments are not inferred from runs. Resumed chats may span separate traces.

## 2. Understand the billing pathways

Based on Salesforce's [billing considerations](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations.html) and [user access guidance](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html). Check current terms before rollout.

| Plan | Direct search, Skills and eligible chat-file processing | Other charges / checks |
|---|---|---|
| Dedicated Coworker Enterprise / Unlimited seat | Included for eligible users | 30 MB per user each month pooled for unstructured ingestion/indexing; verify overage and entitlement |
| Eligible Agentforce 1 / Sales / Service / Industries seat | Included for eligible users | Ingestion/indexing remains separately metered under applicable terms |
| Usage-based | Prompt or applicable usage metering | Flex Credits or legacy Einstein Requests / other Data 360 consumption under contract |
| 30-day trial | Eligible direct usage included during trial | Delegated actions and ingestion/indexing can consume credits; verify billing after expiry |

Delegation follows the specialist agent's billing terms. Data 360 searches triggered directly by Coworker can be included on eligible seats, while a delegated agent's Data 360 queries can consume credits. Unmetered Coworker does not imply all connected services are free.

```mermaid
flowchart TD
    A["Coworker usage"] --> B{"User eligibility & plan"}
    B --> C["Seat / eligible trial"]
    B --> D["Usage-based"]
    C --> E["Included direct activity"]
    D --> F["Metered direct activity"]
    A --> G["Delegation / ingestion"]
    G --> H["Separate billing terms"]
```

### Assignment diagnostics

Dedicated Coworker and other eligible Agentforce seats have distinct permissions. The extension uses authorized Core SOQL to look for Coworker access group assignments, Unmetered User Based AI permission set license and permission set, and the dedicated Coworker Unmetered User permission set. Missing query results mean coverage is unavailable; a missing permission is not proof the user purchased a seat or incurred an incorrect charge. Current assignment evidence does not reconstruct historical license status. The extension does not automatically detect contract entitlements, trial status or pricing changes.

### Pilot scenario

Enter the observed days, number of seats, assumed monthly seat USD price and negotiated USD per FC. The extension projects selected direct Coworker usage tiers (including supported Slack tiers) from explicit metered and seat-equivalent evidence; it does not price every possible feature, delegation, Data 360 activity, unclassified event, trial or legacy entitlement.

```text
30-day equivalent = (observed supported metered FC + seat-equivalent FC) × 30 / observed days
Usage scenario USD = 30-day equivalent × assumed USD per FC
Seat scenario USD = seats × assumed monthly USD per seat
```

Example: 20,000 supported FC equivalents over 15 days gives 40,000 projected equivalents. With a hypothetical USD 0.005/FC this is USD 200 for the usage scenario. Compare with manually entered seat terms; this is not a quote, full cost projection or realized savings.

## 3. Investigate delegation in Unified Timeline

| Evidence state | Meaning |
|---|---|
| Explicit payload ID | A child-session reference is found in a recognized payload field and checked against available session evidence |
| Inferred | A uniquely matching loaded target, normalized query and bounded timestamp window produces a candidate link |
| Ambiguous or candidate only | More than one candidate or query evidence unavailable/different; do not attribute child cost |
| No loaded match / insufficient payload | Hydrate approved target session data if available, or leave unresolved |

The matching implementation is conservative: inferred matching requires a known matching user and rejects known reporting-org conflicts; explicit IDs also reject known user or org conflicts; query comparison uses whitespace-normalized, case-insensitive text; inferred candidates start from five seconds before the hand-off up to 120 seconds after the recorded end (or start if missing). Uniqueness is limited to **loaded** sessions. These are heuristics, not Salesforce parent/child IDs. See [data model documentation](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html).

When Wallet rows carry a matching session/request reference and reporting org, the timeline shows separate Data 360 usage evidence. Amounts use explicit values or recorded usage and multiplier when available. No correlation based only on agent name or time. Missing evidence is not zero consumption. Open the child session for its detail; totals are not added to the parent merely because a possible association exists.

## 4. Pilot evaluation checklist

- Agree success criteria, approval, eligible population, scope and reporting period.
- Use native reports to establish baseline usage and Wallet consumption.
- Review Coworker-enabled observed users, repeated usage, available feedback, Skill counts and delegation paths.
- Separate human prompt count, native queries, LLM calls and billing events; these are not interchangeable.
- Export approved recognized prompts or conversation pairs with best-effort masking, manually review the export, then use only an approved analysis service if needed.
- Correlate findings with sampled quality and business outcomes; raw usage cannot prove productivity or user performance.
- Review estimated metering and separate Data 360 activity; reconcile with current contract and official sources.

## 5. Limitations

No automatic contract/seat pricing or trial detection, no dedicated CLT/HXL or Quick Pages diagnostics. The actual browser and live Salesforce candidate remain to be tested. Telemetry can be partial or delayed. The tool does not invoke AI models or change permissions, licenses, source records or Wallet entitlements.

[Calculation guide](CALCULATION_GUIDE.md) · [Privacy](PRIVACY.md) · [Terms](TERMS.md) · [Current candidate validation](VALIDATION_1.0.8.md) · [Historical v1.0.7 validation](VALIDATION_1.0.7.md)

## 5. Pilot review and offline support (retained from v1.0.7)

The execution scorecard counts distinct identifiable observed users across Coworker query and usage sources. Observed queries/results are deduplicated by available identifiers and conflicting query-to-session links are not assumed. Skill opportunities are exact repeated normalized query-text groups, not semantic topic clustering or automatically generated Skills. Text is hidden by default; review any optional masked preview before sharing. Only recorded durations are used. The direct-usage scenario operates on supported classified usage rows; it does not certify fees.

Offline: all of this local analysis works with sufficient approved extracts; the current assignment/entitlement snapshot, assignment-based review candidates, live Wallet balances and missing-payload hydration require Online mode. See [Offline support](OFFLINE_SUPPORT.md).
