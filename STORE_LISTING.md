# Chrome Web Store listing (v1.0.4 copy-ready candidate)

## Name
AI Trace & Credit Inspector

## Short description
Local, read-only developer analytics compatible with Salesforce: AI usage, prompt analysis, session traces and estimated costs.

## Category
Developer Tools

## Detailed description
AI Trace & Credit Inspector is a free, independent, experimental developer utility compatible with Salesforce. It combines authorized telemetry and approved CSV/TSV extracts into a local investigation workspace for developers and administrators. The extension uses local rules and calculations to visualize existing logs; it does not invoke AI models or submit data to AI inference services.

Explore pilot adoption and recurring use cases. Inspect available user-role prompts separately from system instructions, guardrails and assistant responses, subject to the quality of the available trace data. Export approved prompt samples to identify recurring business requests, training opportunities and knowledge gaps. Review usage by user, feature and session, and inspect feedback and sessionless calls.

Key workflows:
- Review Coworker adoption, engagement, feedback and user-role prompt samples for authorized pilot analysis.
- View live account balances where available and compare filtered Production + Sandbox consumption using processed hourly records with event-based fallback. Inspect six structured metering categories, including unclassified non-metered usage and separately identified estimated or unverified metered exposure, burn trends and calculation records. Review local contract rates and multiplier assumptions in a dedicated register; confirm the rate once before the first live fetch in a workspace; subsequent fetches reuse it.
- Investigate session traces, readable structured LLM responses with raw-response copy, topic and action records, errors, guardrails and feedback. Explore three interactive architecture diagrams with pan, zoom and full-screen viewing.
- Analyze approved CSV/TSV files offline, or use authorized, read-only live queries where browser-session authentication is permitted. No Apex installation is required.
- Navigate reorganized dashboards, chart/ledger views, an automatic readiness checklist and searchable glossary. Export selected local reports, prompt transcripts and session timelines in supported CSV, JSON or text formats. Role detection and masking are best-effort.

Privacy and permissions: analytics are processed within the browser without a developer-operated backend or advertising. Live mode reads Salesforce session cookies for authenticated requests to the selected authorized organization. The extension may process identifiers, AI prompts, responses, feedback and usage records. No records are sent to the developer by the application. Obtain explicit organizational authorization, including for any exports; do not bypass API or access restrictions. If live access is not permitted, use approved offline extracts instead.

This is a companion for investigation, not a substitute for official dashboards, invoices, license entitlements or contractual terms. Results may be incomplete or wrong as schemas, metering and pricing change. Queries may incur charges. Independently verify material outputs against Digital Wallet, your contract and invoices. The extension is provided as-is subject to applicable law. It is not affiliated with, sponsored, endorsed or officially supported by Salesforce.

User agreement: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/TERMS.md
Privacy: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/PRIVACY.md
References: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/blob/main/REFERENCES.md
Support: https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues

Development note: this is an independent vibe-coded developer project.

Salesforce, Agentforce, Data Cloud, Data 360, Einstein and Digital Wallet are trademarks of Salesforce, Inc.
