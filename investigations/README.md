---
description: "How a Polaris investigation works, from triage to verdict and review, and how to find investigations and run them again."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Investigations

An investigation is the work Polaris does on an alert: it gathers evidence with read-only searches, records every step and ends with a verdict, a confidence and recommended actions. Polaris opens one for every alert it brings in. **Investigations** lists them all, so you can follow the pipeline, find a verdict and run an investigation again.

To open it, choose **Operations** in the bar under the top bar, then **Investigations**.

## How an investigation works

1. **Triage.** Every alert gets its own investigation. Investigations wait in a queue and run in the **Order** you choose in [Settings](../settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own), by default the most severe first. An alert that names a confirmed indicator moves up.
2. **Correlate.** Polaris finds the other alerts that share a user, host or other value with this one, or that repeat the same rule within 24 hours, and records why each is linked. Links give context; they never merge investigations.
3. **Enrich.** Before any AI runs, Polaris adds the rule's history over the last 30 days and the environment facts you recorded.
4. **AI reasoning loop.** The AI analyst may only read: search Telemetry, look up an entity's risk, the rule's history, your environment facts and the knowledge base. Every search and its result becomes a step on the **Reasoning timeline**. Text inside an alert is treated as evidence, never as an instruction.
5. **Verdict.** The analyst ends with a verdict, a confidence, a severity and recommended actions. When the model fails or cannot be reached, Polaris never invents a verdict: the investigation waits for a person.
6. **Disposition.** Polaris escalates a confident true positive, closes a confident benign verdict when you allow it, and sends everything else to the [Review Queue](../review-queue/README.md). See [States and verdicts](../reference/states.md#what-happens-after-a-verdict).
7. **Review and feedback.** A person approves, overrides or sends back the conclusion, and says whether the verdict was right. That feedback guides later runs of the same rule.

The investigation page explains the same stages under **How an investigation works: every stage, in order** on its **Reasoning timeline**.

## Find an investigation

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-list.webp" alt="The Investigations page with the search box, the Opened, Status and Verdict filters and investigations in every status"></picture><figcaption><p>Investigations</p></figcaption></figure>

1. **Search investigations** finds investigations by title, status or verdict.
2. **Opened** keeps the investigations opened during the period you choose.
3. **Status** keeps the investigations in the statuses you choose, for example **Awaiting review**.
4. **Verdict** keeps one or more verdicts. **No verdict yet** finds the investigations that are still queued or running, or that failed.
5. **LSASS memory access**, like every title, opens the investigation. See [Read an investigation](read-an-investigation.md).

The table holds these columns:

| Column | What it shows |
| --- | --- |
| **Investigation** | The title, taken from the alert. |
| **Status** | Where the investigation is. See [States and verdicts](../reference/states.md#investigation-statuses). |
| **Verdict** | The verdict, once there is one. |
| **Confidence** | How sure the AI analyst is of its verdict, in percent. |
| **Alerts** | How many alerts the investigation covers. |
| **Opened** | When it was opened. The table opens sorted by it, newest first. |

The page refreshes every few seconds while any investigation is **Queued** or **Running**.

## Run investigations again or approve several

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-bulk.webp" alt="Two investigations selected, with Re-investigate 2 and Approve reviews above the table"></picture><figcaption><p>Two investigations selected</p></figcaption></figure>

1. **2 selected** appears above the table once you tick the box at the start of a row, and counts the rows you ticked. Tick each investigation you want.
2. **Re-investigate 2**, with the number you selected, puts each investigation back in the queue for a fresh run, whatever its status. Use it after you fix the model, add environment facts or change the budget. The earlier steps stay on the timeline.
3. **Approve reviews** approves the AI verdict of every selected investigation that is **Awaiting review**, as if you selected **Approve conclusion** on each. It skips the others and says how many it skipped. It cannot be selected when none of the selected investigations awaits review.

{% hint style="info" %}
Approve several investigations at once only after you have read them. Each approval makes the verdict final and changes the alert. See [Review an AI verdict](../review-queue/review-a-verdict.md).
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See investigations | `polaris_investigations:read` |
| Re-investigate | `polaris_investigations:manage` |
| Approve reviews | `polaris_reviews:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No investigations** | No alert has come in yet. | Connect a SIEM. See [SIEM Connectors](../siem-connectors/README.md). |
| Investigations stay **Queued** | Nothing runs investigations, or every slot is busy. | Check **At once** and **Runs on** in [Settings](../settings/README.md), and the [Investigation Fabric](../investigation-fabric/README.md). |
| Many investigations end **Inconclusive** with a low confidence | The model could not find enough evidence, or cannot reach your Telemetry. | Read a few timelines. Add environment facts, or raise **Searches per investigation**. |
| A message says some approvals **failed** | Someone decided on those investigations first, or they changed. | Reload the page and open them one by one. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [Export an investigation report](export-a-report.md)
