# Agentforce Coworker: execution, licensing and pilot guide

**For v1.0.13 (preserving the existing canonical billing rules).** Use this guide for authorized pilot evaluation, not to certify billing or employee performance.

## Enable native Coworker Insights

1. Provision and activate Data 360 and enable Coworker. Assign appropriate user access using [Manage users](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html).
2. Verify Einstein Audit and Feedback collection in Setup → Einstein Audit, Analytics, and Monitoring Setup. Follow [Salesforce audit setup](https://help.salesforce.com/s/articleView?id=ai.generative_ai_feedback_enable.htm&type=5).
3. As a System Admin with the Coworker Admin permission set, open Setup → Agentforce Coworker → Insights. Ordinarily Insights is installed when Coworker is enabled. If unavailable, select Turn on Insights; retry after a few minutes if installation fails. Use day/week/month, date and surface filters. [Official Insights instructions](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-insights-view.html).
4. For custom skill and tool analyses, include authorized STDM session, interaction, step and participant extracts. See [Monitor metrics](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-monitor-home.html), [Data model](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html), and [Usage queries](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html).

## Coworker Insights — redesigned workspace

Open **Coworker Insights → Skills** (the default tab). The page now starts with **Coworker Skill Intelligence**, not the pilot tools or documentation. Separate tabs provide CRM actions, Agent delegation, Adoption & access, Usage & feedback, Execution explorer, and Tools & exports. The Setup & guide shortcut opens the collapsed setup documentation; license/credit guidance lives there rather than in the analytics workspace. The optional seat-versus-usage simulator, legacy technical request/action scorecard, repeated-query review, and prompt exports remain under Tools & exports.

### Skills analytics
- KPI cards: skills used, invocations, identified skill users, repeat users (more than one invocation), recorded errors/failures, unidentified skill invocations.
- Most used skills and top skill users are scrollable; click a ranking to apply the corresponding filter. The matrix displays up to 50 users and 30 skill identities at once, with filters and CSV reports for the full result.
- Date range is inclusive UTC; unset dates use loaded observations. Daily/weekly trend charts show invocations and distinct identified users per period, with horizontal scrolling across the full filtered range and zero-observation buckets (extremely wide ranges use observed periods only). Weeks begin Monday UTC. Zero is not proof of no activity.
- Dashboard filters include dates, user, target, action type where applicable, and period. The execution explorer has additional independent search and outcome filters, sticky headers, a bounded scrollbar and pagination. Summary CSV follows dashboard filters (target/user counts, errors, outcomes and period counts); executions CSV also includes explorer search and outcome filters. Both include only the selected tab's rows and may contain organizational identifiers; review before sharing.
- Real-world skill payload support: when a structured input contains `{"actionName":"use_skill","actionInput":{"developer_name":"account_team_updates"}}`, the dashboard identifies `account_team_updates` even when the outer STDM step name is generic. The same parser recognizes explicit delegation and candidate create/update action names in the structured envelope. No matches are inferred from prompt prose. Session-level skill evidence also recognizes this shape.

**Online workflow and query economy**

1. Load the permitted metrics range and STDM session headers. Start with a narrow range and necessary layers. Skills and CRM insights immediately incorporate existing loaded steps and complete lazy-loaded sessions.
2. On Skills, choose **Get all skill insights** to search remaining loaded Coworker headers for skill action evidence, without opening sessions. The skill-only query selects action metadata and input, not output. It recognizes snake_case and camelCase action-name variants.
3. On CRM actions, Agent delegation or Execution explorer, choose **Get all action insights** to find STDM action/tool/function steps, including structured input and available output for record references, delegation and skills. An action scan also covers skills; a previous skill-only scan does not establish complete action coverage.
4. **Fetch missing payloads** is a narrower lookup for at most 500 eligible known step IDs per invocation (chunks of up to 200); it uses available schema fields and a SQL row limit of 500. **Refresh local** recomputes from the current workspace data without issuing a Data 360 query.
5. Review the coverage note. Bulk scans are scoped to loaded session headers and the loaded metrics time range (untimed steps may also be included), not the entire org; dashboard date/user/target filters are local. Initial batches contain up to 500 session headers for skills or 250 for actions, with a 10,001-row query cap. Capped batches may retry at smaller size. Complete scans and full session loads are reused; incomplete/failed batches remain eligible for retry. Repeated observations are merged by session and step identity rather than counted twice. Workspace changes invalidate the relevant cache. Queries are explicit, read-only, and may consume Data Services Credits; narrower retrieval does not guarantee a specific bill or savings.

**Offline workflow:** import consistent session, interaction, participant and full STDM step CSV/TSV extracts including structured input/output and identifiers. Select the relevant dashboard; Refresh local and the filters/reports work without API access. If CRM actions are blank, inspect Execution explorer for unclassified tools and missing evidence. No records are created or updated by the extension. Missing, unsupported or capped telemetry remains unknown.

### Skill metadata and permissions (optional, online)
Salesforce's [AiSkill object reference](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-aiskill.html) documents the read-only skill object from API 67.0. Expand Skill catalogue & permission-set evidence and choose Load visible skills & permission labels. The lookup is authorized, capped at 2,000 visible skills; it attempts ID, name, developer name and owner, falling back to ID/name/owner when developer-name access is unavailable. Where an exact trace ID or uniquely matching developer name is present, the catalogue enriches the observed skill label. It cannot establish all org skills, sharing, or that a skill is unused. Unsupported API versions, missing fields or insufficient permissions are disclosed without blocking trace analytics.
 
Salesforce documents the permission set **labels** AI Skill User and AI Skill Manager. Discover the actual API names through Core SOQL:

```sql
SELECT Id, Name, Label FROM PermissionSet
WHERE Label IN ('AI Skill User', 'AI Skill Manager')
```

The optional lookup uses these labels and displays the returned names, rather than guessing developer names. The extension does not assign permissions or request additional rights. See [Give Users Access to Skills](https://help.salesforce.com/s/articleView?id=ai.skill_builder_give_users_access.htm&type=5).

The [Salesforce development skills](https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/overview.html), [sf-skills repository](https://github.com/forcedotcom/sf-skills) and [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) describe reusable coding-agent skills, not a source of Coworker org execution telemetry. No external skill content/code was incorporated.

### Interpretation

- Skill and delegation counts are trace invocations, not unique configured skills, billable actions, or completed business work. Skill ID is preferred; name-only identities are provisional. Skill data doesn't prove ownership, sharing or non-use across the org.
- Session participant attribution is preferred; session owner or derived session user is labelled. Multiple distinct participants remain unattributed. Delegations count the originating Coworker step; the child session is not assumed to be joined or billed to the parent.
- User adoption comparisons use current loaded permission assignments, not historical access, and cannot establish non-usage from missing/capped traces.
- Salesforce says normal field history does not separate Coworker modifications from manual changes. [Record action controls and audit limitation](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-allow-coworker-update-records.html). Record actions require the Agent Actions toggle, existing CRUD/FLS and user confirmation; up to 15 records per command. [Search, Ask and Update](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-navigate-the-experience.html).
- Create/update candidates are recognized from a limited action-name adapter, not an official exhaustive Salesforce tool-name inventory. Status and object/record IDs are taken from structured payload fields only. A pending proposal, failure, cancellation, reported success or unknown outcome is displayed separately. Even a reported success is not independent confirmation of a committed CRM write. Do not count one step as one changed record. Unrecognized action names remain in Other action. Real-org fixtures are needed to validate exact tool-name and result schemas. [Coworker API confirmation contract](https://developer.salesforce.com/docs/data/agentforce-coworker/references/agentforce-coworker-api/agentforce-coworker-search-agent-messages.html).
- File upload guidance: PDF up to 25 MB, JPEG/PNG up to 3.75 MB. Salesforce documents that attached files aren't available for administrative audit review; the extension does not retrieve them or infer upload counts. File upload metering depends on the license and question/file size; no new credit assumptions are made. [Attach files](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-attach-file.html) · [Limits](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-limits-and-guidelines.html).


In v1.0.9, open a loaded session in Session Explorer, then **Session Architecture** for the component topology, chronological map, Step Inspector & Event List, and nested Token & Credit Waterfall / Prompt Architecture & Background / Variables Payload views. Unified Timeline and Topic Flow & Playback remain separate. Tool-role badges identify available tool, skill, topic and call metadata. Use the linked Timeline and Architecture controls to jump to the exact observation; required STDM/reasoning filters are enabled by the jump. Conversation filters are on by default; execution and reasoning traces can be shown when needed. No new entitlement or child-cost attribution rules are introduced. A tool step is not a billed action. Use the canonical ledger for cost context. The playback subtotal is exact request-linked only, with excluded gateway amounts separate. The Rates & Multipliers action-cost estimator is an independent manual text-action scenario; it does not change Coworker prompt metering, entitlement or delegated-session accounting.


### v1.0.12 Coworker readability & provenance enhancements
- **Hide SOQL / read-only queries (default on):** On **CRM actions** and **Execution explorer**, routine SOQL/read/lookup/search actions are hidden by default so **Create** and **Update** candidates stand out immediately. Uncheck the toggle anytime to inspect read queries; a live count shows how many read actions are hidden.
- **Clickable Record IDs with org provenance validation:** Record IDs and output IDs are truncated to 2 links per row on screen (with a `+N more` expander) while CSV exports always include every ID. Clickable `https://<sfHost>/<id>` links are enabled **only** for live-fetched sessions from the currently connected org; offline CSV imports and local Builder traces render plain monospace IDs to prevent opening records in the wrong org.
- **Standard ID object inference & plain-English labels:** When a tool payload omits an explicit Salesforce object API name, standard 3-character Record ID prefixes (`001` → `Account (from ID)`, `006` → `Opportunity (from ID)`, `500` → `Case (from ID)`, etc.) are inferred conservatively. Inline helper notes clarify that **Object unavailable** means the tool JSON omitted an object name and **Outcome not established** means the output JSON lacked an explicit success/failure field (not necessarily a failure).
- **Revision-based cache invalidation:** Coworker trace aggregation is memoized for 30-day responsiveness and automatically invalidated whenever workspace data revision, hydrated session state, or step input/output payloads change.

### v1.0.13 Advanced pilot & execution analysis
Open **Advanced pilot & execution analysis** inside Coworker Insights for six specialized read-only views (with CSV export): **Skill portfolio & adoption**, **Skill efficiency & versions** (p95 latency, explicit/automatic invocation mode), **Delegation & routing**, **CRM action lifecycle** (`Proposed` / `Confirmed` / `Rejected` + field diffs), **Skill access & setup readiness** (optional read-only `AiSkill` / `AiSkillVersion` / `AiSkillShare` describe & shares), and **Skill regression tests** (deterministic local JSON test cases with downloadable template).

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

[Calculation guide](CALCULATION_GUIDE.md) · [Privacy](PRIVACY.md) · [Terms](TERMS.md) · [Current release validation](VALIDATION_1.0.13.md) · [Historical v1.0.7 validation](VALIDATION_1.0.7.md)

## 5. Pilot review and offline support (retained from v1.0.7)

The execution scorecard counts distinct identifiable observed users across Coworker query and usage sources. Observed queries/results are deduplicated by available identifiers and conflicting query-to-session links are not assumed. Skill opportunities are exact repeated normalized query-text groups, not semantic topic clustering or automatically generated Skills. Text is hidden by default; review any optional masked preview before sharing. Only recorded durations are used. The direct-usage scenario operates on supported classified usage rows; it does not certify fees.

Offline: all of this local analysis works with sufficient approved extracts; the current assignment/entitlement snapshot, assignment-based review candidates, live Wallet balances and missing-payload hydration require Online mode. See [Offline support](OFFLINE_SUPPORT.md).
