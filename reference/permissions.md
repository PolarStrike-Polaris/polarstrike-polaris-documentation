---
description: "Every permission Polaris checks, what it allows, which navigation items need it, and which built-in roles hold it."
tags: [Polaris, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Permissions

Polaris authorizes each route against one permission. The Console hides navigation items you cannot open and disables actions you cannot perform. Assign permissions through roles, see [Roles and users](/docs/platform).

## Navigation

| Navigation item | Permission to open it |
| --- | --- |
| **Overview** | `polaris_alerts:read` |
| **SIEM Alerts** | `polaris_alerts:read` |
| **Investigations** | `polaris_investigations:read` |
| **Review Queue** | `polaris_reviews:manage` |
| **Indicators** | `polaris_investigations:read` |
| **Entities** | `polaris_alerts:read` |
| **Threat Intel** | `polaris_alerts:read` |
| **ATT&CK Coverage** | `polaris_alerts:read` |
| **SIEM Connectors** | `polaris_connectors:read` |
| **Marketplace** | `polaris_connectors:read` |
| **Investigation Fabric** | `nodes:read` |
| **Settings** | `polaris_alerts:read` |

## Permission catalog

| Permission | Label | Risk | Allows | Built-in roles |
| --- | --- | --- | --- | --- |
| `polaris_alerts:read` | Polaris SIEM Alerts Read | medium | View alerts, the Overview, entities, ATT&CK coverage, threat intel and settings | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_alerts:manage` | Polaris SIEM Alerts Manage | medium | Transition and suppress alerts | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_investigations:read` | Polaris Investigations Read | medium | View investigations, timelines, verdicts, indicators; Ask Polaris; executor load | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_investigations:manage` | Polaris Investigations Manage | medium | Rerun and escalate investigations; feedback; environment facts | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_reviews:manage` | Polaris Reviews Manage | high | Approve, override or send back conclusions | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| `polaris_connectors:read` | Polaris Connectors Read | medium | View connectors, their health and the catalog | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `polaris_connectors:manage` | Polaris Connectors Manage | high | Create, update, pause and delete connectors and custom definitions; threat intel writes; settings; local execution and Node defaults | `super_admin`, `realm_owner`, `security_admin` |
| `nodes:read` | Nodes Read | medium | Open the Investigation Fabric | `super_admin`, `realm_owner`, `node_operator`, `auditor` |
| `nodes:manage` | Nodes Manage | medium | Edit the executor settings of a Node Policy | `super_admin`, `realm_owner`, `node_operator` |

## Permissions from other products

| Permission | Product | Needed for |
| --- | --- | --- |
| `discover:read` | Atlas | **Open result in Discover** on investigation steps |

## Related

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Roles and users](/docs/platform)
