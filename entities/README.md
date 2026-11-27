---
description: "Use the Entities view to pivot on the users, hosts, IPs, hashes, URLs and processes your alerts name, and see their alert footprint."
tags: [Polaris, Entities]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Entities

Entities are the observable identities your alerts name: users, hosts, IP addresses, hashes, URLs and processes. The Entities view shows each one's alert footprint across the connected environment and the other entities it appears with, so you can pivot from one alert to everything related.

In the Polaris navigation, select **Operations** > **Entities** (`/console/polaris/entities`). Entity values in alerts, investigations and indicators link to the same entity page.

<figure><picture><source srcset="../.gitbook/assets/polaris-entities-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entities.png" alt="Entities index listing users, hosts and IP addresses named by alerts, with alert counts, open alerts and maximum severity"></picture><figcaption><p>Entities extracted from the connected alerts.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Search | **Search value or kind** searches the whole alert store |
| Columns | **Kind**, **Entity**, **Alerts**, **Open now**, **Max severity**, **Last seen** |
| Filters | **Kind** (**Users**, **Hosts**, **IPs**, **Hashes**, **URLs**, **Processes**), **Max severity**, **Open alerts** (**Has open alerts**, **No open alerts**) |
| Entity page | Tiles **Alerts**, **Open now**, **Max severity**, **Confirmed true positives**; **Alerts naming this entity**; **Related entities** with **Overlapping alerts** |

Connectors extract entities with their field mapping. For example, the Elastic Security connector maps `host.name` to a host, `user.name` to a user, and `source.ip` and `destination.ip` to IP addresses.

## States and badges

| Message | Meaning |
| --- | --- |
| **Entity index is waiting for telemetry** | No alert has named an entity yet. |
| **No co-occurring entities** | No other entity shares an alert with this one. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View entities | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `ENTITY_VALUE_REQUIRED` | 400 | The entity request has no value. | Open the entity from a link or search by value. |

## Related

- [SIEM Alerts](../siem-alerts/README.md)
- [Indicators](../indicators/README.md)
- [Build a custom connector](../marketplace/build-a-custom-connector.md)
