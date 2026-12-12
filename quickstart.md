---
description: "Connect Atlas to Polaris, watch Polaris investigate the alerts of your Atlas Detection Rules, and decide on your first verdict."
tags: [Polaris, Quickstart, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Quickstart

This quickstart connects Polaris to Atlas on the same Control Plane, brings in the alerts your Atlas Detection Rules raised, and follows one investigation from the alert to your decision. The steps for another SIEM differ only in the connector. Allow about fifteen minutes.

## Before you begin

- Licenses that include Polaris and Atlas, and Atlas Detection Rules that raise alerts.
- A Smart LLM pool assigned to Polaris. See [Choose the model and what Polaris may do](settings/configure-the-ai-provider.md).
- `polaris_connectors:manage`, `polaris_alerts:read`, `polaris_investigations:read` and `polaris_reviews:manage`, and the right to create API keys and secrets. See [Permissions](reference/permissions.md).

## 1. Create the API key

1. Create an API key with the **Polaris Atlas connector key** preset. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
2. Store the key as a secret, for example named polaris-atlas. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## 2. Connect Atlas

1. Choose **Connect** in the bar under the top bar, then **Marketplace**.
2. Select **PolarStrike Atlas**, then **Connect**.
3. Keep the **Name** and the **Base URL** that the sheet fills in, and choose your secret under **Credentials**.
4. Keep **Initial backfill** on **Last 24 hours** and **Allow private-network target** ticked.
5. Select **Connect**. The message **Connector saved** confirms it.

The full form is described in [Connect Atlas to Polaris](siem-connectors/connect-atlas.md#fill-in-the-connection).

## 3. Check that alerts arrive

1. On **SIEM Connectors**, select the connector, then **More actions**, **Test connection**. A message confirms that Atlas answered.
2. Select **More actions**, **Poll now**. A message says how many alerts came in.
3. Choose **Operations**, then **SIEM Alerts**. The Atlas alerts are listed with **Atlas** as their source.

## 4. Follow an investigation

1. Choose **Investigations**. Polaris opened an investigation for each alert, and put identical ones together; they move from **Queued** to **Running**, then to a verdict.
2. Open one and watch it work: the line at the top says what Polaris does now. Read the **Verdict** with its **Findings**, then select the number of a record to see the search behind it and how many events matched. See [Read an investigation](investigations/read-an-investigation.md).

## 5. Decide on the verdict

1. Choose **Review Queue**. Investigations whose verdict Polaris may not act on alone wait here.
2. Open one, read what it found, then select **Approve verdict**, or **Change verdict** if you disagree. See [Review a verdict](review-queue/review-a-verdict.md).

The verdict becomes final, the alert's status follows it, and Polaris writes the new status back to the Atlas alert.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that the address is private | **Allow private-network target** is not ticked. | Tick it and select **Connect** again. |
| **Connection failed** after **Test connection** | The key is missing the preset's permissions, or the address cannot be reached. | Check the key and the **Base URL**. |
| No alert arrives | Atlas has raised no alert in the backfill window. | Check that your Detection Rules raise alerts in Atlas, or choose a longer **Initial backfill**. |
| Investigations stay **Queued** | The model does not answer, or nothing runs investigations. | Open **Queue** on **Investigations** and read why. Check the model in [Settings](settings/configure-the-ai-provider.md#check-the-model), and the [Investigation Fabric](investigation-fabric/README.md). |

## Next steps

- [Review a verdict](review-queue/review-a-verdict.md)
- [Add a source of intelligence](threat-intel/add-a-source.md)
- [Triage an alert](siem-alerts/triage-an-alert.md)
- [Set what Polaris decides on its own](settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own)
