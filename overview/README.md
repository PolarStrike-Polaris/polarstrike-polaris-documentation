---
description: "Read the Polaris Overview: open alerts, the investigation pipeline, the review backlog, verdicts, noisy rules, outcomes and the weekly digest."
tags: [Polaris, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Overview

The Overview shows the state of the AI SOC on one page: how many alerts are open, where investigations are, how many conclusions wait for a person, what the verdicts were and which rules make the most noise. Open it at the start of a shift and when you tune your Detection Rules.

To open it, choose **Operations** in the bar under the top bar, then **Overview**.

| You want to | Read |
| --- | --- |
| See the queue and the pipeline at a glance | [Read the headline panels](#read-the-headline-panels) |
| See how alerts and investigations spread across their states | [Read the states, noisy rules and outcomes](#read-the-states-noisy-rules-and-outcomes) |
| Find the rules that make the most noise | [Find noisy rules](#find-noisy-rules) |
| Report the week to your team | [Read the states, noisy rules and outcomes](#read-the-states-noisy-rules-and-outcomes) |

## Read the headline panels

<figure><picture><source srcset="../.gitbook/assets/polaris-overview-panels-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-overview-panels.webp" alt="The Polaris Overview with the Open alerts, Awaiting review and Closed by the engine panels, the alerts and outcomes per day chart, the verdicts chart and the Export button"></picture><figcaption><p>The top of the Overview</p></figcaption></figure>

1. **Open alerts** counts the alerts that are **New** or **Triaging**, the work still open. Select a panel to open the list behind it, here **SIEM Alerts** filtered to those two statuses.
2. **Awaiting review** counts the conclusions that apply only after a person decides. It opens the [Review Queue](../review-queue/README.md). The number turns amber when anything waits.
3. **Closed by the engine** is the share of the last 30 days' decisions that Polaris made on its own, without a person.
4. **Alerts and outcomes per day (count)** shows, for each of the last 14 days in UTC, how many alerts came in, how many investigations concluded and how many were escalated.
5. **Verdicts of concluded investigations (count)** splits the concluded investigations by verdict. Select a slice to open the investigations with that verdict.
6. **Export** downloads the page as a PDF report.

The six panels at the top:

| Panel | What it counts |
| --- | --- |
| **Open alerts** | Alerts that are **New** or **Triaging**. |
| **Active investigations** | Investigations that are **Queued** or **Running**. |
| **Awaiting review** | Conclusions that wait for a person. |
| **Connectors** | Enabled connectors out of all connectors, and how many are degraded. The panel turns red when one is degraded. |
| **Time to conclude** | The average time an investigation took, over the investigations concluded in the last 7 days. |
| **Closed by the engine** | The share of decisions in the last 30 days that Polaris took on its own. |

**Updated** next to **Export** says how fresh the numbers are. The page refreshes on its own.

## Read the states, noisy rules and outcomes

<figure><picture><source srcset="../.gitbook/assets/polaris-overview-states-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-overview-states.webp" alt="The Alerts by state and Investigations by state charts, the Noisiest rules panel, and the Operating outcomes and Weekly digest panels with the Copy as Markdown button"></picture><figcaption><p>States, noisy rules and outcomes</p></figcaption></figure>

1. **Alerts by state (count)** shows how many alerts are in each status, from **New** to **Suppressed**. Select a bar to open **SIEM Alerts** filtered to that status.
2. **Investigations by state (count)** does the same for investigations. **In review** is the bar for investigations that are **Awaiting review**.
3. **Noisiest rules** lists the rules that raised the most alerts in the last 30 days. The badge gives each rule's false positive share. See [Find noisy rules](#find-noisy-rules).
4. **Operating outcomes** sums up what Polaris did for the SOC: alerts escalated in the last 7 days, how often reviewers agreed with the AI verdict, an estimate of the analyst time saved, and the share of alerts that got an investigation.
5. **Weekly digest** gives the figures of the last 7 days: alerts fetched, investigations concluded and escalated, decisions Polaris took on its own and those people took, analyst agreement and time reclaimed.
6. **Copy as Markdown** copies the whole digest, with the verdicts of the week and the noisiest rules, so you can paste it into a report or a chat.

What each status means is in [States and verdicts](../reference/states.md). **Time reclaimed** and **Analyst time reclaimed** are estimates: each decision Polaris took on its own counts as 25 minutes of manual triage.

## Find noisy rules

For each rule, **Noisiest rules** gives the number of alerts in the last 30 days, how many investigations found false and true positives, and what analysts said about the verdicts. A rule whose alerts mostly turn out harmless is a rule to tune.

The badge on the right is the rule's false positive share:

| Badge | Meaning |
| --- | --- |
| **No verdicts** | No investigation of this rule's alerts has a true or false positive verdict yet. |
| A share, such as **25% false positive** | The share of false positives among this rule's true and false positives. The badge turns amber from 40%. |
| A share with **tune**, such as **75% false positive, tune** | 70% or more. The rule mostly fires on harmless activity: tune it in the SIEM that runs it. |

## Who can do what

| Action | Permission |
| --- | --- |
| Open the Overview | `polaris_alerts:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No alert source connected** instead of the panels | No connector exists and no alert has come in yet. | Select **Configure connectors** and connect a SIEM. See [Connect an external SIEM](../siem-connectors/connect-a-siem.md). |
| **No digest yet** | Polaris has not been running for a full week. | Wait. The first digest appears after a week of activity. |
| **No rule produced an alert in the last 30 days.** | No alert came in during the last 30 days. | Check the connectors on [SIEM Connectors](../siem-connectors/README.md). |
| **Connectors** says some are **degraded** | A connector's last poll failed. | Open the connector on **SIEM Connectors** and read its **Poll history**. |

## Next steps

- [SIEM Alerts](../siem-alerts/README.md)
- [Review Queue](../review-queue/README.md)
- [States and verdicts](../reference/states.md)
