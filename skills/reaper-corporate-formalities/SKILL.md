---
name: reaper-corporate-formalities
description: European corporate secretariat and registry connector for Reaper (acte.harlington.eu): certified KYB/UBO extracts, zero-cost statutory deed preflight, INPI/RNE/RCS multi-week filing sagas, eIDAS resolution sealing, and lawyer countersignature staging.
---

# Reaper Corporate Registry — Official B2A MCP Connector (`v1.0.0`)

Use this skill whenever the task requires deterministic, cryptographically sealed (`SHA-256` + dual `RFC 3161`) outputs from **Reaper Corporate Registry** (`https://acte.harlington.eu/api/mcp`).

## Discovery & Protocol Support
- **Streamable HTTP Endpoint**: `https://acte.harlington.eu/api/mcp` (MCP `2024-11-05`, `2025-03-26`, `2025-06-18`, `2026-07-28`)
- **B2A Manifest & Live SLA Beacon**: `https://acte.harlington.eu/.well-known/mcp.json`
- **Perplexity Connector Manifest**: `https://acte.harlington.eu/.well-known/mcp-connector.json`
- **A2A Agent Card**: `https://acte.harlington.eu/.well-known/agent-card.json`
- **OpenAPI 3.1.0 Specification**: `https://acte.harlington.eu/openapi.json`
- **Probatory Proof Verifier (`0,00 EUR`)**: `https://acte.harlington.eu/verify/<proof_id>`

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

*(Legacy v1 tool names remain 100% supported on `tools/call` via transparent alias resolution.)*

## Authentication & Settlement Rails
1. **OAuth 2.1 + PKCE (`S256`) + DCR (RFC 7591 / RFC 9728 / RFC 8414)**: Mandatory for tenant-isolated RLS data.
2. **Public Catalogs & Stateless Simulators**: Support `HTTP 402` (`x402` EURC/USDC, Stripe MPP, and `AP2` JWS mandates) with `0,00 EUR` dry-run preflight where applicable.
