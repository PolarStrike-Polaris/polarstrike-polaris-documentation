---
description: "Check the license, the alert source, the model pool, where investigations run and the permissions Polaris needs before your first investigation."
tags: [Polaris, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Before you begin

Polaris runs on the PolarStrike platform. Check each item below before you follow the [Quickstart](quickstart.md).

## A license that includes Polaris

Your platform license must include Polaris. Without it, the Polaris pages are not available. See [Import a license](/docs/platform/administration/import-a-license.md).

## An alert source

Polaris investigates the alerts it brings in from a SIEM. Set up at least one connector:

| Source | Read |
| --- | --- |
| PolarStrike Atlas | [Connect Atlas to Polaris](siem-connectors/connect-atlas.md) |
| Splunk Enterprise Security, Elastic Security, IBM QRadar, Microsoft Sentinel, Google Chronicle or Sumo Logic Cloud SIEM | [Connect an external SIEM](siem-connectors/connect-a-siem.md) |
| Any source with an HTTP and JSON alert API | [Build a custom connector](marketplace/build-a-custom-connector.md) |

Connector credentials live in the secret store: Polaris keeps only a reference to them. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## A model

Polaris investigates with a model from a Smart LLM pool assigned to it. Without a model that answers, investigations still gather what they can, but each one waits for a person with **No AI verdict**. See [Choose the model Polaris uses](settings/configure-the-ai-provider.md) and [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).

## Somewhere to run investigations

By default the Control Plane runs investigations itself. To run them next to a local model instead, enroll Nodes with the executor role. See [Investigation Fabric](investigation-fabric/README.md).

## Permissions

| Permission | Lets you |
| --- | --- |
| `polaris_alerts:read` | See the Overview, alerts, entities, threat intelligence, ATT&CK coverage and settings. |
| `polaris_alerts:manage` | Close, suppress and reopen alerts. |
| `polaris_investigations:read` | See investigations and confirmed indicators, ask Polaris, export reports. |
| `polaris_investigations:manage` | Start and rerun investigations, give feedback, record environment facts. |
| `polaris_reviews:manage` | Work the Review Queue. |
| `polaris_connectors:read` | See connectors and the Marketplace. |
| `polaris_connectors:manage` | Set up connectors, manage threat indicators, change the settings and where investigations run. |

The built-in roles that hold each one are listed in [Permissions](reference/permissions.md).

## Other products

- **Atlas** brings its Detection Rule alerts in through the Atlas connector, and its Telemetry is what investigations search for evidence. See [Working with other products](working-with-other-products.md).
- **Forecast** can manage the threat indicators investigations check. See [Threat Intel](threat-intel/README.md).

## Next steps

- [Quickstart](quickstart.md)
- [Permissions](reference/permissions.md)
- [SIEM Connectors](siem-connectors/README.md)
