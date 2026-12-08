---
description: "Read a Polaris investigation: its verdict and summary, every step on the reasoning timeline with the searches it ran, its statistics, entities and linked alerts."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Read an investigation

The investigation page holds everything Polaris found about an alert and how it got there. Every search and every result is a step on the record, so you can check the verdict against its evidence before you act on it or review it.

Open an investigation from **Investigations**, from the **Review Queue**, or with **View investigation** on an alert.

| You want to | Read |
| --- | --- |
| Read the verdict and what to do next | [Read the verdict](#read-the-verdict) |
| Tell Polaris whether the verdict was right | [Say whether the verdict was right](#say-whether-the-verdict-was-right) |
| Check every step and search | [Follow the reasoning timeline](#follow-the-reasoning-timeline) |
| See how long the run took and why | [Check the statistics](#check-the-statistics) |
| See the alerts and investigations around it | [See linked alerts and investigations](#see-linked-alerts-and-investigations) |

## Read the verdict

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-page.webp" alt="An escalated investigation with Export report, where it ran, its time, confidence, severity, correlated alerts and tokens, the page sections, the verdict summary, the recommended actions and the feedback buttons"></picture><figcaption><p>An investigation</p></figcaption></figure>

1. **Export report** saves the investigation as a report or a file for another tool. See [Export an investigation report](export-a-report.md).
2. **Ran on the Control Plane** says where the investigation ran: the Control Plane, or the executor Node it names. Beside it, when the investigation was opened and the model that reasoned. The badges beside the title give the status, the verdict and, once a person decided, the review decision.
3. **Total time** is how long the investigation took from opening to verdict, with the time spent reasoning below it. While it runs, the figure reads **Elapsed**.
4. **Confidence** is how sure the AI analyst is of its verdict, and **Severity assessment** how severe it judged the activity, from 0 to 100. Both read **Not assessed** until there is a verdict.
5. **Correlated alerts** counts the other alerts linked to this one. **Tokens** counts what the model read and wrote, with the number of model rounds below it.
6. The section list jumps to each section, grouped under **Verdict**, **Reasoning** and **Evidence**. The section you are reading is highlighted.
7. **Verdict & summary** gives the AI analyst's account of what happened, then **Recommended actions**: what to do next, for example isolate a host or reset an account.
8. **Was this verdict right?** asks for your feedback. See [Say whether the verdict was right](#say-whether-the-verdict-was-right).

Until the investigation ends, the summary reads **No conclusion yet**. When it waits for a person, a box under the summary offers **Approve conclusion**, **Override verdict** and **Send back for a fresh run**. See [Review an AI verdict](../review-queue/review-a-verdict.md).

The page refreshes by itself while the investigation is **Queued** or **Running**.

## Say whether the verdict was right

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-feedback-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-feedback.webp" alt="The feedback line of an investigation with Agree, and the Disagree box open asking why the verdict is wrong, with Submit and Cancel"></picture><figcaption><p>Say whether the verdict was right</p></figcaption></figure>

1. **Agree** records at once that the verdict was right. The number beside it counts the people who agreed.
2. **Disagree** opens a box: write why the verdict is wrong. A reason is required.
3. **Submit** records your feedback. The message **Feedback recorded: it feeds the tuning insights** confirms it.
4. **Cancel** closes the box without recording anything.

Feedback does not change the verdict. It becomes guidance for later investigations of alerts from the same rule, it is added to the **Reasoning timeline**, and disagreements count in **Noisiest rules** on the [Overview](../overview/README.md#find-noisy-rules). To change the verdict itself, review it. See [Review an AI verdict](../review-queue/review-a-verdict.md).

## Follow the reasoning timeline

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-timeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-timeline.webp" alt="A search step on the Reasoning timeline of an investigation with the executed query, Open result in Discover and the number of matching events"></picture><figcaption><p>The Reasoning timeline</p></figcaption></figure>

1. **Executed query** shows a search the AI analyst ran, exactly as it ran.
2. **Open result in Discover** opens the same search in Atlas Discover in a new tab, so you can see the events yourself. It appears for searches in Atlas Telemetry.
3. **45 matching events** is what the search found. Beside it: how many events came back to the analyst, for example **20 returned**, and how long the search took. A count of zero shows in red, and a hint may explain why nothing matched.

At the top of the timeline, **How an investigation works: every stage, in order** explains each stage of the run. See [Investigations](README.md#how-an-investigation-works).

Each step shows its number, what kind of step it is, how long it took, its title and what it concluded. Steps are only ever added, never changed, so the timeline is the full record of the run, including feedback and review decisions. While the investigation runs, a line above the steps says what the AI analyst is doing now.

## Check the statistics

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-statistics-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-statistics.webp" alt="The Statistics section of an investigation with the model and tool times, the rounds and attempts, and the Time in each state, Tool executions and Per tool views"></picture><figcaption><p>Statistics</p></figcaption></figure>

1. **Time to first model response** is how long the model took to answer the first time. **Model time (total)** and **Tool time (total)** beside it split the run between thinking and searching.
2. **LLM rounds** counts the times the AI analyst went back to the model. **Attempts** counts how many times a run started; more than 1 means a run was cut off and tried again. **Total wall** is the whole run from start to end.
3. **Time in each state**, **Tool executions** and **Per tool** switch the view below the figures. **Time in each state** lists every state the investigation went through and how long it stayed in each; **Tool executions** lists every search and lookup with its duration; **Per tool** sums the calls, the total, the average and the longest time for each tool.

Use the statistics to see why a run was slow: a long **Time to first model response** points at the model, a long **Tool time (total)** at the searches.

## See linked alerts and investigations

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-links-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-links.webp" alt="The Linked alerts and investigations section with the Correlated alerts and Related investigations views, the Class filter and why each alert is linked"></picture><figcaption><p>Linked alerts and investigations</p></figcaption></figure>

1. **Correlated alerts** and **Related investigations** switch the view. **Correlated alerts** lists the other alerts linked to this one, closest in time first; **Related investigations** lists the investigations of those alerts, with their status and verdict.
2. **Class** keeps **Signal**, alerts from other rules that add evidence, or **Noise**, the same rule firing again and again on these users and hosts. **Time range**, **Severity** and **Link** filter further.
3. **Why linked** explains each link, for example the user or host the two alerts share. **Link** says whether they share **Shared entities** or show the **Same behaviour**, the same rule firing again within 24 hours.

Links give context; they never merge investigations, and each linked alert keeps its own investigation.

The **Entities** section above lists the users, hosts, addresses and files the investigation's alerts name, with the same columns and filters as the [Entities](../entities/README.md) page.

## Who can do what

| Action | Permission |
| --- | --- |
| Read an investigation | `polaris_investigations:read` |
| Agree or disagree with a verdict | `polaris_investigations:manage` |
| Open result in Discover | `discover:read`, with Atlas |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No steps recorded yet** | The investigation is waiting in the queue. | Wait. The timeline fills in once it runs. |
| **No conclusion yet** | The investigation is still running, or it failed. | Follow the **Reasoning timeline** to see where it is. |
| A search shows **0 matching events** in red | The search found nothing, perhaps because the field or the time window does not match your Telemetry. | Read the hint under the search. Recording environment facts helps the next run. See [Record an environment fact](../settings/record-an-environment-fact.md). |
| **No state record** | The investigation ran before Polaris recorded states. | Nothing to do. New runs record every state. |
| **No correlated alerts** | No other alert shares a user, host or other value with this one, or repeats its rule. | Nothing to do. |

## Next steps

- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [Export an investigation report](export-a-report.md)
