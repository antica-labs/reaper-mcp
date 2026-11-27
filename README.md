# Reaper Corporate Registry — Official B2A & Enterprise MCP Connector (`v1.0.0`)

European corporate secretariat and registry connector for Reaper (acte.harlington.eu): certified KYB/UBO extracts, zero-cost statutory deed preflight, INPI/RNE/RCS multi-week filing sagas, eIDAS resolution sealing, and lawyer countersignature staging.

## Sovereign Endpoints & Discovery
| Surface | URL |
| :--- | :--- |
| **MCP Streamable HTTP** | `https://acte.harlington.eu/api/mcp` |
| **MCP Discovery & SLA Beacon** | `https://acte.harlington.eu/.well-known/mcp.json` |
| **Perplexity Connector Manifest** | `https://acte.harlington.eu/.well-known/mcp-connector.json` |
| **A2A Agent Card** | `https://acte.harlington.eu/.well-known/agent-card.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://acte.harlington.eu/.well-known/oauth-protected-resource` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://acte.harlington.eu/.well-known/oauth-authorization-server` |
| **OpenAPI 3.1.0 Spec** | `https://acte.harlington.eu/openapi.json` |
| **Agent Index (`llms.txt`)** | `https://acte.harlington.eu/llms.txt` |

## Primary `Output-First` Tools
- `certify_corporate_kyb_and_ubo_extract`: Certifies live corporate registry standing (SIREN/RCS/RNE), beneficial owners (UBO), and insolvency flags.
- `execute_full_corporate_and_fiduciary_clearance`: Executes bundled KYB + normative + fiduciary clearance emitting a zero-copy URN handoff token.
- `validate_statutory_deed_formalities`: Zero-cost (0 EUR) deterministic preflight check of corporate deeds returning a 15-min locked quote token.
- `orchestrate_registry_filing_saga`: Orchestrates persistent multi-step corporate registry filing sagas with Pay-on-Verified-Receipt protection.
- `seal_corporate_resolution_eidas`: Seals corporate minutes and resolutions with dual qualified RFC 3161 timestamps and 10-year WORM proof.
- `stage_avocat_deed_countersignature`: Zero-cost (0 EUR) B2A2H escalation staging an Acte d'Avocat dossier for Bar counsel countersignature.
- `subscribe_corporate_bodacc_drift`: Subscribes to signed JWS webhooks on BODACC publications, liens, management changes, or insolvency events.
- `search`: Canonical search across corporate entities, statutory formalities, and filing sagas.
- `fetch`: Canonical deterministic retrieval of a certified corporate extract, saga state, or WORM proof.

## Guarantees
- **Zero Data Retention (`ZDR`)**: `X-Data-Retention: zero`, `X-Training-On-Payloads: false`, EU sovereign processing (`EU-FR-LU`).
- **AST Prompt-Injection Defense**: 6-layer deterministic sanitizer (`X-Prompt-Injection-Sanitized: ast-v2`).
- **Cryptographic Opposability**: `SHA-256` payload digest + dual qualified `RFC 3161` timestamps + `0,00 EUR` counterparty verification at `https://acte.harlington.eu/verify/<proof_id>`.
