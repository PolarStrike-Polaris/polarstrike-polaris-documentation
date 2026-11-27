---
description: "Understand Threat Intel in Polaris: the indicator store investigations check before the model runs, and who manages it in local and Forecast modes."
tags: [Polaris, Threat Intel, Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Threat Intel

Threat Intel is the indicator store every investigation checks. Before the model runs, Polaris looks up each observable of the alert; a match against a published indicator moves the investigation up the queue and grounds the analysis with the match. The store is managed either by your analysts (local mode) or by Forecast (Forecast mode).

In the Polaris navigation, select **Operations** > **Threat Intel** (`/console/polaris/intel`).

<figure><picture><source srcset="../.gitbook/assets/polaris-threat-intel-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-threat-intel.png" alt="Threat Intel list of indicators with type, value, severity, confidence, source, status and expiry"></picture><figcaption><p>Threat Intel indicators that investigations check.</p></figcaption></figure>

## Modes

The mode is the **Mode** setting under **Threat intelligence** in [Settings](../settings/README.md):

| Mode | Setting value | Who manages the store |
| --- | --- | --- |
| **Auto (Forecast when present, local otherwise)** | `auto` (default) | Forecast when a Forecast intel provider is registered on the Control Plane, otherwise local |
| **Forecast-managed (feeds, scoring, decay)** | `forecast` | Forecast. The view is read-only and shows **Managed by Forecast** with **Open Forecast**. |
| **Local (analyst-managed indicators)** | `local` | Your analysts: add, import, revoke, expiry |

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Type**, **Indicator**, **Severity**, **Confidence**, **Source**, **Status**, **Expires**, **Added**, **Revoke** |
| Filters | **Type**, **Severity**, **Source**, **Status** |
| Local mode actions | **Add indicator**, **Import CSV**, **Revoke** |

Indicator types are `ip`, `domain`, `url`, `hash`, `email`, `user`, `host` and `file`.

## States and badges

| Status | Meaning |
| --- | --- |
| **Active (published)** | Matches new and queued investigations. |
| **Revoked** | No longer matches. Expired indicators are revoked automatically. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View indicators | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Add, import, revoke (local mode) | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Add a threat indicator](add-an-indicator.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `INTEL_MANAGED_BY_FORECAST` | 400 | The store is in Forecast mode; Polaris does not write beside Forecast. | Manage indicators in Forecast, or switch **Mode** to local in Settings. |
| `VALIDATION_001` | 400 | "indicator_type must be one of ip, domain, url, hash, email, user, host, file", or another field is invalid. | Correct the field. |

## Related

- [Indicators](../indicators/README.md)
- [Working with other products](../working-with-other-products.md)
- [Settings](../settings/README.md)
