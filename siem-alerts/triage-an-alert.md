---
description: "Open a SIEM alert, read its details, entities and ATT&CK mapping, then investigate, close, suppress or reopen it."
tags: [Polaris, SIEM Alerts, Triage]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Triage an alert

Triage decides what happens to an alert: investigate it, close it, suppress it as noise, or reopen it. Polaris writes each decision back to the source SIEM.

## Before you begin

- `polaris_alerts:read` and `polaris_alerts:manage`: [Permissions](../reference/permissions.md).
- A SIEM connector that has fetched alerts: [Connect Atlas to Polaris](../siem-connectors/connect-atlas.md).

## Open the alert

1. In the Polaris navigation, select **Operations** > **SIEM Alerts**.
2. Narrow the list with **Time range**, **Severity** (for example **High (70+)**), **Status** and **Source**.
3. Select the alert. The detail page opens on **Details**.

## Read the evidence

- **Details** shows the **Rule**, **Source**, **External id** (with **Copy external id**), **Source link**, **Occurred** and **Fetched**.
- **Entities** lists the observables the alert names. Select one to pivot to its [entity page](../entities/README.md).
- **MITRE ATT&CK** lists the mapped techniques, for example `T1110.001` for the Atlas rule **Brute force against a single account**.
- **Raw payload** shows the verbatim source event.
- **Open in source** opens the alert in the source SIEM.

## Decide

| Action | Result |
| --- | --- |
| **Investigate** | Opens an investigation (**Investigation opened**). When one exists, **View investigation** opens it. |
| **Close** | Sets the status to `closed` and writes it back to the source. |
| **Suppress** | Sets the status to `suppressed` (written back as closed for Atlas). |
| **Reopen** | Returns a closed or suppressed alert to `new`. |

The Console confirms with **Alert updated (source SIEM synced)**.

To act on many alerts, select their rows in the list and use **Close**, **Suppress** or **Reopen** in the toolbar.

{% hint style="info" %}
Triage opens one investigation per new alert automatically. Use **Investigate** for an alert you reopened or one that has no investigation yet.
{% endhint %}

{% hint style="success" %}
The **Status** column shows the new status, and the alert's **Write-back** section records the update sent to the source SIEM.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `SIEM_ALERT_STATUS_INVALID` | 400 | The status is not valid for the alert. | Retry with **Close**, **Suppress** or **Reopen**. |
| `SIEM_ALERT_BULK_EMPTY` | 400 | No alert selected. | Select at least one alert. |
| **Update failed** | n/a | The change was refused. | Read the code shown with the message. |
| `FORBIDDEN` | 403 | You lack `polaris_alerts:manage`. | See [Permissions](../reference/permissions.md). |

## Next steps

- [Read an investigation](../investigations/read-an-investigation.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Entities](../entities/README.md)
