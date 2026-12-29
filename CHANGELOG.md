# Changelog

## 1.0.13 — Advanced Coworker Pilot Analysis & Per-Layer Hydration Coverage

- **Advanced Pilot & Execution Analysis (`coworker-advanced.js`):**
  - Added a collapsible **Advanced pilot & execution analysis** panel inside Coworker Insights with 6 modes and CSV export: **Skill portfolio & adoption**, **Skill efficiency & versions** (p95 latency, success rate, explicit/automatic invocation mode, version comparison), **Delegation & routing**, **CRM action lifecycle** (`Proposed / pending`, `Confirmed`, `Rejected / cancelled`, and structured `oldValue → newValue` field diffs), **Skill access & setup readiness** (read-only `AiSkill` / `AiSkillVersion` / `AiSkillShare` describe & permission assignments), and **Skill regression tests** (deterministic local JSON test runner + downloadable template, zero AI inference or network calls).
- **Hydration Coverage & Schema-Aware Diagnostics:**
  - Added per-layer hydration coverage tracking (`Variables`, `Participants`, `Interactions`, `Usage`, `Messages`, `Steps`, `Gateway`) in `live-sync.js` and updated `getSessionLoadState()` so partial hydrations accurately show `◐ Partially Loaded` with **↻ Load Complete**.
  - Upgraded **Inspect Unpriced** SQL generation in `inspector.js` to resolve actual org column names (`std__` vs. unprefixed) from discovered Data Cloud metadata.
  - Added read-only `sobjects/(AiSkill|AiSkillVersion|AiSkillShare)/describe` (no query params) to the service-worker allowlist in `background.js` and `describeSkillFields()` in `sf-client.js`.
  - See [validation](VALIDATION_1.0.13.md).

## 1.0.12 — Performance, Trace Readability, Coworker Polish & Hardening

- **30-Day Performance & Anti-Lag:**
  - Deferred rendering of hidden dashboards via `dirtyViews`, automatically flushing required views (`flushDirtyViews()`) before Executive PDF printing and JSON/CSV/Custom exports.
  - Added revision-based + step-payload-digest memoization to `coworkerIntelligence.collect()` with explicit cache invalidation (`bumpDataRevision()` / `coworkerIntelligence.invalidateCache()`).
  - Paginated Background / Sessionless Calls (`#tblOrphanRequests`) into 100-row lazy slices (**Load Next 100** / **Show All**) while preserving complete CSV/JSON/TXT exports.
  - Precomputed session timestamps before sorting, debounced Explorer search (`150ms`), and removed the high-frequency `subtree: true` workspace `MutationObserver`.
- **Session Inspector & Trace Readability:**
  - Added a balanced-brace parser and UI renderer for Salesforce `|[class SourceTypeMessage { ... }]` agent responses: intermediate thoughts and `toolBatch` calls collapse into **"🔍 Agent Reasoning & Tool Batches"** (with `✓`/`✕` tool pills, counts, categories, copyable `tooluse_...` IDs, and raw payload toggle) while the final `agentMessage` renders cleanly as Markdown (and cleans Timeline / Prompts+Responses exports).
  - Detected internal **Auto-Title** LLM requests (`Produce a title for the message delimited by <message> tags`), tagging them `🏷️ Auto-Title`, collapsing them by default, showing the extracted message cleanly, and excluding them from User Prompt Mining exports.
  - Added a collapsible **"⚙️ Turn STDM Actions & Steps"** summary on Agent Responses linking directly to pretty-printed STDM step JSON (**Inspect JSON Tree**) and the turn's **LLM Request**.
  - Added 3-state session load indicators: green `✓` (`✓ Loaded in RAM` / `✓ Loaded (Offline)`), amber `◐` (`◐ Partially Loaded`), and unloaded.
