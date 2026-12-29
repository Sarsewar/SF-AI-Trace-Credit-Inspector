# Chrome Web Store — v1.0.13 listing and release notes

**Maintainer only — do not paste this header or checklist into the listing:** The text below describes v1.0.13. Verification checks are documented in VALIDATION_1.0.13.md; authenticated live-org and installed MV3 testing remain pending. Verify the complete package in an authorized test org, confirm production disclosures and refresh screenshots before public rollout. See [validation](VALIDATION_1.0.13.md). The Markdown ZIP is an overlay for documentation, not the installable extension.

## Name

AI Trace & Credit Inspector

## Short description

Local, read-only developer analytics compatible with Salesforce: AI usage, prompt analysis, session traces and estimated costs.

## Category

Developer Tools

## Detailed description — copy-ready

AI Trace & Credit Inspector is a free, independent developer utility for investigating AI usage, session behavior, pilot adoption and estimated costs. It analyzes authorized Salesforce telemetry or approved CSV/TSV files directly in your browser.

Key features:

• Coworker Skill Intelligence — most-used skills, user-by-skill matrices, weekly adoption trends and filtered reports. Explore structured CRM action candidates and agent hand-offs with trace evidence.  
• Session Explorer — inspect user-role prompts separately from system and guardrail instructions, structured responses, interactive execution maps and error evidence.  
• Credit analytics — distinguish metered usage, seat-based unmetered equivalents, excluded and unknown usage. Review contract rates, action-cost scenarios and available Wallet reconciliation. Estimate usage in Sandbox, SDO or trial orgs where Wallet data is unavailable, subject to supported telemetry.  
• Local reports — analyze recurring requests, adoption and power-user patterns with authorized exports.  
• Online and offline modes — read-only live queries where permitted, or analyze approved CSV/TSV extracts without org API access.

Privacy by design:

• No developer-operated backend, advertising or tracking.  
• No sale of user data.  
• No AI inference or model training on customer data.  
• Local analysis and user-controlled exports.  
• Authenticated HTTPS requests to authorized orgs in live mode.

Live access uses existing browser-session authentication and requires organizational approval. Trace coverage, role detection and masking are best-effort. Queries may consume credits; observed actions are not proof of completed record writes or billable units. Estimates are not invoices: independently verify material results against official billing records and your contract.

Independent, experimental, vibe-coded developer project. Not affiliated with, endorsed by or officially supported by Salesforce. Use only with authorization.

Calculation guide: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/CALCULATION_GUIDE.md

Privacy policy: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/PRIVACY.md

User agreement: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/TERMS.md

Report bugs and feedback: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues

## What's new in v1.0.13 — release-note copy

- Added Advanced Coworker Pilot Analysis: Skill portfolio & versions, p95 efficiency, delegation routing, CRM action lifecycle (`Proposed` / `Confirmed` / `Rejected` + field diffs), read-only `AiSkill` metadata/share readiness, and deterministic JSON Skill regression tests.
- Added per-layer session hydration coverage (`✓` / `◐` + **Load Complete**) and schema-aware **Inspect Unpriced** Data Cloud SQL.
- Carries forward all v1.0.12 performance, `SourceTypeMessage` drawer, Hide-SOQL CRM focus, and security hardening upgrades. No new permissions.

### Included from v1.0.12

- Major 30-day performance upgrade: deferred dashboard rendering, lazy-paginated Background Calls, debounced search, and revision-based Coworker cache invalidation.
- Cleaner Agentforce & Coworker timelines: collapsible Agent Reasoning & Tool Batches drawer for structured `SourceTypeMessage` responses, Auto-Title request tagging/exclusion, Turn STDM Actions ↔ LLM Request jumps with JSON Tree viewer, and 3-state session load indicators (`✓` / `◐`).
- Enhanced Coworker CRM Actions: default-on Hide SOQL / read-only filter to spotlight Create/Update actions, provenance-checked clickable Record ID links (truncated on UI, full in CSV), and standard ID object inference.
- Added Data Layer Presets, opt-in 30-minute billing query reuse, in-flight Data Cloud query deduplication, and consistent `~` prefixes on local estimates.
- Tightened MV3 CSP, read-only single-statement SQL validation, and synchronized mandatory update handling. No new permissions.

## Maintainer submission checklist (not listing copy)

- Upload the **complete** v1.0.13 extension ZIP with manifest.json at its root, not a runtime update or Markdown ZIP alone.
- The manifest still declares cookies and tabs and the existing Salesforce-related host permissions. The extension processes authorized data locally; live mode sends authenticated requests to the selected authorized org. Describe actual handling accurately. No new permissions were introduced.
- Retain the published privacy-policy and support URLs above; verify the public documentation has been updated.
- Replace screenshots with final merged-build screenshots containing synthetic or approved non-sensitive data; do not disclose real prompts, employee names, customer records or credentials.
- Verify the installed version, live/offline behavior and developer dashboard declarations against the actual distribution. This checklist is not a platform-compliance certification or approval.
