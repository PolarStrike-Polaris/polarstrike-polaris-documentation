---
description: "Connect Atlas to Polaris, let Polaris investigate the Atlas Detection Rule alerts, and approve the first AI verdict."
tags: [Polaris, Quickstart, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Quickstart

This quickstart connects Polaris to Atlas on the same Control Plane, pulls the alerts that Atlas Detection Rules raised, and walks one investigation from the alert to your review decision. It uses the Atlas connector because Atlas runs on the same platform; the steps for an external SIEM differ only in the connector form.

## Before you begin

- Licenses that include Polaris and Atlas: [Licensing](/docs/platform).
- Atlas Detection Rules that raise alerts, for example from the Windows pack: [Atlas](/docs/atlas).
- `polaris_connectors:manage`, `polaris_alerts:read`, `polaris_investigations:read` and `polaris_reviews:manage`: [Permissions](reference/permissions.md).
- A reachable model endpoint: [Choose the model Polaris uses](settings/configure-the-ai-provider.md).
- Permission to create API keys and secrets: [API keys and Secrets](/docs/platform).

## Create the credential

1. Mint an API key with the **Polaris Atlas connector** preset in Management, Identity & Access, API Keys. The preset grants only `internal:alerts:read` and `internal:alerts:write`. See [API keys](/docs/platform).
2. Store the key as a secret, for example named `polaris-atlas`. Its reference is `secret:polaris-atlas`. See [Secrets](/docs/platform).

## Connect Atlas

1. In the Polaris navigation, select **Connect** > **Marketplace**.
2. Select **PolarStrike Atlas**, then **Connect**.
3. Fill in the form:

| Field | Value |
| --- | --- |
| **Name** | `Atlas detections` |
| **Base URL** | The Control Plane URL, for example `http://127.0.0.1:8090` on a single-host installation |
| **Credentials** | `secret:polaris-atlas` |
| **Poll interval (seconds)** | `60` |
| **Initial backfill** | **Last 24 hours** |
| **Allow private-network target** | On, because the Control Plane is on a loopback or private address |

4. Select **Connect**. The Console shows **Connector saved**.
5. In **SIEM Connectors**, open the connector and select **Test connection**, then **Poll now**.

{% hint style="success" %}
**Test connection** reports **Connection OK** and **Poll history** shows a poll with **New alerts** greater than zero.
{% endhint %}

## Watch the alerts and investigations

1. Select **Operations** > **SIEM Alerts**. Atlas alerts appear with their Atlas rule, for example **Brute force against a single account** (Atlas severity `high`, normalized to 80) or **Successful logon after repeated failures** (`critical`, 95).
2. Select **Operations** > **Investigations**. Triage opened one investigation per alert; each moves from **Queued** to **Running**.
3. Open an investigation. The **Reasoning timeline** shows each evidence step. A `siem_query` step shows the StrikeQL query it ran against Atlas Telemetry, with **Open result in Discover**.

## Review the verdict

1. Select **Operations** > **Review Queue**. Investigations that concluded with a verdict below the auto-escalation confidence wait here as **Awaiting review**.
2. Open one, read **Verdict & summary** and the evidence, then select **Approve conclusion**.

{% hint style="success" %}
The investigation moves to **Concluded**. Polaris writes the triage status back to the Atlas alert: `closed` for a closed alert, `acknowledged` for an escalated one.
{% endhint %}

## Troubleshooting

| Code or symptom | Meaning | What to do |
| --- | --- | --- |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | The base URL is a private or loopback address and **Allow private-network target** is off. | Turn it on for a trusted on-network Control Plane. |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | **Credentials** holds a raw key instead of `secret:<name>`. | Store the key in Secrets and enter its reference. |
| **Connection failed** | The Control Plane refused the key or is unreachable from itself on that URL. | Check the preset and the base URL. |
| Investigations stay **Queued** | No component runs investigations, or the model endpoint is unreachable. | Check [Investigation Fabric](investigation-fabric/README.md) and [Choose the model Polaris uses](settings/configure-the-ai-provider.md). |

## Next steps

- [Review an AI verdict](review-queue/review-a-verdict.md)
- [Read an investigation](investigations/read-an-investigation.md)
- [Triage an alert](siem-alerts/triage-an-alert.md)
- [Working with other products](working-with-other-products.md)
