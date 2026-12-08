---
description: "Entities lists the users, hosts, addresses, files and processes your alerts name, and each entity page shows its risk, its alerts and what appears with it."
tags: [Polaris, Entities]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Entities

An entity is something an alert names: a user, a host, an IP address, a file hash, a web address or a process. **Entities** shows how often each one appears in your alerts, and each entity's page shows its risk, every alert that names it and the other entities it appears with. Use it to go from one alert to everything around it.

To open it, choose **Operations** in the bar under the top bar, then **Entities**. Every entity named on an alert, an investigation or an indicator links to the same entity page.

| You want to | Read |
| --- | --- |
| Find a user, host or address | [Find an entity](#find-an-entity) |
| See how risky an entity is and which alerts name it | [Read an entity's page](#read-an-entitys-page) |
| See what appears together with an entity | [See related entities](#see-related-entities) |
| Know where entities come from | [Where entities come from](#where-entities-come-from) |

## Find an entity

<figure><picture><source srcset="../.gitbook/assets/polaris-entities-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entities.webp" alt="The Entities page with the search box, the Kind, Max severity, Open alerts and Last seen filters and the hosts, users, addresses and files named by alerts"></picture><figcaption><p>Entities</p></figcaption></figure>

1. **Search value or kind** searches every alert, not only the rows on screen. Type part of a value, such as a host name, or a whole kind, such as host or user.
2. **Kind** keeps **Users**, **Hosts**, **IPs**, **Hashes**, **URLs** or **Processes**.
3. **Max severity** keeps entities by the highest severity of their alerts: **High (70+)**, **Medium** or **Low (<40)**.
4. **Open alerts** keeps the entities that have open alerts, or those that have none.
5. **Last seen** keeps the entities whose latest alert arrived during the period you choose.
6. **fin-ws-114**, like every value in the list, opens the entity's page.

The table lists up to 200 entities, those named by the most alerts first. **Open now** counts the alerts that are still **New** or **Triaging**.

## Read an entity's page

<figure><picture><source srcset="../.gitbook/assets/polaris-entity-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entity-page.webp" alt="The page of the host fin-ws-114 with its risk, its alert counts and the alerts that name it"></picture><figcaption><p>An entity</p></figcaption></figure>

1. **Critical Risk**, **Elevated Risk** or **Normal Risk**: the risk badge sums up the entity. See the table below.
2. **Open now** counts its alerts that are still **New** or **Triaging**. **Alerts** and **Max severity** beside it cover all its alerts.
3. **Confirmed true positives** counts its alerts whose investigation ended **True positive**.
4. **Every alert that names it** is listed under **Alerts**, up to the latest 100, with the source, severity, status and rule.
5. **LSASS memory access**, like every alert title, opens the alert. See [Triage an alert](../siem-alerts/triage-an-alert.md).

| Badge | When |
| --- | --- |
| **Critical Risk** | At least one alert naming it was confirmed a true positive, or it has an open alert and one of its alerts reached a severity of 80 or more. |
| **Elevated Risk** | It has an open alert, or one of its alerts reached a severity of 50 or more. |
| **Normal Risk** | Neither: its alerts are closed and none was severe. |

**First seen** and **Last seen** under the name are the dates of its first and latest alert.

## See related entities

<figure><picture><source srcset="../.gitbook/assets/polaris-entity-related-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entity-related.webp" alt="The Related entities section of a host page, listing the user, addresses and process that appear in the same alerts"></picture><figcaption><p>Related entities</p></figcaption></figure>

1. **What appears in the same alerts as fin-ws-114** is what **Related entities** lists: for example the user signed in on a host, or the address a host talked to.
2. **Overlapping alerts** counts the alerts they share. The list opens with the largest overlap first.
3. **The overlap (sample)** names some of the shared alerts. Select one to open it, or select a related entity to open its own page.

## Where entities come from

Polaris takes entities from the alerts its connectors bring in. Each connector maps fields of the SIEM alert to entities: for example, the Elastic Security connector takes the host name, the user name and the source and destination IP addresses. An alert whose connector maps no entity fields adds nothing here. See [SIEM Connectors](../siem-connectors/README.md).

## Who can do what

| Action | Permission |
| --- | --- |
| See entities and entity pages | `polaris_alerts:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No entities yet** | No alert names an entity. Some connectors, such as the Atlas connector, bring in alerts without entities. | Connect a SIEM whose connector maps entities, or check the connector's field mapping. See [Build a custom connector](../marketplace/build-a-custom-connector.md). |
| **No entity matches** | Nothing in the alerts matches what you typed. | Select **Clear search**, or type a shorter part of the value. |
| **No entity selected** | The page was opened without an entity. | Open the entity from an alert, an investigation or **Entities**. |
| **No co-occurring entities** | No other entity appears in this entity's alerts. | Nothing to do. |

## Next steps

- [Indicators](../indicators/README.md)
- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [Read an investigation](../investigations/read-an-investigation.md)
