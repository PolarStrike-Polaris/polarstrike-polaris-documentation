---
description: "Find the alerts Polaris brought in from your SIEMs, filter them by severity, status and source, and close, suppress, reopen or investigate several at once."
tags: [Polaris, SIEM Alerts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# SIEM Alerts

**SIEM Alerts** lists every alert Polaris brought in from your connected SIEMs. Each alert keeps what the SIEM sent, a severity from 0 to 100 and the investigation Polaris opened for it. Use the page to find an alert, to see what is still open and to act on several alerts at once.

To open it, choose **Operations** in the bar under the top bar, then **SIEM Alerts**.

| You want to | Read |
| --- | --- |
| Find an alert | [Find an alert](#find-an-alert) |
| See only the most severe alerts | [Filter by severity](#filter-by-severity) |
| Close, suppress, reopen or investigate several alerts | [Act on several alerts at once](#act-on-several-alerts-at-once) |
| Bring in new alerts without waiting | [Poll the connectors now](#poll-the-connectors-now) |
| Work on one alert | [Triage an alert](triage-an-alert.md) |

## Find an alert

<figure><picture><source srcset="../.gitbook/assets/polaris-alerts-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alerts-list.webp" alt="The SIEM Alerts page with the search box, the Time range, Severity, Status and Source filters, the Poll connectors button and the alert table"></picture><figcaption><p>SIEM Alerts</p></figcaption></figure>

1. **Search alerts** finds alerts by their title, source, status or rule name.
2. **Time range** keeps the alerts Polaris brought in during the period you choose.
3. **Severity** keeps the alerts in one or more severity bands. See [Filter by severity](#filter-by-severity).
4. **Status** keeps the alerts in the statuses you choose, for example **New** and **Triaging** for the work still open.
5. **Source** keeps the alerts from one kind of SIEM. It lists the SIEMs you have connected and any source the loaded alerts come from.
6. **Poll connectors** asks every enabled connector for new alerts now. See [Poll the connectors now](#poll-the-connectors-now).
7. **Encoded PowerShell command line**, like every alert title, opens the alert. See [Triage an alert](triage-an-alert.md).

The table holds these columns:

| Column | What it shows |
| --- | --- |
| **Alert** | The alert's title as the SIEM sent it. |
| **Source** | The kind of SIEM it came from, for example **Atlas** or **Elastic**. |
| **Severity** | The severity band and the score from 0 to 100. Polaris puts every SIEM's own scale on this one scale, so alerts from different SIEMs sort together. |
| **Status** | Where the alert is in its work. See [States and verdicts](../reference/states.md#alert-statuses). |
| **Rule** | The rule that raised the alert. **Not reported** means the SIEM did not send a rule name. Alerts from Atlas always show **Not reported**. |
| **Fetched** | When Polaris brought the alert in. The table opens sorted by it, newest first. |

The page refreshes on its own every few seconds while any alert is **New** or **Triaging**, so statuses change in front of you as investigations run.

## Filter by severity

<figure><picture><source srcset="../.gitbook/assets/polaris-alerts-severity-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alerts-severity.webp" alt="The Severity filter open on the SIEM Alerts page, offering Critical (90+), High (70+), Medium and Low"></picture><figcaption><p>The Severity filter</p></figcaption></figure>

1. **Critical (90+)** keeps the alerts that score 90 to 100.
2. **High (70+)** keeps 70 to 89.
3. **Medium** keeps 40 to 69.
4. **Low (<40)** keeps everything under 40.

Each connector turns the SIEM's own severity into the score. For Atlas alerts, **critical** becomes 95, **high** 80, **medium** 55, **low** 30 and **info** 10. The alert page shows the SIEM's own word or number beside the score.

## Act on several alerts at once

<figure><picture><source srcset="../.gitbook/assets/polaris-alerts-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alerts-bulk.webp" alt="Two alerts selected on the SIEM Alerts page, with Investigate 2, Close, Suppress and Reopen above the table"></picture><figcaption><p>Two alerts selected</p></figcaption></figure>

1. **2 selected** appears above the table once you tick the box at the start of a row, and counts the rows you ticked. The box in the header ticks every alert on the page.
2. **Investigate 2**, with the number of alerts you selected, opens and runs an investigation for each selected alert that has none yet. An alert that already has one keeps it.
3. **Close** closes the selected alerts.
4. **Suppress** puts the selected alerts aside as noise.
5. **Reopen** sets closed or suppressed alerts back to **New**.

Polaris writes each new status back to the SIEM the alert came from. A message then says how many alerts changed. When some could not change, it names how many failed and why, for example an alert that already has that status.

## Poll the connectors now

Connectors ask their SIEM for new alerts on their own interval. **Poll connectors** asks every enabled connector at once, for example after you fix a connector or when you expect an alert. Point at the button to see how many connectors it will poll and when they last polled. While a poll runs, the button reads **Polling…**.

When it finishes, a message says how many connectors polled and how many new alerts arrived, and names any connector that failed.

## Who can do what

| Action | Permission |
| --- | --- |
| See the alerts | `polaris_alerts:read` |
| Close, suppress and reopen alerts | `polaris_alerts:manage` |
| Investigate alerts | `polaris_investigations:manage` |
| Poll the connectors | `polaris_connectors:manage` |

A button you may not use stays visible but cannot be selected. Point at it to read which permission it needs.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No alert source connected** | No enabled connector feeds the page. | Select **Add connector** and connect a SIEM. See [Connect an external SIEM](../siem-connectors/connect-a-siem.md). |
| **No alerts yet** | The connectors are ready, but no alert has arrived. | Select **Poll now**, or wait for the next poll. Check that the SIEM has alerts in the backfill period. |
| **No enabled connectors to poll: add or enable a SIEM connector first.** | Every connector is paused, or none exists. | Resume a connector on [SIEM Connectors](../siem-connectors/README.md). |
| A poll message names connectors that **failed** | A connector could not reach its SIEM or was refused. | Open the connector on **SIEM Connectors** and read its **Poll history**. |
| A message says some alerts **failed** after an action on several | Those alerts could not take the new status. | Read the reasons in the message and act on those alerts one by one. |

## Next steps

- [Triage an alert](triage-an-alert.md)
- [Investigations](../investigations/README.md)
- [States and verdicts](../reference/states.md)
