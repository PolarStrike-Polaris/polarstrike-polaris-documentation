---
description: "Add, import or revoke threat indicators in local mode so investigations naming the observable are boosted and grounded with the match."
tags: [Polaris, Threat Intel]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add a threat indicator

In local mode your analysts manage the indicator store. An indicator is published immediately: new and queued investigations that name the observable are boosted and grounded with the match.

## Before you begin

- `polaris_connectors:manage`: [Permissions](../reference/permissions.md).
- Threat intelligence **Mode** set to local, or to auto without Forecast: [Threat Intel](README.md).

## Add one indicator

1. In the Polaris navigation, select **Operations** > **Threat Intel**, then **Add indicator**.
2. Fill in the fields:

| Field | Value |
| --- | --- |
| **Type** | `ip`, `domain`, `url`, `hash`, `email`, `user`, `host` or `file` |
| **Value** | The observable, for example `203.0.113.9` or a SHA-256 file hash |
| **Severity** | **Critical**, **High**, **Medium** or **Low** |
| **Confidence** (0 to 100) | How sure you are |
| **Description (optional)** | Where the indicator came from and what it means |
| **Expires (optional)** | Expired indicators revoke automatically |

3. Select **Publish indicator**. The Console shows **Indicator published: it matches new and queued investigations immediately**.

## Import from CSV

1. Select **Import CSV**.
2. Paste one indicator per line in the format `indicator_type,value[,severity[,confidence[,description]]]`.

{% code title="CSV lines" %}
```csv
ip,203.0.113.9,high,90,Source of the brute-force attempts against the domain controller
ip,198.51.100.24,medium,60
```
{% endcode %}

3. Select **Import**. The Console reports how many lines were imported and skipped, with the reason for each rejected line.

## Revoke an indicator

Select **Revoke** on the row and confirm **Revoke indicator**. The Console shows **Indicator revoked: it stops matching immediately**.

{% hint style="success" %}
The indicator shows **Active (published)**. The next investigation naming the observable records a threat-intel match in its **Reasoning timeline**.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `INTEL_MANAGED_BY_FORECAST` | 400 | The store is in Forecast mode. | Manage the indicator in Forecast. |
| `VALIDATION_001` | 400 | The type, severity or confidence is invalid. | Correct the field. |
| **Add failed**, **Import failed**, **Revoke failed** | n/a | The request was refused. | Read the code shown with the message. |

## Next steps

- [Threat Intel](README.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [Working with other products](../working-with-other-products.md)