- **Coworker Intelligence & Query Controls:**
  - Added **Hide SOQL / read-only queries (focus on Create & Update)** (checked by default on **CRM actions** and **Execution explorer**) with live hidden-count indicator.
  - Turned Record IDs into clickable Salesforce links truncated to 2 on UI (`+N more` expander, full list in CSV), gated by `canLinkToConnectedOrg()` so offline imports and Builder traces render plain `<code>` IDs and never open in the wrong org.
  - Added conservative 3-character standard Salesforce ID object inference (`Account (from ID)`, `Opportunity (from ID)`, etc.) and plain-English helper notes for `Object unavailable`, `Outcome not established`, and bulk scan vs. lazy session loading.
  - Added **Data Layer Presets** and an opt-in **Reuse complete billing queries (up to 30 min)** toggle inside the **Layers** popover, backed by in-flight Data Cloud query deduplication (`pendingDc`), epoch invalidation, and `structuredClone` cache isolation.
- **UI, Estimates, Security & Update Gate:**
  - Preserved the v1.0.11 2-row compact header, restored creator attribution and all 6 curated themes cleanly, removed the `#v109ViewCrumb` badge so `#liveOrgPill` stays visible, added the Accuracy Warning card on Home, and applied consistent `~` prefixes to local estimates (keeping reported Wallet THEC/TEUE totals exact).
  - Expanded MV3 CSP (`img-src 'self' data: blob:; frame-src 'none'; font-src 'self' data:;`), enforced single-statement read-only SQL (`isSingleRead` rejecting `;`, `--`, `/*`), rejected encoded path traversal and duplicate query parameters, set `referrerPolicy: 'no-referrer'`, synchronized mandatory update persistence (`updatePersistPromise`), and handled `UPDATE_REQUIRED` directly in `sfFetch()`.
  - See [validation](VALIDATION_1.0.12.md).

## 1.0.11 — Mandatory Chrome update gate

- Automatically responds to a Chrome-confirmed update-ready event; the browser-owned action badge communicates pending updates and the popup, launcher and workspace require updating before continuing.
- No repeated Web Store polling, new permissions or changes to billing and query logic. A missing, failed or throttled check alone does not block offline use.
- Mocked lifecycle, worker restart, popup, launcher, workspace and offline regression tests passed. Installed Chrome and live-org acceptance are pending.

## 1.0.10 — Maintenance release

- Retains the v1.0.9 UI; removes unused v1.1.0 prototype assets.
- Carries forward the logic-only Coworker evidence update: discovery across loaded headers, full associated session history, shared deduplicated action counts and safe reuse of complete query results.
- Corrects Session Explorer Learn Mode Step 3; batches timeline observer work and debounces architecture resizing. Empty badges are hidden and native controls follow light/dark canvas themes.
- Preserves financial calculations, manifest permissions, read-only API boundaries and offline features. See [validation](VALIDATION_1.0.10.md).

## 1.0.9 — Coworker Intelligence & refreshed Studio UI

- Refreshed the Studio interface, popup, page launcher and extension icons, retaining existing features. Added active-view breadcrumb, collapsed-rail tooltips, Comfy/Compact density and Alt+B rail toggle; retained all six themes. Preferences are in-memory.
- Coworker Insights opens on Skills and includes CRM actions, Agent delegation, Adoption & access, Usage & feedback, Execution explorer and Tools & exports. Added clickable rankings, filtered user-by-target matrices, scrolling UTC daily/weekly trends, bounded execution explorer and separate summary/execution CSV reports.
- Recognizes structured skill envelopes such as `actionName: use_skill` and `actionInput.developer_name`, including camelCase variants. CRM create/update and delegation evidence uses conservative structured-tool classification, record/object references and explicit trace outcomes. Reported success does not certify a committed CRM write.
- **Get all skill insights** and **Get all action insights** perform optional targeted, bounded, schema-aware STDM scans across remaining loaded session headers. Complete lazy-loaded sessions and completed scans are reused and merged by session/step identity; incomplete batches can be retried. Skill-only scan omits output payloads. Fetch missing payloads targets known step IDs; Refresh local rebuilds from memory without a query. Data 360 queries may consume credits.
- Optional authorized visible AiSkill and permission-set label lookup; no assignments or record writes.
- Unified Timeline defaults to user/agent conversation; STDM and LLM filters remain available. Tool-role badges and exact bidirectional Timeline/Architecture event links include reasoning-step visibility. Excluded gateway estimates remain separate from playback subtotals.
- Collapsed setup and execution/consumption guides, improved Learn Mode navigation, aligned collapse/expand controls, initial empty-state rendering and coverage notices.
- Preserved canonical billing behavior, Wallet reconciliation, offline analysis and browser permissions. No new third-party service or storage. See [validation](VALIDATION_1.0.9.md) for the five focused regression suites and outstanding live org checks.

