---
description: "What Polaris does with your SIEM alerts, how its pages are organized and where to start."
tags: [Polaris, AI SOC]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Polaris overview

Polaris is the AI SOC of PolarStrike. It brings in the alerts your SIEM raises, opens an investigation for each one, gathers evidence with read-only searches and reaches a verdict with a confidence and recommended actions. Analysts use it to work the alert queue, to approve or correct each conclusion, and to see which indicators, users, hosts and ATT&CK techniques the alerts point at.

1. **Alert arrives.** A SIEM connector asks the SIEM for new alerts every minute or on its own interval. Polaris rates every alert from 0 to 100, whatever scale the SIEM uses.
2. **Investigation opens.** Every new alert gets its own investigation. The most severe and oldest run first.
3. **Evidence and verdict.** The AI analyst may only read: it searches Telemetry, checks threat intelligence, the rule's history and your environment facts, and records every step. It ends with a verdict, a confidence and a severity.
4. **Decision.** A confident true positive is escalated to the SOC. A confident benign verdict can close itself when you allow it. Everything else waits for a person in the **Review Queue**.
5. **Back to the SIEM.** The alert's new status is written back to the SIEM, so both sides agree.

## Start here

| You want to | Read |
| --- | --- |
| Check what Polaris needs before the first investigation | [Before you begin](before-you-begin.md) |
| Connect Atlas and review your first verdict | [Quickstart](quickstart.md) |
| See the state of the AI SOC at a glance | [Overview](overview/README.md) |
| Find and triage an alert | [SIEM Alerts](siem-alerts/README.md) |
| Read what an investigation found | [Read an investigation](investigations/read-an-investigation.md) |
| Approve, override or send back a verdict | [Review an AI verdict](review-queue/review-a-verdict.md) |
| Connect a SIEM | [SIEM Connectors](siem-connectors/README.md) |
| Choose the model and what Polaris decides on its own | [Settings](settings/README.md) |

## How the pages are organized

The Polaris navigation has four groups. Choose the group name at the left of the bar under the top bar to switch between them.

| Group | Page | Use it to |
| --- | --- | --- |
| **Operations** | [Overview](overview/README.md) | See open alerts, investigations, the review backlog, verdicts and connector health. |
| **Operations** | [SIEM Alerts](siem-alerts/README.md) | Find alerts, start investigations, close, suppress or reopen alerts. |
| **Operations** | [Investigations](investigations/README.md) | Read evidence, reasoning and verdicts, ask questions and export reports. |
| **Operations** | [Review Queue](review-queue/README.md) | Decide on the conclusions that wait for a person. |
| **Operations** | [Indicators](indicators/README.md) | See the values that true-positive investigations confirmed as malicious. |
| **Operations** | [Entities](entities/README.md) | Follow a user, host, address, file or process across every alert. |
| **Operations** | [Threat Intel](threat-intel/README.md) | See or manage the indicators investigations check. |
| **Operations** | [ATT&CK Coverage](attack-coverage/README.md) | See which ATT&CK techniques the alerts map to. |
| **Connect** | [SIEM Connectors](siem-connectors/README.md) | Watch, test, poll, pause and edit connectors. |
| **Connect** | [Marketplace](marketplace/README.md) | Connect a SIEM or build a connector for any HTTP source. |
| **Infrastructure** | [Investigation Fabric](investigation-fabric/README.md) | See where investigations run: on the Control Plane, on executor Nodes or both. |
| **Settings** | [Settings](settings/README.md) | Choose the model, the thresholds, the threat intelligence source, retention and site context. |

## Next steps

- [Before you begin](before-you-begin.md)
- [Quickstart](quickstart.md)
- [Working with other products](working-with-other-products.md)
