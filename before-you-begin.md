---
description: "Check the license, the alert source, the model pool, where investigations run and the permissions Polaris needs before your first investigation."
tags: [Polaris, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Before you begin

Polaris runs on the PolarStrike platform. Check each item below before you follow the [Quickstart](quickstart.md).

## A license that includes Polaris

Your platform license must include Polaris. Without it, the Polaris pages are not available. See [Import a license](/docs/platform/administration/import-a-license.md).

The license limits AI analyses per day. An investigation counts once, on the day Polaris first concludes it; running it again and a run that fails do not count. The built-in trial allows 15 a day. Investigations are never held back at the limit: a day over it counts toward **Read-only** instead. See [Licensing states](/docs/platform/concepts/licensing-states.md).

## An alert source

Polaris investigates the alerts it brings in from a SIEM. Set up at least one connector:

| Source | Read |
| --- | --- |
| PolarStrike Atlas | [Connect Atlas to Polaris](siem-connectors/connect-atlas.md) |
| Splunk Enterprise Security, Elastic Security, IBM QRadar, Microsoft Sentinel, Google Chronicle or Sumo Logic Cloud SIEM | [Connect an external SIEM](siem-connectors/connect-a-siem.md) |
| Any source with an HTTP and JSON alert API | [Build a custom connector](marketplace/build-a-custom-connector.md) |

Connector credentials live in the secret store: Polaris keeps only a reference to them. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## A model

Polaris investigates with a model from a Smart LLM pool assigned to it. A small local model and a large hosted one both work. Without a model that answers, investigations wait in the queue and go on when it does; after an hour they go to a person. See [Choose the model and what Polaris may do](settings/configure-the-ai-provider.md) and [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).

## Somewhere to run investigations

By default the Control Plane runs investigations itself. To run them next to a local model instead, enroll Nodes with the executor role. See [Investigation Fabric](investigation-fabric/README.md).

## Sources of intelligence

Investigations work with your own alerts and Telemetry alone. To let them look up who registered a domain, what others report about an address or whether a file is known malware, add the sources you want. Nothing outside is asked before you do. See [Add a source](threat-intel/add-a-source.md).

## Permissions

| Permission | Lets you |
| --- | --- |
| `polaris_alerts:read` | See the Overview, alerts, entities, threat intelligence, ATT&CK coverage and settings. |
| `polaris_alerts:manage` | Close, suppress and reopen alerts. |
| `polaris_investigations:read` | See investigations and confirmed indicators, ask Polaris, export reports. |
| `polaris_investigations:manage` | Start and rerun investigations, give feedback, record environment facts. |
| `polaris_reviews:manage` | Work the Review Queue. |
| `polaris_connectors:read` | See connectors and the Marketplace. |
| `polaris_connectors:manage` | Set up connectors, manage the sources of intelligence, change the settings and where investigations run. |

The built-in roles that hold each one are listed in [Permissions](reference/permissions.md).

## Other products

- **Atlas** brings its Detection Rule alerts in through the Atlas connector, and its Telemetry is what investigations search for evidence. See [Working with other products](working-with-other-products.md).
- **Forecast** gives investigations its indicators, reports and assessments as soon as it is part of the deployment. See [Intelligence](threat-intel/README.md).

## Next steps

- [Quickstart](quickstart.md)
- [Permissions](reference/permissions.md)
- [SIEM Connectors](siem-connectors/README.md)
