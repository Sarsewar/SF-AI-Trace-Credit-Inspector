# AI Trace & Credit Inspector — User Agreement and Responsible Use

**Applies to:** AI Trace & Credit Inspector v1.0.5  
**Agreement revision:** 2026-12-21  
**Maintainer:** [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)

Please read this agreement and the [Privacy Policy](PRIVACY.md) before using the extension. This is an independent, experimental developer utility informed by publicly available documentation. It is not a product of, affiliated with, sponsored by, endorsed by, or officially supported by Salesforce, Inc. Nothing in this agreement grants rights to Salesforce software, services, data, trademarks, APIs or third-party materials.

## 1. Authorized use only

Use the extension only with the explicit authorization of the organization that owns or controls the Salesforce environment and the data being accessed. Your own ability to log in, a valid browser session, or an administrator role does not by itself establish permission to monitor other people, process their messages, or export their data. Obtain appropriate approval for the org, Data Space, users, fields, analysis, retention, and permitted recipients of exports. Keep any required customer consent or approval records under your organization's governance processes. Use live browser-session authentication only where permitted by the applicable Salesforce terms and your organization. If it is blocked or not approved, use authorized offline extracts instead. Do not bypass authentication, API restrictions, licensing, usage limits, security controls, or other applicable requirements. Comply with Salesforce's applicable agreement and [API terms](https://www.salesforce.com/company/legal/sfdc-api-terms-of-service/), your employer/customer policies, and relevant laws.

The acknowledgement in the extension is a per-workspace declaration, retained in memory; it is not independent verification of authorization and does not create a durable consent log. If you do not have permission, decline, close the workspace, and do not use it. Offline mode is available for approved CSV/TSV extracts, Agentforce Builder or DX trace JSON, and synthetic data. Offline use remains subject to the same authorization, confidentiality and data-handling requirements.

Use only API access methods permitted by Salesforce and your organization. The maintainer’s obligations under applicable API and platform terms remain independent of user acknowledgements. Organization approval alone does not authorize an unsupported API access method.

## 2. Scope and limitations

The extension provides local visualizations, observational analysis, reports and estimates from available Salesforce telemetry or user-supplied files. It is not an official billing statement, financial advice, a security audit, legal advice, an employee performance assessment, or a certification of safety, accuracy, compliance or pilot success. It is intended to complement official Salesforce dashboards, APIs and reports, not to replace or benchmark Salesforce services. Do not use it to evade fees, entitlements or usage controls.

The utility supports authorized Coworker pilot evaluation, user-level conversation diagnostics, background AI execution investigation, guided learning, trace visualization, topic-flow analysis, and consumption monitoring. These features depend on the availability and quality of source records. Production, Sandbox, SDO and trial environments can differ in telemetry coverage, supported objects, license entitlements and billing data.

The offline Builder/DX trace analyzer processes supplied files locally. Guided walkthroughs and visualizations are learning aids. Reconstructed conversations, action sequences and inferred relationships should be checked against the underlying records before drawing conclusions.

This is a vibe-coded experimental developer project without independent certification. Its runtime processes and visualizes existing records using local rules and calculations; it does not invoke AI models for analysis. Calculations, classifications, attribution, field availability, data joins, prompt role detection and privacy masking can be incomplete or incorrect. Salesforce can change metadata, API behavior, metering, rate cards, licenses, data refresh timings or permissions at any time. Some records may be absent or duplicated; incomplete coverage can affect all downstream results. Unknown and missing data must not be assumed to be zero.

## 3. Billing, queries and decisions

Flex Credits, Data 360 service credits and storage are different measures. Estimated equivalents for seat-based unmetered or platform-excluded activities are hypothetical comparisons. An unknown metering classification does not establish whether an event was billed.

Where Wallet data is absent, delayed or incomplete, including in some SDOs, Sandboxes and trials, the utility may use available usage quantities, token counts and configured multipliers to produce estimates. The presence of an estimate does not establish measured or actual consumption. No minimum accuracy percentage or agreement with official billing is guaranteed. Compare like-for-like reporting periods, organizations, environments and usage categories before interpreting discrepancies.

You are responsible for the queries you authorize and their potential Salesforce API, Data 360 and other usage costs. Enter the correct contract price and verify applicable multipliers and metering treatment. The example USD price and bundled fallback multipliers are not verified contract terms. Estimated unmetered credits or avoided costs do not establish actual cash savings or a license entitlement. Do not use the tool as an invoice, reconciliation certificate, purchasing authority, source of contractual truth or basis for financial commitments. Independently validate material outputs against your contract, official Digital Wallet, invoices and authoritative records. Confirm discrepancies with the appropriate Salesforce and organizational contacts.

### Local rate review
Before the first dashboard, session-page or connected-sandbox live fetch in each workspace, users must review and acknowledge the local USD price estimate. Later fetches reuse the active rate, which can be edited in Rates & Multipliers. A fresh workspace requires confirmation again. The illustrative USD price of $500 per 100,000 Flex Credits may differ from current pricing or your negotiated contract. Confirming it does not establish actual charges, license coverage or entitlement. The user remains responsible for validating their negotiated rate and query costs.

## 4. Confidentiality, privacy and exports

The extension processes data locally using browser memory and conventional application code. It has no developer-operated data collection backend, advertising, tracking or in-extension AI inference. Live mode makes authenticated requests to authorized Salesforce environments. Read/query operations can incur service charges. Offline analysis of a supplied Builder trace JSON does not itself submit queries to Salesforce.

Only process the minimum data necessary for an authorized, legitimate purpose. User prompts, conversation traces, names, IDs, feedback and financial data may be sensitive or subject to confidentiality, privacy, employment or other requirements. Use aggregate insights where possible; do not use prompt analytics for covert surveillance, discriminatory decisions, or unsupported judgments about individuals. The extension's role filtering, inference and masking are best-effort and cannot guarantee human-only content or de-identification. Inspect each export before using or sharing it. Prompts-only exports, paired prompt/response transcripts, raw trace exports and other selectable datasets may contain personal information, confidential business records, credentials or other sensitive content, even when optional masking is enabled. Masked and original Trust Layer records are useful investigative evidence but do not establish that all sensitive data was successfully protected. Review any apparent exposure through your organization's security processes.

The optional topic-clustering prompt template is intended for manual use with an organization-approved external AI service. The extension does not perform this AI analysis or send the exported data to that service. Check the service's processing, retention and sharing terms and obtain the required authorization before submitting any content. Obtain separate authorization before exporting or submitting any data to an external AI tool, third party or public issue tracker. Protect and delete exported files in accordance with your organization's requirements. Do not send secrets, session cookies, unredacted logs, customer or employee data to the maintainer.

## 5. Warranty disclaimer and limitation of liability

The extension and documentation are provided AS IS and AS AVAILABLE, without warranties or conditions of any kind, express or implied, to the fullest extent permitted by applicable law, including accuracy, availability, security, merchantability, fitness for a particular purpose and non-infringement. Use is at your own risk. You are responsible for your authorized use, data handling, interpretation, validation and decisions. To the extent permitted by law, the maintainer and contributors are not liable for loss or damage arising from use, inability to use, reliance on results, query charges, data loss or third-party changes. Nothing in this agreement excludes liability, duties, consumer rights, remedies or other protections that cannot lawfully be excluded. The maintainer remains responsible for obligations that applicable law or platform terms place on the maintainer. No promise of maintenance, availability, support or future source publication is made.

## 6. License, distribution and third-party rights

The accompanying MIT license applies only to material the maintainer has rights to license; third-party material remains subject to its own applicable terms. This agreement does not revoke rights already granted under an applicable license, or impose restrictions that conflict with the MIT grant on covered material. The public GitHub repository provides documentation and issue tracking. Availability of implementation source in the repository may vary by release. The installable Chrome extension contains client-side code that can be inspected. No guarantee is made regarding the date of a future source repository release. Public documentation references are not a blanket license to reproduce proprietary code, branding or content. See [References](REFERENCES.md).

Salesforce, Agentforce, Data Cloud, Data 360, Einstein and Digital Wallet are trademarks of Salesforce, Inc. Other marks are their respective owners' property.

## 7. Stop use, revoke access and report concerns

Disconnect and clear the workspace or close the tab to release in-memory data; uninstall the extension or revoke its site access in Chrome to stop future access. Disconnect does not log you out of Salesforce. Delete local exports separately. Contact your Salesforce administrator for session revocation if necessary. For privacy or security concerns, contact the maintainer privately via the link above; see [Security guidance](SECURITY.md). Do not share confidential information in public issues. If you disagree with these terms, stop using the extension.

Review the agreement applicable to your installed version when updating the extension. These terms do not establish legal compliance or replace applicable agreements or legal advice.
