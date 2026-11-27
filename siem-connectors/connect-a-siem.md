---
description: "Connect Splunk Enterprise Security, Elastic Security, IBM QRadar, Microsoft Sentinel, Google Chronicle or Sumo Logic Cloud SIEM to Polaris."
tags: [Polaris, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Connect an external SIEM

Polaris ships connectors for six external SIEMs. Each one pulls alerts over the SIEM's REST API and writes triage decisions back.

## Before you begin

- A license that includes Polaris: [Licensing](/docs/platform).
- `polaris_connectors:manage`: [Permissions](../reference/permissions.md).
- A token for the SIEM API, stored as a secret: [Secrets](/docs/platform).
- Network access from the Control Plane to the SIEM API: [Connector kinds](README.md).

## Prepare the credential

Create the token in the SIEM with read access to alerts and write access to their status, then store it as a secret. The credential on the connector is always a reference of the form `secret:<name>`.

{% tabs %}
{% tab title="Splunk" %}
Kind `splunk`. Use a Splunk token (Bearer). Polaris runs a blocking search export checkpointed on `_time`; the default search is `` search `notable` | fields * ``.
{% endtab %}
{% tab title="Elastic" %}
Kind `elastic`. Use an Elastic API key; Polaris sends `Authorization: ApiKey <key>`. Entities map from `host.name`, `user.name`, `source.ip` and `destination.ip`; severity from `kibana.alert.risk_score`.
{% endtab %}
{% tab title="QRadar" %}
Kind `qradar`. Use a QRadar authorized service token; Polaris sends it in the `SEC` header. Severity maps from `magnitude` (scaled by 10); the entity is `offense_source`.
{% endtab %}
{% tab title="Sentinel" %}
Kind `sentinel`. Use a Bearer token for the Azure management API. Polaris pulls Sentinel incidents.
{% endtab %}
{% tab title="Chronicle and Sumo Logic" %}
Kinds `chronicle` (Bearer OAuth token, regional base URL) and `sumologic` (basic authentication with access id and key). Both are starting templates: adjust the field map in the connector builder if your tenant differs.
{% endtab %}
{% endtabs %}

## Create the connector

1. In the Polaris navigation, select **Connect** > **Marketplace** and open the SIEM.
2. Read **What this connector does** (**Pulls alerts**, **Two-way sync**), then select **Connect**.
3. Enter **Name**, **Base URL**, **Credentials**, **Poll interval (seconds)** and **Initial backfill**.
4. Select **Connect**. The Console shows **Connector saved**.
5. Open the connector in **SIEM Connectors**, select **Test connection**, then **Poll now**.

{% hint style="success" %}
**Test connection** reports **Connection OK**, and **Poll history** records the first poll with its new alerts.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | 400 | **Credentials** is not a `secret:` reference. | Enter the secret reference. |
| `CONNECTOR_URL_SCHEME_INVALID` | 400 | The base URL is not `http` or `https`. | Correct the URL. |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | 400 | The SIEM is on a private address. | Turn on **Allow private-network target** for a trusted on-network SIEM. |
| **Connection failed** | n/a | The SIEM refused the token or is unreachable. | Check the token's permissions and the network path. |

## Next steps

- [Build a custom connector](../marketplace/build-a-custom-connector.md)
- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [SIEM Connectors](README.md)
