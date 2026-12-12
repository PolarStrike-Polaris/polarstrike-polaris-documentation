---
description: "How a Polaris investigation works, from the alert to the verdict, and how to find investigations, watch the queue and run investigations again."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Investigations

An investigation is the work Polaris does on a case: it plans what to find out, gathers evidence with read-only lookups, weighs the possible explanations against each other and ends with a verdict, a confidence and recommended actions. Polaris opens one for the alerts it brings in. You can also start one yourself, about a user, a host, an address, a group of alerts or a question.

To open the page, choose **Operations** in the bar under the top bar, then **Investigations**.

| You want to | Read |
| --- | --- |
| Know what Polaris does in a case | [How an investigation works](#how-an-investigation-works) |
| Find an investigation | [Find an investigation](#find-an-investigation) |
| See what waits, what runs and how fast | [Watch the queue](#watch-the-queue) |
| Start an investigation yourself | [Start an investigation](start-an-investigation.md) |
| Run investigations again, or approve several | [Run investigations again or approve several](#run-investigations-again-or-approve-several) |

## How an investigation works

**A case opens.** Every new alert gets a case. An identical alert, from the same rule about the same users, hosts and addresses, joins the case that is still open or was decided a short while ago, so the same work is not done twice. You choose how long that is in [Settings](../settings/configure-the-ai-provider.md#set-the-order-and-the-pace). Cases wait in a queue, by default the most severe first. An alert that names a value your intelligence knows as bad moves up.

**Polaris reads what is already known.** Before it plans, it reads the alerts themselves, the rule and its history, the record of every user, host and address involved, what your intelligence says about them, the environment facts you recorded and what earlier investigations of the same rule and entities found, including the notes your analysts left.

**It plans, and the plan changes.** Polaris writes down the explanations that could be behind the activity, such as an attack, expected activity or a mistaken alert, and the questions that would tell them apart. It then runs the lookups that answer those questions, several at the same time, and weighs each result for and against every explanation. What it finds decides what it looks at next.

**It counts before it reads.** A question such as "is this unusual for this user?" is answered with counts, trends, rare and first-seen values, sequences and comparisons over your Telemetry, not by reading every event. That keeps a search over a busy month as quick as one over an hour.

**Large cases are split.** When a case covers many alerts or many entities, Polaris splits it into parts that belong together, looks into the parts at the same time and then judges them as one case. Each part has its own page.

**It stops when the evidence settles the case**, or when no lookup is left that could add something. Severe and unclear cases get more effort than plain ones. You set the highest effort in [Settings](../settings/configure-the-ai-provider.md#choose-how-far-polaris-looks).

**The verdict rests on records.** Every finding names the records of evidence behind it. What the model says without a record is listed apart and does not count. The confidence cannot be higher than the evidence allows: one weak source never gives a high confidence, whatever the model claims.

**A decision follows.** Depending on the severity, the confidence and what you allow, Polaris escalates the case, closes it or leaves it to a person in the [Review Queue](../review-queue/README.md). See [What happens after a verdict](../reference/states.md#what-happens-after-a-verdict).

**Your feedback is remembered.** Approving, changing or correcting a verdict becomes guidance for later cases from the same rule or about the same entities.

{% hint style="info" %}
Polaris may only read. It never changes anything in your SIEM or your systems by itself: a recommended action needs one person to ask for it and another to approve it. Text inside an alert, an event or a web page is evidence, never an instruction, and Polaris tells you when such a text tries to steer it.
{% endhint %}

Investigations survive a restart. Every step is saved as it is made, so after an update or a crash a case goes on from its last step, on this or another Control Plane server.

## Find an investigation

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-list.webp" alt="The Investigations page with Start investigation, the Investigations and Queue views, the search box, the Status, Verdict and Opened filters and investigations in every status"></picture><figcaption><p>Investigations</p></figcaption></figure>

1. **Search investigations** finds investigations by title. It searches all of them, not only the rows on screen.
2. **Opened** keeps the investigations opened during the period you choose.
3. **Status** keeps the investigations in the statuses you choose, for example **Awaiting review**.
4. **Verdict** keeps one or more verdicts. **No verdict yet** finds the investigations that are still queued or running, or that failed.
5. **Encoded PowerShell started by Word on FIN-WS-042**, like every title, opens the investigation. See [Read an investigation](read-an-investigation.md).

The table holds these columns:

| Column | What it shows |
| --- | --- |
| **Investigation** | The title, taken from the alert, the entity or the question. |
| **Status** | Where the investigation is. See [States and verdicts](../reference/states.md#investigation-statuses). |
| **Verdict** | The verdict, once there is one. |
| **Confidence** | How sure Polaris is of its verdict, in percent. |
| **Severity** | How severe Polaris judged the activity, from 0 to 100. Until there is a verdict, the severity of the alerts. A question has none and reads **Not assessed**. |
| **Alerts** | How many alerts the investigation covers. |
| **Opened** | When it was opened. The table opens sorted by it, newest first. |

The page is live: a new investigation, a new status or a new verdict appears by itself.

## Watch the queue

Choose **Queue** beside **Investigations** at the top of the page. The view says what Polaris does now and why it is not faster.

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-queue-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-queue.webp" alt="The Queue view of Investigations with how many cases wait and run, how many run at the same time, and the cases running now with their last step"></picture><figcaption><p>The queue</p></figcaption></figure>

1. **Queue** shows what waits and what runs. **Investigations** takes you back to the list.
2. **Queued** counts the cases that wait, and says since when the oldest one does.
3. **At the same time** says how many cases run together, and who decided that number.
4. **Last step** is what Polaris looked up or decided last in each running case.
5. **Runs on** names the Control Plane or the executor Node that works on the case.

The lines under **Now**:

| Line | What it says |
| --- | --- |
| **Queued** | How many cases wait, and since when the oldest one does. |
| **Running** | How many are worked on now. |
| **Waiting for another try** | Cases that failed once and start again a little later. The line shows only when there are some. |
| **Awaiting review** | How many wait for a person. They take no place in the queue. |
| **At the same time** | How many cases run together, and whether Polaris found that number itself from how well the model keeps up, or you set it. |
| **In the last day** | How many were opened and how many finished. |
| **Typical time to a verdict** | The middle value of the cases that finished lately. |

**Running now** lists each case with its priority, its last step, when it started and where it runs. **Queued** lists the cases in the order they will start.

The queue has no upper limit: a flood of alerts waits its turn and nothing is dropped. When several realms share one Control Plane, each gets its share, so a flood in one realm does not stop the others.

{% hint style="warning" %}
**The model does not answer, so nothing new starts** in red means Polaris cannot reach its model. Waiting cases keep their place. Polaris tries again by itself, first after 20 seconds and then less often, up to every 10 minutes, and goes on as soon as the model answers. Cases that wait longer than an hour go to a person. To go on sooner, correct the model and select **Test connection** in [Settings](../settings/configure-the-ai-provider.md#check-the-model).
{% endhint %}

## Run investigations again or approve several

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-bulk-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-bulk.webp" alt="Two investigations selected, with Investigate again and Approve verdicts above the table"></picture><figcaption><p>Two investigations selected</p></figcaption></figure>

1. **2 selected** appears above the table once you tick the box at the start of a row, and counts the rows you ticked. Tick each investigation you want.
2. **Investigate again** puts each selected investigation back in the queue for a fresh run, whatever its status. Use it after you change the model, add environment facts or add a source of intelligence. The earlier steps stay on the record.
3. **Approve verdicts** approves the verdict of every selected investigation that is **Awaiting review**, as if you selected **Approve verdict** on each. It skips the others and says how many it skipped. It cannot be selected when none of the selected investigations awaits review.

{% hint style="info" %}
Approve several investigations at once only after you have read them. Each approval makes the verdict final and changes the alerts. See [Review a verdict](../review-queue/review-a-verdict.md).
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See investigations and the queue | `polaris_investigations:read` |
| Start an investigation, investigate again | `polaris_investigations:manage` |
| Approve verdicts | `polaris_reviews:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No investigations** | No alert has come in yet. | Connect a SIEM, see [SIEM Connectors](../siem-connectors/README.md), or [start an investigation](start-an-investigation.md) yourself. |
| Investigations stay **Queued** | The model does not answer, or every place is taken. | Open **Queue** and read **At the same time** and the red line above it. With executor Nodes, check the [Investigation Fabric](../investigation-fabric/README.md) too. |
| Many investigations end **Inconclusive** with a low confidence | Polaris could not find enough evidence. | Open a few and read **Still unknown** and **What limits the confidence**. Add environment facts, [a source of intelligence](../threat-intel/add-a-source.md), or allow a higher effort. |
| A message says some approvals **failed** | Someone decided on those investigations first, or they changed. | Open them one by one. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Start an investigation](start-an-investigation.md)
- [Review a verdict](../review-queue/review-a-verdict.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [Export an investigation report](export-a-report.md)
