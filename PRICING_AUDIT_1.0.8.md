# Pricing audit & assumptions — v1.0.8
Research note dated 22 December 2026; package-scope correction dated 23 December 2026. This is a local observability extension, not a billing system or a contract quote. The cited external pricing research is preserved from the supplied audit and has not been independently reverified in this package review.

**Package status:** The local action-cost scenario and optional session billing-evidence UI are integrated in Rates & Multipliers. The core billing engine remains identical to v1.0.7. Scenario inputs never modify the canonical ledger, rate register or Wallet. See [validation](VALIDATION_1.0.8.md).

## Critical finding: two different action-counting policies

The current [Salesforce Flex Credits Billable Usage Types](https://help.salesforce.com/s/articleView?id=ai.usage_flex_credits.htm&language=en_US&type=5) explains that standard and custom text actions generally count once per execution regardless of token count, while advising readers to consult individual feature documentation for exceptions. Nonbillable utilities such as topic transitions, variable assignment and escalation must not be interpreted as charged actions.

The [Guided Shopping documentation](https://help.salesforce.com/s/articleView?id=commerce.comm_agent_guided_shopping_considerations.htm&language=en_US&type=5) and [Salesforce partner FAQ](https://partners.salesforce.com/pdx/s/learn/article/agentforce-is-oem-ready-the-launchpad-for-the-next-generation-of-ai-native-compa-MCVI4JMADJDZEXXKX3TZIWIMNOOQ?language=en_US) describe the 10K policy for applicable actions; the latter excludes reasoning tokens and describes BYO-LLM as one action. These descriptions are not a universal rule for every feature.

**Decision:** honor recorded DMO units, including zero; never recompute them. Retain the existing single-action fallback for quantity-less rows so unknown eligibility and aggregate Gateway token counts cannot manufacture billed consumption. Do not treat STDM steps as billed actions. The estimator compares both rules in **Rates & Multipliers → Action Cost Estimator** using manually supplied eligible tokens **per action execution**, not aggregate session tokens. This is a scenario, not a modification to billing totals, DMO quantities, Wallet reconciliation or exports. Mixed token sizes should be modeled separately. A recorded quantity above one is not proof of an overflow.

| Eligible tokens per action | Flat policy units | Applicable 10K units | Production FC (10K) | Sandbox FC (10K) |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 20 | 16 |
| 10,000 | 1 | 1 | 20 | 16 |
| 10,001 | 1 | 2 | 40 | 32 |
| 20,000 | 1 | 2 | 40 | 32 |
| 20,001 | 1 | 3 | 60 | 48 |

Rates assume the published base text-action rates, before contract overrides or entitlements. The [November 2026 rate card](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/assets/pdf/agentforce/Flex-Credits-Rate-Card-11.3.2026.pdf) confirms 20/16 for standard and custom actions, 30/24 for voice actions, 2/2 for Starter and Basic prompts, 4/4 for Standard, 16/16 for Advanced, 400/0 for listed Help Agent/IT and HR Employee Agent resolutions. [Generative AI billing](https://help.salesforce.com/s/articleView?id=generative_ai_usage.htm&language=en_US&type=5) distinguishes native unit measurement from credit conversion. Scratch orgs qualify for pre-production multipliers according to the rate card; not all trials, SDOs or orgs necessarily have identical contract terms. The extension's configured environment remains the user's responsibility.

## Coworker and independently delegated agents

[Official Coworker billing considerations](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations) distinguish licenses, usage-based access, and the trial. Native CRM/Slack/federated queries and skills can be included or use prompt tiers (or legacy Einstein Requests). Delegated agent activity follows the delegated agent's own terms; Data 360 ingestion/indexing may be charged even during the trial. [Coworker data documentation](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html) explains that linked delegated-session evidence can be missing. This release preserves existing metering classifications and 2K prompt calculation/cache handling. It does not turn 11 observed tool steps or 5 Gateway calls into 11 or 5 chargeable action units. Unmetered equals hypothetical exposure, not realized cash savings.

## Comparison with supplied calculators

| Reference | Useful planning concepts reviewed | v1.0.8 outcome / remaining gap |
|---|---|---|
| [CalculateForce](https://calculateforce.com/agentforce) | Actions, unit-price and annual cost comparisons, workflow cost, contracted-rate vs list rate, purchase model and ROI | Available: monthly/annual cost and contract-rate-aware action scenario. Existing inspector has rate register, actual trace evidence & Wallet reconciliation. No contract upload, commitment/overage scenario or ROI profitability model in this release. |
| [Sirocco](https://www.siroccogroup.com/resources/flex-credit-calculator/) | Variable long-action share, multiple agents, term growth, confidence ranges, purchase packs, grounding | Available: per-execution 10K boundary comparison and retries. Mixed distributions require separate scenarios; future multi-agent forecast and growth/range modeling. Do not apply its long-action assumption universally. |
| [ForceFolks](https://forcefolks.com/agentforce-pricing/) | Conversation versus Flex, seat/access/allowance comparison, voice workload | Existing Coworker seat scenario retained. Alternative conversation and access-fee quotes need explicit eligibility and contractual prices. Never add alternative pricing models together. |
| [GAT Solutions](https://www.gatechsolutionsllc.com/tools/flex-credit-calculator#calculator) | Workload-to-action math, testing/retry overhead, production vs sandbox, voice/prompts | Available: retry and environment selection for text actions; original voice and prompt ledger rates retained. Combined multi-environment planning and heterogeneous workload forecasts remain outside this update. |
| [Codleo](https://www.codleo.ai/blog/salesforce-agentforce-pricing) | Licensing, outcomes, Data 360, operational costs | Distinct metering/exclusion categories already present. Implementation cost, storage, licensing, integration, tax and total cost of ownership are not inferable from STDM; do not include them in estimated FC. |

## Further gaps & risks for a later schema-focused release

- New rate-card products (e.g., Leads Worked, speech foundations, alternative voice minutes, Headless Platform Interactions with unpublished multiplier, and personalization) require validated usage codes and native quantities before pricing. The current extension is not an exhaustive multi-product bill calculator. No invented multiplier, unit conversion or broad heuristic mapping is added in v1.0.8. Existing gateway fallback classification is heuristic and may misclassify product-specific features; use confirmed DMO quantities and org multipliers instead.
- The Gateway estimate can miss actions without Gateway requests, and a shared request may represent multiple executions. Eligible action-only tokens excluding reasoning, per-execution grouping, BYO-LLM and product/contract-specific policy are not reliably present in existing extracts; never infer them from full request/session totals.
- Timing, source coverage, conflicting multiplier records, exact delegation mapping and contract license eligibility remain uncertain. Reconcile against Digital Wallet and the contract rather than claiming invoice accuracy.
- Native SVG architecture and execution map are retained; no GSAP CDN, no new canvas dependency or external runtime. The map is a timeline snapshot rather than a live stream.

The scenario calculator runs locally before any import; optional billing evidence uses loaded extracts. Observed STDM step counts may be copied only as a manual scenario assumption, not evidence of billed executions. Session Explorer now has three top-level tabs, including the redesigned Session Architecture with nested deep dives; its core ledger logic remains unchanged. Refresh, live org discovery, permission/entitlement checks and missing-payload retrieval require authorized online access. See OFFLINE_SUPPORT.md.
