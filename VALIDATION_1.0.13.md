# v1.0.13 — Release validation

**Date:** December 29, 2026.  
**Scope:** Standalone Chrome Manifest V3 extension package (`AI_Trace_Credit_Inspector_v1.0.13_Final.zip`, 38 runtime files: 19 JS, 12 CSS, 2 HTML, 3 PNG icons at 16/48/128 px, `manifest.json`, `LICENSE.txt`).

## Changes verified in v1.0.13

- **Advanced Coworker Pilot Analysis (`coworker-advanced.js`):** Independent read-only RAM module never mutating canonical accounting ledgers. Supports 6 analysis modes (Skill portfolio & adoption, Skill efficiency & versions, Delegation & routing, CRM action lifecycle with structured field diffs, Skill access & setup readiness, and deterministic JSON Skill regression tests with template download and CSV export).
- **Narrow read-only metadata allowlist:** `background.js` adds strictly parameterless `GET /services/data/vX.Y/sobjects/(AiSkill|AiSkillVersion|AiSkillShare)/describe` to the existing read-only broker; `sf-client.js` exposes `describeSkillFields()`. Zero write endpoints or new browser permissions (`cookies`, `tabs` unchanged).
- **Per-layer hydration coverage & schema-aware Unpriced SQL:** `live-sync.js` tracks per-layer completeness (`Variables`, `Participants`, `Interactions`, `Usage`, `Messages`, `Steps`, `Gateway`) and preserves prior traces safely; `inspector.js` resolves actual Data Space column names (`std__` vs. unprefixed) in the **Inspect Unpriced** SQL generator.
- **Carries forward all v1.0.12 RC2 optimizations & fixes:** Deferred `dirtyViews` rendering with `flushDirtyViews()` before PDF/exports, revision + payload-digest Coworker cache invalidation, `SourceTypeMessage` reasoning/tool-batch drawer, Auto-Title filtering, Turn STDM Actions ↔ LLM Request jumps, default-on Hide SOQL filter, provenance-checked Record ID links, 100-row lazy Background Calls pagination, Data Layer Presets, opt-in billing reuse, and synchronized mandatory update persistence.

## Remaining acceptance before Chrome Web Store publication

1. Load `AI_Trace_Credit_Inspector_v1.0.13_Final.zip` unpacked in Chrome (`chrome://extensions/` → Developer mode → **Load unpacked**) and verify MV3 service worker startup, popup, Shadow-DOM launcher, all 6 themes, and all 6 **Advanced pilot & execution analysis** modes.
2. Run live-org acceptance in an authorized Salesforce sandbox/production org (including API v67+ `AiSkill` / `AiSkillVersion` / `AiSkillShare` describe & share lookup, 30-day fetch responsiveness, per-layer `Load Complete`, and Digital Wallet reconciliation).
3. Confirm Chrome Web Store Privacy Practices declarations and public HTTPS accessibility of `PRIVACY.md`.

No independent security certification, billing certification, or Chrome Web Store approval is claimed. See [Calculation Guide](CALCULATION_GUIDE.md), [Coworker Guide](COWORKER_GUIDE.md), [Offline Support](OFFLINE_SUPPORT.md), [Privacy](PRIVACY.md), and [historical v1.0.12 validation](VALIDATION_1.0.12.md).
