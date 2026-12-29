# Security guidance — applies through v1.0.12

Use a dedicated Salesforce test org and non-sensitive data for validation. The extension inherits the permissions of the logged-in user. Use least-privilege Salesforce roles; the broker restricts operations but does not replace Salesforce authorization. Never share screenshots or logs containing session credentials, sensitive query text, prompts or employee data. Do not attach the extension bundle or unredacted diagnostics to public issues.

Report suspected vulnerabilities privately using [GitHub private vulnerability reporting](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/security/advisories/new), if enabled. Otherwise contact [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/) privately. Request a secure channel before sending confidential evidence. Do not post sensitive reproduction data publicly. Include version, affected feature, sanitized reproduction steps and impact.

Session cookie rotation is intentionally fail-closed. Reconnect starts a fresh workspace; export required data first. Disconnect clears the current extension workspace, not Salesforce login cookies. Cached records remain in the current workspace until it is cleared, closed or reloaded.

The release has automated mocked regression coverage, not a formal security certification. A real Chrome install, sandbox integration test, independent DOM/security audit and billing verification are release gates.

## Reporting scope

Include the installed version, browser and OS, affected feature, sanitized steps, expected/actual behavior and potential impact. Use only authorized test environments and accounts. For ordinary bugs or feature requests, use [GitHub Issues](https://github.com/Sarsewar/SF-AI-Trace-Credit-Inspector/issues). No response-time or vulnerability-bounty commitment is implied.

## v1.0.12 hardening summary

- Expanded extension-page CSP (`img-src 'self' data: blob:; frame-src 'none'; font-src 'self' data:;`).
- Single-statement read-only SQL enforcement (`isSingleRead`) rejecting `;`, `--`, and `/*` outside quoted strings across both Core SOQL and Data Cloud SQL.
- Encoded path-traversal rejection (`%25`, `%2f`, `%5c`, control chars), duplicate parameter rejection, and `referrerPolicy: 'no-referrer'` on brokered Salesforce requests.
- Synchronized mandatory update persistence (`updatePersistPromise`) and org-provenance validation before enabling clickable Salesforce Record ID links.