## 1.0.8 — Consolidated 3-Tab Session Inspector & Redesigned Session Architecture

- **Consolidated 3-Tab Session Inspector:** Streamlined Session Inspector from 6 tabs down to 3 (`📜 Unified Timeline`, `🕸️ Topic Flow & Playback`, and `🏗️ Session Architecture`) by integrating **Token & Credit Waterfall**, **Prompt Architecture & Related Background Calls**, and **Variables Payload** as deep-dive sub-tabs directly inside `Session Architecture`.
- **Redesigned Session Architecture Workspace (`session-architecture.js` / `.css`):**
  - Added a **4-Stat Sparkline KPI Strip** (Session Duration, Total Tokens, Metered Estimate FC, Unmetered Equivalent FC).
  - Preserved and restyled V1.0.7's **Recorded Components** topology diagram with zoom and one-click jump to each component's first recorded event.
  - Upgraded the Execution Map to a **3-Lane Interactive Swimlane Map** (*Conversation*, *Reasoning & Trust*, *Tools & Actions*) with Bezier step paths, future dashed states, metered/unmetered/unpriced credit badges, fullscreen focus mode, keyboard playback (`←`/`→`/`Space`), and a local **Running Credit Ticker** (exact timed request-linked events only; excluded estimates displayed separately).
  - Added a **Split Event List + Step Detail Inspector** with search, category filters (*Metered*, *Unmetered*, *LLM calls*, *Conversation*, *Tools*, *Errors / Unpriced*), token split bar, and direct links to Full Request Inspector and Unified Timeline.
- **Preserved core engines and permissions:** The original accounting, THEC/TEUE reconciliation, Coworker evidence, live query and offline import engine files are unchanged from v1.0.7. The manifest changes only the version; existing permissions and host scope remain unchanged.
- **Playback credit display correction:** Excluded gateway estimates never enter metered or unmetered playback totals, event badges or linked-row sparklines. Excluded and unpriced evidence remains visible; standalone rows remain in the canonical waterfall.
- **Rates & Multipliers — Action Cost Estimator:** Local comparison of flat text-action and applicable 10K eligible-token assumptions, monthly/annual cost, retries, environment and editable scenario rates. Optional loaded-session action billing evidence distinguishes observed steps, recorded quantities, inferred quantities and prompt units. The estimator does not change the canonical ledger, contract register or Wallet totals. See [validation](VALIDATION_1.0.8.md).

## 1.0.7 — Trace linkage, Coworker evidence and offline reliability

- Replace the workspace-wide Graph Health gauge with **Session Trace Linkage Coverage**: weighted resolved explicit references, excluding sessionless, unscoped, synthetic and heuristic-only references; missing headers or applicable references show N/A. Topic Flow topology diagnostics remain separate.
- Preserve established usage calculations and rates. Flag generic unknown usage types and same-ranked conflicting effective rate records as unpriced; no assumed standard-prompt charge.
- Separate Flex Credits, Data Services Credits, Einstein Requests and storage; remove repeated identified Wallet rows and exclude conflicting identities. Preserve zero and signed adjustments.
- Coworker scorecard uses distinct observed users, deduplicated query/result evidence, conservative delegation, current assignment evidence, direct-usage scenarios and group-level repeated-query review with text hidden by default. No AI inference, no automatic entitlement detection or child-cost aggregation.
- Offline CSV/TSV replacement is transactional, with per-file recognition counts, unsupported/empty extract warnings and prior dataset restoration on failure. Added grouped THEC import via SQL Pack 6. Clear stale identity, entitlement and sandbox state between batches.
- Core and Tooling SOQL pagination fails closed on missing/repeated continuation locators; current assignment checks refresh. No new permissions or external services.
- 89 automated mock/fixture tests pass; see validation report for migrated legacy tests, known limits and manual Chrome/org checklist.

