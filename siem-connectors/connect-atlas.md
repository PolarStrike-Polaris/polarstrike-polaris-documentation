---
description: "Connect PolarStrike Atlas to Polaris with a scoped API key so Atlas Detection Rule alerts flow into Polaris investigations and triage status flows back."
tags: [Polaris, SIEM Connectors, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Connect Atlas to Polaris

The Atlas connector is a real HTTP source: Polaris polls the Control Plane's machine API with a scoped Bearer API key, the same request path an external SIEM gets, and writes triage status back to each Atlas alert.

## Before you begin

- Licenses that include Polaris and Atlas: [Licensing](/docs/platform).
- `polaris_connectors:manage`: [Permissions](../reference/permissions.md).
- Permission to create API keys and secrets: [API keys and Secrets](/docs/platform).
- Atlas Detection Rules that raise alerts: [Atlas](/docs/atlas).

## Create the API key and secret

1. Mint an API key with the **Polaris Atlas connector** preset in Management, Identity & Access, API Keys. The preset grants `internal:alerts:read` and `internal:alerts:write` only.
2. Store the key as a secret, for example `polaris-atlas`, and note its reference `secret:polaris-atlas`.

## Create the connector

1. In the Polaris navigation, select **Connect** > **Marketplace**, open **PolarStrike Atlas** and select **Connect**.
2. Fill in the form:

| Field | Value | Notes |
| --- | --- | --- |
| **Name** | `Atlas detections` | Shown in **Source** on each alert |
| **Base URL** | The Control Plane URL, for example `http://127.0.0.1:8090` | The connector calls `/atlas/v1/alerts` on it |
| **Credentials** | `secret:polaris-atlas` | A secret reference, never the raw key |
| **Poll interval (seconds)** | `60` | The default comes from **Default poll interval (s)** in Settings |
| **Initial backfill** | **Last 24 hours** | Also **Last hour**, **Last 7 days**, **Last 30 days**, **Custom duration**, **All history** |
| **Allow private-network target** | On for a loopback or private Control Plane address | Private targets are blocked by default (SSRF guard) |
| **Skip TLS certificate verification (self-signed SIEM)** | Off unless the Control Plane uses a self-signed certificate | |

3. Select **Connect**.

## Verify intake

1. In **SIEM Connectors**, open the connector.
2. Select **Test connection**. The probe requests `/atlas/v1/alerts?limit=1`.
3. Select **Poll now**. Each poll fetches up to 200 alerts and advances the **Fetch cursor**.

{% hint style="success" %}
**Poll history** shows a poll with **New alerts** above zero, and **Operations** > **SIEM Alerts** lists the Atlas alerts with their Atlas rule names.
{% endhint %}

## What Polaris maps from Atlas

| Polaris field | Atlas alert field |
| --- | --- |
| External id | `id` |
| Title | `title` |
| Description | `summary` |
| Rule | `policy_id` |
| MITRE techniques | `mitre_techniques` |
| Severity | `severity`: `critical` 95, `high` 80, `medium` 55, `low` 30, `info` 10, otherwise 40 |

Write-back sends `PUT /atlas/v1/alerts/{external_id}/status` with the mapped status: `new` to `open`, `triaging` and `escalated` to `acknowledged`, `closed` and `suppressed` to `closed`.

{% hint style="danger" %}
The API key can read and change the status of every Atlas alert in the realm. Keep it only as a secret reference and revoke it when you delete the connector.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | 400 | The base URL is private or loopback. | Turn on **Allow private-network target**. |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | 400 | **Credentials** holds a raw key. | Enter `secret:<name>`. |
| **Connection failed** | n/a | The key lacks the preset scopes or the URL is unreachable from the Control Plane. | Check the preset and the base URL. |
| **Poll failed** | n/a | The poll returned an error. | Read **Last error** in **Health**. |

## Next steps

- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [Working with other products](../working-with-other-products.md)
- [Read an investigation](../investigations/read-an-investigation.md)
