---
description: "Learn what Polaris does with SIEM alerts, how the Console is organized, and where to start your first AI investigation."
tags: [Polaris, AI SOC]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Polaris overview

Polaris is the AI SOC of PolarStrike. It pulls alerts from your SIEM through SIEM connectors, opens one investigation per alert, gathers evidence with read-only tools, and concludes with a verdict, a confidence and recommended actions. SOC analysts use Polaris to work the alert queue, to approve or correct each AI conclusion in the Review Queue, and to see confirmed indicators, entities and ATT&CK coverage across the connected environment.

## Start here

1. [Before you begin](before-you-begin.md): the license, permissions, model pool and connectors Polaris needs.
2. [Quickstart](quickstart.md): connect Atlas, let Polaris investigate its alerts, and review a verdict.
3. [Investigations](investigations/README.md): how an investigation works, stage by stage.
4. [Review Queue](review-queue/README.md): the human decision on each AI conclusion.
5. [SIEM Connectors](siem-connectors/README.md): the alert sources Polaris reads and writes back to.

## Prerequisites

| You need | Documented in |
| --- | --- |
| A license that includes Polaris (product key `polaris`) | [Licensing](/docs/platform) |
| At least one SIEM connector, for example to Atlas | [Connect Atlas to Polaris](siem-connectors/connect-atlas.md) |
| An OpenAI-compatible model endpoint or a Smart LLM pool | [Choose the model Polaris uses](settings/configure-the-ai-provider.md) |
| Polaris permissions such as `polaris_alerts:read` | [Permissions](reference/permissions.md) |
| Optional: Nodes with the `executor` role | [Investigation Fabric](investigation-fabric/README.md) |

## How Polaris works

<figure><picture><source srcset=".gitbook/assets/polaris-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/polaris-overview.svg" alt="SIEM sources feed SIEM connectors, which write alerts into SIEM Alerts. Each alert opens an investigation that uses evidence tools and threat intel and concludes with a verdict; low-confidence conclusions go to the Review Queue."></picture><figcaption><p>From SIEM alert to reviewed verdict.</p></figcaption></figure>

1. A SIEM connector polls its source, by default every 60 seconds, and stores new alerts as SIEM Alerts with a severity normalized to 0 to 100.
2. Triage opens one investigation per alert. An alert whose observable matches a published threat indicator moves up the queue.
3. The investigation correlates related alerts, enriches entities, and runs the AI reasoning loop. The model may only request read-only evidence tools, such as `siem_query` (StrikeQL over Atlas Telemetry), `entity_risk`, `threat_intel_lookup`, `rule_history` and `knowledge_search`.
4. The verdict is `true_positive`, `false_positive`, `benign_true_positive` or `inconclusive`. Disposition escalates confident true positives, can auto-close confident benign verdicts when you allow it, and sends the rest to the Review Queue.
5. Triage status is written back to the source SIEM.

## How the Console is organized

| Navigation group | View | Use it to |
| --- | --- | --- |
| Operations | [Overview](overview/README.md) | Read queue depth, pipeline state, verdict mix and connector health. |
| Operations | [SIEM Alerts](siem-alerts/README.md) | Triage alerts and open investigations. |
| Operations | [Investigations](investigations/README.md) | Read evidence, reasoning and verdicts. |
| Operations | [Review Queue](review-queue/README.md) | Approve, override or send back AI conclusions. |
| Operations | [Indicators](indicators/README.md) | See observables confirmed malicious by investigations. |
| Operations | [Entities](entities/README.md) | Pivot on users, hosts, IPs, hashes, URLs and processes. |
| Operations | [Threat Intel](threat-intel/README.md) | Manage or read the indicators investigations check. |
| Operations | [ATT&CK Coverage](attack-coverage/README.md) | See technique-level alert activity. |
| Connect | [SIEM Connectors](siem-connectors/README.md) | Configure, test and poll alert sources. |
| Connect | [Marketplace](marketplace/README.md) | Choose a connector kind or build a custom one. |
| Infrastructure | [Investigation Fabric](investigation-fabric/README.md) | Decide where investigations run. |
| Settings | [Settings](settings/README.md) | Choose the model, set the disposition, intel mode and retention. |

## Related

- [Quickstart](quickstart.md)
- [Working with other products](working-with-other-products.md)
- [Investigation and alert states](reference/states.md)
- [Error codes](reference/error-codes.md)
