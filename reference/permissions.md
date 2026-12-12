---
description: "Every permission Polaris checks, what it lets a person do, which pages need it and which built-in roles hold it."
tags: [Polaris, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Permissions

Polaris checks one permission for every page and every action. An administrator grants permissions through roles. The names below are the ones listed under **Identity & Access**, **Permissions**. See [Create a custom role](/docs/platform/identity/create-a-role.md) and [Assign a role](/docs/platform/identity/assign-a-role.md).

A page you may not open is missing from the Polaris navigation. A button you may not use stays visible but cannot be selected; point at it to read which permission it needs.

## Pages

| Page | You need |
| --- | --- |
| **Overview** | `polaris_alerts:read` |
| **SIEM Alerts** | `polaris_alerts:read` |
| **Investigations** | `polaris_investigations:read` |
| **Review Queue** | `polaris_reviews:manage` |
| **Indicators** | `polaris_investigations:read` |
| **Entities** | `polaris_alerts:read` |
| **Intelligence** | `polaris_alerts:read` |
| **ATT&CK Coverage** | `polaris_alerts:read` |
| **SIEM Connectors** | `polaris_connectors:read` |
| **Marketplace** | `polaris_connectors:read` |
| **Investigation Fabric** | `nodes:read`, and `polaris_investigations:read` to see whether the Control Plane runs investigations |
| **Settings** | `polaris_alerts:read`; **Environment facts** also needs `polaris_investigations:read` |

## Polaris permissions

| Permission | Label | Risk | Lets you |
| --- | --- | --- | --- |
| `polaris_alerts:read` | Polaris SIEM Alerts Read | Medium | See alerts, the Overview, entities, ATT&CK coverage, threat intelligence and the settings. |
| `polaris_alerts:manage` | Polaris SIEM Alerts Manage | Medium | Close, suppress and reopen alerts, one at a time or several at once. |
| `polaris_investigations:read` | Polaris Investigations Read | Medium | See investigations, the queue, confirmed indicators and environment facts. Ask Polaris about an investigation. Export a report. |
| `polaris_investigations:manage` | Polaris Investigations Manage | Medium | Start an investigation, run one again, ask for a recommended action, say whether a verdict was right, and add or delete environment facts. |
| `polaris_reviews:manage` | Polaris Reviews Manage | High | Open the Review Queue, approve or change a verdict, have a case investigated again, and approve a recommended action somebody else asked for. |
| `polaris_connectors:read` | Polaris Connectors Read | Medium | See connectors, their health and poll history, and the Marketplace. |
| `polaris_connectors:manage` | Polaris Connectors Manage | High | Connect, edit, test, poll, pause, resume and delete connectors. Build custom connectors. Add, change and check sources of intelligence, and manage your own list of values. Change the settings and check the model. Decide whether the Control Plane runs investigations. |

## Built-in roles

| Role | Polaris permissions |
| --- | --- |
| **Platform administrator** | All of them. |
| **Realm administrator** | All of them. |
| **Security engineer** | All of them. |
| **Security analyst** | `polaris_alerts:read`, `polaris_alerts:manage`, `polaris_investigations:read`, `polaris_investigations:manage`, `polaris_reviews:manage`, `polaris_connectors:read`. An analyst works the queue but cannot change connectors or settings. |

## Permissions from the platform and other products

| Permission | Needed for |
| --- | --- |
| `nodes:read` | Opening **Investigation Fabric**. |
| `nodes:manage` | Changing the executor settings on the **Polaris** tab of a Node Policy. |
| `llm:read`, `llm:manage` | Seeing and changing which Smart LLM pool Polaris uses. See [Choose the model and what Polaris may do](../settings/configure-the-ai-provider.md). |
| `discover:read` | Opening a search of an investigation in Discover. This needs Atlas. |

## Next steps

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Assign a role](/docs/platform/identity/assign-a-role.md)
