---
description: "How Polaris works with Atlas and Forecast: Atlas alerts into Polaris investigations, StrikeQL evidence over Atlas Telemetry, Forecast-managed threat intel, and executor Nodes on the composed Node."
tags: [Polaris, Atlas, Forecast, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Working with other products

Polaris shares the platform with Atlas and Forecast. Four features cross product boundaries: the Atlas SIEM connector, StrikeQL evidence searches over Atlas Telemetry, threat intel managed by Forecast, and the composed Node that runs the Polaris `executor` role next to other products' roles.

<figure><picture><source srcset=".gitbook/assets/polaris-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/polaris-cross-product.svg" alt="Atlas alerts flow into Polaris through the atlas connector and triage status flows back; investigation steps run StrikeQL over Atlas Telemetry and open results in Discover; Forecast manages the threat indicators Polaris investigations check."></picture><figcaption><p>Cross-product flows of Polaris.</p></figcaption></figure>

## Atlas alerts into Polaris investigations

**What flows**: the alerts that Atlas Detection Rules raise flow into Polaris SIEM Alerts; Polaris opens one investigation per alert; the triage status flows back to the Atlas alert (`open`, `acknowledged` or `closed`).

**Where it appears**: **Connect** > **SIEM Connectors** (connector kind `atlas`, display name **PolarStrike Atlas**); **Operations** > **SIEM Alerts** with the Atlas rule name, for example **Brute force against a single account**; the Atlas alert's status in Atlas.

**What it needs**: Polaris and Atlas licenses; an API key with the **Polaris Atlas connector** preset (`internal:alerts:read`, `internal:alerts:write`) stored as a secret; `polaris_connectors:manage`.

**Steps**: follow [Connect Atlas to Polaris](siem-connectors/connect-atlas.md).

## StrikeQL evidence over Atlas Telemetry

**What flows**: during the AI reasoning loop the `siem_query` tool runs StrikeQL against Atlas Telemetry (target connector `atlas`) to corroborate the alert. Polaris ships a knowledge base `siem-query-languages` with the StrikeQL, SPL and Lucene references the model consults. The step records the executed query and its match count.

**Where it appears**: the investigation's **Reasoning timeline**, with **Open result in Discover** (opens `/console/atlas/discover` with the query).

**What it needs**: Atlas with an Indexer holding the Telemetry; `discover:read` to open the link. Without a Telemetry backend the step reports that the search is unavailable and the model concludes from the other evidence.

See [Read an investigation](investigations/read-an-investigation.md) and [StrikeQL](/docs/strikeql).

## Threat intel managed by Forecast

**What flows**: investigations check every observable against the shared threat indicator store before the model runs; a published indicator match moves the investigation up the queue. In Forecast mode, Forecast feeds, scores and decays that store, and Polaris reads it.

**Where it appears**: **Operations** > **Threat Intel** shows **Managed by Forecast** and **Open Forecast**; **Operations** > **Indicators** links **Open Forecast sources**; **Settings** > **Threat intelligence** > **Mode**.

**What it needs**: a Forecast license with a registered intel provider. With **Mode** on **Auto (Forecast when present, local otherwise)**, Polaris uses Forecast automatically when it is present. In Forecast mode, Polaris refuses local writes with `INTEL_MANAGED_BY_FORECAST`.

**Steps**:

1. Select **Settings** > **Settings**, open **Threat intelligence** and choose **Forecast-managed (feeds, scoring, decay)** or keep **Auto**.
2. Select **Save changes**.
3. Manage indicators and sources in Forecast, see [Forecast](/docs/forecast).

## Executor Nodes on the composed Node

**What flows**: the composed `polarstrike-node` binary carries the role runtimes of Atlas, Breaker, Keystone, Frontier and Polaris. A Node runs the roles its Node Policy assigns, so the Polaris `executor` role can run on the same host as, for example, the Atlas `collector`.

**Where it appears**: **Infrastructure** > **Investigation Fabric** and the **Polaris** tab of the Node Policy.

**What it needs**: `nodes:manage` and a license for each product whose role the Node runs.

**Steps**: follow [Run investigations on executor Nodes](investigation-fabric/run-on-executor-nodes.md).

## Related

- [SIEM Connectors](siem-connectors/README.md)
- [Threat Intel](threat-intel/README.md)
- [Atlas documentation](/docs/atlas)
- [Forecast documentation](/docs/forecast)
