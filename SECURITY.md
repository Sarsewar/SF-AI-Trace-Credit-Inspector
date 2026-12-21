# Security guidance — AI Trace & Credit Inspector

**Applies to v1.0.5 and v1.0.6 Beta candidate. Updated December 21, 2026.**

Use a dedicated Salesforce test org and non-sensitive data for validation. The extension inherits the permissions of the logged-in user. Use least-privilege Salesforce roles; the broker restricts operations but does not replace Salesforce authorization. Never share screenshots or logs containing session credentials, sensitive query text, prompts or employee data. Do not attach the extension bundle or unredacted diagnostics to public issues.

Report suspected vulnerabilities privately using [GitHub private vulnerability reporting](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/security/advisories/new), if enabled. Otherwise contact [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/) privately. Request a secure channel before sending confidential evidence. Do not post sensitive reproduction data publicly. Include version, affected feature, sanitized reproduction steps and impact.

Session cookie rotation is intentionally fail-closed. Reconnect starts a fresh workspace; export required data first. Disconnect clears the current extension workspace, not Salesforce login cookies. Cached records remain in the current workspace until it is cleared, closed or reloaded.

The release has automated mocked regression coverage, not a formal security certification. A real Chrome install, sandbox integration test, independent DOM/security audit and billing verification are release gates.

## Reporting scope

Include the installed version, browser and OS, affected feature, sanitized steps, expected/actual behavior and potential impact. Use only authorized test environments and accounts. For ordinary bugs or feature requests, use [GitHub Issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues). No response-time or vulnerability-bounty commitment is implied.

## Coworker-specific investigations

- Review permissions and customer approval before inspecting Skill text, delegated queries, conversation history, feedback or related tool payloads. Current permission assignments and inferred hand-offs are not definitive evidence of entitlement or user intent.
- Inspect masking only where recorded values exist. Do not treat a mask comparison or toxicity flag as a security audit. Data 360 consumption records may expose sensitive org metadata. Use the minimum authorized scope.
- Do not enter real secrets in pilot prompts. If a trace indicates potential exposure of a credential or confidential record, follow your organization's incident response process; do not publish it.
- The v1.0.6 candidate adds no browser permissions or developer backend. It introduces interpretation and correlation logic, not additional access privileges. Live validation and organizational security review remain required.
