---
description: "How Polaris works with Atlas and Forecast: Atlas alerts become Polaris investigations, investigations search Atlas Telemetry, Forecast can manage threat indicators, and executor Nodes run beside other products' roles."
tags: [Polaris, Atlas, Forecast, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Working with other products

Polaris shares the platform with the other PolarStrike products. Four things cross product lines: Atlas alerts flow into Polaris, investigations search Atlas Telemetry for evidence, Forecast can manage the threat indicators investigations check, and an executor Node can run beside other products' roles on the same Node.

1. **Atlas alert.** An Atlas Detection Rule raises an alert in Atlas.
2. **Polaris pulls it.** The Atlas connector asks Atlas for new alerts on its poll interval.
3. **Investigates.** Polaris opens an investigation, which searches Atlas Telemetry for evidence and reaches a verdict.
4. **Status goes back.** When the alert changes in Polaris, Polaris sets the status of the Atlas alert to match.

| You want to | Read |
| --- | --- |
| Bring Atlas alerts into Polaris | [Atlas alerts become investigations](#atlas-alerts-become-investigations) |
| Know how investigations use Atlas Telemetry | [Investigations search Atlas Telemetry](#investigations-search-atlas-telemetry) |
| Let Forecast manage threat indicators | [Forecast manages threat indicators](#forecast-manages-threat-indicators) |
| Run investigations on a Node that does other work | [Executor Nodes beside other roles](#executor-nodes-beside-other-roles) |

## Atlas alerts become investigations

- **What crosses:** every alert an Atlas Detection Rule raises becomes a Polaris alert with its own investigation. Your decision goes back to the Atlas alert as **Open**, **Acknowledged** or **Closed**.
- **Where you see it:** **SIEM Connectors** lists the **PolarStrike Atlas** connector; **SIEM Alerts** lists the alerts with **Atlas** as their source; in Atlas, each alert's status follows the Polaris decision.
- **What it needs:** Polaris and Atlas licenses, an API key with the **Polaris Atlas connector key** preset stored as a secret, and `polaris_connectors:manage`.
- **How:** [Connect Atlas to Polaris](siem-connectors/connect-atlas.md).

## Investigations search Atlas Telemetry

- **What crosses:** while it investigates, the AI analyst searches Atlas Telemetry with StrikeQL to confirm or rule out the alert. It only reads.
- **Where you see it:** on the investigation's **Reasoning timeline**, each search shows its query and how many events matched, with **Open result in Discover** to see the events in Atlas.
- **What it needs:** Atlas with an Indexer that holds the Telemetry, and `discover:read` to open the results. Without Telemetry, the search reports that it cannot run and the analyst concludes from the rest of the evidence.
- **Read more:** [Read an investigation](investigations/read-an-investigation.md#follow-the-reasoning-timeline) and [StrikeQL](/docs/strikeql/README.md).

## Forecast manages threat indicators

- **What crosses:** investigations check every alert against the threat indicator store before the AI analyst starts. With Forecast in charge, Forecast feeds, scores and ages the indicators, and Polaris reads them.
- **Where you see it:** **Threat Intel** shows **Managed by Forecast** and **Open Forecast**; **Managed by** under **Threat intelligence** in Settings says which product is in charge.
- **What it needs:** a Forecast license. With **Managed by** on **Automatic: Forecast when it is there**, Polaris uses Forecast as soon as it is present.
- **How:** in [Settings](settings/README.md#choose-where-indicators-and-investigations-come-from), keep **Automatic** or choose **Forecast: feeds, scoring and decay**, then manage the indicators in Forecast. See the [Forecast documentation](/docs/forecast/README.md).

## Executor Nodes beside other roles

- **What crosses:** one Node can run roles of several products. A Node Policy can give the executor role to a Node that also runs, for example, an Atlas collector.
- **Where you see it:** the **Investigation Fabric** and the **Polaris** tab of the Node Policy.
- **What it needs:** `nodes:manage`, and a license for each product whose role the Node runs.
- **How:** [Run investigations on executor Nodes](investigation-fabric/run-on-executor-nodes.md).

## Next steps

- [SIEM Connectors](siem-connectors/README.md)
- [Threat Intel](threat-intel/README.md)
- [Atlas documentation](/docs/atlas/README.md)
