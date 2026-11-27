---
description: "Check the license, permissions, AI provider, SIEM connector and optional executor Nodes Polaris needs before your first investigation."
tags: [Polaris, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Before you begin

Polaris runs on the PolarStrike platform. Confirm each item below before you follow the [Quickstart](quickstart.md).

## License

Polaris is licensed under the product key `polaris`, billed by AI analyses per day. Every Polaris route is gated on that entitlement: without it the Control Plane answers `403 FEATURE_NOT_LICENSED`; a hard-locked license answers `423 PRODUCT_HARD_LOCKED`; a soft lock makes Polaris read-only with `423 LICENSE_READ_ONLY`. See [Licensing](/docs/platform).

## An alert source

Polaris investigates alerts it pulls from a SIEM. Configure at least one SIEM connector:

| Source | Connector kind | Guide |
| --- | --- | --- |
| PolarStrike Atlas | `atlas` | [Connect Atlas to Polaris](siem-connectors/connect-atlas.md) |
| Splunk Enterprise Security | `splunk` | [Connect an external SIEM](siem-connectors/connect-a-siem.md) |
| Elastic Security, IBM QRadar, Microsoft Sentinel, Google Chronicle, Sumo Logic Cloud SIEM | `elastic`, `qradar`, `sentinel`, `chronicle`, `sumologic` | [Connect an external SIEM](siem-connectors/connect-a-siem.md) |
| Any HTTP or JSON source | `generic-http` or a custom kind | [Build a custom connector](marketplace/build-a-custom-connector.md) |

Connector credentials are secret references (`secret:<name>`), never raw tokens. Store the token in Secrets first, see [Secrets](/docs/platform).

## An AI provider

The reasoning loop calls an OpenAI-compatible `/chat/completions` endpoint. The default is provider `ollama` at `http://127.0.0.1:11434/v1` with model `qwen3:8b`. An assigned Smart LLM pool takes precedence over these settings. See [Configure the AI provider](settings/configure-the-ai-provider.md) and [LLM pools](/docs/platform).

## Where investigations run

By default the Control Plane runs investigations itself. To run the reasoning loop next to a local model, enroll Nodes with the `executor` role. See [Investigation Fabric](investigation-fabric/README.md) and [Enroll a Node](/docs/platform).

## Permissions

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `polaris_alerts:read` | Overview, SIEM Alerts, Entities, Threat Intel, ATT&CK Coverage, Settings (read) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_alerts:manage` | Close, suppress, reopen and investigate alerts | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_investigations:read` | Investigations, Indicators, Ask Polaris | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_investigations:manage` | Rerun, escalate, feedback, environment facts | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_reviews:manage` | Review Queue decisions | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_connectors:read` | SIEM Connectors, Marketplace | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_connectors:manage` | Connectors, Threat Intel writes, Settings, Investigation Fabric | `super_admin`, `realm_owner`, `security_admin` |

The complete table is in [Permissions](reference/permissions.md).

## Optional products

- **Atlas**: an Atlas connector and StrikeQL evidence searches over Atlas Telemetry. See [Working with other products](working-with-other-products.md).
- **Forecast**: in Forecast mode, Threat Intel shows Forecast-managed indicators. See [Forecast](/docs/forecast).

## Related

- [Quickstart](quickstart.md)
- [Permissions](reference/permissions.md)
- [SIEM Connectors](siem-connectors/README.md)
- [Settings](settings/README.md)
