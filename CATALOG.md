# Catalog

| Area | Type | Item | Notes |
| --- | --- | --- | --- |
| `boomi-to-polyapi` | Pack | `AGENTS.md` | Shared migration rules |
| `boomi-to-polyapi` | Agent | `specialised_agents/BOOMI_ARCHITECT.md` | Boomi source analysis and manifest generation |
| `boomi-to-polyapi` | Agent | `specialised_agents/POLYAPI_CODEAGENT.md` | PolyAPI TypeScript implementation orchestration |
| `boomi-to-polyapi` | Skill | `boomi-download-source` | Download raw Boomi component XML and metadata |
| `boomi-to-polyapi` | Skill | `boomi-compress-source` | Compress Boomi XML into compact evidence for analysis |
| `boomi-to-polyapi` | Skill | `boomi-to-polyapi-conversion` | Stage-3 conversion workflow, playback, and approval gates |
| `boomi-to-polyapi` | Skill | `naming-conventions-boomi` | Naming rules for Boomi-derived workflows, artifacts, and contexts |
| `boomi-to-polyapi` | Skill | `generate-schemas-boomi` | Derive JSON Schemas from Boomi profiles and operations |
| `mulesoft-to-polyapi` | Pack | `AGENTS.md` | Shared migration rules |
| `mulesoft-to-polyapi` | Agent | `specialised_agents/MULE_ARCHITECT.md` | MuleSoft analysis and manifest generation |
| `mulesoft-to-polyapi` | Agent | `specialised_agents/POLYAPI_CODEAGENT.md` | Generic PolyAPI implementation orchestration |
| `mulesoft-to-polyapi` | Skill | `compress-source` | Compress Mule XML and RAML into migration artefacts |
| `mulesoft-to-polyapi` | Skill | `extract-redact-mule-jars` | Unpack Mule jars and redact configuration |
| `mulesoft-to-polyapi` | Skill | `generate-schemas` | Generate JSON Schemas and optional Python helper classes from RAML |
| `polyapi-common` | Skill | `ai-functions` | Design approved AI Function boundaries when contracts are known but scenarios are not, then evolve them from logs toward deterministic code |
| `polyapi-common` | Skill | `mcp-servers` | Expose approved PolyAPI functions as MCP tools with fixed bindings, guarded writes, and Flow artefacts |
| `polyapi-common` | Skill | `design-analysis` | Interpret PolyAPI design diagrams |
| `polyapi-common` | Skill | `generate-overview` | Refresh same-folder `OVERVIEW.md` files |
| `polyapi-common` | Skill | `polyapi-implementation-principles` | Shared PolyAPI implementation principles for architecture-sensitive repo changes |
| `polyapi-common` | Skill | `polyapi-constructs` | Language-agnostic definitions and decision rules for PolyAPI constructs (schemas, webhooks and direct function bindings, triggers, functions, jobs, vari, tabi, canopy) |
| `polyapi-common` | Skill | `canopy-ui` | Customer-facing Canopy app authoring through Application JSON: collections, forms, actions, argument mapping, and deployment via PolyUI |
| `polyapi-common` | Skill | `tabi` | Design, create, query, review, and maintain PolyAPI Tabi tables, SDK row operations, and lifecycle state |
| `polyapi-common` | Skill | `polyapi-performance` | Performance and scaling checks for function layout, waiting, fan-out, gateway requests, caching, and logging for the workflow that changed, reported in the reply and written to a review file on request |
| `polyapi-python` | Skill | `polyapi-sdk` | Python SDK, typing quirks, Flow resource cleanup, server-function logs and push behaviour |
| `polyapi-python` | Skill | `api-function-training` | OpenAPI/Swagger API Function training, operation selection, saved models and native SDK verification |
| `polyapi-python` | Skill | `coding-conventions` | Python naming and file-layout conventions |
| `polyapi-python` | Skill | `artefacts-usage` | Python artefact structure and placement |
| `polyapi-python` | Skill | `coding-standards` | Python logging and error-handling rules |
| `polyapi-typescript` | Skill | `polyapi-sdk` | TypeScript SDK, runtime/sync rules, Flow resource cleanup, server-function logs and push behaviour |
| `polyapi-typescript` | Skill | `api-function-training` | OpenAPI/Swagger API Function training, operation selection, saved models and TypeScript SDK verification |
| `polyapi-typescript` | Skill | `polyapi-runtime-testing` | TypeScript deployed-function integration testing and log verification |
| `polyapi-typescript` | Skill | `coding-conventions` | TypeScript PolyAPI conventions |
| `polyapi-typescript` | Skill | `artefacts-usage` | TypeScript artefact structure and placement |
| `polyapi-typescript` | Skill | `coding-standards` | TypeScript implementation standards |
| `general` | Skill | `markdownlint-compliance` | Markdown authoring rules |
| `general` | Skill | `clean-code` | General engineering reference |

Internal maintainer guidance lives under `.agents/skills/` and is not part of
the public catalog.
