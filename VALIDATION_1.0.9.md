# v1.0.9 — Historical merged-build validation

> Historical record of the v1.0.9 overlay. The complete v1.0.10 Chrome Web Store package is standalone; see [current validation](VALIDATION_1.0.10.md).

**Date:** December 23, 2026.  
**Scope:** Final v1.0.9 Studio redesign merged with the latest v1.0.9 review-fixes implementation. The release update is a 16-file overlay, not a standalone Chrome extension. Apply it to the complete supported v1.0.9 folder (either the latest validated baseline or the supplied redesigned baseline); retain all other application files. The two Markdown update packages are documentation overlays only.

## Integrity and financial isolation

- The final merged source has 17 JavaScript files and 11 CSS stylesheets (including the launcher stylesheet). Every JavaScript file passed Node syntax checking. Inspector HTML has 595 unique IDs and popup HTML 12; no duplicate IDs or inline HTML event handlers were found. Local HTML asset references resolved. The icon PNG dimensions are 16, 48 and 128 pixels.
- Manifest V3, version 1.0.9; existing cookies and tabs permissions, host scope and CSP are unchanged by the merge. The Chrome Web Store package must contain the complete extension, with manifest.json at its root.
- The final merge retains the latest validated logic files, including inspector.js, live-sync.js, coworker-intelligence.js, session-architecture.js and the existing Salesforce query client. These files have evolved since v1.0.7/v1.0.8; it is the existing billing behavior that is preserved, not a claim that every file is byte-identical to those releases.
- Synthetic comparisons confirmed canonical financial-state parity under identical fixture inputs. Skill/CRM/delegation analysis and action-cost scenarios do not change recorded billing totals. Excluded gateway estimates are separate from metered and seat-equivalent playback subtotals.
- Overlay ZIP integrity and file-by-file equality to the merged non-Markdown application tree were verified for both supported v1.0.9 baselines. No Markdown was included in the runtime update.

## Five focused browser regression suites — passed

| Area | Verified in the local Chromium test harness |
|---|---|
| Review fixes | Initial empty-state rendering, setup heading and collapsed guides, toolbar alignment, five visible Learn Mode checkpoints, exact guardrail jump and filter persistence, schema-aware bounded payload lookup, camelCase skill detection. |
| CRM action evidence | Imported and raw action envelopes, repeated-step deduplication, structured record references and nested outcomes, delegation, full lazy-session cache reuse, partial scan and retry, shared skill evidence, Refresh local without SQL, expiry and dataset reset, unchanged financial state. Desktop, dark and narrow layouts rendered. |
| Skills bulk retrieval and trace navigation | Exact skill tool envelope and role identifiers, collapsed execution/consumption evidence, same-timestamp exact bidirectional Timeline/Architecture jumps, skill-only scan across loaded headers, partial retry, deduplication, offline/expiry/reset and ledger parity. |
| Coworker dashboards | User/skill identification, rankings, filters, 31 inclusive UTC daily buckets, weekly trends, separate summary/execution reports, tabs, guides, mocked payload hydration and catalogue, offline mode and canonical parity. |
| Merged UI | Active-view breadcrumb, Comfy/Compact density, Alt+B rail toggle, all six themes, offline popup opening, explicit authorization before org discovery, mock connection/window controls, passive launcher and session-cookie detection messaging. |

Offline fixture paths showed no unexpected network requests. Connected-mode checks used mocked Salesforce query responses and mocked Chrome runtime messaging; they were not authenticated live-org or installed-extension tests. These suites exercised the reported regressions, not every possible feature, data distribution or org schema.

## Coverage and interpretation

- Bulk scans cover identified loaded Coworker headers and the loaded metrics range, not every session in the org. Skill-only scan excludes outputs; action scan includes available structured input/output. Complete traces and successful scans are reused. Capped, incomplete or failed batches remain incomplete, with retry and smaller-batch behavior where applicable. Query cost is not measured by these tests.
- Skill names and permissions can vary by API version and org access. Optional AiSkill enrichment is not required for trace analytics. Missing or unsupported telemetry remains unknown.
- Candidate create/update detection is conservative. Reported success, object names, record references and output IDs are observations, not independent proof of a committed record transaction, unique records changed, or a billing unit. Delegation observations do not establish exact child-session cost attribution.
- Matrix display is bounded to 50 users × 30 targets. Full reports follow the selected dashboard filters; very wide trend ranges use observed periods rather than generating every empty date. No attachment contents are retrieved.

## Remaining acceptance before public rollout

1. Install the complete merged extension in Chrome using an authorized test profile and sandbox; verify the real MV3 service worker, popup, launcher, permission broker, CSP and offline import/export.
2. In authorized orgs, exercise initial fetch, Data Space and permission variations, missing/capped datasets, lazy loading, both bulk scans, optional AiSkill lookup, payload hydration, expiry/reconnect and local refresh.
3. Verify sanitized real-world skill, CRM create/update and delegation traces (including failed/proposed/cancelled/reported-success outcomes). Check coverage against the source telemetry and compare estimates with actual Wallet/contract data where available.
4. Confirm privacy disclosures, organization authorization, platform terms and screenshots representative of the merged build. No independent security certification, billing certification, live org acceptance or Chrome Web Store approval is claimed.

See [Coworker Guide](COWORKER_GUIDE.md), [Offline Support](OFFLINE_SUPPORT.md), [Calculation Guide](CALCULATION_GUIDE.md), [Privacy](PRIVACY.md), and [historical v1.0.8 validation](VALIDATION_1.0.8.md).
