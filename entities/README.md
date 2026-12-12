---
description: "Entities lists the users, hosts, addresses, files and processes your alerts name, and each entity page shows its risk, its alerts and what appears with it."
tags: [Polaris, Entities]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Entities

An entity is something an alert names: a user, a host, an IP address, a file hash, a web address or a process. **Entities** shows how often each one appears in your alerts, and each entity's page shows its risk, every alert that names it and the other entities it appears with. Use it to go from one alert to everything around it.

To open it, choose **Operations** in the bar under the top bar, then **Entities**. Every entity named on an alert, an investigation or an indicator links to the same entity page.

| You want to | Read |
| --- | --- |
| Find a user, host or address | [Find an entity](#find-an-entity) |
| See how risky an entity is and which alerts name it | [Read an entity's page](#read-an-entitys-page) |
| See what appears together with an entity | [See related entities](#see-related-entities) |
| Have Polaris look into an entity | [Investigate an entity](#investigate-an-entity) |
| Know where entities come from | [Where entities come from](#where-entities-come-from) |

## Find an entity

<figure><picture><source srcset="../.gitbook/assets/polaris-entities-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entities.webp" alt="The Entities page with the search box, the Type, Highest severity, Open alerts and Last seen filters and the hosts, users, addresses and files named by alerts"></picture><figcaption><p>Entities</p></figcaption></figure>

1. **Search entities** searches every entity, not only the rows on screen. Type part of a value, such as a host name.
2. **Type** keeps users, hosts, IP addresses, domains, URLs, file hashes, files, processes, email addresses or sessions.
3. **Highest severity** keeps entities by the most severe of their alerts: **Critical**, **High**, **Medium** or **Low**.
4. **Open alerts** keeps the entities that have open alerts, or those that have none.
5. **Last seen** keeps the entities whose latest alert occurred during the period you choose.
6. **FIN-WS-042**, like every value in the list, opens the entity's page.

Every entity your alerts name is in the list, those named by the most alerts first. Select a column header to sort by it. **Open alerts** counts the alerts that are still **New** or **Triaging**.

## Read an entity's page

<figure><picture><source srcset="../.gitbook/assets/polaris-entity-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entity-page.webp" alt="The page of the host FIN-WS-042 with its risk, its alert counts and the alerts that name it"></picture><figcaption><p>An entity</p></figcaption></figure>

1. **Critical risk**, **Elevated risk** or **Normal risk**: the risk badge sums up the entity. See the table below.
2. **Open now** counts its alerts that are still **New** or **Triaging**. **Alerts** and **Highest severity** beside it cover all its alerts.
3. **Confirmed true positives** counts its alerts whose investigation ended **True positive**.
4. **Every alert that names it** is listed under **Alerts**, the latest first, with its severity, status and source. Search them, or keep some by severity or status.
5. **Encoded PowerShell started by Word on FIN-WS-042**, like every alert title, opens the alert. See [Triage an alert](../siem-alerts/triage-an-alert.md).

| Badge | When |
| --- | --- |
| **Critical risk** | At least one alert naming it was confirmed a true positive, or it has an open alert and one of its alerts reached a severity of 80 or more. |
| **Elevated risk** | It has an open alert, or one of its alerts reached a severity of 50 or more. |
| **Normal risk** | Neither: its alerts are closed and none was severe. |

**First seen** and **Last seen** under the name are the dates of its first and latest alert.

## See related entities

<figure><picture><source srcset="../.gitbook/assets/polaris-entity-related-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-entity-related.webp" alt="The Related entities section of a host page, listing the user, addresses and process that appear in the same alerts"></picture><figcaption><p>Related entities</p></figcaption></figure>

1. **What appears in the same alerts as FIN-WS-042** is what **Related entities** lists: for example the user signed in on a host, or the address a host talked to.
2. **Alerts with both** counts the alerts they share. The largest overlap comes first. **Search related entities** finds one among them.
3. **Some of them** names the latest of the shared alerts. Select one to open it, or select a related entity to open its own page.

## Investigate an entity

On an entity's page, select **Investigate** to have Polaris look into it: what it did, what is unusual about it and what connects it to other activity. The sheet opens with the entity filled in. Add a question if you want to know something in particular, choose how far back to look and select **Start**. See [Start an investigation](../investigations/start-an-investigation.md).

## Where entities come from

Polaris takes entities from the alerts its connectors bring in. Each connector maps fields of the SIEM alert to entities: for example, the Elastic Security connector takes the host name, the user name and the source and destination IP addresses. For an Atlas alert, Polaris reads them from the evidence of the detection: the group, the entity or the row it fired on. An alert whose connector maps no entity fields adds nothing here. See [SIEM Connectors](../siem-connectors/README.md).

## Who can do what

| Action | Permission |
| --- | --- |
| See entities and entity pages | `polaris_alerts:read` |
| Investigate an entity | `polaris_investigations:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No entities yet** | No alert names an entity. An Atlas Detection Rule that only counts events, without a group, raises alerts that name none. | Connect a SIEM whose connector maps entities, or check the connector's field mapping. See [Build a custom connector](../marketplace/build-a-custom-connector.md). |
| **No entity matches** | Nothing in the alerts matches what you typed. | Type a shorter part of the value, or clear the filters. |
| **No entity selected** | The page was opened without an entity. | Open the entity from an alert, an investigation or **Entities**. |
| **No related entities** | No other entity appears in this entity's alerts. | Nothing to do. |

## Next steps

- [Indicators](../indicators/README.md)
- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [Read an investigation](../investigations/read-an-investigation.md)
