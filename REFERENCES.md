# Public references and source provenance

**Reference register reviewed:** 2026-12-14. URLs are for independent verification; documentation may be updated or moved by its owner. Inclusion does not imply Salesforce sponsorship, approval or certification. Public availability alone is not a grant of permission to redistribute content. Use the current version applicable to your org, contract, region and API release.

## Salesforce: usage, metering and billing

| Reference | Why it matters |
|---|---|
| [Agentforce and Generative AI Usage and Billing](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage.htm) | Usage types, units, multipliers and lifecycle billing concepts. |
| [Metering for Agentforce and Generative AI Usage](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_metering_logic.htm&language=en_US&type=5) | User/context-specific metered and unmetered treatment; underlying services can still consume credits. |
| [Flex Credits Billable Usage Types](https://help.salesforce.com/s/articleView?id=ai.usage_flex_credits.htm&language=en_US&type=5) | Prompt units, usage type classification and feature-specific cached token treatment. |
| [Agentforce pricing and Rate Card link](https://www.salesforce.com/agentforce/pricing/) | Public pricing and current rate-card navigation; $500 USD per 100,000 Flex Credits ($0.005/FC) checked December 14, 2026. Actual prices depend on the applicable agreement. |
| [About Digital Wallet](https://help.salesforce.com/s/articleView?id=sf.wallet_about.htm&language=en_US&type=5) | Official consumption cards, analytics, consumption tags and license utilization. |
| [AI Agent Generative AI Usage DMO](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentgenerativeaiusagedmo-dmo.html) | Field mapping and availability for granular AI usage records. |

## Salesforce: Agentforce Coworker

| Reference | Why it matters |
|---|---|
| [Coworker data and architecture](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-data.html) | Session tracing objects, incomplete columns, steps and delegation/skill telemetry. |
| [Query Coworker usage and adoption data in Data 360](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-query-usage-data.html) | Authorized usage and adoption analysis, active users, usage frequency and reporting. |
| [Monitor Agentforce Coworker metrics](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-monitor-home.html) | Official overview of adoption, responses and credit monitoring. |
| [Agentforce Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-insights-home.html) | Native dashboard already covers active users, queries, engagement, credit usage and feedback. The extension complements these capabilities. |

Additional links for v1.0.9 workflows (see [Coworker guide](COWORKER_GUIDE.md); verify current org/API applicability):
- [Manage Coworker user access](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-manage-user-access.html)
- [View and enable Coworker Insights](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-insights-view.html)
- [Navigate the Coworker experience](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-navigate-the-experience.html)
- [Allow Coworker to update records](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-allow-coworker-update-records.html)
- [Attach files](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-attach-file.html) and [limits and guidelines](https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-limits-and-guidelines.html)
- [AiSkill object reference](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-aiskill.html) and [Give Users Access to Skills](https://help.salesforce.com/s/articleView?id=ai.skill_builder_give_users_access.htm&type=5)

## Salesforce: query APIs and trace schemas

| Reference | Why it matters |
|---|---|
| [Data 360 Query API](https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/data-cloud-query-api-reference/c360a-api-queryservices-overview.html) | Supported query methods, result retrieval, pagination and cancellation. |
| [Salesforce Developer documentation](https://developer.salesforce.com/docs) | API and schema reference entry point. Validate authentication and documented client integration requirements. |

## Additional official developer references

- [Authorization through external client apps or connected apps and OAuth 2.0](https://developer.salesforce.com/docs/platform/api-rest/guide/intro-oauth-and-connected-apps.html) — documented client authorization options; this release does not implement OAuth client registration.
- [AI Agent Session DMO](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentsessiondmo-dmo.html)
- [AI Agent Interaction DMO](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentinteractiondmo-dmo.html)
- [AI Agent Interaction Step DMO](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentinteractionstepdmo-dmo.html)
- [AI Agent Session Participant DMO](https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-si-aiagentsessionparticipantdmo-dmo.html)

## Salesforce: agent identity and planner metadata

- [Get Your Employee Agent ID](https://developer.salesforce.com/docs/platform/accsdk/guide/acc-sdk-get-acc-agent-id.html) — the Employee Agent record ID copied from Setup is an 18-character identifier used to initialize the Conversation Client SDK. This is a reference for identification only; the extension neither initializes the SDK nor invokes agents.
- [GenAiPlannerDefinition — Tooling API](https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-genaiplannerdefinition.html) — documented planner metadata, access requirements and planning strategies. Use read-only queries and verify fields and API version in your org.
- [GenAiPlannerDefinition field reference](https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-genaiplannerdefinition.html) — documents PlannerType and LinkedBotVersionId. Do not infer that planner, agent and runtime identifiers are interchangeable.

## Community reference and scope

The existing illustrative ERDs were inspired by the [SF Explorer community model catalog](https://github.com/sf-explorer/app) ([model package, listed as MIT](https://www.npmjs.com/package/@sf-explorer/salesforce-data-models)). No SF Explorer runtime dependency is installed. See [Third-party notices](THIRD_PARTY_NOTICES.md). Object availability and relationships are illustrative; verify against the official object mapping and live schema. The optional research-derived semantic/evaluation workspace is not distributed in this initial build.

## Platform rules and licensing

- [Salesforce APIs License and Terms of Service](https://www.salesforce.com/company/legal/sfdc-api-terms-of-service/)
- [Salesforce Trademark & Copyright Usage Guidelines](https://www.salesforce.com/company/legal/tmcusageguidelines/)
- [Chrome Web Store Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)
- [Chrome Web Store Limited Use Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)
- [Chrome Web Store Impersonation and Intellectual Property Policy](https://developer.chrome.com/docs/webstore/program-policies/impersonation-and-intellectual-property)
- [MIT license text](LICENSE.txt) in the extension distribution; the public documentation repository retains its own existing MIT license.

Public references inform its implementation; this is not a representation that every implementation decision is an official Salesforce recommendation or that every third-party right has been cleared. All product names are used for identification of interoperability or the relevant data source. Salesforce, Agentforce, Data Cloud, Data 360, Einstein and Digital Wallet are trademarks of Salesforce, Inc.

- [AI Agent Generative AI Usage Data Model](https://help.salesforce.com/s/articleView?id=ai.generative_ai_usage_data_model.htm&language=en_US&type=5) — final metering versus intended billability.
