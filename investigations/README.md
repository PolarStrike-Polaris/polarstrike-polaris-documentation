---
description: "Understand how a Polaris investigation works: its stages, evidence tools, states, verdicts and disposition."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Investigations

An investigation is Polaris's correlated analysis of an alert: the evidence it gathered, the reasoning it recorded, and the verdict it reached. Triage opens one investigation per alert. Use this view to follow the pipeline, read evidence, ask questions about a conclusion, and export a report.

In the Polaris navigation, select **Operations** > **Investigations** (`/console/polaris/investigations`).

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations.png" alt="Investigations list with status, verdict, confidence and the number of covered alerts"></picture><figcaption><p>Investigations opened for the Atlas alerts.</p></figcaption></figure>

## How an investigation works

| Stage | What happens |
| --- | --- |
| Triage | One investigation per alert, queued by severity then age. A threat-intel match moves it up the queue. |
| Correlate | Alerts that share entities or repeat the same behaviour are linked as signal or noise. |
| Deterministic enrichment | Entities are checked against threat intel, entity risk and environment memory before the model runs. |
| AI reasoning loop | The model works in a bounded session and may only request read-only evidence tools or conclude. Every tool call and result is a recorded step. Alert content stays inside untrusted fences. |
| Verdict | The model concludes with a verdict, a confidence and a severity assessment. |
| Disposition | Confident true positives escalate; confident benign verdicts auto-close when allowed; the rest await review. |
| Review & feedback | An analyst approves, overrides or sends back, and rates the verdict. |
| Report | The record exports as a report in several standards. |

### Evidence tools

`alert_details`, `investigation_lookup`, `rule_history`, `entity_risk`, `threat_intel_lookup`, `related_alerts`, `siem_query`, `siem_alerts`, `knowledge_search` and `environment_memory`. The `siem_query` tool runs StrikeQL over Atlas Telemetry (connector `atlas`) or the source platform's language on other connectors, with a lookback of 1 to 8,760 hours (default 24). See [StrikeQL](/docs/strikeql).

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-flow.svg" alt="An investigation moves from queued to running to awaiting_review, then to concluded or escalated; it can fail, and Send back for a fresh run returns it to queued."></picture><figcaption><p>Investigation states and the review loop.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Opened**, **Investigation**, **Status**, **Verdict**, **Confidence**, **Alerts** |
| Filters | **Opened**, **Status**, **Verdict**, **Search investigations** |
| Toolbar | **Approve reviews** for selected investigations awaiting review |
| Detail sections | **Verdict & summary**, **Ask Polaris**, **Reasoning timeline**, **Statistics**, **Entities**, **Linked alerts and investigations** |

## States and badges

| Status | Meaning |
| --- | --- |
| **Queued** | Waiting for an engine slot. |
| **Running** | The engine is working the investigation. |
| **Awaiting review** | Concluded; the conclusion applies only after a human decision. |
| **Concluded** | Closed with a final verdict. |
| **Escalated** | A true positive at or above the escalation confidence, handed to the SOC with a notification. |
| **Failed** | The run could not complete. |

| Verdict | Meaning |
| --- | --- |
| **True positive** | Malicious activity confirmed. |
| **False positive** | The alert fired on activity that is not what the rule describes. |
| **Benign true positive** | The activity happened and matches the rule, but is sanctioned. |
| **Inconclusive** | The evidence does not support a decision. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View investigations, Ask Polaris | `polaris_investigations:read` (**Polaris Investigations Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Rerun, escalate, give feedback | `polaris_investigations:manage` (**Polaris Investigations Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Approve, override, send back | `polaris_reviews:manage` (**Polaris Reviews Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Read an investigation](read-an-investigation.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [Export an investigation report](export-a-report.md)

## Related

- [Review Queue](../review-queue/README.md)
- [Settings](../settings/README.md)
- [Investigation and alert states](../reference/states.md)
