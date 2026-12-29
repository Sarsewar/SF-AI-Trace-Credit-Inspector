# Privacy Policy - AI Trace & Credit Inspector

**Applies to:** v1.0.0–v1.0.12 | **Last updated:** December 29, 2026  
**Developer:** [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)

## Processing and transmission

Chrome manages extension update checks and downloads. Once Chrome reports a downloaded update, the extension uses a browser-owned toolbar badge/title (version only) to signal the pending update and requires it before further use. No customer telemetry, Salesforce records or credentials are sent for this purpose. No developer update service or new storage permission is used.

The extension has no developer-operated backend, analytics, tracking or crash-reporting service. It performs CSV/TSV parsing, calculations, visualizations and best-effort masking locally using conventional application code. The extension does not invoke AI models, send logs to AI inference services or use them for model training. In live mode, the background service worker sends authenticated HTTPS read/query requests and query cancellation requests to the selected Salesforce org. In v1.0.1, the optional live Wallet balance view also sends a narrowly scoped authenticated request to the selected Production org’s consumption-card action to read credit balances; the POST method is used for this read operation, not to purchase or change credit entitlements. Org timezone metadata may be read to align reporting dates. Retrieved balances and timezone settings are processed locally. Explicitly confirmed sandbox reconciliation may query additional logged-in sandbox orgs. API redirects are rejected. Imported files may contain sensitive text; skip-text import options and best-effort export masking reduce exposure but do not guarantee anonymization.

Offline CSV mode does not discover Salesforce sessions or issue Salesforce API requests within the Inspector workspace. The toolbar popup and page launcher request explicit authorization before attempting cookie discovery to offer live-mode choices. The workspace requires a separate acknowledgement before connecting, importing data or exporting. Acknowledgement is held in memory and is not a durable record of organization consent. User-clicked external links and Chrome-managed update checks are separate from application API traffic; an external site may receive ordinary browser navigation information.

In v1.0.3, live name resolution is limited to relevant license assignments or identifiers observed in loaded telemetry. ID-filtered Salesforce Core queries can retrieve User, Contact and MessagingEndUser names and MessagingSession-to-MessagingEndUser identifiers where authorized. The extension no longer queries the full active-user directory or projects Username for that directory. These values are processed locally.

## Session and data retention

For live access only, the background service worker reads the Salesforce `sid` cookie for the selected org. Use live access only where approved; the extension does not override organization API access controls. The raw cookie is not returned to Inspector pages or content scripts. A non-bearer SHA-256 fingerprint binds the workspace to the same session; cookie rotation requires reconnecting in a fresh workspace. Extension data and caches are held in memory, not in localStorage, sessionStorage, IndexedDB or chrome.storage. Switching orgs, switching Data Spaces and disconnecting reload the workspace and discard its in-memory data. Disconnecting the extension does not log out of Salesforce or delete its cookies. Closing the tab releases its workspace state; Chrome and the operating system may retain their own diagnostic or memory data.

Exports are user-initiated files saved on disk and are not removed automatically by the extension. Prompts, responses, names, identifiers, feedback and billing records may be confidential. PII masking is best-effort, not anonymization. Some reports retain technical identifiers; orphan exports enable best-effort masking by default and mask known identifying fields when enabled. Applicable export flows ask for confirmation and CSV exports neutralize common spreadsheet formula prefixes. Review exports before sharing them.

## Permissions

- `cookies`: Chrome grants a cookie-access permission, not a read-only permission. This implementation uses cookie read operations to discover and authenticate selected Salesforce org sessions; it does not write or remove cookies.
- `tabs`: used to detect org tabs and open or reuse the Inspector workspace.
- Salesforce-related `host_permissions` and content-script matches: used for Salesforce HTTPS requests and the launcher. The background broker validates the sender, selected host, session binding, HTTP method and API path.

## Limited use and accuracy

