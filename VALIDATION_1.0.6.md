# v1.0.6 Coworker execution validation
Baseline: exact supplied SF AI Trace & Credit Inpsector V1.0.5(1).zip (manifest v1.0.5). This package is an unreleased replacement candidate, not a published update.

- Existing regression suite: 60/69 passed on both baseline and updated code, with the same 9 pre-existing failures (older expected billing/attribution behavior and snapshot tests).
- New targeted tests: 7/7 passed (unique target/query/time match, ambiguous and missing matches, explicit child ID, exact same-org Wallet references, category/amount segregation, rendering without altering totals, actual fixture import).
- Synthetic fixture: 2,548 metered estimated FC and 586 seat-unmetered equivalent FC unchanged.
- Original v1.0.5 home, navigation, popup styling and themes retained. Visual Lab is absent.
- All JavaScript files syntax checked. Manifest unchanged except version bump to 1.0.6; permissions unchanged. Local resource references and ZIP integrity checked.
- Actual live Salesforce org and browser UI validation not completed. Verify in an authorized SDO or sandbox before production rollout; role, telemetry and data space availability vary.
- Unresolved limitations: no automatic contract or trial detection; current permission assignments are not proof of paid/historical entitlement; inferred hand-offs require loaded matching payloads and candidate messages; exact Wallet correlations require explicit catalog fields and reporting org identity. Quick Pages and dedicated CLT/HXL rendering are not implemented. Existing native JSON viewers remain available. Legacy Einstein Requests are flagged, not priced. No claim of a fixed reconciliation accuracy.
