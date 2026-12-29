# AI Trace & Credit Inspector (Beta)

![Release](https://img.shields.io/badge/release-1.0.13-blue)
[![Support](https://img.shields.io/badge/support-GitHub%20Issues-orange)](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues)
[![Chrome](https://img.shields.io/badge/Chrome-Extension-green)](#installation)
[![Manifest](https://img.shields.io/badge/Manifest-V3-teal)](#)
![Processing](https://img.shields.io/badge/analytics-local%20browser-brightgreen)

**Developed & Maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**  
**Documentation & Issue Tracker:** [github.com/Sarsewar/SF-AI-Trace-Credit-Inspector](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector) · **Privacy Policy:** [PRIVACY.md](PRIVACY.md) · **Repository License:** [MIT License](LICENSE.txt)

**AI Trace & Credit Inspector** is an **independent, experimental Chrome developer extension** for authorized developers, administrators, architects and technical pilot leads to inspect **Agentforce** and **Agentforce Coworker** sessions, reconcile **Flex Credits** across **Production + Sandbox** orgs, track **Coworker Insights (`afcw_*`)** telemetry and written feedback, visualize **Consumption Analytics**, explore **Live Interactive ERDs**, audit **STDM topics/steps/guardrails**, investigate **Background / Sessionless AI Calls**, and export **recognized user-role prompts with optional best-effort masking** — either **Online** directly against your logged-in org or **Offline** via local CSV/TSV uploads.

**About this release:** This documentation describes **v1.0.13** (`AI_Trace_Credit_Inspector_v1.0.13_Final.zip`) prepared for validation and submission. Check the Chrome Web Store listing for the currently published version. The public GitHub repository is a documentation and issue-tracking portal; an installable package is not proof of Chrome Web Store publication. The MIT license applies to covered distributed materials.

**What's new in v1.0.13:**
- **Advanced Coworker Pilot & Execution Analysis (`coworker-advanced.js`):** New collapsible **Advanced pilot & execution analysis** panel inside Coworker Insights with **6 specialized modes** and CSV export:
  1. **Skill portfolio & adoption** — skill version tracking, explicit/slash vs. automatic invocation mode, unique users, and mean session FC.
  2. **Skill efficiency & versions** — success rate, p95 latency, error rates, and version-by-version comparison.
  3. **Delegation & routing** — target-agent hand-off breakdown and routing reliability.
  4. **CRM action lifecycle** — tracks `Proposed / pending` → `Confirmed` / `Rejected / cancelled` states plus structured `oldValue → newValue` field diffs.
  5. **Skill access & setup readiness** — optional read-only Core describe/SOQL lookup for `AiSkill`, `AiSkillVersion`, `AiSkillShare`, and permission assignments (zero writes).
  6. **Skill regression tests** — import deterministic JSON test cases (with downloadable template) and evaluate them locally against loaded traces with zero AI inference or network requests.
- **Per-Layer Session Hydration Coverage & Schema-Aware Unpriced SQL:** Tracks exact per-layer hydration completeness (`Variables`, `Participants`, `Interactions`, `Usage`, `Messages`, `Steps`, `Gateway`) so partial sessions accurately show `◐ Partially Loaded` with **↻ Load Complete**, and resolves actual org column names (`std__` vs. unprefixed) when generating **Inspect Unpriced** Data Cloud SQL. See [v1.0.13 validation](VALIDATION_1.0.13.md).

**What's new in v1.0.12:** Major performance, readability, Coworker analytics, and security release while preserving the 2-row compact header, all six themes, and canonical billing formulas:
- **30-Day Performance & Anti-Lag:** Deferred hidden dashboard rendering (`dirtyViews`, with automatic `flushDirtyViews()` before Executive PDF and JSON/CSV exports), revision + payload-digest memoization in Coworker Intelligence, 100-row lazy pagination for Background Calls (full exports intact), precomputed session timestamps, debounced Explorer search (`150ms`), and removal of expensive `subtree` mutation observers.
- **Structured Agent Responses & Turn Traceability:** Parses Salesforce `|[class SourceTypeMessage { ... }]` payloads into a collapsible **Agent Reasoning & Tool Batches** drawer (with `✓`/`✕` tool pills, counts, categories, copyable `tooluse_...` IDs, and clean final Markdown), detects and collapses internal **Auto-Title** LLM requests (excluding them from User Prompt Mining), links each turn's **STDM Actions & Steps** directly to its pretty-printed JSON / **JSON Tree** and **LLM Request**, and marks sessions with 3-state load indicators (`✓ Loaded in RAM`, `◐ Partially Loaded`, or unloaded).
- **Coworker Intelligence & Query Control:** Defaults to **Hide SOQL / read-only queries** so CRM Create/Update actions stand out; renders clickable Salesforce Record ID links (truncated to 2 on UI with `+N more`, full list in CSV, enabled only for live-fetched connected-org records to prevent cross-org navigation); infers standard objects from 3-character ID prefixes when tool JSON omits object names; adds plain-English explanations for `Object unavailable` and `Outcome not established`; and adds **Data Layer Presets** plus an opt-in **30-minute billing query reuse** toggle inside **Layers** alongside in-flight Data Cloud query deduplication and `structuredClone` cache isolation.
- **Security, Estimates & UI Polish:** Tighter MV3 CSP (`img-src`, `frame-src 'none'`, `font-src`), single-statement read-only SQL enforcement (`isSingleRead` blocking comments and `;`), encoded path/duplicate-parameter rejection, `referrerPolicy: 'no-referrer'`, synchronized mandatory update persistence, consistent `~` prefixes on local estimates (exact Wallet values unmarked), wider live org name visibility in the header, and the Accuracy Warning card on Home. See [v1.0.12 validation](VALIDATION_1.0.12.md).

**What's new in v1.0.11:** Chrome's native update-ready notification activates a mandatory update gate in the workspace, popup and launcher. Updates are not repeatedly polled; a confirmed update must be applied before further analysis. Reload discards RAM-only data. When no newer update is confirmed, offline mode remains available. No new permissions. Native installed Chrome and live-org acceptance are still required.

**What's new in v1.0.10:** Retains the v1.0.9 Studio interface and all existing dashboards, with validated Skill/CRM/delegation coverage, complete-session history scanning and safe cache reuse, plus a corrected Learn Mode link, batched timeline rendering and debounced architecture resizing.

**What's new in v1.0.9:** A refreshed Studio UI, popup, launcher and icons; a view breadcrumb, compact/comfortable density, six themes and Alt+B navigation-rail shortcut. Coworker Insights opens directly on Skills, with dedicated CRM actions, Agent delegation, Adoption & access, Usage & feedback, Execution explorer and Tools & exports tabs. Explore skill/user rankings, UTC daily/weekly trends, matrices, structured action outcomes and filtered CSV reports. Optional **Get all skill insights** and **Get all action insights** search remaining loaded Coworker session headers without opening every session; complete lazy-loaded traces and prior scans are reused. Refresh local rebuilds the dashboards without an API query. The Unified Timeline shows tool/skill/topic/call identifiers where available, defaults to user messages and agent responses, and supports exact bidirectional jumps with Session Architecture, including hidden reasoning steps. Guides and execution/consumption evidence start collapsed. These trace observations are not a CRM write audit or billing ledger. Existing billing rules and browser permissions are preserved. See [Coworker guide](COWORKER_GUIDE.md) and [v1.0.9 validation](VALIDATION_1.0.9.md).

**What's new in v1.0.8:** Session Explorer retains Unified Timeline and Topic Flow & Playback and adds a redesigned **Session Architecture** workspace: a four-stat summary, component topology, interactive three-lane execution map, playback, searchable timed event list, step details, and integrated Token & Credit Waterfall, Prompt Architecture & Background, and Variables Payload sub-tabs. The canonical billing, live query and offline import engines remain identical to v1.0.7. No browser or host permissions were added.

**Release notes:** [Changelog](CHANGELOG.md) · [Offline support](OFFLINE_SUPPORT.md) · [Calculation guide](CALCULATION_GUIDE.md) · [Coworker guide](COWORKER_GUIDE.md) · [Validation](VALIDATION_1.0.13.md) · [Pricing research and scope](PRICING_AUDIT_1.0.8.md).

**Action-cost planning:** Open **Rates & Multipliers → Action Cost Estimator** to compare flat text-action and feature-specific 10K eligible-token scenarios. Optional session action evidence reads the loaded ledger, separating recorded/estimated quantities, observed STDM steps and prompt units. Scenario inputs never alter billing totals.


**Intended audience:** Authorized developers and administrators performing approved technical investigation. No employee surveillance, cross-customer benchmarking, or replacement of official services.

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
> - **Data 360 Query Credits:** Running queries in Online Mode uses your logged-in browser session and consumes standard Data 360 query consumption, depending on your contract and query type (the extension uses metadata discovery, Core SOQL user lookups, in-memory caching and lazy loading to reduce unnecessary retrieval).
> - **No Warranty:** Provided "as is" for observability, adoption measurement, and cost-estimation workflows. See the applicable license and distribution terms.

---

---

## ✨ Visual Tour — Key USPs Beyond Native Salesforce Reports

> All screenshots were captured from v1.0.13 using synthetic data imported offline. Try the sample datasets in [`demo-data/`](demo-data/). The extension complements native Salesforce reporting with ready-to-use trace investigations; the underlying telemetry may also be available through native reports or custom queries. Figures are illustrative, not customer results.

### 1. Daily Unmetered vs. Metered Flex Credit Trends & Prod + Sandbox Reconciliation

Compare daily, weekly and monthly metered estimates with unmetered equivalents. Drill into seat-based and platform-excluded usage, skip reasons and unclassified amounts. Review available TEUE/THEC records separately from estimates. When wallet records are unavailable (for example, in an SDO, Sandbox or Trial), inspect approximate consumption from available AI usage and session telemetry.

![Daily metered estimates and unmetered credit equivalents](screenshots/06-daily-metered-unmetered.png)

<details>
<summary>Unmetered breakdown, TEUE reconciliation and no-TEUE estimates</summary>

![Unmetered usage breakdown by feature, source and usage type](screenshots/07-unmetered-usage-breakdown.png)

![Digital Wallet TEUE/THEC reconciliation](screenshots/09-teue-reconciliation.png)

![Estimated consumption without TEUE or THEC sample files](screenshots/16-no-teue-estimation.png)

*The no-TEUE example uses the default Production rate setting; it illustrates the estimation workflow rather than actual SDO consumption. Verify all figures against official billing records.*

</details>

---

### 2. Coworker Skill Intelligence, User × Skill Heatmaps & Advanced Pilot Analysis (v1.0.13)

Automatically identifies Skills from structured tool envelopes (`use_skill` / `useSkill`), displays Skill rankings, weekly adoption and User × Skill heatmaps. The Advanced pilot & execution analysis panel also supports observed version comparisons, efficiency, invocation modes, access evidence and deterministic JSON regression checks against loaded traces.

![Coworker Skill Intelligence — most used Skills and top users](screenshots/01-coworker-skill-adoption.png)

![Weekly Skill adoption and distinct observed users](screenshots/15-weekly-skill-adoption.png)

![User × Skill usage heatmap](screenshots/02-user-skill-matrix.png)

<details>
<summary>Pilot evaluation — user adoption and prompt exports</summary>

![User utilization, weekly adoption and prompt export controls](screenshots/14-pilot-prompt-exports.png)

</details>

---

### 3. Coworker CRM Create/Update Actions, Hide-SOQL Focus & Agent Delegation

When Last Modified By identifies the user, investigate Coworker's involvement using action evidence from session traces. Hide read-only queries to focus on Create & Update candidates, record references, confirmation states and reported outcomes. Review which agents received hand-offs and who initiated them. Trace evidence does not prove a committed CRM write.

![Coworker CRM actions and create/update candidate counts](screenshots/03-coworker-crm-actions.png)

<details>
<summary>CRM execution evidence and agent delegation</summary>

![CRM action execution explorer and recorded outcomes](screenshots/04-crm-action-evidence.png)

![Agent delegation analytics and hand-offs](screenshots/05-agent-delegation.png)

</details>

---

### 4. Unified Session Investigation, Tool Batches & Topic Playback

Inspect structured tool batches, user/agent messages, STDM actions and LLM requests. Internal Auto-Title requests can be collapsed, and recorded events can be explored through the session architecture and topic playback. Session load badges help identify incomplete traces.

![Topic Flow & Playback — recorded Sub-Agent execution loop](screenshots/13-topic-flow.png)

---

### 5. Interactive 3-Lane Session Architecture & Live Data Model ERDs

Explore recorded components and chronological session events across Conversation, Reasoning & Trust, and Tools & Actions. Review running credit estimates and inspect illustrative Data 360 entity relationships, metadata and execution pipelines.

![Session Architecture — recorded components and execution overview](screenshots/12-session-architecture.png)

![Three-lane execution map with playback and running estimates](screenshots/18-execution-map.png)

<details>
<summary>Interactive data model and execution pipeline diagrams</summary>

![End-to-end AI execution, Trust Layer and Flex Credits pipeline](screenshots/10-execution-pipeline.png)

![Interactive ERD for Agentforce session and billing telemetry](screenshots/11-interactive-erd.png)

</details>

---

### 6. Prompt Batch & Background AI Diagnostics

Investigate gateway requests without a mapped interactive session, including Prompt Batch (`PromptTemplateBatch`), `copilot-p13n`, Prompt Builder previews and other background features. Filter by feature, user or metering evidence and inspect the underlying records. The extension also includes Data 360 consumption and spike diagnostics, and schema-aware SQL for investigating unpriced usage.

![Prompt Batch and background gateway call diagnostics](screenshots/08-prompt-batch-diagnostics.png)

---

### 7. Trust Layer Masking Verification

Compare original and recorded masked content side by side. Review replacements and potential gaps manually; neither the comparison nor optional export masking guarantees de-identification or compliance.

![Original vs masked prompt comparison using a fictional email address](screenshots/17-trust-layer-mask-comparison.png)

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
11. [Release history](#11-release-history)
12. [License & Attribution](#12-license--attribution)
13. [Public references and responsible-use documents](#13-public-references-and-responsible-use-documents)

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
| Can I work offline or reproduce the analysis? | Import approved CSV/TSV extracts, use query pack examples and export a calculation audit. | Independently check source schemas, query scope, filtering, caps and data governance. |

### Suggested Coworker pilot workflow

1. **Define success before collecting data.** Agree on the approved pilot cohort and time window, intended use cases, eligible users, repeat usage, usefulness, quality and acceptable cost. Obtain customer/employer approval for prompt review and exports. Prefer aggregate analysis; avoid employee surveillance or individual performance judgments.
2. **Start with official data.** Review [Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-insights-home.html), [Coworker adoption queries](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html) and [Digital Wallet](https://help.salesforce.com/s/articleView?id=sf.wallet_about.htm&language=en_US&type=5). Establish the baseline and the correct denominators.
3. **Fetch a narrow, approved window.** Accept the terms, select the authorized organization and Data Space, choose date/user scope and layers, then confirm the local contract-rate estimate before fetching metrics. Inspect coverage before comparing results. Never assume missing telemetry means inactivity.
4. **Study the actual user requests.** In User Utilization select the cohort or week and export the recognized human/user-role utterances. Unlike full gateway trace inspection (which can include system context, guardrail instructions, assistant messages and tools), this export is designed to focus on user text. It is heuristic, can miss or include content, and deduplicates repeated text within sessions. Review every exported record, keep best-effort masking enabled, and never send it to an outside LLM without separate approval. This is useful for clustering common questions, identifying training opportunities and identifying possible workflows to investigate; it is not a guaranteed measure of behavior or unique business outcomes.
5. **Explore the cost context.** Set contract rate in **Rates & Multipliers**; review loaded org rates and the metering/skip-reason breakdown. Use Burn & Analytics to view metered and unmetered trends separately; use the cost hub and audit logs to trace an estimate. Reconcile with Digital Wallet. Additional Data 360 query costs may apply.
6. **Connect quality with context.** Review feedback, sampled sessions, action errors and available guardrail and feedback records where available. Validate observations with authorized owners. Track changes in comparable cohorts over time, and record caveats and follow-up questions.
7. **Prepare a responsible pilot readout.** Summarize adoption and repeat usage, common approved use-case themes, observed problems, approximate consumption and next actions. Include scope, coverage, uncertainty and independent checks. Do not include raw employee/customer text unless specifically authorized.

The application is useful because it assembles these investigation steps in one local workspace; it makes no claim that native Salesforce tools cannot perform them or that its calculations are more authoritative. The official Coworker documentation itself describes native adoption dashboards, reports and usage queries. See [public references](REFERENCES.md).

---

## 2. Key Features

### ⚡ Dual-Mode Architecture (Online + Offline Analysis)
- **Online Mode (Direct to Your Org):** Discovers available browser sessions and connects to the selected org through a restricted background service worker (uses existing session-cookie authentication rather than a configured Connected App; organization approval and compatibility with Salesforce API terms must be verified), with Data Space selection and **8 configurable Data Layers**. Switching orgs or Data Spaces starts a fresh workspace.
- **Offline CSV / TSV Mode:** Chunk-based CSV/TSV parser (8 MB chunks) for local analysis or orgs with strict API Access Control, paired with a built-in **12 SOQL + 6 Data Cloud SQL Query Pack**.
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
- **THEC:** A single grouped query for processed Flex Credit records uses the same date range as TEUE (all users), sums the recorded `unitsconsumed__c` without applying multipliers again, and keeps TEUE as a separate source for feature/action attribution. No overlap is added. Compare the displayed source variance and latest UTC timestamps; a successful query and event timestamp do not certify billing completeness. Validate against official Digital Wallet and statements. [THEC reference](https://help.salesforce.com/s/articleView?id=xcloud.wallet_thec_reference.htm&language=en_US&type=5).
- **Live Digital Wallet balance cards:** In a supported Production connection, use **Refresh live balances** to retrieve recognized Flex Credit and Data Services Credit cards (consumed, entitled, remaining and utilization percentage). These are account-level values, independent of the dashboard date/user filters. Cards remain separate; storage cards are not treated as Flex Credits.
- **Filtered consumption:** A separate section prefers processed Flex Credit aggregates from THEC when valid and covering observed nonzero TEUE orgs; otherwise it uses loaded TEUE or the connected-org estimate. Data Services remain separately sourced from TEUE. No matching Data Services records means unavailable, not zero.
- **Prod + Sandbox Reconciliation (THEC preferred, TEUE fallback):** Auto-resolves Sandbox Org IDs (`usagereportingorgid__c`) to human-readable Sandbox Names via Tooling SOQL (`SandboxProcess`) and displays both an **Org & Environment Breakdown** (Production vs. Sandbox visual split bar) and **Consumption By Type**.
- **⚡ Pull Open Sandbox Tab(s) & ➕ Add Sandbox Usage:** Pull live metered consumption from other open Sandbox tabs in Chrome or manually add Sandbox Org ID / Name / Units directly on **System Overview**.
- **Six-category financial clarity:** Separates DMO metered estimates, gateway estimates, unverified assumed metered, seat-based unmetered, platform-excluded and unclassified unmetered volume with a live visual Donut chart and editable Rate Card / Multipliers registry.

### ⭐ Agentforce Coworker Insights
- **Skill Intelligence, CRM actions and agent delegation:** Structured action evidence, most-used skills, user-by-target matrices, adoption trends, default-on **Hide SOQL / read-only queries** focus filter for Create/Update actions, clickable live-org Record ID links (truncated on UI, full in CSV, disabled for offline/Builder traces to prevent cross-org links), 3-character ID object inference, plain-English `Object unavailable` / `Outcome not established` guidance, revision-based cache invalidation, and summary/execution exports. Use the targeted bulk scan buttons in connected mode or import full STDM step payloads offline. See the [Coworker guide](COWORKER_GUIDE.md).
- **Usage & feedback** retains the existing `afcw_*` telemetry:
- Queries `afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, and `afcw_ResultInteractionEvent__dlm` (Online optional layer or Offline Data Cloud SQL 3–5):
  - **Headline Adoption & Usage:** Distinct **Active Users** across all surfaces, **Total Queries**, **Avg Queries / Active User**, and **Median Query Length** (Ask-Mode `Surface_q = Conversational` word-count formula).
  - **Surface & Engagement Analytics:** Breakdown by `Surface_q`, `queryOrigin`, `experience`, `applicationName`, `clientSource`, plus answer engagement (**Clicks, Citations, Copies**) and **Positive Feedback Rate (%)**.
  - **Top Coworker Consumers:** Ranks users by `AiSearch__SearchAgent` tokens/credits & query activity — resolving blank `UserId__c` via `GenAIGatewayRequest.CreatedById` and showing real **User Names**.
  - **Written Feedback Messages (`feedbackMessage__c`):** Displays feedback source, user name, timestamp, and one-click **Open Session** deep links bridged through `afcw_ResultEvent__dlm.agentSessionId`.

### 📊 Burn & Consumption Analytics
- Y-axis scaled charts with gridlines & legends for **Daily Token Burn**, **Daily / Weekly / Monthly Flex Credits**, and full **Consumption Analytics** with **Scope** (*Metered Only*, *All*, *Unmetered / Skipped Only*) and **Feature Focus** (*All Features*, **`AgentforceCoworker Only (DW Tag)`**, *Non-Coworker Only*):
  - **Period Trend KPIs** (2nd-half vs. 1st-half comparison)
  - **Top Sources**, **Top Usage Types**, **Consumption by Feature**, **Flex Credits by Agent**, **Flex Credits by Agent Action**, and **Metering & Skip Reason Breakdown**
  - Inline Digital Wallet guidance highlighting seat-based CRM/Slack search exclusions, prompt-only tag scope, and separate Data 360 query usage types.

### 🔍 Deep Session Explorer & Lazy Loading
- **Structured `SourceTypeMessage` & Auto-Title Handling (v1.0.12):** Automatically parses Salesforce `|[class SourceTypeMessage { ... }]` responses into a collapsible **Agent Reasoning & Tool Batches** drawer (`✓`/`✕` tool pills, counts, categories, copyable `tooluse_...` IDs) while displaying the final response as clean Markdown. Internal conversation **Auto-Title** LLM requests are tagged, collapsed by default, and excluded from User Prompt Mining.
- **Turn Action Linkage & 3-State Load Indicators (v1.0.12):** Each Agent Response includes a collapsible **Turn STDM Actions & Steps** summary jumping directly to pretty-printed STDM JSON (**Inspect JSON Tree**) and the turn's **LLM Request**. The Session List and header distinguish **✓ Fully Loaded**, **◐ Partially Loaded**, and unloaded sessions.
- **Three top-level tabs:** Unified Timeline (default), Topic Flow & Playback, and Session Architecture. Open Session Architecture for the new four-stat overview, recorded-component topology, three-lane chronological map, scrubber and timed event search. Its four sub-tabs contain Step Inspector & Event List, Token & Credit Waterfall (including the visual credit journey), Prompt Architecture & Background, and Variables Payload.
- **Interpretation:** The execution map depicts loaded trace order, not a continuous live stream or proof of causality. Untimed records may be included in the component counts but are not in chronological playback. Step counts are not chargeable action counts. Use the canonical ledger for billing estimates; the running ticker covers exact timed request-linked rows only. Excluded gateway estimates are shown separately, and unlinked ledger rows are counted without attributing them to steps.
- Paginated session browser filtered by **User**, **Week**, and **Search**; heavy prompts, responses, masked Trust Layer payloads, and STDM step I/O are **lazy-loaded only when you click a session**.
- **Diffchecker-Style Masked Prompt / Response Compare:** Side-by-side Split & Unified inline diff comparing raw vs. Einstein Trust Layer masked payloads (`prompt__c` vs. `maskedPrompt__c` and `responseText__c` vs. `maskedResponseText__c`), where the org exposes both recorded values (masked generated response text is not stored for Coworker, per Salesforce documentation), with a clickable **Detected Masked Entities Table**, Only-Changes filter, Next/Prev jump navigation, Local PII Redactor preview, and `.txt` diff export.
- **Bridged Coworker Engagement Badges:** Displays Clicks, Citations, Copies, Thumbs Up/Down, and Feedback Note counts directly in the Session Explorer header via `afcw_ResultEvent__dlm`.
- **Direct Org Domain Links:** Relative record links inside prompts and agent responses (e.g., `/lightning/r/Account/001.../view`) automatically open on your connected Lightning / My Domain.
- **Context Growth Waterfall:** Tracks token growth per call (`Δ Tokens`) and flags high context bloat or retry loops.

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
- **Complete Export Suite:** Printable Landscape Executive Briefing PDF, Financial CSV, Calculation Audit Log (CSV/JSON), Consumption Analytics CSV, Coworker Insights Summary CSV, Coworker Feedback CSV, Weekly User Adoption CSV, Prompt Sophistication CSV, Filtered User Prompts (TXT/JSON), and All-Metrics JSON.
- **Chrome Web Store Update Alerts:** Uses native MV3 `chrome.runtime.onUpdateAvailable` and on-demand update checks (use the version badge).

---

## 3. Installation

### Chrome Web Store

Install AI Trace & Credit Inspector from the [official Chrome Web Store listing](https://chromewebstore.google.com/detail/ai-trace-credit-inspector/dmmdpabahlcmkcedjccppilbhindgeip). Use the installed version displayed in `chrome://extensions/` when reporting an issue. Chrome-managed updates apply to store installations.

This GitHub repository is **not an installable extension**. Cloning or downloading the repository will only retrieve public documentation.

### Authorized local testing (optional)

If you have received an extension bundle directly from the maintainer for testing:
1. Extract the supplied bundle into a dedicated folder.
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Select **Load unpacked** and choose the extracted folder containing `manifest.json`.
4. Use a Salesforce sandbox and approved test data first. Update unpacked installations manually using the maintainer's latest bundle.

---

## 4. Org Setup & Prerequisites

Verify the following in your org before using **Online Mode** (or running exports for **Offline Mode**). Setup labels, entitlement requirements and telemetry availability may vary by release, license and org configuration; confirm with your Salesforce administrator and current official documentation:

| Area | What Must Be Enabled in Setup | Required Permissions & Notes |
| :--- | :--- | :--- |
| **1. Edition & Data 360 (Data Cloud)** | Enterprise, Unlimited, or Agentforce 1 Edition with **Data Cloud (Data 360)** provisioned and active. | Target Data Space (usually `default`) must be active. |
| **2. Einstein Audit & Feedback** | *Setup → Einstein Setup* (Turn On) → *Einstein Audit, Analytics, and Monitoring Setup* → Turn On **Audit and Feedback**. | Populates `GenAIGatewayRequest__dlm`, `GenAIGatewayResponse__dlm`, `GenAIGeneration__dlm`, `GenAIFeedback__dlm`, and `GenAIContentQuality__dlm`. Also required for **Coworker Insights**. |
| **3. AI Session Tracing (STDM)** | *Setup → Einstein Audit, Analytics, and Monitoring Setup* → Turn On **AI Session Tracing** (SSOT package ≥ `1.130`). | Populates `ssot__AiAgentSession__dlm`, `Participant`, `Interaction`, `Message`, and `Step`. Applies to new conversations after enablement. |
| **4. Agentforce Coworker & Insights *(Optional)*** | *Setup → Agentforce Coworker → Get Started → Turn On*. Assign end users the `Access_Ai_Search` Permission Set Group. | **Important for Seat-Based Pricing:** Check whether the **`Unmetered User-Based AI`** Permission Set License is required for eligible users under your contract; do not infer billing solely from license assignment. Telemetry DMOs (`afcw_*`) populate automatically when Audit & Feedback is enabled (refresh timing and availability may vary). |
| **5. User Permissions (Online Mode)** | Active org user with API + Data 360 SQL query permissions. | • Profile/PS: **API Enabled**<br>• Data 360: **Data Cloud Architect** (formerly *Data Cloud Admin*), **Data Cloud Data Aware Specialist**, or **Data Cloud User** with **Data Cloud Query Access**<br>• Data Governance: Read access to Audit, Session Tracing, and Coworker Insights DMOs<br>*(Note: Activation-only roles cannot execute Data Cloud SQL queries.)* |
| **6. Digital Wallet DLOs *(Production Only, Optional)*** | *Data Cloud → Data Spaces → default → Add Data Lake Objects* → Add `TenantUsageTypeMultiplier__dll`, `TenantEnrichedUsageEvent__dll`, and optionally `TenantHourlyEntitlementConsumption__dll`. | Available in **Production** orgs only. Skipped when absent, with fallback to the editable legacy rate card. |
| **7. Live Wallet balances (optional)** | Supported Production connection with REST API v63+ and access to the consumption-card action. | Requires applicable Digital Wallet access, including View Consumption permission where required. Missing or inaccessible cards do not prevent offline analysis. |
| **8. API Access Control** | Uses an existing browser session cookie. Confirm this method is authorized and permitted under your applicable Salesforce API terms; do not bypass controls. Use offline approved extracts if access is not permitted. | If your org blocks browser session REST APIs via API Access Control, use **Offline CSV / TSV Mode**. |

---

## 5. How to Use (Online & Offline Modes)

### Option 1: Online Mode (Direct to Your Connected Org)
1. Log into any Production or Sandbox org in Chrome.
2. Click the toolbar icon or page launcher. Authorize cookie discovery only for approved use, choose **Open in Tab** or **Pop-out**, and read/accept the workspace terms. No live initialization begins until the acknowledgement.
3. Review the **Home** tab's automatic **Permission Pre-Check** banner to verify your org & Data Space readiness.
4. Select the intended **Org** and **Data Space**, then a **Date Range** (start with *Last 7 Days* to keep Data 360 query scans small), optionally filter by **User**, adjust **Cap**, and configure **Layers (8/8)** (*Usage & Sessions, Multipliers DLO, STDM Topics & Errors, Background Calls, Feedback & Toxicity, Digital Wallet THEC / TEUE, Gateway Metadata, Coworker Insights `afcw_*`*).
5. Click **⚡ Fetch Metrics**. On your first live fetch in the workspace, review the contract-rate dialog, enter or confirm your USD price per 100,000 Flex Credits, check the acknowledgement, then select **Confirm rate & fetch**. Later fetches reuse the active rate. Available dashboards populate from retrieved sources; review coverage warnings for missing or partial results.
6. Open **Session Explorer** and choose a session to lazy-load available prompts, responses, masked Trust Layer payloads and STDM steps. Open **Session Architecture → Token & Credit Waterfall** for the existing ledger; choose the Step Inspector & Event List sub-tab for the execution map and timed events.
7. In System Overview, compare live account balances with filtered consumption separately. In Burn & Analytics, check the reporting timezone and refetch if you change it.
8. Click **Query Log** to inspect executed SQL/SOQL, row counts and local cache hits. Query text may contain confidential identifiers; do not share unredacted logs.
9. Use **Disconnect & Clear** before changing context when needed. This clears the extension workspace, not the Salesforce login. Reconnecting and switching orgs or Data Spaces start fresh workspaces.

### Option 2: Offline CSV / TSV Mode (Zero Org API Access Needed)
1. Choose **Offline CSV Mode** from the extension launcher, read and accept the workspace terms, then open **SQL Pack** in the header. This workspace does not discover Salesforce sessions or issue Salesforce API requests. Run exports separately using an authorized tool; those queries may incur charges.
2. Run **SOQL 1–12** in your SOQL export tool (e.g., *Data Export*) and export as CSV/TSV.
3. Run **Data Cloud SQL 1–6** in *Data Cloud → Query Editor*:
   - **SQL 1–2:** Production Digital Wallet DLOs (`TenantUsageTypeMultiplier__dll`, `TenantEnrichedUsageEvent__dll`)
   - **SQL 3–5:** Agentforce Coworker Insights DMOs (`afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, `afcw_ResultInteractionEvent__dlm`)
4. Click **Upload CSV** in the top-right corner and select all exported files at once (reads files in chunks; practical size depends on browser memory).
5. *(Optional)* Include the same-scope TEUE export and grouped processed-hourly THEC (SQL Pack 6) for Wallet reconciliation. Live sandbox pulls and live account balances are not available offline. If using manually entered sandbox usage, keep it separate from contract Wallet totals.

---

## 6. Tab-by-Tab Walkthrough

| Tab | Purpose |
| :--- | :--- |
| **Home** | Quick-start onboarding, live execution pipeline strip, automatic Permission Pre-Check, safe diagnostic export, and GitHub links. |
| **System Overview** | Live Flex Credit and Data Services Credit balance cards, separate filtered consumption and **Digital Wallet Reconciliation (Prod + Sandbox)** by Org & Consumption Type, seat adoption checks, Model Utilization & Latency, Feature Distribution, and Top 8 Token-Burning Sessions. |
| **Flex Credits & Cost** | Six-category metering breakdown (confirmed DMO metering, gateway estimates, unknown metering, seat-based, platform-excluded and unclassified unmetered) with visual Donut chart, Feature & User/System attribution, Calculation Breakdown, TEUE Variance, Editable Rate Card, CSV & Landscape Executive PDF export. |
| **Rates & Multipliers** | USD per Flex Credit, environment, editable fallback multipliers, matched organization records and CSV register. A separate local Action Cost Estimator compares planning scenarios; optional session evidence distinguishes recorded and estimated quantities. Scenario inputs do not change the register or ledger. |
| **Burn & Analytics** | Daily Token Burn, Daily/Weekly/Monthly Flex Credits, and **Consumption Analytics** (Top Sources, Usage Types, Feature, Agent, Agent Action, Skip Reasons, and **`AgentforceCoworker`** Digital Wallet Focus Filter). |
| **Session Explorer** | Unified Timeline, Topic Flow & Playback and Session Architecture. Inspect available user/agent messages, STDM steps, LLM traces, masking, feedback, and errors. Session Architecture contains the execution map, Step Inspector & Event List, Token & Credit Waterfall, Prompt Architecture & Background, and Variables Payload. |
| **User Utilization** | Filtered PII-masked Prompt Mining (by User, Cohort, Week), Weekly User Adoption trends, Power User Segmentation & Prompt Sophistication Matrix, and **Gateway Telemetry Breakdown (By Date & User)** with Trigger Context & Inspect modal. |
| **Coworker Insights** | Skills, CRM actions, Agent delegation, Adoption & access, Usage & feedback, Execution explorer and Tools & exports. Targeted optional skill/action scans, weekly/daily trends, user-by-target matrices and filtered reports; retains all-surface `afcw_*` metrics, engagement and feedback with session links. |
| **STDM & Guardrails** | Topic distribution, Action failure rates, Step Execution Errors, Guardrail steps, Session Abandonment rate, and clickable Feedback & Toxicity prompt/response inspection. |
| **Background Calls** | Sessionless AI calls (`copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows) with User, Feature & Metering filters (`Metered`, `Unmetered`, `Est.`), prompt viewer, and CSV/JSON/TXT exports. |
| **Data Model & ERDs** | Responsive, live-annotated Interactive ERDs (*Interactions & Billing + `afcw_*`*, *AI Metadata ERD*, *Live Execution Pipeline*) with full-screen / expanded mode, auto-fit, pan, zoom, detail drawer, and copyable SQL/SOQL queries. |
| **Diagnostics** | Raw row ingestion counts (including `afcw_*` DMOs), Session Trace Linkage Coverage (explicit reference resolution), auto-healed call counts, session abandonment rate, and Data Cloud metadata availability table. |
| **How to Use** | Accuracy & privacy notice, live Permission Pre-Check, step-by-step guide, org prerequisites, supported objects matrix, Flex Credits formula & Data 360 rate card reference, and official documentation links. |

---

## 7. Flex Credits, Coworker Insights & Prod + Sandbox Reconciliation Logic

### Three numbers, three different scopes

| View | Source and interpretation |
|---|---|
| Live Digital Wallet cards | Read-only consumption-card API. Account-level consumption and entitlement; not restricted to the selected date range or user. Remaining = max(entitlement − consumed, 0); percentage = consumed / entitlement × 100 when entitlement is positive. Separate overage is displayed when applicable. |
| Filtered Digital Wallet reconciliation | Loaded Tenant Enriched Usage Events (TEUE), including reported Production/Sandbox events. Uses a recorded credit amount (including zero and signed adjustments) when available; otherwise estimates usage value × multiplier. This is not a live balance. |
| Flex Credits & Cost Hub | Local AI Usage DMO estimates for the connected org, with gateway fallback where applicable. Includes confirmed, estimated and unverified metered exposure separately from hypothetical unmetered equivalents. |

Example: a live card with 9,634 consumed and 300,000 entitled has 290,366 remaining and 3.21% used. A dashboard filtered to the last seven days could show a different amount without implying any error. Compare matching dates, reporting timezone, credit type, environment, and available data before investigating discrepancies.

### User lookup and data minimization

Online mode resolves only IDs from loaded sessions, AI usage, gateway/Coworker activity, or relevant Coworker access and unmetered-license assignments. Names are fetched in ID-filtered Core SOQL batches; the former all-active-User directory scan and Username projection are removed. MessagingEndUser names and exact MessagingSession relationships are supported where visible to the connected user. Missing permissions or identity metadata can leave raw IDs; the first user selection is limited to relevant licensed users and users discovered from loaded activity.

### Reporting dates and scope

Live ranges support Last 24 Hours, Last 7/30/90 Days, and Custom (additional options may be available). Calendar ranges use the Salesforce org default timezone when discoverable, or a labeled UTC fallback. An optional manual reporting timezone can be set; refetch afterward. Calendar-day queries use local midnight through the next midnight (exclusive); date-only values are preserved. Last 24 Hours is a rolling interval. The calculation audit includes reporting dates and timezone. Days without loaded events are not proof of zero usage.

### Configure and inspect your rate assumptions first

Open **Rates & Multipliers** from the left navigation (or the link in the Cost Hub). Enter your contract USD per FC. The public list-price reference is $500 USD per 100,000 Flex Credits, or `$0.005` per FC, as shown on the [official pricing page](https://www.salesforce.com/agentforce/pricing/); negotiated prices may differ. Before the first dashboard, session-page or connected-sandbox fetch in a workspace (including an initial metrics fetch requested by an export), a modal requires the user to review the equivalent pack price and explicitly acknowledge it. Subsequent fetches use the active rate without another prompt. Editing the rate in Rates & Multipliers or Quick Settings updates the active estimate immediately; opening a fresh workspace requires confirmation again. Changing the pack price updates the USD/FC estimate and both rate controls; canceling the modal leaves the current rate unchanged and prevents that fetch. On-demand trace hydration and already-loaded offline analysis use the active rate without prompting again. The price assumption is kept only in the current workspace and does not alter the customer contract. Both rate inputs and the environment selector reflect the same in-memory settings. Inspect the active tier summary and the loaded `TenantUsageTypeMultiplier` rows. The calculation uses a matching multiplier record (ID, usage type/subtype/environment or tier), when available; otherwise a custom fallback override or the bundled legacy default for recognized types. Equally ranked conflicting effective rates and unsupported generic usage are unpriced, not proof of free use. The updated register recognizes additional DLO identifiers, subtype, environment and unit fields, uses effective-dated matching when historical records and event timestamps are available. The explicit metrics fetch retrieves multiplier rows newest-first with the selected row cap, or without a SQL LIMIT when No Cap is selected, and refreshes Usage DMO/TEUE data rather than serving stale local cache. Historical periods may require separate rate verification. A tier-level display is not proof that every event uses that rate. Export the register to CSV to record your assumptions. Reset tier overrides to return to the bundled legacy values. Switching org/Data Space or reopening the workspace resets in-memory settings. No edits are written back to Salesforce.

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

The same event-based metering model can describe mixed metered and unmetered usage in one org; it does not need a profile/SKU inventory to classify explicit DMO flags. However, it cannot prove a user’s current contractual entitlement or distinguish all license models when telemetry is missing. No hybrid-license optimizer or licensing calculator is included.

The Calculation Audit CSV and JSON carry structured categories and coverage warnings. To investigate a missing-metering warning, filter exported rows by `meteringCategory = metered_unverified`; review event ID, date, type, tokens, quantity, flag and formula. Blank/undated rows with zero credits may contribute to the warning count without increasing estimated credits. A missing flag is not proof of metered or unmetered consumption. Daily/weekly/monthly and financial CSVs contain category splits. Background payload exports identify query completion and available payload status separately.

### LLM response inspection and raw copy

The response viewer recognizes common structured answer envelopes and content arrays, shows readable text and retains expandable JSON and tool-call details. Unrecognized structures remain visible as JSON. **Copy Raw Response** copies the original recorded payload, not the formatted display; multiple generation payloads are joined by two newlines. The masked panel copies the recorded masked payload, not the original. These are local deterministic parsing operations, not AI inference. Inspect confidential raw payloads only with authorization. Successful retrieval does not prove text was recorded; prompt-only, empty, metadata-only and incomplete states are distinct.

### Coworker Insights Attribution & Digital Wallet Reconciliation Rules
- **User Credit Ranking (`AiSearch__SearchAgent`):** When `UserId__c` is blank on `AiAgentGenerativeAiUsage_std__dlm`, AI Trace & Credit Inspector joins to `GenAIGatewayRequest.CreatedById` (canonicalized 15/18-char) on quote-stripped `sessionId`, as an attribution heuristic, resolving available IDs to user names.
- **Median Query Length:** Computed on `afcw_QueryEvent__dlm.queryString__c` filtered to `Surface_q = 'Conversational'` (Ask mode) using word count `LEN(TRIM) - LEN(REPLACE(TRIM,' ','')) + 1`.
- **Digital Wallet Caveats:** Eligible seat-based CRM/Slack searches may be excluded from Flex Credit billing depending on entitlement and platform rules; the `AgentforceCoworker` feature tag reflects Agentforce prompt consumption only; downstream Data 360 queries appear under their own Data 360 usage types.

---

## 8. Known Limitations & Platform Notes

1. **Sandbox vs. Production Digital Wallet Cards:** Depending on the contract and available records, Digital Wallet can include production and nonproduction consumption. Avoid assuming universal pooling. Connect to Production with **Digital Wallet Prod+Sandbox (TEUE)** enabled (or use *Pull Open Sandbox Tab(s)*) for an estimated combined view, subject to completeness and billing rollups.
2. **Digital Wallet Asynchronous Rollups & Data 360 Credits:** Digital Wallet applies org-specific contract rate cards, credit reimbursements, and asynchronous rollups. Downstream Data 360 consumption (*Data 360 Queries*, *Unstructured Processing*, *Intelligent Processing*) is metered under separate Data 360 usage types.
3. **Native Insights Refresh Latency:** Native reporting and source ingestion may lag; check the actual refresh timing and scope in your organization.
4. **Row Cap Boundaries:** Supported online queries default to `5,000` rows. **No Cap** removes the selected dashboard row limit but does not bypass Salesforce limits, timeouts, pagination guards or browser memory constraints. Some query-specific limits still apply. Large queries may increase Data Cloud credit consumption. Narrow the date range or filter by user.
5. **Org Schema Variations:** Some orgs expose `std__`-prefixed fields on `AiAgentGenerativeAiUsage_std__dlm` or omit optional DLOs/DMOs (`Tenant*`, `afcw_*`). AI Trace & Credit Inspector discovers available tables/columns via `/ssot/metadata` and attempts to adapt; missing required fields can still limit available results.
6. **PII Redaction is Best-Effort:** The built-in regex + Luhn/IBAN PII redactor covers common identifiers and credentials, but free-text company names or custom internal identifiers should still be reviewed before sharing exported prompt or feedback files externally.
7. **Chrome Web Store Auto-Updates:** Automatic update banners (`chrome.runtime.onUpdateAvailable`) activate once the extension is installed from the Chrome Web Store; local unpacked installations must be updated manually.
8. **Coverage warnings:** The dismissible banner reports query-specific row caps, incomplete results, unavailable fields and failed sources. Dismiss hides the banner, not the underlying completeness state. Missing data is not proof of zero usage.
9. **Validation scope:** The maintainer reported that the v1.0.1 candidate reconciled with Digital Wallet in their tested Production org. This is a single-org observation, not a universal accuracy measurement or independent billing certification. Hybrid and seat-only orgs, sandbox/trial configurations and other scenarios still need validation. Unknown final metering is conservatively included in estimated exposure and separately identified; it does not prove a charge. User-only prompt extraction is heuristic, not a guaranteed filter.
10. **Coverage edge cases:** v1.0.3 removes identical identified Usage DMO repeats and excludes conflicting identified rows with a warning. Anonymous records cannot be safely deduplicated. Explicit signed/zero TEUE amounts are retained and local sandbox estimates remain separate from contract-scoped TEUE. Non-Flex-only TEUE is not evidence of zero Flex consumption. Source delays, missing rows and incomplete joins can still affect reconciliation.

---

## 9. Privacy & Security Architecture

Full policy: **[PRIVACY.md](PRIVACY.md)** · [Security reporting](SECURITY.md)

- **Local browser analytics (no developer backend):** All CSV/TSV parsing, graph linking, Flex Credit math, Coworker Insights aggregations, PII redaction, and diagram rendering run exclusively in your browser's local RAM. The extension has no developer-operated backend or telemetry; live mode sends queries to the selected Salesforce org. User-initiated exports and external links are separate actions.
- **RAM-Only Session Token:** The service worker alone reads the org `sid` cookie and sends it over HTTPS to the selected org. Inspector pages receive only connection metadata and a non-bearer SHA-256 session binding. A changed session requires a fresh workspace. Credentials are never written to extension storage.
- **Minimal Manifest V3 Permissions:** Requests only `cookies` and `tabs`, scoped via `host_permissions` exclusively to official org domains.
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

## 11. Release history

### v1.0.13 — Advanced Coworker Pilot Analysis & Hydration Coverage

- Added `coworker-advanced.js` inside Coworker Insights with 6 analysis modes: Skill portfolio & adoption, Skill efficiency & versions, Delegation & routing, CRM action lifecycle (`Proposed` / `Confirmed` / `Rejected` + field diffs), Skill access & setup readiness (`AiSkill` / `AiSkillVersion` / `AiSkillShare` read-only describe), and deterministic local Skill regression tests.
- Added per-layer session hydration coverage tracking (`Variables`, `Participants`, `Interactions`, `Usage`, `Messages`, `Steps`, `Gateway`) and schema-aware column resolution for the **Inspect Unpriced** SQL generator. See [v1.0.13 validation](VALIDATION_1.0.13.md).

### v1.0.12 — Performance, Trace Readability, Coworker Polish & Hardening

- Deferred dashboard rendering (`dirtyViews`) with automatic pre-export flushing, revision-based Coworker cache invalidation, 100-row lazy Background Calls pagination, and debounced Explorer search for smooth 30-day analysis.
- `SourceTypeMessage` reasoning/tool-batch drawer, Auto-Title detection & prompt-mining exclusion, Turn STDM Actions ↔ LLM Request jumps with pretty JSON/Tree viewer, and 3-state session load indicators (`✓` / `◐`).
- Default-on Coworker **Hide SOQL / read-only queries** filter, provenance-checked clickable Record ID links, 3-char ID object inference, Data Layer Presets, opt-in 30-minute billing query reuse, in-flight Data Cloud query dedup, `~` estimate prefixes, expanded MV3 CSP, single-read SQL hardening, and synchronized mandatory update persistence. See [v1.0.12 validation](VALIDATION_1.0.12.md).

### v1.0.11 — Mandatory Chrome update gate

- Enforces Chrome-confirmed extension updates across popup, launcher, and workspace using the browser-owned toolbar badge/title without adding permissions or storage.

### v1.0.10 — Maintenance release

- Removed unused prototype assets, fixed Session Explorer Learn Mode Step 3, batched timeline observer updates, debounced architecture resizes, and aligned native light/dark form controls. See [v1.0.10 validation](VALIDATION_1.0.10.md).

### v1.0.9 — Coworker Intelligence and Studio refresh

- Redesigned UI and icons, improved navigation and density controls; enhanced Skills, CRM action and delegation analytics with selective live evidence retrieval and local cache reuse.
- Exact Timeline/Architecture event navigation, tool identifiers, collapsed guides and improved Learn Mode. Billing formulas and permission scope preserved; see [validation](VALIDATION_1.0.9.md) for tested scenarios and remaining acceptance checks.

### v1.0.8 — Interactive Session Architecture

- Three top-level session tabs with deep-dive sub-tabs in Session Architecture.
- Four-stat overview, component topology, swimlane map, playback, search and step details. Playback shows linked metered, unmetered and excluded gateway amounts separately.
- Integrated read-only action billing evidence and local flat-versus-applicable-10K action estimator in Rates & Multipliers.
- Existing v1.0.7 query, rate, metering, Wallet reconciliation and import engines unchanged. See [validation](VALIDATION_1.0.8.md) for candidate-specific results and outstanding issues.

### v1.0.7 — Trace linkage, Coworker evidence and offline reliability

- Explicit reference-based coverage, deduplicated Coworker evidence, distinct Wallet units and transactional offline imports.
- Unknown generic usage and conflicting effective rate records remain unpriced. See [historical validation](VALIDATION_1.0.7.md).

### v1.0.6 — Coworker execution and licensing (previous release)

- Coworker Insights: visual seat/usage/trial pathways, permission assignment evidence, distinct observed-user adoption, direct prompt-only scenario model and Skill/search/delegation counts. Current assignments cannot establish purchased or historical entitlements.
- Unified Timeline: recognizes recorded `use_skill`, `enterprise_search` and `delegate_to_agent` steps; opens candidate or uniquely correlated delegated sessions. Inference requires a matching target, normalized query and a bounded time window; ambiguous/missing evidence is not attributed. Explicit payload references are shown separately. No linked costs are added to the parent.
- Data 360: show exact session/request Wallet references only with known matching org scope. Feature names and timestamps alone are insufficient. Data Services Credits charts exclude legacy Einstein Requests, storage, Flex Credits and unknown cards; amounts must be provided or calculable from recorded multiplier and usage.
- No new host/browser permissions or automatic Data Cloud query calls for these views. Step details and candidate messages are hydrated using existing on-demand session loading. Live validation is required; absence of a trace is not proof of no consumption.

[Salesforce Coworker data](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html) · [Billing](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations.html) · [User access](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html).

### v1.0.1 — Maintenance update

- Compact icon-led header, with Inspector version sourced from the installed manifest.
- Live Wallet balance cards and separate filtered consumption reporting, preserving the original System Overview.
- Org-timezone reporting and date-range improvements; expanded multiplier metadata handling and query row/column mapping.
- User-attributed background calls in Session Explorer, Background Calls user filter and JSON response parsing/raw copy improvements.
- Preserves the original v1.0.0 metering assumptions and coverage warnings; no additional license/SKU discovery or hybrid optimization dashboard.
- Maintainer-reported Production reconciliation match; other orgs and edge cases remain subject to verification.

### v1.0.0 — Original release

- Background service-worker credential handling, restricted Salesforce read/query requests, session-change detection and explicit Offline CSV Mode.
- Fresh workspaces for org/Data Space switching, reconnect and disconnect.
- Bounded in-memory query caching, improved polling, pagination, cancellation and timeout handling, including `ResultsProduced` readiness handling.
- No Cap option for supported queries, query-specific dismissible coverage warnings and improved sandbox reconciliation retrieval.
- Schema-aware session feedback and content-quality queries, including support for orgs using `feedbackId__c` rather than `id__c`.
- Default orphan PII masking, sensitive-export confirmations and CSV formula-injection protection.
- Collapsed-by-default navigation, collapsible header and dashboard sections, and improved layout and accessibility controls.
- Dedicated contract rate and multiplier register, user acknowledgement, explicit launcher cookie-discovery authorization, and clear source and estimate disclosures. The original icon assets and six themes are retained. See [CHANGELOG.md](CHANGELOG.md) for details and remaining validation gates.

---

## 12. License & attribution

Developed and maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/). This repository is a documentation and support portal; its existing [MIT license](LICENSE.txt) is retained. Refer to the license supplied with any extension distribution for its applicable terms. MIT is permissive: recipients of licensed software can exercise the license rights, including redistribution, subject to its notices. It does not require a separately published source repository. This notice does not revoke previously granted rights. The installable extension is client-side code that can be inspected; delaying GitHub source publication does not make distributed code confidential. Third-party licenses still apply. Review license provenance and any intended future licensing change before release.

Agentforce, Data Cloud, Data 360, Digital Wallet, Einstein and Salesforce are trademarks of Salesforce, Inc. This is an independent community tool, not affiliated with, endorsed by, sponsored by or officially supported by Salesforce, Inc.

## 13. Public references and responsible-use documents

- [Official documentation and reference register](REFERENCES.md) — checked reference register for usage, Coworker, billing, DMO and query APIs.
- [User Agreement](TERMS.md) — authorization, permitted use, financial and privacy limitations, and user responsibility.
- [Privacy Policy](PRIVACY.md) — data handled, cookie access, network behavior, retention and exports.
- [Security guidance](SECURITY.md) — safe testing and private vulnerability reporting.
- [Changelog](CHANGELOG.md) — release history.
- [v1.0.13 validation](VALIDATION_1.0.13.md) — current v1.0.13 checks and remaining live acceptance.
- [v1.0.12 validation](VALIDATION_1.0.12.md) — historical v1.0.12 RC2 checks.
- [v1.0.10 validation](VALIDATION_1.0.10.md) — historical maintenance release checks.
- [v1.0.9 validation](VALIDATION_1.0.9.md) — historical merged-build checks.
- [v1.0.8 validation](VALIDATION_1.0.8.md) — historical candidate checks.
- [Pricing research](PRICING_AUDIT_1.0.8.md) — action-unit assumptions and implementation limits.

**Release readiness:** Validate the installed extension in an authorized sandbox, confirm organization-specific access and costs, and verify the applicable platform terms. The live mode uses existing session-cookie authentication; use it only where permitted. If it is not approved, use authorized offline extracts. No Salesforce or Google endorsement, legal clearance, or independent security certification is claimed.