## 1.0.6 — Coworker execution & licensing

- Rebased on the supplied v1.0.5 ZIP; original navigation, home screen, popup styles, themes, and credit engine retained. No Visual Lab.
- Coworker execution layer: license pathways and current assignment checks, pilot direct prompt scenario, skill/search/delegation steps in Unified Timeline, explicit or conservative inferred hand-offs, same-org exact Data 360 Wallet references.
- Core SOQL now checks both unmetered permission pathways; optional TEUE identifiers are fetched only when available in discovered schema. No additional Data Cloud queries. Data Services Credit dashboard excludes other cards and unknown amounts.

## 1.0.5 — Data Cloud Features Dashboard, Topic Flow & Bottleneck Diagnostics, Builder Trace Analyzer, Prompts + Responses Export & Custom Export Selector

- **Zero Calculation Logic Changes & Zero New Permissions:** `inspector.js`, `live-sync.js`, `sf-client.js`, `background.js`, `credit-overview.js`, `release-notice.js`, and `compact-header.js` remain untouched. Permissions stay strictly `cookies` + `tabs` with 100% RAM-only processing.
- **New Data Cloud (Data 360) Features Dashboard, Reports & Graphs:** Added a dedicated `☁️ Data Cloud Features` tab analyzing Data Services Credit consumption (Ingestion/Pipelines, Transforms, Identity Resolution, Data Queries, Unstructured & Intelligent Processing, Calculated Insights, Segmentation, Activations, Storage, Zero-Copy), Daily Burn with automated **>1.5× Spike Detection**, Org/Environment split, Data Space object coverage, and CSV/JSON exports.
- **Session Explorer — Topic Flow Graph, Diagnostics, FSM & Playback:**
  - Added a **Session KPI & Topic Flow Trail** strip (Duration, Turns, LLM Calls, Actions, Errors, Containment / Escalation).
  - Added a **`🕸️ Topic Flow & Playback`** tab featuring an interactive SVG Topic Transition Graph, automated **Graph Health & Bottleneck Diagnostics** (cycles / ping-pong loops, self-retries, disconnected islands, graph density/diameter, bottleneck topic centrality), **Sub-Agent FSM View**, keyboard step playback (`←`/`→` or `J`/`K`), fullscreen zoom/pan modal, and **Copy Analysis (.md)**.
  - Added **STDM Variable Diffs** highlighting only added, changed, or removed variables per step plus **Granular Noise Filters** (Variable Updates, Reasoning/Grounding, Hide Internal Variables).
  - Added a **Collapsible JSON / YAML Tree Inspector Modal** for nested payloads and a **`🧠 Prompt Architecture`** reference tab with dual Technical + Plain-English explanations.
  - Added a **Zero-Credit Builder Trace Analyzer** (Paste, Drag-and-Drop, or Upload Agentforce Builder / DX plan JSON directly into Session Explorer).
