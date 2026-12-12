---
description: "How Polaris works with Atlas and Forecast: Atlas alerts and cases become Polaris investigations, investigations search Atlas Telemetry and ask Forecast, approved actions start Atlas playbooks, and executor Nodes run beside other products' roles."
tags: [Polaris, Atlas, Forecast, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Working with other products

Polaris shares the platform with the other PolarStrike products. Alerts and cases of Atlas flow into Polaris, investigations search Atlas Telemetry and ask Forecast for evidence, an approved action can start an Atlas playbook, and an executor Node can run beside other products' roles on the same Node. Polaris also works without Atlas and Forecast, with another SIEM and your own sources of intelligence.

1. **Atlas alert.** An Atlas Detection Rule raises an alert in Atlas.
2. **Polaris pulls it.** The Atlas connector asks Atlas for new alerts on its poll interval.
3. **Investigates.** Polaris opens an investigation, which searches Atlas Telemetry for evidence and reaches a verdict.
4. **Status goes back.** When the alert changes in Polaris, Polaris sets the status of the Atlas alert to match.

| You want to | Read |
| --- | --- |
| Bring Atlas alerts into Polaris | [Atlas alerts become investigations](#atlas-alerts-become-investigations) |
| Know how investigations use Atlas Telemetry | [Investigations search Atlas Telemetry](#investigations-search-atlas-telemetry) |
| Have Polaris look into an Atlas case | [Atlas cases are handed to Polaris](#atlas-cases-are-handed-to-polaris) |
| Act on a verdict | [Approved actions start Atlas playbooks](#approved-actions-start-atlas-playbooks) |
| Know what Forecast adds | [Investigations ask Forecast](#investigations-ask-forecast) |
| Run investigations on a Node that does other work | [Executor Nodes beside other roles](#executor-nodes-beside-other-roles) |

## Atlas alerts become investigations

- **What crosses:** every alert an Atlas Detection Rule raises becomes a Polaris alert with an investigation. Polaris takes the users, hosts, addresses and files from the evidence of the detection. Your decision goes back to the Atlas alert as **Open**, **Acknowledged** or **Closed**.
- **Where you see it:** **SIEM Connectors** lists the **PolarStrike Atlas** connector; **SIEM Alerts** lists the alerts with **Atlas** as their source; in Atlas, each alert's status follows the Polaris decision.
- **What it needs:** Polaris and Atlas licenses, an API key with the **Polaris Atlas connector key** preset stored as a secret, and `polaris_connectors:manage`.
- **How:** [Connect Atlas to Polaris](siem-connectors/connect-atlas.md).

## Investigations search Atlas Telemetry

- **What crosses:** while it investigates, Polaris counts, compares and searches Atlas Telemetry with StrikeQL to confirm or rule out each explanation, asks what Atlas knows about a host and who owns it, and reads the Detection Rule behind the alert. It only reads.
- **Where you see it:** in the **Evidence** of the investigation, each search shows its query and how many events matched, with a link to see the events in Discover.
- **What it needs:** Atlas with an Indexer that holds the Telemetry, and `discover:read` to open the results. Without Telemetry, the search reports that it cannot run and Polaris judges from the rest of the evidence.
- **Read more:** [Read an investigation](investigations/read-an-investigation.md#open-a-record-of-evidence) and [StrikeQL](/docs/strikeql/README.md).

## Atlas cases are handed to Polaris

- **What crosses:** from an Atlas case, an analyst can hand the case over for an investigation. Polaris investigates the alerts and entities of the case together.
- **Where you see it:** the investigation is on **Investigations** like any other, and the Atlas case shows the hand-over.
- **What it needs:** both licenses. The person who hands the case over needs the permission Atlas asks for.

## Approved actions start Atlas playbooks

- **What crosses:** when a recommended action on an address, a domain or a file is approved, Atlas receives it as an event, and the playbooks that react to it start under their own rules and approvals.
- **Where you see it:** **Recommended actions** on the investigation, the request in **Approvals**, and the run of the playbook in Atlas.
- **What it needs:** `polaris_investigations:manage` to ask, and another person with `polaris_reviews:manage` to approve. See [Ask for a recommended action](investigations/read-an-investigation.md#ask-for-a-recommended-action).

## Investigations ask Forecast

- **What crosses:** Polaris compares every alert with the indicators of Forecast, with their scores and decay, finds the reports and actors behind a value, and may ask Forecast for an assessment. When a case ends as a true positive, Forecast records a sighting of the indicators it confirmed.
- **Where you see it:** **Intelligence** says that Forecast is part of the deployment, with **Open Forecast**; the **Evidence** of an investigation names Forecast as the source.
- **What it needs:** a Forecast license. There is nothing to connect.
- **How:** manage the indicators in Forecast. See the [Forecast documentation](/docs/forecast/README.md). The sources you add on [Intelligence](threat-intel/README.md) are used beside it.

## Executor Nodes beside other roles

- **What crosses:** one Node can run roles of several products. A Node Policy can give the executor role to a Node that also runs, for example, an Atlas collector.
- **Where you see it:** the **Investigation Fabric** and the **Polaris** tab of the Node Policy.
- **What it needs:** `nodes:manage`, and a license for each product whose role the Node runs.
- **How:** [Run investigations on executor Nodes](investigation-fabric/run-on-executor-nodes.md).

## Next steps

- [SIEM Connectors](siem-connectors/README.md)
- [Intelligence](threat-intel/README.md)
- [Atlas documentation](/docs/atlas/README.md)
