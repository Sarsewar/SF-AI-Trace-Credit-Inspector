# AI Trace & Credit Inspector (Beta)

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install-blue)](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip)
[![Release candidate](https://img.shields.io/badge/candidate-v1.0.6-orange)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Issues](https://img.shields.io/badge/support-GitHub%20Issues-blue)](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues)

**Understand what happens behind Agentforce and Coworker — one session, one user and one execution at a time.**

AI Trace & Credit Inspector is a free, independent, experimental Chrome developer utility for authorized Salesforce administrators, architects, developers and pilot teams. It connects available telemetry into readable investigation views and helps teams learn how agent execution, usage classification and governance evidence work.

**Release status:** v1.0.6 is a test candidate built from v1.0.5. Check the version actually installed in Chrome. New v1.0.6 features are not a claim that they are already published in the Chrome Web Store. The original v1.0.5 workspace design is retained.

Developed by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/). This public repository hosts documentation, synthetic examples, screenshots and issue tracking, not the complete extension source or installable bundle.

> **Responsible use:** Obtain organizational approval before connecting to an org or analyzing/exporting records. Results are incomplete or experimental when telemetry is missing. This is not official billing, independent security certification or a substitute for native reporting. Verify material conclusions against Salesforce, your contract, Digital Wallet and invoices. Live queries may incur Data 360 service charges.

## Why use it alongside native Salesforce tools?

| Practical question | What the extension helps you investigate |
|---|---|
| What are users actually asking Coworker? | Extract recognized human prompts, review adoption and feedback, compare user/cohort activity, and optionally export reviewed prompt samples for topic clustering in an approved service. |
| How do I review a user's conversation? | Resolve available user names and reconstruct related session messages, steps and gateway records; export paired prompt/response history where recorded. |
| Where did a Coworker request go? | Inspect enterprise search, Skill execution and agent hand-offs in the Unified Timeline (v1.0.6). |
| Is this usage covered by a seat, or metered? | Compare observed metering categories and hypothetical credit equivalents; review current assignment evidence and model pilot scenarios (v1.0.6). |
| Why did a background process consume tokens? | Investigate sessionless calls, Prompt Builder previews, batch jobs, Flow/Apex-related execution and evaluations when source telemetry exposes them. |
| Did an agent repeatedly retry or switch topics? | Explore Topic Flow, bottleneck diagnostics, step playback, variable diffs and structured payloads. |
| What masking evidence is available? | Compare original and masked values where both are captured, review toxicity signals and feedback. Missing data or a successful mask is not proof of complete protection. |
| How can I learn/debug in an SDO or sandbox? | Use architecture ERDs, guided learning, local Builder/DX trace analysis and clearly labeled credit estimates without relying on complete Wallet data. |

Salesforce already provides native adoption, sessions, Trust Layer and Digital Wallet capabilities. The extension complements those tools by assembling investigation evidence locally; it does not claim to replace their authoritative records or provide a more accurate billing statement.

## What's new in v1.0.6

### Coworker execution and licensing

- Visual reference for dedicated Coworker seats, other eligible Agentforce seats, usage-based billing and the 30-day trial.
- Compare distinct observed Coworker users with currently assigned access. Review the different unmetered assignment pathways and potentially unexpected metered events; current permissions do not establish historical entitlement or erroneous charges.
- Inspect recorded `use_skill`, `enterprise_search` and `delegate_to_agent` steps.
- Explore available Skill names, run counts, errors and mean recorded durations.
- Compare direct usage-equivalent and seat-cost scenarios using manually entered cohort and contract assumptions. Excludes known unrelated consumption; not a purchasing recommendation.

```mermaid
flowchart TD
    A["Employee prompt"] --> B["Coworker Search Agent"]
    B --> C["Enterprise search / Skills"]
    B --> D["Delegated agent"]
    C --> E["Direct usage evidence"]
    D --> F["Separate child session"]
    F --> G["Agent-specific usage evidence"]
    E --> H["Unified Timeline"]
    G --> H
```

### Unified Timeline and Data 360 evidence

A recorded hand-off can open an explicitly referenced child session or a uniquely inferred match using the target, normalized query and bounded timing evidence. Ambiguous or incomplete candidates remain unassigned. Salesforce's [Coworker data documentation](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html) describes why delegated sessions require separate investigation.

Data 360 Wallet rows are shown as correlated only when a matching request/session identifier and known reporting org are available. Agent names, feature labels and timestamps alone do not establish billing attribution. Parent and child estimates remain separate; the extension never adds the displayed child estimate to the parent. Data Services Credits are not combined with Flex Credits, storage or legacy Einstein Requests in the dedicated Data Cloud dashboard.

See [Coworker Execution & Licensing Guide](COWORKER_GUIDE.md) and [Calculation Guide](CALCULATION_GUIDE.md).

## Existing features retained

- **Online and offline:** authorized read/query API access; approved CSV/TSV extracts; SQL/SOQL query pack, metadata discovery, in-memory caches and lazy session hydration.
- **Financial context:** separate Wallet balances, filtered THEC/TEUE reconciliation, six local metering categories, contract-rate and multiplier register, daily/weekly/monthly trends and calculation audit exports.
- **Coworker adoption:** surface breakdown, recognized user prompts, engagement, feedback, usage attribution and user/cohort/week exports.
- **Governance:** role-aware extraction, best-effort local masking, available original/masked comparison, structured trace inspection and user-controlled exports.
- **Learning and debugging:** interactive architecture ERDs, existing Learn Mode and Calm UI, Topic Flow and Playback, variable diffs, expandable JSON/YAML and offline Builder Trace Analyzer.
- **Workspace:** original navigation, custom themes and collapsible sections. v1.0.6 does not introduce a separate Visual Lab.

## Getting started

1. Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip). For an authorized candidate build, extract the maintainer-provided ZIP and load the folder through Chrome's developer-mode extension page.
2. Select **Online** only if browser-session API access is approved by Salesforce and your organization; otherwise use the offline workspace with approved files. Read and acknowledge [Terms](TERMS.md).
3. Connect to the permitted org, choose its Data Space, review readiness, scope the date/user filters, select the relevant data layers, and confirm the local rate before fetching.
4. Start with official adoption and billing reports. In the extension use **Coworker Insights** for pilot and licensing context; **Session Explorer** to hydrate selected traces; **Background Calls** for sessionless records.
5. Validate coverage and sources in **System Diagnostics** and **Calculation Audit** before exporting or reporting. Unknown values and missing records do not establish zero activity.