- **User-Level "Prompts + Responses (All Sessions)" Export:** Added `.txt` and `.json` exports pairing every user prompt chronologically with the agent's response across all sessions for a user (or filtered User / Cohort / Week), with PII masking and on-demand Online hydration.
- **Customizable "Export All" Modal (Extract Selector):** Clicking the topbar Export button now lets you select exactly which sections to export (Global Stats, Financial Ledger, Feature/Model Attribution, Daily Burn, Data Cloud Consumption, STDM & Guardrails, Coworker Insights, Session Summaries, User Prompts Only, User Prompts + Agent Responses, Background Calls) in JSON, CSV, or TXT format.
- **UX Polish & First-Timer Guided Learning Mode:**
  - **Single-Topic Sub-Agent Promotion & Sticky Playback:** In `Topic Flow & Playback`, the playback toolbar is now sticky, inline `◀ Prev / Next ▶` buttons appear directly on the Sub-Agent FSM card, and single-topic sessions automatically promote the Sub-Agent Execution Loop + Step Inspector to the top so every step transition is immediately visible.
  - **Collapsible Session Inspector Header:** Added a `▴ Hide Header / ▾ Show Header` toggle with a single-line compact summary (User, Tokens, Credits, Containment) to maximize workspace reading area.
  - **Prompt Architecture Trace & Background Call Linking:** Every row in `Active Session Prompt Phase Breakdown` now links directly to **🔍 Inspect** (Request Inspector Modal), **↗ Timeline** (auto-expands & scrolls to the exact LLM Trace card), and **⚙️ Background** calls, plus displays related unlinked background calls from the same user/time window.
  - **🎓 Interactive First-Timer Learn Mode & 🎨 Calm UI:** Added a topbar `Learn Mode` coach banner tailored for developers/architects running on an SDO or client Sandbox for the first time (interactive click-to-highlight checkpoints + guided path) and a `Calm UI` mode to tone down color clutter.
  - **Coworker Top 10 Topics Workflow:** Clarified in Coworker Insights and Glossary that the extension performs zero AI inference; added one-click **All Prompts Only (.txt/.json)** exports plus a **Copy Approved-LLM Prompt** template for clustering Top 10 Coworker Topics in an approved enterprise LLM.
- **Shadow-DOM Page Launcher (`content.js`):** Isolated the floating launcher and drawer inside a closed Shadow DOM so Salesforce Lightning CSS updates cannot distort it.
- **Updated Docs & Glossary:** Added a comparison guide explaining how AI Trace & Credit Inspector helps bridge current Salesforce observability & Digital Wallet reporting limitations, plus 8 new searchable Glossary entries.

## 1.0.4 — UI/UX Redesign, Component Restructuring, Searchable Glossary & Dual TXT/JSON Exports

- **Zero Calculation Logic Changes:** `inspector.js`, `live-sync.js`, `sf-client.js`, `background.js`, `credit-overview.js`, `release-notice.js`, and `compact-header.js` are preserved byte-for-byte from v1.0.3. All THEC/TEUE reconciliation, six-category metering, multiplier precedence, and query broker behavior remain identical.
- **Restructured Tabs & Cards:**
  - **Home:** Added an interactive 8-item *Org Prerequisites & Features to Enable* checklist (RAM-only), updated Online/Offline quickstart steps (including THEC, live balances, and `.txt`/`.json` exports), and a 6-card Quick-Jump Workspace Directory.
  - **System Overview:** Streamlined into an executive snapshot with live account balances, a color-coded Quick Summary Strip linking to FinOps and Coworker views, semantic KPI cards, Model Latency, Feature Distribution, and Top Sessions.
  - **Flex Credits & Cost Hub:** Organized into 3 clean sub-tabs (*Cost & Metering Split*, *Digital Wallet Prod + Sandbox* relocated from System Overview alongside TEUE Variance, and *Calculation Breakdown & Audit*). Removed duplicate Multiplier Registry table.
  - **Burn & Analytics:** Organized into 2 sub-tabs (*Burn Trends* with unified `Chart | Ledger | Split` switchers pairing each chart with its exact ledger to eliminate redundancy, plus *Consumption Breakdown*).
  - **Rates & Multipliers:** Consolidated as the single source of truth for contract rate, visual 5-step calculation precedence, tier overrides, and loaded org multiplier records.
  - **Coworker Insights:** Consolidated the *Employee AI Seat Adoption & Unmetered Entitlement Check* card above `afcw_*` telemetry.