The extension uses data to provide the requested observability, audit and reporting features. It does not sell data, use it for advertising, or send it to the developer for AI training. This is an independent community tool, not a Salesforce product. Rates, row caps, missing data, schema differences and estimates can affect accuracy. Verify results against official Digital Wallet and billing statements.

## Self-audit and reporting

Inspect the extension page and background service worker in Chrome DevTools. In live mode, application requests should target only the selected org or explicitly confirmed sandbox. In offline mode, no Salesforce API requests should occur. Verify that extension storage is unused. Report security concerns privately via [SECURITY.md](SECURITY.md); do not publish tokens, raw prompts, employee information or customer records.

## Support and issue reporting

The [GitHub repository](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector) hosts public documentation and issue tracking, not the complete extension source. Any issue, diagnostic or screenshot you choose to submit to GitHub is a separate disclosure governed by GitHub and may be public. Do not submit sensitive Salesforce data. Contact the developer privately through the LinkedIn link above for privacy or security concerns.

## Authorization, rights and control

You must obtain explicit organization authorization and an appropriate lawful basis before accessing or processing Salesforce data, especially employee/customer conversation text and feedback. The extension does not independently verify that authorization. Do not use it for unauthorized monitoring. Only access fields and date ranges necessary for your stated purpose. Exports are a separate user-controlled disclosure; do not send them to third-party AI tools or other recipients without the required approval. The application does not send your Salesforce data to the maintainer or a developer-operated analytics service. You can stop processing by disconnecting, closing the workspace or uninstalling; delete any saved exports separately. For a data-deletion or privacy inquiry, use the private contact above. Consult [TERMS.md](TERMS.md) and [REFERENCES.md](REFERENCES.md).

## Chrome Web Store Limited Use

AI Trace & Credit Inspector's use of information received through Chrome APIs is intended to adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements: the implementation uses data for its disclosed local Salesforce analytics and reporting purpose, not for advertising, resale, or lending. Before public submission, the publisher must confirm compliance and publish the affirmative Limited Use certification consistent with the final distribution and actual practices. User acknowledgements do not waive the developer's independent obligations.

The first live fetch in each workspace requires rate review. The confirmed rate and acknowledgement are held in memory for subsequent fetches; edits update the active local rate. A new workspace clears them. The application does not persist or transmit that rate to the developer or modify the Salesforce contract.

Coworker Intelligence analyzes loaded step inputs and outputs locally. The optional, user-confirmed skill-only and action-only scans query remaining loaded Coworker session headers within the loaded metrics scope. The action scan can read structured step inputs and outputs, including record identifiers; the skill-only scan omits outputs. Fetch missing payloads targets known step IDs. Complete session evidence and scan results are held in workspace memory and reused; Refresh local does not query the org. All supplemental requests are authenticated read-only queries to the authorized Salesforce org; no new browser permissions or third-party transfers are introduced. Its user-initiated evidence CSV may include user names, user IDs, session IDs, skill names, agent names and structured record references, but excludes raw prompt text and record field values. Treat it as sensitive organizational data. Attachment contents are not retrieved.

The optional Skill catalogue and permission label lookup reads only visible authorized org skill metadata (ID, name, available developer name and owner ID) and actual permission set names/labels. Results remain in memory, scoped to the loaded workspace; no assignments, definitions or CRM records are changed.

The redesigned v1.0.9 UI, launcher, icons and density/theme controls do not introduce persistent extension preferences, tracking or data collection by the developer. A session-cookie detection indicator is not confirmation of API authorization.

In v1.0.12, the extension expands its Manifest V3 Content Security Policy (`img-src 'self' data: blob:; frame-src 'none'; font-src 'self' data:;`), sends Salesforce broker requests with `referrerPolicy: 'no-referrer'`, enforces single-statement read-only SQL checks (`SELECT` only, rejecting `;`, `--`, and `/*` outside literals), and gates clickable CRM Record ID links on live connected-org provenance so offline extracts cannot accidentally navigate to an unrelated org. An optional, opt-in 30-minute local RAM billing-query reuse setting remains strictly in-memory.
