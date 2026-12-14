---
description: "Connect Splunk, Elastic Security, QRadar, Sentinel, Chronicle, Sumo Logic or any HTTP and JSON alert API to Polaris, with the credential kept in the secret store."
tags: [Polaris, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Connect an external SIEM

Polaris brings in alerts from the SIEM you already run. You choose the SIEM in the Marketplace, store its credential in the secret store, and give Polaris the SIEM's address. From then on Polaris fetches new alerts on a schedule and, for SIEMs that allow it, writes your decisions back.

1. **Store the key.** The SIEM's credential goes into the secret store, never into the connector itself.
2. **Connect.** Open the SIEM in the Marketplace and fill in its address and the stored credential.
3. **Test.** **Test connection** checks that the SIEM answers and accepts the credential.
4. **Poll.** **Poll now** brings in the first alerts; after that, Polaris polls on the connector's interval.

## Before you begin

- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).
- A credential for the SIEM's API with the right to read alerts, and to update them for a two-way SIEM. See the table below.
- The SIEM's API address, reachable from the Control Plane.
- To store the credential first, the platform's secret permissions. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## Choose your SIEM

| SIEM in the Marketplace | Credential to store | Decisions go back |
| --- | --- | --- |
| **Splunk Enterprise Security** | A Splunk token. | Yes |
| **Elastic Security** | An Elastic API key. | Yes |
| **IBM QRadar** | A QRadar authorized service token. | Yes |
| **Microsoft Sentinel** | An access token for the Azure management API. | No |
| **Google Chronicle** | An access token for Google Security Operations. | No |
| **Sumo Logic Cloud SIEM** | A Sumo Logic access ID and access key, stored as a username and password pair. | No |
| **Generic HTTP / JSON SIEM** | A token for your source's API. | No |

**Google Chronicle**, **Sumo Logic Cloud SIEM** and **Generic HTTP / JSON SIEM** are starting points: check that their fields fit your source. To change a template's fields, build a custom connector with the same short name; it replaces the template in your tenant. See [Build a custom connector](../marketplace/build-a-custom-connector.md).

## Open the connector

Choose **Connect** in the bar under the top bar, then **Marketplace**, and select your SIEM.

<figure><picture><source srcset="../.gitbook/assets/polaris-catalog-elastic-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-catalog-elastic.webp" alt="The Elastic Security page of the Marketplace with Connect, its source, its alert sync and what the connector does"></picture><figcaption><p>A SIEM connector in the Marketplace</p></figcaption></figure>

1. **Built-in template** under **Source** says the connector is a template that ships with Polaris. Other connectors read **Native connector**, when the connector ships with Polaris and runs its own code, or **Custom connector**, when it was built in your tenant.
2. **2-way** under **Alert sync** says Polaris writes decisions back. **Read only** means it only fetches alerts.
3. **What this connector does** sums up what it fetches and sends back.
4. **Connect** opens the connect sheet.

## Fill in the connection

<figure><picture><source srcset="../.gitbook/assets/polaris-connect-siem-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connect-siem.webp" alt="The Connect Elastic Security sheet with the name, the base URL, the credential, the poll interval, the initial backfill, the private network and certificate options and the Connect button"></picture><figcaption><p>Connect a SIEM</p></figcaption></figure>

1. **Name** is how the connector appears in Polaris, for example Elastic production.
2. **Base URL** is the address of the SIEM's API, starting with https, for example https://siem.example.com:8089.
3. **Credentials**: choose the secret that holds the credential, or **Create new secret** to store it now. Only a stored secret is accepted: a credential pasted as text is refused.
4. **Poll interval (seconds)** is how often Polaris asks for new alerts, 15 seconds or more.
5. **Initial backfill** is how far back the first poll fetches existing alerts: choose from **Last hour** to **Last 30 days**, **Custom duration** or **All history**. Each poll fetches up to 200 alerts, so a long backfill arrives over several polls.
6. **Allow private-network target** lets Polaris call a SIEM on a private or local address. It is refused otherwise. Tick it only for a SIEM on your own network that you trust.
7. **Skip TLS certificate verification (self-signed SIEM)** accepts any certificate from the SIEM, including one an attacker presents. Use it only for a lab SIEM; in production, make the SIEM's certificate trusted instead.
8. **Connect** saves the connector. The message **Connector saved** confirms it and **SIEM Connectors** opens.

Then select the connector and use **More actions**, **Test connection** to check the credential, and **Poll now** to fetch the first alerts. See [SIEM Connectors](README.md#test-poll-pause-or-delete-a-connector).

## What Polaris takes from each alert

Each connector maps fields of the SIEM's alert to the alert in Polaris: the title, the rule name, the description, the severity on a scale of 0 to 100, the ATT&CK techniques, and the users, hosts and addresses involved. What a SIEM does not send stays empty in Polaris. For example, the **Elastic Security** connector takes the host name, the user name and the source and destination IP addresses, so its alerts fill [Entities](../entities/README.md). An address is taken only when it is one: a **QRadar** offense indexed on a user name names no address.

What each SIEM says about the match shows on the alert under **What matched**. See [What matched for other SIEMs](../siem-alerts/triage-an-alert.md#what-matched-for-other-siems).

To change what a connector takes, build a custom connector from it. See [Build a custom connector](../marketplace/build-a-custom-connector.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Connect a SIEM | `polaris_connectors:manage` |
| Store the credential in the secret store | The platform's secret permissions. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Connect** cannot be selected and asks for a field | **Name**, **Base URL** or **Credentials** is empty or not valid. | Fill in the field the message names. |
| A message that the address is private | The SIEM has a private or local address and **Allow private-network target** is not ticked. | Tick it if you trust the SIEM. |
| A message that the address must start with http or https | **Base URL** has another scheme. | Correct the address. |
| A message that the credential must be a stored secret | **Credentials** holds text instead of a secret. | Store the credential in the secret store and choose it. |
| **Connection failed** after **Test connection** | The SIEM refused the credential, or cannot be reached from the Control Plane. | Check the credential's rights, the address and the certificate, then test again. |
| Alerts arrive without a rule, users or hosts | The SIEM does not send those fields, or the connector does not map them. | Build a custom connector that maps them. |

## Next steps

- [SIEM Connectors](README.md)
- [Marketplace](../marketplace/README.md)
- [Triage an alert](../siem-alerts/triage-an-alert.md)