- **Prominent Active Rate Pill in Header:** Added an always-visible active USD/FC + Environment + Source pill in the top bar with a quick-glance popover and direct jump to the Contract Rate Register.
- **Semantic Color System:** Applied consistent, theme-aware color tokens across all 6 themes (`light`, `frost`, `sand`, `cobalt`, `dark`, `forest`) for Metered, Seat-Based Unmetered, Platform-Excluded, Cost/Wallet, Unclassified, Users, and Alerts.
- **Searchable Glossary & Inline Explainers:** Added a persistent `📚 Glossary` modal (and inline `?` buttons) with instant search, category filters, and a side-by-side comparison matrix explaining *Platform-Excluded* vs. *Seat-Based Unmetered* vs. *Unclassified* vs. *Metered* and their exact `AiAgentGenerativeAiUsage_std__dlm` basis.
- **Expanded `.txt` & `.json` Exports:** Added `.json` exports for Session User Prompts, Full Session Timeline, Gateway Bucket Prompts, Flex Credit Burn, and Token Burn; added `.txt` prompt transcript exports for Background Calls; and added companion `.json` prompt buttons on User Utilization and Cost Hub rows.
- **Version Sync:** Updated `manifest.json`, `popup.html`, and `content.js` to `1.0.4`.

## 1.0.3 — Scoped identities and refreshed rate data

- Prefer complete processed hourly Flex Credit aggregates (THEC) in Production Digital Wallet reconciliation; fallback to TEUE when unavailable, incomplete, invalid or missing observed nonzero org coverage. Show source variance and UTC event/hour timestamps. Do not combine overlapping records; AI Usage DMO, rate logic, detailed TEUE attribution, date filters and live balances unchanged. Verified sample: 4,296 Production + 386 Sandbox FC = 4,682 FC; other orgs and periods require validation. Five targeted THEC tests passed. Existing regression suite: 45/49 passed on both prior and updated patch (same four pre-existing failed assertions); real-org and browser validation of the new integration remain outstanding.

- Rebased on the actual published v1.0.2 ZIP; unchanged compact header, existing layout, permissions and user-authored dynamic feature labels.
- Name resolution restricted to observed activity or relevant license assignments; supports MessagingEndUser and exact MessagingSession links.
- Multiplier SQL honors selected row cap, No Cap, and descending time sort. Explicit metrics fetch refreshes source data; connected sandbox fetch respects row cap and available schema.
- Date-effective multiplier matching, exact-ID trace attribution, row-local token fallback and Coworker/Vibes cache handling for fallback only. Reported Usage DMO quantities take priority.
- Identified duplicate usage safeguards, signed/zero TEUE amount handling, and separate sandbox estimates to avoid double counting. Audit retains dynamic feature attribution and raw evidence.
- Tested with synthetic fixtures; validate real-org reconciliation and source completeness before release.


## 1.0.1 — Maintenance update

Based on the original published v1.0.0, not the experimental strict-metering branch.

- Added live Flex Credit and Data Services Credit balance cards for supported Production connections, with consumed, entitled, remaining and utilization percentage. Filtered period consumption remains separate from live account balances.
- Preserved the original System Overview and six-category metering model, including separately identified unverified estimated metered exposure.
- Org-default timezone reporting, manual timezone override, calendar-day query boundaries, expanded date ranges and reporting-date audit fields.
- Expanded org multiplier field and unit handling, effective-date filtering and conflict selection; improved SQL response metadata mapping.
- Session Explorer now includes attributable background requests; added a Background Calls user filter and improved structured response rendering and raw copy.
- Compact header and Inspector version display sourced from the extension manifest.
- Added scope and sandbox-lag guidance. No licensing/SKU optimization calculator or new license discovery.

**Validation:** Maintainer reported a Production Digital Wallet reconciliation match for the tested org. This is not a cross-org billing accuracy certification. The original duplicate Usage DMO ID, manual sandbox overlap, nonpositive TEUE credits, and non-Flex-only TEUE edge cases remain documented in the README.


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
