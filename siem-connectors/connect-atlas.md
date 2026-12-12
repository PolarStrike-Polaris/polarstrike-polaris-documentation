---
description: "Connect PolarStrike Atlas to Polaris with a scoped API key, so the alerts of Atlas Detection Rules become Polaris investigations and your decisions go back to Atlas."
tags: [Polaris, SIEM Connectors, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Connect Atlas to Polaris

The Atlas connector brings the alerts of your Atlas Detection Rules into Polaris, and sends your decisions back to each Atlas alert. Polaris reaches Atlas the way it reaches any SIEM: over the Control Plane's address, with an API key that may only read alerts and change their status.

## Before you begin

- Licenses that include Polaris and Atlas.
- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).
- The right to create API keys and secrets. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
- Atlas Detection Rules that raise alerts. See the [Atlas documentation](/docs/atlas/README.md).

## Create the API key

1. Create an API key and, under **Permissions**, choose the **Polaris Atlas connector key** preset. It allows reading Atlas alerts and changing their status, nothing else. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
2. Store the key as a secret, for example named polaris-atlas. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md). You can also create the secret later, from the **Credentials** box of the connect sheet.

{% hint style="warning" %}
The key can read every Atlas alert of the tenant and change its status. Keep it only in the secret store, and delete it when you delete the connector.
{% endhint %}

## Open the Atlas connector

Choose **Connect** in the bar under the top bar, then **Marketplace**, and select **PolarStrike Atlas**.

<figure><picture><source srcset="../.gitbook/assets/polaris-catalog-atlas-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-catalog-atlas.webp" alt="The PolarStrike Atlas page of the Marketplace with Connect, its source and alert sync, and what the connector does"></picture><figcaption><p>The Atlas connector in the Marketplace</p></figcaption></figure>

1. **Native connector** under **Source** says the connector ships with Polaris and runs its own code.
2. **2-way** under **Alert sync** says Polaris fetches the alerts and writes your decisions back.
3. **What this connector does** sums up what it fetches and sends back.
4. **Connect** opens the connect sheet.

## Fill in the connection

<figure><picture><source srcset="../.gitbook/assets/polaris-connect-atlas-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connect-atlas.webp" alt="The Connect PolarStrike Atlas sheet with the name, the Control Plane address, the credential, the poll interval, the initial backfill and the private network option"></picture><figcaption><p>Connect PolarStrike Atlas</p></figcaption></figure>

1. **Name** is how the connector appears in Polaris. Keep **PolarStrike Atlas** or write your own, for example Atlas detections.
2. **Base URL** is filled with the Control Plane's address. Change it only if Polaris must reach the Control Plane at another address.
3. **Credentials**: choose the secret that holds the API key, or **Create new secret** to store it now. Only a stored secret is accepted; Polaris never keeps the key itself in the connector.
4. **Poll interval (seconds)** is how often Polaris asks for new alerts, 15 seconds or more. The default is 60.
5. **Initial backfill** is how far back the first poll fetches existing alerts. Choose **Last hour**, **Last 24 hours**, **Last 7 days**, **Last 30 days**, **Custom duration** or **All history**. Later polls continue where the last one stopped.
6. **Allow private-network target** is ticked for Atlas, because the Control Plane usually has a private or local address. Leave it ticked.
7. **Connect** saves the connector. The message **Connector saved** confirms it and **SIEM Connectors** opens.

Tick **Skip TLS certificate verification (self-signed SIEM)** only if the Control Plane's certificate is self-signed and not trusted, for example in a lab.

## Check that alerts arrive

1. On **SIEM Connectors**, select the connector, then **More actions**, **Test connection**. A message confirms that Atlas answered.
2. Select **More actions**, **Poll now**, or wait for the first poll.
3. Open **SIEM Alerts**. The Atlas alerts are listed with **Atlas** as their source, and each one gets an investigation.

**Poll history** on the connector shows each poll with the number of new alerts. See [SIEM Connectors](README.md#open-a-connector).

## What goes back to Atlas

When an alert changes in Polaris, Polaris sets the status of the Atlas alert:

| Polaris alert status | Atlas alert status |
| --- | --- |
| **New** | **Open** |
| **Triaging** or **Escalated** | **Acknowledged** |
| **Closed** or **Suppressed** | **Closed** |

The alert's **Write-back** figure in Polaris says whether Atlas took the change. See [Triage an alert](../siem-alerts/triage-an-alert.md), and [Alerts](/docs/atlas/security/alerts.md) in the Atlas documentation.

{% hint style="info" %}
Polaris reads the users, hosts, addresses and files of an Atlas alert from its evidence: the group, the entity or the row the Detection Rule fired on. A rule that only counts events, without a group, names none, so its alerts add nothing to [Entities](../entities/README.md). The **Rule** column reads **Not reported** for Atlas alerts, whose titles already start with the name of the rule.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| Connect Atlas | `polaris_connectors:manage` |
| Create the API key and the secret | The platform's API key and secret permissions. See [Create an API key](/docs/platform/identity/create-an-api-key.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Connect** cannot be selected and asks for a field | **Name**, **Base URL** or **Credentials** is empty or not valid. | Fill in the field the message names. |
| A message that the address is private | **Allow private-network target** is not ticked and the Control Plane has a private address. | Tick **Allow private-network target**. |
| **Connection failed** after **Test connection** | The key is missing the preset's permissions, it was deleted, or the address cannot be reached from the Control Plane. | Check the key's permissions and the **Base URL**, then test again. |
| **Poll failed** | Atlas answered the poll with an error. | Read the error in **Poll history**. |

## Next steps

- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [Working with other products](../working-with-other-products.md)