### Navigation at a glance

| View | Use it for |
|---|---|
| Home / System Overview | Setup, readiness, Wallet balances and source comparisons |
| Flex Credits & Cost / Burn & Analytics | Estimated consumption, metering categories and trends |
| Data Cloud Features | Recognized Data Services Credit records and daily spikes |
| Rates & Multipliers | Review/edit local contract assumptions and inspect multiplier sources |
| Coworker Insights | Adoption, user engagement, license evidence, execution scorecard and scenario comparison |
| User Utilization | User/cohort/week investigation and recognized prompt/response exports |
| Session Explorer | Unified Timeline, Topic Flow, waterfall, prompt architecture and payload inspection |
| STDM & Guardrails / Background Calls | Errors, guardrails, feedback and available sessionless AI activity |
| Data Model & ERDs | Explore execution and data relationships |
| System Diagnostics / How to Use | Loaded record counts, linkage coverage, help and query pack |

## Understanding the numbers

An AI Usage DMO calculation is **an estimate**, even when its metering flag is explicit. A Wallet balance, processed hourly aggregate, granular usage event, local estimate and unmetered hypothetical equivalent are different things; do not sum them. The extension may use loaded quantities and rates or fallback blocks and multipliers where records are missing. Legacy Einstein Requests pricing is not implemented. See [Calculation Guide](CALCULATION_GUIDE.md).

### What does Overall Graph Health mean?

This currently averages gateway-to-session and message-to-session linkage rates. A displayed 8% is not a measure of AI quality or credit-estimation accuracy. Unloaded datasets currently count as 0%, and valid sessionless requests can reduce the value. Interpret it alongside loaded counts, optional layers and Query Log; it is a trace linkage indicator, not overall org health.

## Privacy and security

- No developer-operated backend or advertising/tracking service.
- Local in-memory processing; no in-extension AI inference or training on customer data.
- Live mode uses existing session credentials and read/query calls to authorized selected Salesforce environments. Permissions and host access remain unchanged in v1.0.6.
- User-initiated exports persist on disk. Review before sharing; role extraction and masking are best-effort. Obtain separate approval for any external AI analysis.
- Do not use for covert employee monitoring or unsupported individual assessments. Prefer approved aggregate metrics.

Read the [Privacy Policy](PRIVACY.md), [User Agreement](TERMS.md) and [Security guidance](SECURITY.md).

## Coverage and validation

v1.0.6 includes seven passing synthetic/targeted tests; existing tests have the same nine failures as the v1.0.5 baseline (60/69 passed in each). The tested sample's metered estimate and seat-equivalent totals did not change. Live-org and actual browser UI validation remain pending; no fixed reconciliation accuracy is claimed.

Data availability varies by org, licenses, logging settings, Data Space, API/schema versions and query caps. A saved/exported transcript does not guarantee full history; masked generated response text may be unavailable. Automatic contract or trial detection, dedicated Quick Pages diagnostics, CLT/HXL rendering and legacy Einstein Requests pricing are not provided.

See [Validation notes](VALIDATION_1.0.6.md) and [Changelog](CHANGELOG.md).

## Documentation and support

[Existing screenshots](screenshots/) · [Synthetic demo data](demo-data/) (examples may represent earlier releases; check the installed version).

- [Coworker execution, licensing and pilot guide](COWORKER_GUIDE.md)
- [Calculation guide](CALCULATION_GUIDE.md)
- [References and official documentation](REFERENCES.md)
- [Changelog](CHANGELOG.md)
- [Chrome Web Store description](STORE_LISTING.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

Report reproducible defects or suggestions through [GitHub Issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues). Include version, affected view, environment, approved synthetic reproduction and expected/actual behavior. Do not upload real session IDs, customer data, prompts, tokens, cookies or private logs. Security concerns should be reported privately.

## License and attribution

The [MIT license](LICENSE) applies to covered distributed materials. All third-party marks belong to their respective owners. AI Trace & Credit Inspector is an independent community project, not affiliated with, endorsed, sponsored or officially supported by Salesforce. Provided as-is, subject to applicable law.
