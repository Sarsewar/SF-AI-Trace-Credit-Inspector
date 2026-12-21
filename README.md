# AI Trace & Credit Inspector (v1.0.6 Beta)

[![Beta candidate](https://img.shields.io/badge/beta%20candidate-1.0.6-orange)](CHANGELOG.md)
[![Support](https://img.shields.io/badge/support-GitHub%20Issues-orange)](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues)
[![Chrome](https://img.shields.io/badge/Chrome%20Web%20Store-Install-green)](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip)
[![Manifest](https://img.shields.io/badge/Manifest-V3-teal)](#)
![Processing](https://img.shields.io/badge/analytics-local%20browser-brightgreen)

**Developed & Maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**  
**Documentation & Issue Tracker:** [github.com/Sarsewar/SF-AI-Trace-Credit-Inspector](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector) · **Privacy Policy:** [PRIVACY.md](PRIVACY.md) · **Repository License:** [MIT License](LICENSE)

**AI Trace & Credit Inspector** is an **independent, experimental Chrome developer extension** for authorized developers, administrators, architects and technical pilot leads to inspect **Agentforce** and **Agentforce Coworker** sessions, reconcile **Flex Credits** across **Production + Sandbox** orgs, track **Coworker Insights (`afcw_*`)** telemetry and written feedback, visualize **Consumption Analytics**, explore **Live Interactive ERDs**, audit **STDM topics/steps/guardrails**, investigate **Background / Sessionless AI Calls**, and export **recognized user-role prompts with optional best-effort masking** — either **Online** directly against your logged-in org or **Offline** via local CSV/TSV uploads.

**About this repository:** This is the public documentation, feedback and issue-tracking portal. The complete extension source and installation bundle are not hosted here. The v1.0.6 Beta candidate is based on the original v1.0.5 extension. It adds Coworker execution, licensing and pilot analysis without replacing the original UI or calculation engine. Check the version actually installed in Chrome; the candidate is not claimed to be published yet. A separate source repository release may be considered after the initial feedback period; no date is promised. The MIT license applies to covered distributed materials; a Chrome package is inspectable and its recipients may exercise the applicable license rights.


**Intended audience:** Authorized Salesforce developers, architects, administrators and AI adoption teams performing approved technical investigation, pilot evaluation and hands-on SDO/Sandbox learning. No employee surveillance, cross-customer benchmarking, or replacement of official services.

**Read before use:** [User Agreement](TERMS.md) · [Privacy Policy](PRIVACY.md) · [Official documentation and reference links](REFERENCES.md) · [Security](SECURITY.md)


---

> ### ⚠️ Accuracy Warning & Independent Community Tool Disclaimer
>
> **AI Trace & Credit Inspector is an independent community tool and is NOT affiliated with, endorsed by, sponsored by, or officially supported by Salesforce, Inc.**
>
> Vibe-coded independent developer project, informed by public documentation. It uses local parsing, filtering, joins, calculations and visualizations of existing records; it does not run AI models or send data to AI inference services. This is not independently certified or a guarantee of correctness, security, licensing or legal compliance. Users must obtain organization authorization, read and accept the [User Agreement](TERMS.md), and independently verify outcomes.
>
> - **May Not Be 100% Accurate:** Metrics, Flex Credit estimates, and session attributions depend on org schema variations, query row caps, rate-card updates, and platform metering rules. **Always cross-verify credit balances, consumption, and billing figures against your official Digital Wallet and monthly billing statements/invoices.**
> - **Local analytics — no developer backend:** Analytics run in your browser without a developer-operated backend. Live mode sends authenticated HTTPS requests to Salesforce; confirmed sandbox pulls can access additional selected orgs. Exports are saved locally, and external links and browser-managed updates are separate actions.
> - **Data 360 Query Credits:** Running queries in Online Mode uses your logged-in browser session and consumes standard Data 360 query consumption where applicable, depending on your contract and query type (the extension uses metadata discovery, Core SOQL user lookups, in-memory caching and lazy loading to reduce unnecessary retrieval).
> - **No Warranty:** Provided "as is" for observability, adoption measurement, and cost-estimation workflows. See the applicable license and distribution terms.

---

## Table of Contents

1. [Why AI Trace & Credit Inspector?](#1-why-ai-trace--credit-inspector)
2. [Key Features](#2-key-features)
3. [Installation](#3-installation)
4. [Org Setup & Prerequisites](#4-org-setup--prerequisites)
5. [How to Use (Online & Offline Modes)](#5-how-to-use-online--offline-modes)
6. [Tab-by-Tab Walkthrough](#6-tab-by-tab-walkthrough)
7. [Flex Credits, Coworker Insights & Prod + Sandbox Reconciliation Logic](#7-flex-credits-coworker-insights--prod--sandbox-reconciliation-logic)
8. [Known Limitations & Platform Notes](#8-known-limitations--platform-notes)
9. [Privacy & Security Architecture](#9-privacy--security-architecture)
10. [Reporting Issues & Feedback](#10-reporting-issues--feedback)
11. [Release History & Validation](#11-release-history--validation)
12. [License & Attribution](#12-license--attribution)
13. [Public references and responsible-use documents](#13-public-references-and-responsible-use-documents)
14. [Product screenshots and synthetic demo](#14-product-screenshots-and-synthetic-demo)

---

## 🧮 How Are the Numbers Calculated?

Explore the [Developer Calculation Handbook](CALCULATION_GUIDE.md) and the [Coworker Execution & Licensing Guide](COWORKER_GUIDE.md) to understand the calculation engine and pilot-evaluation workflows behind AI Trace & Credit Inspector.

Learn how Flex Credits, metered and unmetered usage, agent action costs, Coworker licensing, Skills, delegation, Data 360 correlation, session analytics and Digital Wallet reconciliation work — with technical field mappings, diagrams, worked examples and a hands-on tutorial.

---

## 1. Why AI Trace & Credit Inspector?

**One investigation workspace for authorized Salesforce AI pilots and operations.** Salesforce already provides official tools for consumption, adoption, feedback, session tracing and Data 360 querying. Start with those authoritative sources. AI Trace & Credit Inspector is a companion for people who want to connect the available data, examine individual traces, compare locally calculated usage categories, and produce approved exports without building a custom reporting pipeline. It does not benchmark or replace Salesforce services. Available capabilities depend on the actual org, license, permissions and loaded data.

| Your operational question | Workflow in AI Trace & Credit Inspector | What to verify |
|---|---|---|
| Who is using Coworker, how often, and on which surface? | Coworker Insights joins available usage and engagement data, displays resolved user names where authorized, and provides user/cohort and trend views. | Compare to the native Insights dashboard and licensed-user population. |
| What do participants actually ask Coworker to do? | User Utilization and Session Explorer collect STDM messages marked as user plus recognized user-role blocks from gateway prompts. TXT/JSON prompt exports can be filtered by user, cohort or week. | Review role extraction: system, assistant, tool and guardrail context are intended to be excluded from user-only exports; ambiguous or nested content can still leak through or be omitted. |
| Is the pilot being adopted and helping with real work? | Combine adoption trends, repeated usage, feedback, prompt themes and session-level quality signals. | Validate representativeness, pilot objectives and a business outcome sample; volume or heuristic sophistication is not proof of value. |
| What appears metered versus unmetered? | Flex Credits & Cost and Burn & Analytics show both estimated billed and non-billed categories, including a view of unmetered/skipped usage. | Check usage flags, skip reasons, eligibility and Digital Wallet; unmetered AI does not imply all associated services are free. |
| What assumptions drive estimated cost? | Rates & Multipliers exposes the example USD per FC, environment, editable fallback tiers, loaded org multiplier records and CSV register. | Use the applicable contract, current rate card and invoice; do not treat hypothetical cost equivalents as savings realized. |
| Which requests were slow, incomplete or low quality? | Session Explorer, STDM, background calls and feedback provide trace evidence, measured durations, source coverage and interactive ERDs. | Review trace completeness, actual timestamps, thresholds, and ambiguity of joins. |
| Where did Coworker hand off my request? | **v1.0.6:** inspect recorded Skill runs, enterprise searches and agent hand-offs; navigate explicit or uniquely inferred child sessions directly from Unified Timeline. | Confirm inferred matches against the underlying session data; Salesforce does not provide a universal direct link between parent and delegated sessions. |
| Are seat assignments and pilot costs consistent with expectations? | **v1.0.6:** review current access and unmetered assignment evidence, plus scenario comparison of seat and selected direct usage-equivalent costs. | Current permissions do not establish historical eligibility or contracted seats; use approved pricing assumptions. |
| Can Data 360 consumption be tied to a session? | **v1.0.6:** inspect exact session/request Wallet references with known matching reporting organization. | Do not attribute cost solely by timing or feature; absence of an exact reference is not zero usage. |
| How can I learn and debug in an SDO or sandbox? | Guided learning, interactive ERDs, Topic Flow graphs, step playback, variable diffs and offline Builder trace JSON. | Availability varies by telemetry; local estimates are not official Wallet charges. |
| Can I work offline or reproduce the analysis? | Import approved CSV/TSV extracts, use query pack examples and export a calculation audit. | Independently check source schemas, query scope, filtering, caps and data governance. |

### Suggested Coworker pilot workflow

1. **Define success before collecting data.** Agree on the approved pilot cohort and time window, intended use cases, eligible users, repeat usage, usefulness, quality and acceptable cost. Obtain customer/employer approval for prompt review and exports. Prefer aggregate analysis; avoid employee surveillance or individual performance judgments.
2. **Start with official data.** Review [Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-insights-home.html), [Coworker adoption queries](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html) and [Digital Wallet](https://help.salesforce.com/s/articleView?id=sf.wallet_about.htm&language=en_US&type=5). Establish the baseline and the correct denominators.
3. **Fetch a narrow, approved window.** Accept the terms, select the authorized organization and Data Space, choose date/user scope and layers, then confirm the local contract-rate estimate before fetching metrics. Inspect coverage before comparing results. Never assume missing telemetry means inactivity.
4. **Study the actual user requests.** In User Utilization select the cohort or week and export the recognized human/user-role utterances. Unlike full gateway trace inspection (which can include system context, guardrail instructions, assistant messages and tools), this export is designed to focus on user text. It is heuristic, can miss or include content, and deduplicates repeated text within sessions. Review every exported record, keep best-effort masking enabled, and never send it to an outside LLM without separate approval. This is useful for clustering common questions, identifying training opportunities and identifying possible workflows to investigate; it is not a guaranteed measure of behavior or unique business outcomes.
5. **Explore the cost context.** Set contract rate in **Rates & Multipliers**; review loaded org rates and the metering/skip-reason breakdown. Use Burn & Analytics to view metered and unmetered trends separately; use the cost hub and audit logs to trace an estimate. Reconcile with Digital Wallet. Additional Data 360 query costs may apply.
6. **Connect quality with context.** Review feedback, sampled sessions, action errors and available guardrail and feedback records where available. Validate observations with authorized owners. Track changes in comparable cohorts over time, and record caveats and follow-up questions.
7. **Prepare a responsible pilot readout.** Summarize adoption and repeat usage, common approved use-case themes, observed problems, approximate consumption and next actions. Include scope, coverage, uncertainty and independent checks. Do not include raw employee/customer text unless specifically authorized.

### What makes Coworker pilot evaluation different?

- **Adoption and use-case discovery:** review recognized human prompts and paired responses rather than raw gateway context. Export reviewed prompts only and use the included topic-clustering prompt template with an organization-approved external LLM, if separately authorized. The extension itself performs no semantic LLM clustering.
- **Licensing and cost evidence:** understand included direct usage, metered events, delegated execution, and ingestion/indexing as different sources of consumption. Review candidate licensing diagnostics; model scenarios using your own seat price, period and USD per Flex Credit.
- **Developer experience:** follow a request from Search Agent through searches, Skills and delegated actions; inspect child traces and available Wallet correlation without manually reconstructing all the data joins.

The application is useful because it assembles these investigation steps in one local workspace; it makes no claim that native Salesforce tools cannot perform them or that its calculations are more authoritative. The official Coworker documentation itself describes native adoption dashboards, reports and usage queries. See [public references](REFERENCES.md).

---

## 2. Key Features

### ⚡ Dual-Mode Architecture (Online + Offline Parity)
- **Online Mode (Direct to Your Org):** Discovers available browser sessions and connects to the selected org through a restricted background service worker (uses existing session-cookie authentication rather than a configured Connected App; organization approval and compatibility with Salesforce API terms must be verified), with Data Space selection and **8 configurable Data Layers**. Switching orgs or Data Spaces starts a fresh workspace.
- **Offline CSV / TSV Mode:** Chunk-based CSV/TSV parser (8 MB chunks) for local analysis or orgs with strict API Access Control, paired with a built-in **12 SOQL + 5 Data Cloud SQL Query Pack**.
- **Graceful Session Expiry Handling:** If the Salesforce session expires or changes, authenticated requests stop. Previously loaded data may remain visible in the current workspace; reconnecting starts a fresh workspace. Export any needed data before clearing or reconnecting.
- **Modern Workspace UX & Built-In Guidance:** Left navigation collapsed by default, collapsible header and navigation rail, **6 color themes** (*Daylight, Arctic, Sandstone, Cobalt, Obsidian, Evergreen*), Quick Command Palette (`Ctrl+K` / `⌘K`), collapsible card/table sections (*Collapse All / Expand All*), a **12-Step Interactive Guided Tour** (`Tour` button in header / Home / `Ctrl+K`), and contextual **`ⓘ` Info Icons** on every view and major card explaining *what it is* and *what it does*.

### 🔐 Automatic Permission & Readiness Pre-Check
Immediately upon connecting to an org (using metadata and core API checks before running analytics queries), automatically verifies:
1. Org Session & **API Enabled** (`UserPermissionAccess`)
2. **Data 360 / Data Cloud Query Access** (via `PermissionSetAssignment` + `/ssot/metadata` discovery)
3. **AI Usage DMO** (`AiAgentGenerativeAiUsage_std__dlm`)
4. **STDM Session Tracing & Einstein Audit DMOs**
5. **Optional Production Digital Wallet DLOs** (`TenantHourlyEntitlementConsumption__dll`, `TenantEnrichedUsageEvent__dll`, `TenantUsageTypeMultiplier__dll`)

### 💳 Production + Sandbox Digital Wallet Reconciliation
- **Processed hourly reconciliation (THEC preferred):** In supported Production workspaces, the optional Wallet layer retrieves valid hourly Flex Credit aggregates from `TenantHourlyEntitlementConsumption__dll`. It uses reported consumed credits directly, with TEUE as fallback when THEC is unavailable, invalid or missing observed nonzero org/environment coverage. Never add overlapping THEC and TEUE amounts.
- **Live Wallet balance cards:** Recognized Production consumption cards show reported consumed, entitled, remaining and utilization values where supported. Account balances are independent of date and user filters.
- **Prod + Sandbox Reconciliation (TEUE):** Auto-resolves Sandbox Org IDs (`usagereportingorgid__c`) to human-readable Sandbox Names via Tooling SOQL (`SandboxProcess`) and displays both an **Org & Environment Breakdown** (Production vs. Sandbox visual split bar) and **Consumption By Type**.
- **⚡ Pull Open Sandbox Tab(s) & ➕ Add Sandbox Usage:** Pull live metered consumption from other open Sandbox tabs in Chrome or manually add Sandbox Org ID / Name / Units directly on **System Overview**.
- **Six-category financial clarity:** Separates DMO metered estimates, gateway estimates, unverified assumed metered, seat-based unmetered, platform-excluded and unclassified unmetered volume with a live visual Donut chart and editable Rate Card / Multipliers registry.

### ⭐ Agentforce Coworker Insights (`afcw_*` Telemetry)
- Queries `afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, and `afcw_ResultInteractionEvent__dlm` (Online optional layer or Offline Data Cloud SQL 3–5):
  - **Headline Adoption & Usage:** Distinct **Active Users** across all surfaces, **Total Queries**, **Avg Queries / Active User**, and **Median Query Length** (Ask-Mode `Surface_q = Conversational` word-count formula).
  - **Surface & Engagement Analytics:** Breakdown by `Surface_q`, `queryOrigin`, `experience`, `applicationName`, `clientSource`, plus answer engagement (**Clicks, Citations, Copies**) and **Positive Feedback Rate (%)**.
  - **Top Coworker Consumers:** Ranks users using available Search Agent usage and query activity; resolves missing user identity where a suitable gateway request provides it, and displays names where authorized. Unresolved identities remain unknown.
  - **Written Feedback Messages (`feedbackMessage__c`):** Displays feedback source, user name, timestamp, and one-click **Open Session** deep links bridged through `afcw_ResultEvent__dlm.agentSessionId`.

### 🧭 Coworker Execution & Licensing (v1.0.6)

The new Coworker Insights section explains how a user's license, direct search/Skills and delegated agent execution can lead to different usage and billing pathways. See the [Coworker guide](COWORKER_GUIDE.md) for full technical details and the [Salesforce billing reference](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations.html).

```mermaid
flowchart TD
    A["Employee prompt"] --> B["Coworker Search Agent"]
    B --> C["Enterprise search / Skills"]
    B --> D["Delegated agent"]
    C --> E["Direct billing pathway"]
    D --> F["Child trace & actions"]
    F --> G["Separate agent billing"]
    E --> H["Unified Timeline"]
    G --> H
```

| License pathway | Included / potentially metered activity | Assignment evidence to review |
|---|---|---|
| **Dedicated Coworker seat (Enterprise / Unlimited)** | Eligible direct usage included; unstructured ingestion/indexing allowance of 30 MB per user per month pooled across the organization, with overage subject to terms. | Coworker access group and dedicated unmetered permission set. |
| **Agentforce 1 / Sales / Service / Industries seat** | Eligible direct usage included; ingestion/indexing remains separately metered under contract. | Coworker access group, Unmetered User Based AI permission set license and matching permission set. |
| **Usage-based** | Applicable prompt/usage charges; Data 360 charges may apply separately. | Coworker access group; verify Foundations and contractual terms. Legacy Einstein Requests pricing is not implemented. |
| **30-day trial** | Eligible direct activity included during the trial; ingestion/indexing and delegated work may still consume credits. | Confirm trial eligibility, timing and post-trial terms independently. |

Delegated agents follow their own billing terms. Seat-included direct Data 360 queries do not imply that downstream queries are included. The extension does not automatically determine contractual entitlements or trial dates.

- **Current assignment diagnostics:** Read-only Core SOQL checks for current Coworker access and both unmetered assignment pathways. Display distinct observed Coworker users and compare with assigned access; flag selected metered events for review when current assignment evidence suggests an unmetered pathway. Missing permissions do not prove an erroneous charge or purchased seat.
- **Pilot execution scorecard:** Counts recorded `use_skill`, `enterprise_search` and `delegate_to_agent` steps, available Skill names, errors and durations.
- **Seat-versus-usage scenario:** Enter observed days, proposed seat count, assumed monthly seat USD cost and USD/FC. Project selected supported Coworker usage estimates and hypothetical seat equivalents across 30 days. Excludes unmodeled charges; not a quote, forecast guarantee or purchase recommendation.

### 📊 Burn & Consumption Analytics
- Y-axis scaled charts with gridlines & legends for **Daily Token Burn**, **Daily / Weekly / Monthly Flex Credits**, and full **Consumption Analytics** with **Scope** (*Metered Only*, *All*, *Unmetered / Skipped Only*) and **Feature Focus** (*All Features*, **`AgentforceCoworker Only (DW Tag)`**, *Non-Coworker Only*):
  - **Period Trend KPIs** (2nd-half vs. 1st-half comparison)
  - **Top Sources**, **Top Usage Types**, **Consumption by Feature**, **Flex Credits by Agent**, **Flex Credits by Agent Action**, and **Metering & Skip Reason Breakdown**
  - Inline Digital Wallet guidance highlighting seat-based CRM/Slack search exclusions, prompt-only tag scope, and separate Data 360 query usage types.

### ☁️ Data Cloud (Data 360) Feature Analytics
- Dedicated dashboard for recognized Data Services Credit cards and recorded amounts, grouped by feature area, day and environment. The v1.0.6 candidate excludes Flex Credits, Einstein Requests, storage cards and unknown amounts from the Data Services Credit chart; it is not a total of every possible Data 360 charge.
- Daily spike indicator flags loaded dated totals greater than **1.5×** their average; missing calendar dates are not zero-filled.
- Inspect discovered Data Space objects with metadata checks and source coverage. Optional live Data 360 data queries may incur charges.
- Exact same-org session/request Wallet references can appear in **Unified Timeline** independently of direct or delegated Flex Credit estimates. Agent/feature names and timestamps alone are insufficient for attribution.

### 🔍 Deep Session Explorer & Lazy Loading
- Paginated session browser filtered by **User**, **Week**, and **Search**; heavy prompts, responses, masked Trust Layer payloads, and STDM step I/O are **lazy-loaded only when you click a session**.
- **Diffchecker-Style Masked Prompt / Response Compare:** Side-by-side Split & Unified inline diff comparing available original vs. recorded Einstein Trust Layer masked values (for example `prompt__c` vs. `maskedPrompt__c`; response comparisons require both recorded values), with a clickable **Detected Masked Entities Table**, Only-Changes filter, Next/Prev jump navigation, Local PII Redactor preview, and `.txt` diff export. Salesforce documents that masked generated response text is not stored for Coworker; a missing masked value is not evidence that no masking happened. A comparison does not certify complete masking.
- **Bridged Coworker Engagement Badges:** Displays Clicks, Citations, Copies, Thumbs Up/Down, and Feedback Note counts directly in the Session Explorer header via `afcw_ResultEvent__dlm`.
- **Direct Org Domain Links:** Relative record links inside prompts and agent responses (e.g., `/lightning/r/Account/001.../view`) automatically open on your connected Lightning / My Domain.
- **Context Growth Waterfall:** Tracks token growth per call (`Δ Tokens`) and flags high context bloat or retry loops.
- **Topic Flow & Playback:** Explore observed topic transitions using an interactive flow graph, cycle/ping-pong and bottleneck diagnostics, and step playback (`←`/`→` or `J`/`K`). Single-topic executions remain inspectable; graphs are based on loaded steps.
- **STDM variable diffs and JSON/YAML tree:** Inspect added, changed and removed state variables, optionally hide internal keys, and expand structured payloads.
- **Prompt Architecture:** Navigate from available request context to relevant LLM traces or background calls.
- **Offline Builder Trace Analyzer:** Paste, drop or upload supported Agentforce Builder/DX plan JSON without issuing Data 360 queries.
- **Coworker execution evidence (v1.0.6):** A recognized hand-off step shows an explicit payload session reference or a uniquely inferred match when a target, normalized query and bounded timestamp window align. Conflicting or incomplete candidates remain unresolved. Child estimates are shown separately; never added to parent totals merely because of the link. Inspect direct and child Data 360 Wallet references where exact identifiers and reporting organization are available.

### 🗺️ Interactive Architecture & Data Model ERDs

Select **Full screen** from the ERD toolbar for an expanded workspace. All existing diagram tabs, object/relationship selection, detail panel, pan, zoom and Fit remain available. Escape or **Exit full screen** returns to the normal dashboard; if the browser denies native fullscreen, the application expands the workspace within its tab instead.
- **Live Interactions & Billing ERD:** Models STDM, Einstein Audit & Trust Layer, AI Usage + Digital Wallet TEUE, and **Zone 4 — Agentforce Coworker Telemetry (`afcw_*`)** overlaid with live row counts and Data Space availability dots.
- **Agent identity & planner reference:** [Employee Agent ID](https://developer.salesforce.com/docs/platform/accsdk/guide/acc-sdk-get-acc-agent-id.html) and [GenAiPlannerDefinition Tooling API](https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-genaiplannerdefinition.html) are linked from the diagram details. Agent, planner and session IDs are distinct; verify joins with your org schema. No SDK or agent execution is added.
- **AI Agent Metadata ERD:** Models `BotDefinition`, `BotVersion`, `GenAiPlannerDefinition`, `GenAiPluginDefinition`, `GenAiFunctionDefinition`, `GenAiPromptTemplate`, Flows, Apex, Retrievers, and Trust Layer config.
- **Animated Execution Pipeline:** End-to-end live telemetry trace from User Utterance → Atlas Planner → Trust Layer → LLM Gateway → Metering Skip Rules → Digital Wallet.
- Auto-fits your viewport with Fit / Zoom / Detail drawer controls and one-click copyable SQL/SOQL for every entity.

### 🛡️ STDM Observability, Guardrails, Feedback & Background Calls
- Topic distribution, Action execution reliability, Step Error triage, Guardrail flags, Session Abandonment rate, and clickable **Einstein Audit Feedback (👍/👎) & Trust Layer Toxicity** prompt/response inspection.
- **Background Calls & `SYSTEM_UNMAPPED` Drill-Down:** Shows **Metered vs. Unmetered** status, skip reason, Prompt Template, `UserContext__c`, and full prompt downloads.

### 📤 Exports, Built-in PII Redaction & Update Alerts
- **Built-in PII Redaction Engine:** Attempts to mask common identifiers and secret patterns (such as email, phone, card, IBAN, IP and token patterns) when masking is enabled. Review outputs; it is not anonymization.
- **Complete Export Suite:** Printable Landscape Executive Briefing PDF, Financial CSV, Calculation Audit Log (CSV/JSON), Consumption Analytics CSV, Coworker Insights Summary CSV, Coworker Feedback CSV, Weekly User Adoption CSV, Prompt Sophistication CSV and filtered user prompts (TXT/JSON). A selectable Export All dialog supports available report sections in JSON, CSV or TXT. User/cohort/week conversation exports pair recognized user prompts with available chronological agent replies; missing messages cannot be recovered from absent telemetry.
- **Guided learning:** The existing Learn Mode and Calm UI, contextual glossary and architecture diagrams remain available.
- **Chrome Web Store Update Alerts:** Uses native MV3 `chrome.runtime.onUpdateAvailable` and on-demand update checks (use the version badge).

---

## 3. Installation

### Chrome Web Store

Install **AI Trace & Credit Inspector** for free from the
[Chrome Web Store](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip).

1. Click **Add to Chrome** and review the requested permissions.
2. Open an authorized Salesforce organization.
3. Launch the extension and complete the responsible-use acknowledgement.
4. Run the readiness check before fetching data.

Alternatively, use **Offline CSV / TSV Mode** without connecting
to a Salesforce organization.

### Authorized local candidate testing

If the maintainer provides a test ZIP, extract it to a local folder and load that folder with Chrome Developer Mode at `chrome://extensions/` → **Load unpacked**. Keep candidate testing separate from your installed Web Store version. Only use approved non-sensitive data. The documented v1.0.6 candidate is not claimed to be published.

### Updates & Support

- Chrome automatically manages updates for Web Store installations.
- Check your installed version at `chrome://extensions/`.
- Review the [Prerequisites](#4-org-setup--prerequisites)
  before using Live Mode.
- Report bugs, incorrect calculations or concerns through
  [GitHub Issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues).
- Include the installed version when reporting an issue.
- Never include session credentials, confidential logs or
  customer data in public issue reports.

---

## 4. Org Setup & Prerequisites

Verify the following in your org before using **Online Mode** (or running exports for **Offline Mode**). Setup labels, entitlement requirements and telemetry availability may vary by release, license and org configuration; confirm with your Salesforce administrator and current official documentation:

| Area | What Must Be Enabled in Setup | Required Permissions & Notes |
| :--- | :--- | :--- |
| **1. Edition & Data 360 (Data Cloud)** | Enterprise, Unlimited, or Agentforce 1 Edition with **Data Cloud (Data 360)** provisioned and active. | Target Data Space (usually `default`) must be active. |
| **2. Einstein Audit & Feedback** | *Setup → Einstein Setup* (Turn On) → *Einstein Audit, Analytics, and Monitoring Setup* → Turn On **Audit and Feedback**. | Populates `GenAIGatewayRequest__dlm`, `GenAIGatewayResponse__dlm`, `GenAIGeneration__dlm`, `GenAIFeedback__dlm`, and `GenAIContentQuality__dlm`. Also required for **Coworker Insights**. |
| **3. AI Session Tracing (STDM)** | *Setup → Einstein Audit, Analytics, and Monitoring Setup* → Turn On **AI Session Tracing** (SSOT package ≥ `1.130`). | Populates `ssot__AiAgentSession__dlm`, `Participant`, `Interaction`, `Message`, and `Step`. Applies to new conversations after enablement. |
| **4. Agentforce Coworker & Insights *(Optional)*** | *Setup → Agentforce Coworker → Get Started → Turn On*. Assign end users the `Access_Ai_Search` Permission Set Group. | **Seat-based access:** Verify the dedicated Coworker unmetered permission or the Agentforce seat PSL and permission set pair, as appropriate. See [user access guidance](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html). Coworker telemetry depends on logging, org setup and refresh timing. |
| **5. User Permissions (Online Mode)** | Active org user with API + Data 360 SQL query permissions. | • Profile/PS: **API Enabled**<br>• Data 360: **Data Cloud Architect** (formerly *Data Cloud Admin*), **Data Cloud Data Aware Specialist**, or **Data Cloud User** with **Data Cloud Query Access**<br>• Data Governance: Read access to Audit, Session Tracing, and Coworker Insights DMOs<br>*(Note: Activation-only roles cannot execute Data Cloud SQL queries.)* |
| **6. Digital Wallet DLOs *(Production Only, Optional)*** | *Data Cloud → Data Spaces → default → Add Data Lake Objects* → Add the available `TenantUsageTypeMultiplier__dll`, `TenantEnrichedUsageEvent__dll` and `TenantHourlyEntitlementConsumption__dll` objects. | Optional Production reconciliation sources; absence or inaccessibility is handled with labeled telemetry estimates and fallback assumptions where possible. |
| **7. API Access Control** | Uses an existing browser session cookie. Confirm this method is authorized and permitted under your applicable Salesforce API terms; do not bypass controls. Use offline approved extracts if access is not permitted. | If your org blocks browser session REST APIs via API Access Control, use **Offline CSV / TSV Mode**. |

---

## 5. How to Use (Online & Offline Modes)

### Option 1: Online Mode (Direct to Your Connected Org)
1. Log into any Production or Sandbox org in Chrome.
2. Click the toolbar icon or page launcher. Authorize cookie discovery only for approved use, choose **Open in Tab** or **Pop-out**, and read/accept the workspace terms. No live initialization begins until the acknowledgement.
3. Review the **Home** tab's automatic **Permission Pre-Check** banner to verify your org & Data Space readiness.
4. Select the intended **Org** and **Data Space**, then a **Date Range** (start with *Last 7 Days* to keep Data 360 query scans small), optionally filter by **User**, adjust **Cap**, and configure **Layers (8/8)** (*Usage & Sessions, Multipliers DLO, STDM Topics & Errors, Background Calls, Feedback & Toxicity, Digital Wallet THEC / TEUE, Gateway Metadata, Coworker Insights `afcw_*`*).
5. Click **⚡ Fetch Metrics**. On your first live fetch in the workspace, review the contract-rate dialog, enter or confirm your USD price per 100,000 Flex Credits, check the acknowledgement, then select **Confirm rate & fetch**. Later fetches reuse the active rate. Available dashboards populate from retrieved sources; review coverage warnings for missing or partial results.
6. Open **Session Explorer** and click any session to lazy-load its available prompts, responses, Trust Layer evidence, STDM steps, and token waterfall. Select hand-off candidates and inspect child traces where supported.
7. Click **Query Log** to inspect executed SQL/SOQL, row counts and local cache hits. Query text may contain confidential identifiers; do not share unredacted logs.
8. Use **Disconnect & Clear** before changing context when needed. This clears the extension workspace, not the Salesforce login. Reconnecting and switching orgs or Data Spaces start fresh workspaces.

### Option 2: Offline CSV / TSV Mode (Zero Org API Access Needed)
1. Choose **Offline CSV Mode** from the extension launcher, read and accept the workspace terms, then open **SQL Pack** in the header. This workspace does not discover Salesforce sessions or issue Salesforce API requests. Run exports separately using an authorized tool; those queries may incur charges.
2. Run **SOQL 1–12** in your SOQL export tool (e.g., *Data Export*) and export as CSV/TSV.
3. Run **Data Cloud SQL 1–5** in *Data Cloud → Query Editor*:
   - **SQL 1–2:** Production Digital Wallet DLOs (`TenantUsageTypeMultiplier__dll`, `TenantEnrichedUsageEvent__dll`)
   - **SQL 3–5:** Agentforce Coworker Insights DMOs (`afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, `afcw_ResultInteractionEvent__dlm`)
4. Click **Upload CSV** in the top-right corner and select all exported files at once (reads files in chunks; practical size depends on browser memory).
5. *(Optional)* To include Sandbox usage alongside Production offline, upload approved Wallet extracts or click **➕ Add Sandbox Usage** on **System Overview**. Avoid overlapping manual and imported amounts.
6. To study a Builder/DX plan without org calls, use the **offline Builder Trace Analyzer** and paste or import the supported JSON. Synthetic examples do not establish real billing.

---

## 6. Tab-by-Tab Walkthrough

| Tab | Purpose |
| :--- | :--- |
| **Home** | Quick-start onboarding, live execution pipeline strip, automatic Permission Pre-Check, safe diagnostic export, and GitHub links. |
| **System Overview** | **Digital Wallet Reconciliation (Prod + Sandbox)** by Org & Consumption Type, source comparison and account balances, Model Utilization & Latency, Feature Distribution, and Top 8 Token-Burning Sessions. |
| **Flex Credits & Cost** | Six-category metering breakdown (confirmed DMO metering, gateway estimates, unknown metering, seat-based, platform-excluded and unclassified unmetered) with visual Donut chart, Feature & User/System attribution, Calculation Breakdown, TEUE Variance, Editable Rate Card, CSV & Landscape Executive PDF export. |
| **Data Cloud Features** | Recognized Data Services Credit rows, feature/category breakdown, daily spike indicator and metadata coverage; other billing cards excluded. |
| **Rates & Multipliers** | USD per Flex Credit, environment, editable fallback multipliers, matched organization records and CSV register. Changes affect local estimates only. |
| **Burn & Analytics** | Daily Token Burn, Daily/Weekly/Monthly Flex Credits, and **Consumption Analytics** (Top Sources, Usage Types, Feature, Agent, Agent Action, Skip Reasons, and **`AgentforceCoworker`** Digital Wallet Focus Filter). |
| **Session Explorer** | Lazy-loaded conversation inspector showing User Messages, STDM Steps/Topics/Errors, bridged Coworker engagement/feedback badges, LLM Traces (raw + available Trust Layer evidence), Feedback (👍/👎), Toxicity badges, Token & Credit Waterfall, Context Growth, Session Variables JSON, Topic Flow & Playback, Prompt Architecture, and Coworker hand-off and Wallet evidence. |
| **User Utilization** | Filtered PII-masked Prompt Mining (by User, Cohort, Week), Weekly User Adoption trends, Power User Segmentation & Prompt Sophistication Matrix, and **Gateway Telemetry Breakdown (By Date & User)** with Trigger Context & Inspect modal, plus prompts-only and paired response exports. |
| **Coworker Insights** | All-surface `afcw_*` telemetry (Active Users, Queries/User, Median Ask-Mode Word Length, Clicks/Citations/Copies, Feedback Rate, Top Coworker Consumers with identity attribution where supported, and Written Feedback Messages with one-click Session deep links) + CSV exports; v1.0.6 license assignments, execution scorecard, scenario simulator. |
| **STDM & Guardrails** | Topic distribution, Action failure rates, Step Execution Errors, Guardrail steps, Session Abandonment rate, and clickable Feedback & Toxicity prompt/response inspection. |
| **Background Calls** | Sessionless AI calls (`copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows) with Feature & Metering filters (`Metered`, `Unmetered`, `Est.`), prompt viewer, and CSV/JSON/TXT exports. |
| **Data Model & ERDs** | Responsive, live-annotated Interactive ERDs (*Interactions & Billing + `afcw_*`*, *AI Metadata ERD*, *Live Execution Pipeline*) with full-screen / expanded mode, auto-fit, pan, zoom, detail drawer, and copyable SQL/SOQL queries. |
| **Diagnostics** | Raw row ingestion counts (including `afcw_*` DMOs), relational linkage coverage (Overall Graph Health ring), auto-healed call counts, session abandonment rate, and Data Cloud metadata availability table. |
| **How to Use** | Accuracy & privacy notice, live Permission Pre-Check, step-by-step guide, org prerequisites, supported objects matrix, Flex Credits formula & Data 360 rate card reference, and official documentation links. |

---

## 7. Flex Credits, Coworker Insights & Prod + Sandbox Reconciliation Logic

### Configure and inspect your rate assumptions first

Open **Rates & Multipliers** from the left navigation (or the link in the Cost Hub). Enter your contract USD per FC. The public list-price reference is $500 USD per 100,000 Flex Credits, or `$0.005` per FC, as shown on the [official pricing page](https://www.salesforce.com/agentforce/pricing/); negotiated prices may differ. Before the first dashboard, session-page or connected-sandbox fetch in a workspace (including an initial metrics fetch requested by an export), a modal requires the user to review the equivalent pack price and explicitly acknowledge it. Subsequent fetches use the active rate without another prompt. Editing the rate in Rates & Multipliers or Quick Settings updates the active estimate immediately; opening a fresh workspace requires confirmation again. Changing the pack price updates the USD/FC estimate and both rate controls; canceling the modal leaves the current rate unchanged and prevents that fetch. On-demand trace hydration and already-loaded offline analysis use the active rate without prompting again. The price assumption is kept only in the current workspace and does not alter the customer contract. Both rate inputs and the environment selector reflect the same in-memory settings. Inspect the active tier summary and the loaded `TenantUsageTypeMultiplier` rows. The calculation uses a matching multiplier record (ID, usage type/subtype/environment or tier), when available; otherwise a custom fallback override or the bundled legacy default. A tier-level display is not proof that every event uses that rate. Export the register to CSV to record your assumptions. Reset tier overrides to return to the bundled legacy values. Switching org/Data Space or reopening the workspace resets in-memory settings. No edits are written back to Salesforce.

**Current references:** [official billing overview](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage.htm), [metering logic](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_metering_logic.htm&language=en_US&type=5), [pricing and current rate card](https://www.salesforce.com/agentforce/pricing/). Do not substitute examples for the contract, official usage type definitions or invoices. The cached-token rules differ across features, including Coworker, so token-only fallback calculations may diverge from billing.

### Local token block fallback (illustrative, not universal)
```text
Total_Tokens       = Prompt_Tokens + Completion_Tokens (+ Separate Cache Tokens if reported)
Units (2k Blocks)  = UsageQuantity__c  (or Math.ceil(Total_Tokens / 2000) fallback)
Flex_Credits       = Units * Tier_Multiplier
Estimated_USD      = Flex_Credits * Contract_Rate_Per_Credit   (default: $0.005)
```

### Legacy fallback multipliers (not a current verified Salesforce rate card)

These are the inherited v1.0.0 defaults, labeled `legacy-v1.0.0` in the revised build. Source and effective dates have not been independently validated. Org multiplier records, when available and applicable, may override these values. The example USD rate above is editable and is not a contractual price. Validate against your own Digital Wallet, invoice and agreement before using any estimate.

| Usage Tier | Unit | Production | Sandbox |
| :--- | :--- | :---: | :---: |
| Starter / Basic Prompts | 2k token blocks | 2 FC | 2 FC |
| Standard Prompts | 2k token blocks | 4 FC | 4 FC |
| Advanced Prompts | 2k token blocks | 16 FC | 16 FC |
| Agentforce Actions | per action | 20 FC | 16 FC |
| Voice Actions | per action | 30 FC | 24 FC |
| Help / Employee Resolutions | per resolution | 400 FC | 0 FC |
| Slackbot Standard / Advanced Action | per action | 40 / 200 FC | 40 / 200 FC |

### Metering categories and estimated costs

Salesforce documents `IsMeteredIndicator__c` as the final metering decision and `IsBillableIndicator__c` as intended billability. See the [AI Agent Generative AI Usage Data Model](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_data_model.htm&language=en_US&type=5) and [official metering rules](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_metering_logic.htm&language=en_US&type=5).

| Structured category | Meaning |
|---|---|
| `metered_confirmed` | Usage DMO explicitly records metered=true. Flex Credit and USD quantities remain calculated estimates, not an invoice. |
| `metered_estimated` | Gateway-derived metered estimate, where Usage DMO events are unavailable. |
| `metered_unverified` | Final metering flag unavailable; conservatively included in estimated metered exposure, not confirmed metered totals. |
| `seat_saved` | Explicit non-metered usage with a recognized observed seat-related code (`PUPM_WITH_HUMAN_USE`, `SEAT_BASED`, `UNMETERED_USER_AI`). |
| `platform_excluded` | Explicit non-metered usage with a recognized observed platform code (`AGENTFORCE_USAGE_WITH_FLEX_CREDITS`, `FEATURE_ID_BASED_ACTION_UNMETERING`). |
| `unclassified_unmetered` | Explicitly non-metered but the exemption reason is missing or unrecognized. |

The skip-code mapping is a conservative local interpretation of observed codes, not a complete or official Salesforce code dictionary. Unknown reasons, license assignments and intended billability alone do not establish seat or platform exemptions. The gross calculated equivalents equal the sum of all six categories. Metered exposure includes estimated and unverified values; the confirmed DMO metered subset is separate. Non-metered equivalents × contract rate are hypothetical values only. Legacy JSON keys containing `billed`, `saved` or `avoidedCostUSD` remain for compatibility; they do not certify charges or savings. Digital Wallet records in Consumption Analytics are labeled separately from the DMO calculation ledger. All material financial outputs must be verified.

The Calculation Audit CSV and JSON carry structured categories and coverage warnings. Daily/weekly/monthly and financial CSVs contain category splits. Background payload exports identify query completion and available payload status separately.

### LLM response inspection and raw copy

The response viewer recognizes common structured answer envelopes and content arrays, shows readable text and retains expandable JSON and tool-call details. Unrecognized structures remain visible as JSON. **Copy Raw Response** copies the original recorded payload, not the formatted display; multiple generation payloads are joined by two newlines. The masked panel copies the recorded masked payload, not the original. These are local deterministic parsing operations, not AI inference. Inspect confidential raw payloads only with authorization. Successful retrieval does not prove text was recorded; prompt-only, empty, metadata-only and incomplete states are distinct.

### Coworker Insights Attribution & Digital Wallet Reconciliation Rules
- **User Credit Ranking (`AiSearch__SearchAgent`):** When a usage user ID is blank, the extension may use an exact gateway request association and available invoking/creator identity; ambiguous or unresolved IDs remain unattributed. Names are resolved via permission-scoped identity lookups where supported.
- **Median Query Length:** Computed on `afcw_QueryEvent__dlm.queryString__c` filtered to `Surface_q = 'Conversational'` (Ask mode) using word count `LEN(TRIM) - LEN(REPLACE(TRIM,' ','')) + 1`.
- **Digital Wallet Caveats:** Eligible direct Coworker searches may be included on a seat under applicable terms; the `AgentforceCoworker` Wallet tag covers prompt consumption, with Data 360 usage reported separately. Do not add delegated cost on top of an already counted organization total.
- **THEC vs TEUE:** Prefer accepted processed hourly Flex Credit aggregates, otherwise use loaded TEUE or local estimates. The sources are not additive. Live balance cards are account-level, and selected user/date filters do not change their reported entitlement.
- **Data 360 correlation:** v1.0.6 examines recognized Wallet records with exact request/session references and matching reporting org. Unknown amounts remain unknown; same-time usage does not prove a relationship.

### Pilot cost scenario (v1.0.6)

```text
30-day usage equivalent = (supported explicit metered FC + supported seat-equivalent FC) × 30 / observed days
Usage scenario USD      = 30-day usage equivalent × entered USD per FC
Seat scenario USD       = proposed seats × entered monthly USD per seat
```

This is a simplified model using selected direct Coworker usage tiers, including supported Slack tiers. It excludes unmodeled events, delegation, Data 360 activity and legacy/trial pricing; current assignments are not contractual seat ownership. Check the [Coworker guide](COWORKER_GUIDE.md).

### Overall Graph Health — trace linkage, not billing accuracy

```text
Gateway linkage = linked gateway requests / loaded gateway request count × 100
Message linkage = linked messages / loaded message count × 100
Overall Graph Health = (Gateway linkage + Message linkage) / 2
```

The current implementation contributes 0% if either denominator is zero. For example, 16% gateway linkage and no loaded messages produces 8%. Legitimate sessionless calls, lazy-loaded messages, missing IDs and incomplete telemetry may lower the score. It does not measure agent quality, security or the accuracy of Flex Credit calculations. The existing score remains unchanged in this release candidate; inspect source counts, Query Log and orphan records alongside it.

---

## 8. Known Limitations & Platform Notes

1. **Sandbox vs. Production Digital Wallet Cards:** Depending on the contract and available records, Digital Wallet can include production and nonproduction consumption. Avoid assuming universal pooling. Connect to Production with **Digital Wallet Prod+Sandbox (THEC / TEUE)** enabled (or use *Pull Open Sandbox Tab(s)*) for an estimated combined view, subject to completeness and billing rollups.
2. **Digital Wallet Asynchronous Rollups & Data 360 Credits:** Digital Wallet applies org-specific contract rate cards, credit reimbursements, and asynchronous rollups. Downstream Data 360 consumption (*Data 360 Queries*, *Unstructured Processing*, *Intelligent Processing*) is metered under separate Data 360 usage types.
3. **Native Insights Refresh Latency:** Native reporting and source ingestion may lag; check the actual refresh timing and scope in your organization.
4. **Row Cap Boundaries:** Supported online queries default to `5,000` rows. **No Cap** removes the selected dashboard row limit but does not bypass Salesforce limits, timeouts, pagination guards or browser memory constraints. Some query-specific limits still apply. Large queries may increase Data Cloud credit consumption. Narrow the date range or filter by user.
5. **Org Schema Variations:** Some orgs expose `std__`-prefixed fields on `AiAgentGenerativeAiUsage_std__dlm` or omit optional DLOs/DMOs (`Tenant*`, `afcw_*`). AI Trace & Credit Inspector discovers available tables/columns via `/ssot/metadata` and attempts to adapt; missing required fields can still limit available results.
6. **PII Redaction is Best-Effort:** The built-in regex + Luhn/IBAN PII redactor covers common identifiers and credentials, but free-text company names or custom internal identifiers should still be reviewed before sharing exported prompt or feedback files externally.
7. **Chrome Web Store Auto-Updates:** Automatic update banners (`chrome.runtime.onUpdateAvailable`) activate once the extension is installed from the Chrome Web Store; local unpacked installations must be updated manually.
8. **Coverage warnings:** The dismissible banner reports query-specific row caps, incomplete results, unavailable fields and failed sources. Dismiss hides the banner, not the underlying completeness state. Missing data is not proof of zero usage.
9. **Validation scope:** For the exact v1.0.5 baseline and rebased v1.0.6 candidate, 60/69 existing tests pass with the same nine baseline failures; all seven new targeted tests pass. Synthetic fixture totals are unchanged. Live-org and actual browser UI testing of the candidate are pending. No fixed billing-matching percentage, accessibility conformance or security certification is claimed.
10. **Inference and history gaps:** Hand-off matching is limited to loaded sessions and available payloads. Resumed chats may span separate traces. Current access is not historical entitlement. Masked generated response text may not be stored for Coworker. No complete history or full masking verification is guaranteed.
11. **Unimplemented areas:** Automatic contract/seat price detection, automatic trial status, legacy Einstein Requests pricing, dedicated Quick Pages diagnostics and dedicated CLT/HXL rendering are not included.

---

## 9. Privacy & Security Architecture

Full policy: **[PRIVACY.md](PRIVACY.md)** · [Security reporting](SECURITY.md)

- **Local browser analytics (no developer backend):** CSV/TSV parsing, graph linking, Flex Credit math, Coworker Insights aggregations, assignment evidence analysis, pilot scenario inputs, PII redaction and diagram rendering are processed in browser memory. The extension has no developer-operated backend or telemetry; live mode sends queries to the selected Salesforce org. User-initiated exports and external links are separate actions.
- **RAM-Only Session Token:** The service worker alone reads the org `sid` cookie and sends it over HTTPS to the selected org. Inspector pages receive only connection metadata and a non-bearer SHA-256 session binding. A changed session requires a fresh workspace. Credentials are never written to extension storage.
- **Manifest V3 Permissions:** Requests `cookies` and `tabs` with Salesforce-related host access and content-script matches; the broker restricts operations and the selected host. This is not a read-only Chrome permission grant, but the application is implemented for read/query workflows. v1.0.6 introduces no additional browser permissions.
- **Strict MV3 Content Security Policy:** `script-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none';` plus Salesforce-only `connect-src` — zero external scripts, zero remote fonts, zero `eval()`, and zero inline JavaScript event handlers.

### Suggested local security checks (for admins and InfoSec)
1. **Network Isolation Check:** Open Chrome DevTools (`F12`) → **Network** tab while fetching metrics or uploading CSVs. Inspect both the page and extension service worker Network panels. Confirm that application API calls go to the selected org, or explicitly selected sandbox during reconciliation. Offline CSV mode makes no Salesforce API calls. User-opened links and Chrome-managed extension updates are separate.
2. **Storage Check:** Open DevTools → **Application** tab and verify **Local Storage**, **Session Storage**, and **IndexedDB** remain completely empty.
3. **Permissions Check:** Review requested Chrome permissions and use the least-privilege Salesforce account that can access the required analytics. The extension does not bypass Salesforce access controls.
4. **Export Check:** Review masked exports for identifiers before sharing. Masking is best-effort, not guaranteed anonymization. The current build asks for confirmation before applicable sensitive exports and protects CSV strings against common spreadsheet formula injection.

These checks do not constitute an independent security audit. The repository does not publish the full extension source.

---

## 10. Reporting Issues & Feedback

Found a bug, org-specific schema difference, or have a feature request?

- [Report a bug or request a feature](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues).
- Include installed extension version, browser version, operating system, Production/Sandbox, Online/Offline mode, affected dashboard, reproduction steps, expected and actual behavior, and a sanitized error message.
- If available, use **Copy Safe Diagnostics** in the app, but review the result before posting. Redact org hostnames, IDs, user details and any confidential information. Share only sanitized screenshots.
- **Never post** session cookies, tokens, credentials, raw AI prompts/responses, employee or customer data, unredacted network logs, confidential SQL or billing records.
- Report suspected vulnerabilities privately as described in [SECURITY.md](SECURITY.md), not in public issues.

## 11. Release History & Validation

| Version | Highlights |
|---|---|
| **1.0.6 Beta candidate** | Coworker current licensing evidence, seat vs usage scenarios, execution scorecard, Skill/search/hand-off diagnostics in Unified Timeline, exact Data 360 Wallet references and stricter Data Services Credit classification. Original v1.0.5 UI and calculation engine retained. |
| **1.0.5** | Data Cloud Features, Topic Flow and Playback, STDM variable diffs, JSON/YAML tree, offline Builder Trace Analyzer, prompt/response exports, export selector and guided learning. |
| **1.0.4** | Restructured UI and themes, searchable glossary, rate register, dual TXT/JSON exports and consumption breakdowns. |
| **1.0.3** | THEC reconciliation, scoped identity resolution and rate source improvements. |
| **Earlier releases** | Read/query broker, local caching, schema-aware coverage, CSV parsing, rate acknowledgement, source disclosures and responsible-use workflows. |

### Validation of the v1.0.6 candidate

| Test | Result |
|---|---|
| New targeted tests | **7/7 passed** |
| Existing tests | **60/69 passed** in both v1.0.5 and v1.0.6, with the same nine pre-existing failures |
| Synthetic fixture | **2,548** metered estimated FC and **586** seat-unmetered equivalent FC unchanged |
| JavaScript syntax, archive and local resource references | Passed |
| Browser permissions | Unchanged |
| Live Salesforce and real-browser UI validation | Pending |

See [CHANGELOG.md](CHANGELOG.md) and [VALIDATION_1.0.6.md](VALIDATION_1.0.6.md) for scope and limitations. These tests do not guarantee correct reporting across all organizations.

---

## 12. License & attribution

Developed and maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/). This repository is a documentation and support portal; its existing [MIT license](LICENSE) is retained. Refer to the license supplied with any extension distribution for its applicable terms. MIT is permissive: recipients of licensed software can exercise the license rights, including redistribution, subject to its notices. It does not require a separately published source repository. This notice does not revoke previously granted rights. The installable extension is client-side code that can be inspected; delaying GitHub source publication does not make distributed code confidential. Third-party licenses still apply. Review license provenance and any intended future licensing change before release.

Agentforce, Data Cloud, Data 360, Digital Wallet, Einstein and Salesforce are trademarks of Salesforce, Inc. This is an independent community tool, not affiliated with, endorsed by, sponsored by or officially supported by Salesforce, Inc.

## 13. Public references and responsible-use documents

- [Official documentation and reference register](REFERENCES.md) — checked reference register for usage, Coworker, billing, DMO and query APIs.
- [User Agreement](TERMS.md) — authorization, permitted use, financial and privacy limitations, and user responsibility.
- [Privacy Policy](PRIVACY.md) — data handled, cookie access, network behavior, retention and exports.
- [Security guidance](SECURITY.md) — safe testing and private vulnerability reporting.
- [Calculation guide](CALCULATION_GUIDE.md) — source fields, unit calculation, worked examples, Wallet reconciliation and Graph Health.
- [Coworker execution & licensing guide](COWORKER_GUIDE.md) — licensing paths, step telemetry and pilot scenario workflow.
- [Changelog](CHANGELOG.md) — release history.
- [Validation notes](VALIDATION_1.0.6.md) — tested behavior and outstanding checks.
- [Third-party notices](THIRD_PARTY_NOTICES.md) — attribution and provenance.

**Release readiness:** Validate the installed extension in an authorized sandbox, confirm organization-specific access and costs, and verify the applicable platform terms. The live mode uses existing session-cookie authentication; use it only where permitted. If it is not approved, use authorized offline extracts. No Salesforce or Google endorsement, legal clearance, or independent security certification is claimed.

---

## 14. Product screenshots and synthetic demo

The gallery below retains the original repository screenshot paths and historical captures, using fictional data where applicable. They may depict earlier versions rather than the newly added v1.0.6 Coworker panels. They do not represent a live customer organization, independently verified billing or an official Salesforce dashboard. New candidate screenshots should be captured from the actual installed extension before publishing them.

[Download the 15-file synthetic CSV demo](demo-data/synthetic-demo-csv.zip). Open an offline workspace, accept the acknowledgement and import all CSVs.

### Responsible-use acknowledgement

Explicit authorization before starting analysis.

![Responsible-use acknowledgement](screenshots/00-responsible-use.png)

### System Overview

Reconcile loaded Production and Sandbox usage sources.

![System Overview](screenshots/01-system-overview.png)

### Flex Credits & Cost Hub

Metered/unmetered estimates and transparent cost assumptions.

![Flex Credits & Cost Hub](screenshots/02-flex-credits.png)

### User Utilization & Intent Mining

Authorized user-role prompt export and adoption analysis.

![User Utilization & Intent Mining](screenshots/03-user-utilization.png)

### Daily Burn

Gateway tokens and estimated daily credit consumption.

![Daily Burn](screenshots/04-daily-burn.png)

### Coworker Insights

Available engagement, usage and feedback signals.

![Coworker Insights](screenshots/05-coworker-insights.png)

### Data Diagnostics

Source coverage and trace linkage coverage (not billing accuracy).

![Data Diagnostics](screenshots/06-health-and-performance.png)

### STDM & Trust Layer

Available turns, actions, error and feedback signals.

![STDM & Trust Layer](screenshots/07-trust-layer.png)

### Session Explorer

Investigate conversation events and selected user prompts.

![Session Explorer](screenshots/08-session-explorer.png)

### Consumption Analytics

Feature and usage-type breakdowns.

![Consumption Analytics](screenshots/09-consumption-analytics.png)

### Contract Rate & Multiplier Register

Review the local rate, equivalent price per 100,000 credits and source-labelled estimates.

![Contract Rate & Multiplier Register](screenshots/10-rates-and-multipliers.png)

### Architecture ERD

Pan, zoom and inspect the interactive relationship model, or open it full screen.

![Architecture ERD](screenshots/11-architecture-erd.png)

### Required contract-rate review

A simulated live connection is used only to show the one-time rate confirmation before the first live fetch in a workspace. No organization is queried for the screenshot.

![Required contract-rate review](screenshots/12-contract-rate-review.png)

### Full-screen architecture diagram

Inspect the same interactive ERD in the expanded workspace.

![Full-screen architecture ERD](screenshots/13-fullscreen-erd.png)
