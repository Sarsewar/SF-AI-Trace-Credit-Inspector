# Chrome Web Store Listing (v1.0.5 — Copy-Ready)

## Name
AI Trace & Credit Inspector

## Short Description (≤132 chars)
Local, read-only Salesforce Agentforce & Coworker trace debugger: conversation history, governance, SDO learning & credit insights.

## Category
Developer Tools

## Detailed Description
AI Trace & Credit Inspector is a free, independent, 100% local Chrome extension for Salesforce Architects, Developers, and Admins working with Agentforce, Agentforce Coworker, and Data 360. It bridges practical day-to-day gaps in native observability—focusing on Agentforce Coworker pilot evaluation, user-level conversation reconstruction, background AI diagnostics, AI governance, and hands-on SDO / Sandbox learning & debugging—with Flex Credit & Data Cloud consumption tracking as supporting capabilities.

All analytics run strictly in browser RAM using local rules and calculations. There is no developer-operated backend, no tracking, no ads, and zero in-extension AI/LLM inference.

### Why Teams Use It Alongside Native Salesforce Tools
Salesforce already provides Coworker Insights, Digital Wallet, Trust Layer reports, and Sessions & Intents. AI Trace & Credit Inspector complements them where engineers and pilot leads hit everyday friction:

- **Agentforce Coworker Conversation Reconstruction (Primary Differentiator):** Auto-stitches 10+ fragmented STDM (`ssot__AiAgent*`), Einstein Audit (`GenAI*`), and Coworker (`afcw_*`) DMOs into a single chronological session timeline—and resolves opaque `005...` User IDs to real human names at 0 Data Cloud credits via Core SOQL.
- **User-Level Prompt & Response History (Primary Differentiator):** Export every human prompt paired chronologically with the agent's response across all sessions for a specific user, cohort, or week (`.txt` / `.json`) for quality review and hallucination audits—or export clean Prompts-Only transcripts (PII-masked) to cluster Top 10 Coworker Topics in your organization's approved enterprise LLM.
- **Background AI Execution Diagnostics (Primary Differentiator):** Inspect sessionless and background LLM calls (`copilot-p13n`, Prompt Builder previews, Flows, Apex, batch jobs) linked directly from Prompt Architecture into the Unified Timeline and Background Calls view.
- **Bulk Conversation Export & AI Governance (Primary Differentiator):** Customizable Extract Selector lets you pick from 11 workspace datasets (JSON, CSV, or TXT) with best-effort local PII masking, Einstein Trust Layer Masked vs. Original Diff Compare, toxicity flags, and thumbs up/down feedback triage.
- **Built for SDO & Sandbox Learning + Debugging:**
  - **First-Timer `Learn Mode` & `Calm UI`:** Interactive architect coach on every tab with click-to-highlight checkpoints and reduced visual clutter—ideal when exploring an SDO or client Sandbox for the first time.
  - **Topic Flow Graph, Bottleneck Diagnostics & Sub-Agent FSM Playback:** Interactive topic transition graph, automated ping-pong loop (cycle) and self-retry detection, bottleneck centrality, Containment vs. Escalation KPI, single-topic FSM promotion, and keyboard step playback (`←`/`→` or `J`/`K`).
  - **STDM Variable Diffs & Collapsible JSON / YAML Tree:** See only `+ Added`, `~ Changed`, and `− Removed` state variables per step (hiding noisy internal keys) and inspect nested payloads as an expandable Tree or YAML.
  - **Zero-Credit Builder Trace Analyzer:** Paste, drag-drop, or upload Agentforce Builder / DX plan JSON offline to debug agent plans with 0 Data Cloud query credits.
- **Supporting FinOps & Data 360 Visibility:** Dedicated Data Cloud (Data 360) Features dashboard with >1.5× daily spike detection, Production + Sandbox Digital Wallet reconciliation (THEC / TEUE), and editable local Flex Credit assumptions. *(Note: SDO/Sandbox cost estimates are experimental and for local reference only—always reconcile billing against official Salesforce Digital Wallet and invoices.)*

### Online & Offline Parity — Zero Apex or Connected App Required
- **Online Mode:** Reuses your authorized Salesforce browser session with 0-credit metadata pre-checks, 30-minute local RAM caching, and lazy session loading to protect Data Cloud query credits.
- **Offline CSV / Builder Mode:** Includes a built-in 12 SOQL + 5 Data Cloud SQL Query Pack for orgs restricting browser session APIs.

### Privacy & Permissions
- **Minimal Permissions:** Strictly `cookies` + `tabs` only. Zero `localStorage`, `IndexedDB`, or `chrome.storage` persistence—everything lives in RAM and clears when closed.
- **Direct HTTPS Only:** Live queries communicate exclusively between your browser and your authorized Salesforce org.
- **Responsible Use:** Independent experimental community tool by Ankush Sarsewar (MIT License), not affiliated with or endorsed by Salesforce. Use only with organization authorization and review all exports before sharing.
