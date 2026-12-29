# AI Trace & Credit Inspector (Beta)

**Don't just measure AI consumption. Understand AI adoption, execution and business value.**

[![Install on Chrome](https://img.shields.io/badge/Chrome%20Web%20Store-Install%20free-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip)
![Release documentation](https://img.shields.io/badge/documentation-v1.0.13-blue)
![Manifest](https://img.shields.io/badge/Manifest-V3-green)
![Processing](https://img.shields.io/badge/processing-local%20browser-teal)
[![Feedback](https://img.shields.io/badge/feedback-GitHub%20Issues-orange)](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues)

A free, independent, read-only Chrome extension for authorized Salesforce developers, administrators, architects and AI pilot teams. Investigate **Agentforce and Agentforce Coworker** using the Salesforce session, usage, audit and consumption records already available in your organization.

**Developed and maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/).**

> **Free · Local browser RAM processing · No developer backend · No tracking · No AI inference or training on customer data.**
>
> This repository contains documentation and feedback resources, not the full extension source. The screenshots below show the v1.0.13 package using synthetic offline data. They are illustrative, not customer records or measured business results. Check the Chrome Web Store for the currently published version.

[Install](#getting-started) · [Key differentiators](#what-makes-it-different) · [Coworker](#1-coworker-skill-intelligence--pilot-evaluation) · [Consumption](#3-unmetered-usage--flex-credit-consumption) · [Debugging](#4-prompt-batch--background-ai-diagnostics) · [Learning](#6-learn-agentforce-with-interactive-diagrams) · [Privacy](#privacy--security) · [Limitations](#important-limitations) · [Documentation](#documentation--feedback)

## What makes it different?

Salesforce provides Digital Wallet, native Coworker Insights, Sessions & Intents, Einstein Trust Layer and Data 360 reporting. These are important starting points. However, connecting the data to answer detailed operational questions can require custom queries, joins, transforms or manual trace inspection.

The Inspector brings these investigations together in one workspace.

| The question | What the Inspector adds |
| --- | --- |
| **Which Coworker Skills are actually used, and by whom?** | Skill rankings, user × Skill matrix, daily/weekly adoption and observed efficiency. |
| **Who used Coworker to create or update CRM records?** | Trace-based create/update candidates, record identifiers, confirmation evidence, reported outcomes and agent delegation. |
| **How much AI usage is seat-based and not billed as Flex Credits?** | Separate metered, unmetered and excluded classifications, period trends and hypothetical credit equivalents. |
| **Why are tokens being consumed when users aren't chatting?** | Sessionless and background gateway calls, including Prompt Batch, broken down by feature and attribution. |
| **No TEUE data in an SDO, Sandbox or Trial?** | Clearly labeled estimates from available Salesforce AI usage and session traces; TEUE analysis when records exist. |
| **What happened inside an Agentforce session?** | Unified timeline, topic graph, Sub-Agent playback, execution map and variable/LLM payload inspection. |
| **Did the Trust Layer mask sensitive data?** | Side-by-side original and masked content, feedback and content-quality signals for manual review. |
| **How do I learn or investigate without live queries?** | Interactive ERDs, Learn Mode, Builder Trace JSON and offline CSV/TSV analysis. |

These are **workflow differentiators**, not claims that Salesforce cannot expose the underlying records. Salesforce documents native [Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-insights-view.html), including adoption and feedback, and [Data 360 queries for Skill runs and hand-offs](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html). The Inspector provides prepared analyses over those authorized records without requiring users to assemble each report themselves.

---

## 1. Coworker Skill Intelligence & pilot evaluation

**10,000 pilot prompts — but what are users actually asking?**

**Created dozens of Skills — which are gaining adoption, and which have no observed usage?**

- Review most-used Skills, unique users, observed runs, weekly trends and repeat usage.
- Filter by UTC date range, user, Skill and trend interval.
- Compare adoption across users using the **User × Skill matrix**.
- Inspect explicit invocation evidence, including `use_skill` step payloads with `actionInput.developer_name`.
- Explore Skill portfolio, observed execution efficiency, version comparison and invocation mode when recorded.
- Optionally load visible `AiSkill` catalogue metadata, version/share information and permission-set evidence in authorized compatible orgs (API v67+; field availability varies).
- Replay expected regression scenarios against loaded traces using a local JSON test definition. This is evidence checking, not live agent execution or semantic evaluation.
- Export filtered summary and execution CSV reports.

![Coworker Skill Intelligence — synthetic adoption trends and rankings](screenshots/01-coworker-skill-adoption.png)

### Weekly Skill adoption

![Weekly Skill invocations and distinct observed users](screenshots/15-weekly-skill-adoption.png)

### User × Skill adoption matrix

![User by Skill matrix with synthetic invocation counts](screenshots/02-user-skill-matrix.png)

**Pilot workflow:** Define a cohort and success criteria, compare weekly adoption, review common requests, and inspect representative successes/failures. Export recognized user-role prompts (optional best-effort PII masking) or chronological prompts and responses for approved reviews. If your organization permits using an enterprise LLM, independently review and approve the exported content before sharing it to identify recurring business themes, training needs and candidates for reusable Skills. The extension itself performs no semantic LLM analysis.

**Coverage matters:** Online, use **Get all skill insights** to retrieve missing Skill evidence across the loaded Coworker session headers, and **Refresh local** to rebuild reports using already-loaded data. The action scan is bounded by the selected source scope and returned records. A Skill absent from the loaded traces is not proof that nobody used it; catalogue access is not proof of effective access. Reviewing trace evidence does not establish business value or employee performance.

## 2. Coworker CRM actions & agent delegation

**Coworker updated a record, but Last Modified By shows the user. How do you investigate Coworker's involvement?**

Find observed create/update candidates from available STDM steps and tool payloads. Filter out read-only queries, then inspect users, target objects, recorded record references, action outcomes and source sessions. Where a trace contains explicit proposal/confirmation information, examine the lifecycle without treating a request as a confirmed write.

![Coworker CRM action dashboard — create and update candidates](screenshots/03-coworker-crm-actions.png)

<details>
<summary>Drill down to execution evidence</summary>

![CRM action execution explorer with synthetic record evidence](screenshots/04-crm-action-evidence.png)

</details>

### Agent delegation and routing

**Which specialist agents were called, by whom, and where did hand-offs fail?**

Inspect delegation targets, adoption, measured durations (where available), recorded errors, user/agent relationships and the original session. Advanced analysis supports Skill-to-agent associations when trace evidence is available.

![Agent delegation analytics and observed hand-offs](screenshots/05-agent-delegation.png)

In live mode, select **Get all action insights** to search missing action evidence across the loaded Coworker session headers. Use **Fetch missing payloads** for known action IDs where available. Local refresh reuses evidence rather than querying again.

> CRM create/update candidates and delegation evidence are not a database write audit or an authoritative account of committed transactions. Record IDs, success/error states, confirmation, and attribution depend on the content of the source logs. Verify against the actual records and your approved audit mechanisms.

## 3. Unmetered usage & Flex Credit consumption

**Digital Wallet tracks consumption. How do you investigate the daily AI usage covered by seats, or distinguish it from platform exclusions?**

### Daily, weekly and monthly usage trends

Compare metered credit estimates and unmetered equivalents across the selected period. Switch between chart, ledger and split views; export the underlying period dataset. Drill into features, agents, actions and skip reasons to investigate non-billed usage.

![Daily Flex Credit chart contrasting metered estimates and unmetered equivalents](screenshots/06-daily-metered-unmetered.png)

<details>
<summary>Explore the unmetered and skipped usage breakdown</summary>

![Unmetered and skipped usage breakdown](screenshots/07-unmetered-usage-breakdown.png)

</details>

| Category | Interpretation |
| --- | --- |
| Metered | Observed metered usage; compare estimated quantities/costs with official recorded consumption. |
| Seat-based unmetered | Usage identified by supported non-metered seat-related evidence. Credit equivalents are hypothetical, not invoiced charges or cash savings. |
| Platform-excluded | Usage excluded by recognized platform metering conditions, distinct from seat entitlement. |
| Unclassified / unverified | Insufficient evidence for a reliable billing classification or attribution. |

### Agentforce with TEUE / Digital Wallet

Use available Tenant Enriched Usage Event (TEUE) consumption records and THEC hourly consumption aggregates for reconciliation. Retain distinctions between record-based totals, estimated usage and unmatched evidence; do not add overlapping sources together. The workspace supports selected Production/Sandbox comparisons where authorized. Rates & Multipliers and the isolated Action Cost Estimator provide configurable planning scenarios.

![Digital Wallet reconciliation with synthetic TEUE/THEC evidence](screenshots/09-teue-reconciliation.png)

### SDO, Sandbox and Trial orgs without TEUE

No consumption logs? The Inspector can calculate **approximate** Flex Credit quantities and cost equivalents using the available Salesforce AI usage and session/trace evidence and applicable local rate assumptions. Look for the estimate indicator (`~`) and review the source/coverage. Gateway-only estimates cannot establish metered status. If the source data needed for a metric is absent, it cannot be reconstructed reliably.

![Local estimated consumption dashboard, with TEUE and THEC sample files excluded](screenshots/16-no-teue-estimation.png)

*Offline example with both wallet files omitted; the interface retains its default Production rate setting. This illustrates the estimation workflow, not actual SDO consumption.*

These values are not official billing or contractual entitlements. Verify estimates, rates, usage classifications and any recorded TEUE figures against the applicable Digital Wallet and invoices. Unmetered AI does **not** mean all related Data 360 services are free.

See the [Calculation guide](CALCULATION_GUIDE.md), [official metering guidance](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_metering_logic.htm&language=en_US&type=5) and [Agentforce pricing](https://www.salesforce.com/agentforce/pricing/).

## 4. Prompt Batch & background AI diagnostics

**Nobody is chatting — so what is consuming tokens?**

Background & Sessionless AI Calls exposes available gateway requests without a mapped interactive session, including `PromptTemplateBatch`, `copilot-p13n`, Prompt Builder previews and other background features where identifiable.

- Feature-level request counts, LLM token usage and credit attribution where evidence supports it.
- User, feature, metering and date sorting filters.
- Inspect individual requests and responses when available.
- Export selected feature evidence for approved troubleshooting.
- Distinguish estimated, unverified and ledger-attributed quantities.

![Prompt Batch feature filter with synthetic sessionless gateway requests](screenshots/08-prompt-batch-diagnostics.png)

An unmapped request is not proof of a scheduled batch or unauthorized activity. Feature names and trace coverage determine what can be identified; this is not a batch-job administration console.

## 5. Agentforce debugging & AI governance

**Still switching between session traces, audit records and multiple DMOs to explain an incorrect response?**

Reconstruct a chronological Unified Timeline from loaded STDM, gateway and audit data. Inspect user/agent messages, action and tool names, action inputs/outputs, LLM traces, topic transitions, durations and recorded errors. Follow recorded events through Session Architecture and jump back to the corresponding timeline event.

![Interactive Session Architecture and playback map](screenshots/12-session-architecture.png)

<details>
<summary>Show the execution swimlane and playback controls</summary>

![Interactive execution map — user message, guardrail, Skill, delegation and response](screenshots/18-execution-map.png)

</details>

### Topic Flow & Playback

Investigate observed transitions, repeated paths, possible loops and bottlenecks. Review the event order and available variable differences before drawing conclusions.

![Recorded topic flow and playback](screenshots/13-topic-flow.png)

### Trust Layer verification & feedback

**How do you demonstrate whether the Trust Layer masked sensitive data as expected?**

Compare original and masked prompts/responses when both are present. Review potential masking gaps, toxicity/content-quality information, guardrail-related evidence and feedback. Optional export masking is best-effort; it does not constitute anonymization, automated compliance certification or a replacement for security controls.

![Original vs. masked prompt comparison using a fictional email address](screenshots/17-trust-layer-mask-comparison.png)

### User-level prompt review

Inspect recognized user-role prompts and chronological response evidence with user and cohort filtering. Resolve user IDs to names where authorized directory records are available.

![User utilization and prompt export controls](screenshots/14-pilot-prompt-exports.png)

## 6. Learn Agentforce with interactive diagrams

**New to Agentforce, STDM or Data 360? Understand how the records relate before writing queries.**

Use Learn Mode and contextual guidance, interactive Entity Relationship Diagrams (ERDs), AI metadata and the execution pipeline. Zoom, pan, inspect relationships and open the detail drawer.

![Execution pipeline diagram](screenshots/10-execution-pipeline.png)

<details>
<summary>Explore the interactive ERD</summary>

![Interactive ERD for Agentforce and consumption telemetry](screenshots/11-interactive-erd.png)

</details>

Diagrams are illustrative data relationships with available counts, not a verified deployment architecture. **Offline Builder Trace JSON analysis** and approved CSV/TSV imports run without live Data 360 queries. Useful for learning in SDOs and sandboxes, reproducible debugging and reviewing previously exported traces.

## Getting started

1. [Install AI Trace & Credit Inspector from the Chrome Web Store](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip).
2. Obtain organizational approval and read the [Terms](TERMS.md), [Privacy Policy](PRIVACY.md) and [Security guidance](SECURITY.md).
3. **Online:** open your authorized Salesforce org, launch the extension, select the org, Data Space, narrow date/user scope and relevant data layers. Review readiness, configured rates, source coverage and query costs before fetching.
4. **Offline:** import approved CSV/TSV extracts (the repository's [demo-data](demo-data/) directory contains sample files), or open Builder Trace JSON. No live Data 360 queries are needed for local analysis.
5. Start with the workspace overview, then choose Coworker Insights, Sessions, Burn & Analytics, or another relevant dashboard. Use Learn Mode for contextual guidance. Load more detail only when necessary.

### Enable native Coworker Insights and tracing

Salesforce documents Coworker Insights as normally activated with Coworker, with Einstein Audit and Feedback Data enabled. In authorized compatible orgs, go to **Setup → Agentforce Coworker → Insights**; if Insights is off, turn it on. Consult the official setup guidance for current editions, admin permissions and telemetry prerequisites. The Inspector complements native Insights and does not enable it or change org settings.

- [Monitor Coworker metrics](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-monitor-home.html)
- [View or enable Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-insights-view.html)
- [Manage Coworker user access](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html)
- [Query Coworker usage and Skill runs](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html)
- [AiSkill object reference](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-aiskill.html)

For Agentforce session tracing, enable the applicable tracing/audit features according to your org's Salesforce documentation and licensing. The extension cannot display telemetry that was not collected, made available or authorized.

## Data 360 consumption & query efficiency

Investigate loaded Data Services credit and storage records, object coverage and daily consumption spikes where available. These are distinct from Flex Credits and must be reconciled with official Data 360 consumption reporting.


- Schema/column discovery and scoped requests.
- Date, user, Data Space and layer filtering.
- In-memory query and trace reuse, bounded batch retrieval and lazy loading of heavy payloads.
- Targeted Skill and action evidence scans; missing-payload fetches for already identified steps.
- Core SOQL for supported identity and metadata lookups rather than additional Data 360 queries where possible.
- Local filtering, charting and report refresh without repeat Salesforce requests.
- Offline analysis with no live Data 360 queries.

These measures aim to avoid unnecessary requests; they do not guarantee credit savings. Live queries may consume Data 360 credits. Monitor actual consumption and coverage; use full-scope fetching only if required.

## Privacy & security

| Design | Scope |
| --- | --- |
| Local analysis | Data is processed in browser memory; no developer-operated analytics backend. |
| Read-only | Query and inspection workflows; no CRM write or agent execution capability in the extension. |
| Authorized access | Live mode uses the selected Salesforce browser session and authenticated HTTPS requests. Use only where organizational policy and platform terms permit this method. |
| No tracking or AI training | No developer tracking, external AI inference or training on customer data. |
| User-controlled exports | Explicit local exports; optional heuristic masking, not a guarantee of de-identification. |
| Offline option | Import approved data and inspect it locally without live Data 360 requests. |

Salesforce API requests still leave the browser for the selected Salesforce services. Browser-managed extension updates and external documentation links are separate actions. Exported files persist wherever users save them; protect them according to policy. Do not use for surveillance or unauthorized user monitoring.

See [Privacy](PRIVACY.md), [Security](SECURITY.md) and [Terms](TERMS.md). Report suspected security issues privately according to SECURITY.md; never post session cookies, customer prompts or unredacted customer traces in public issues.

## Important limitations

- Independent, experimental community tool; not affiliated with, endorsed or supported by Salesforce, Inc. Not a substitute for official observability or billing.
- Data availability varies by edition, telemetry configuration, permissions, API version, date ranges, row caps, trace completeness and org schema.
- Trace joins, action classification, masking and estimates require independent review. Missing records are not zero activity. Session attribution is not proof of causation, transaction commitment, cost or business outcomes.
- User-role extraction and masking are heuristic. Review and obtain separate authorization before exporting or sharing content to any third-party tool.
- Use current contract terms and official Digital Wallet/invoices for billed amounts. See [Calculation guide](CALCULATION_GUIDE.md).
- No warranty or independent compliance certification. Obtain organizational approval and follow applicable Salesforce/API terms.

## Documentation & feedback

| Resource | Purpose |
| --- | --- |
| [Calculation guide](CALCULATION_GUIDE.md) | Consumption rules and estimate assumptions |
| [Changelog](CHANGELOG.md) | Release history |
| [Privacy policy](PRIVACY.md) | Data handling and permissions |
| [Security](SECURITY.md) | Responsible disclosure |
| [User agreement](TERMS.md) | Terms of use and limitations |
| [References](REFERENCES.md) | Salesforce documentation and source provenance |
| [Third-party notices](THIRD_PARTY_NOTICES.md) | Attribution |
| [Repository license](LICENSE) | MIT license for covered materials |
| [Sample data](demo-data/) | Offline practice |
| [GitHub issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues) | Feature ideas and non-sensitive bug reports |

**What is the hardest AI observability question you face today?** Feedback from architects, developers, administrators and pilot teams is welcome. Share your challenges, reproduction steps and sanitized examples.

**Try it in your SDO or Sandbox. Let's learn, experiment and build together.**

[Get the free Chrome extension](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip)
