---
description: "Understand SIEM Alerts in Polaris: the alerts connectors pull, their fields, severity bands, statuses and the write-back to the source SIEM."
tags: [Polaris, SIEM Alerts]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# SIEM Alerts

SIEM Alerts lists the alerts Polaris collected from connected SIEM sources, ready for triage and investigation. Each alert keeps its source record verbatim, a severity normalized to 0 to 100, the entities it names and its ATT&CK mapping. Triage decisions you make here are written back to the source SIEM.

In the Polaris navigation, select **Operations** > **SIEM Alerts** (`/console/polaris/alerts`).

<figure><picture><source srcset="../.gitbook/assets/polaris-siem-alerts-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-siem-alerts.png" alt="SIEM Alerts list with Atlas detection alerts, their source, severity, status and rule"></picture><figcaption><p>SIEM Alerts from the Atlas connector.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Fetched**, **Alert**, **Source**, **Severity**, **Status**, **Rule** |
| Filters | **Time range**, **Severity**, **Status**, **Source**, **Search alerts** |
| Toolbar | **Poll connectors** (poll every enabled connector now), **Add connector**, bulk **Close**, **Suppress**, **Reopen** |
| Alert detail (`/console/polaris/alerts/<alert id>`) | **Details** (**Rule**, **Source**, **External id**, **Source link**, **Occurred**, **Fetched**, **Severity (normalized 0 to 100)**), **Entities**, **MITRE ATT&CK**, **Raw payload**, **Write-back** |

### Severity bands

| Filter | Range |
| --- | --- |
| **Critical (90+)** | 90 to 100 |
| **High (70+)** | 70 to 89 |
| **Medium (40 to 69)** | 40 to 69 |
| **Low (<40)** | 0 to 39 |

Each connector maps the source severity to this scale. The Atlas connector maps `critical` to 95, `high` to 80, `medium` to 55, `low` to 30 and `info` to 10.

## States and badges

| Status | Meaning | Written back to Atlas as |
| --- | --- | --- |
| **New** (`new`) | Fetched, not yet triaged. | `open` |
| **Triaging** (`triaging`) | An investigation is working the alert. | `acknowledged` |
| **Investigated** (`investigated`) | The investigation concluded. | (unchanged) |
| **Escalated** (`escalated`) | Handed to the SOC as a confident true positive. | `acknowledged` |
| **Closed** (`closed`) | Closed by an analyst or by auto-close. | `closed` |
| **Suppressed** (`suppressed`) | Suppressed as noise. | `closed` |

Other connector kinds use their own status maps, shown on the connector's catalog page.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View alerts | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Close, suppress, reopen, investigate | `polaris_alerts:manage` (**Polaris SIEM Alerts Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Poll connectors | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Triage an alert](triage-an-alert.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `SIEM_ALERT_STATUS_INVALID` | 400 | The requested status is not one of the six statuses. | Use **Close**, **Suppress** or **Reopen**. |
| `SIEM_ALERT_BULK_EMPTY` | 400 | No alert was selected for a bulk action. | Select alerts first. |
| `SIEM_ALERT_BULK_ACTION_INVALID` | 400 | The bulk action is not `close`, `suppress` or `reopen`. | Retry from the toolbar. |
| **No enabled connectors to poll: add or enable a SIEM connector first.** | n/a | **Poll connectors** found nothing to poll. | Add or resume a connector. |

## Related

- [Investigations](../investigations/README.md)
- [SIEM Connectors](../siem-connectors/README.md)
- [Investigation and alert states](../reference/states.md)
