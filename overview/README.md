---
description: "Read the Polaris Overview: alert intake, investigation pipeline, operating outcomes, verdict mix, detection tuning and the weekly digest."
tags: [Polaris, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Overview

The Overview shows the state of the AI SOC at a glance: live queue depth, where investigations are in the pipeline, the verdict mix, connector health, and which Detection Rules produce the most noise. Open it at the start of a shift and when you tune detections.

In the Polaris navigation, select **Operations** > **Overview** (`/console/polaris`).

<figure><picture><source srcset="../.gitbook/assets/polaris-overview-page-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-overview-page.png" alt="Polaris Overview with open alert intake, active investigations, awaiting review and connector coverage, followed by operating outcomes and the verdict composition"></picture><figcaption><p>The Overview with alerts arriving from the Atlas connector.</p></figcaption></figure>

## What the view shows

| Section | Content |
| --- | --- |
| Headline tiles | **Open alert intake**, **Active investigations**, **Awaiting review** (human decision queue), **Connector coverage** |
| **Operating outcomes** | **Mean time to conclude (7d)**, **Escalated (7d)**, **Autonomous close rate (30d)**, **Review agreement (30d)**, **Analyst time reclaimed (30d)**, **Investigation coverage (30d)** |
| **Alerts and investigation outcomes per day (count)** | Daily alert inflow and outcomes over the last 14 UTC days |
| **Workload lifecycle** | Alerts by status (**New**, **Triaging**, **Investigated**, **Escalated**, **Closed**, **Suppressed**) and investigations by state (**Queued**, **Running**, **In review**, **Concluded**, **Failed**) |
| **Verdict composition** | **True positive**, **False positive**, **Benign true positive**, **Inconclusive** across concluded investigations |
| **Detection tuning** | Noisy rules ranked by alert volume, disposition quality and analyst feedback over 30 days: **Rule**, **Alerts (30d)**, **FP / TP**, **Feedback**, **Disposition** |
| **Weekly operating digest** | A seven-day summary with **Copy as markdown** |

## States and badges

| Message | Meaning |
| --- | --- |
| **Establish the alert pipeline** | No SIEM source is connected. Polaris begins measuring after a connector exists. |
| **No connector configured** | **Connector coverage** has nothing to measure. |
| **No degraded connectors** | Every connector polls successfully. |
| **No verdicts yet** | No investigation has concluded. |
| **Weekly digest unavailable** | The weekly query failed; the live overview stays available while it retries. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the Overview | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Tasks

- [Triage an alert](../siem-alerts/triage-an-alert.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Connect Atlas to Polaris](../siem-connectors/connect-atlas.md)

## Related

- [SIEM Alerts](../siem-alerts/README.md)
- [Investigations](../investigations/README.md)
- [Settings](../settings/README.md)
