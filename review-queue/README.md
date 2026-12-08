---
description: "The Review Queue lists the investigations whose AI conclusion waits for a person to approve it, override it or send it back."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Review Queue

The **Review Queue** lists the investigations whose conclusion waits for a person. Polaris acts on its own only when it is confident enough and you allow it; everything else lands here. Nothing happens to the alert until someone approves the verdict, replaces it or sends the investigation back for a fresh run.

To open it, choose **Operations** in the bar under the top bar, then **Review Queue**.

1. **Waits for review.** The verdict was not confident enough to act on, the AI analyst could not run, or Polaris found something in the evidence that did not add up.
2. **Read the evidence.** Open the investigation and read the summary, the timeline, the entities and the linked alerts.
3. **Decide.** Approve the verdict, override it with your own, or send it back with guidance.
4. **Alert updated.** A final verdict changes the alert's status, and Polaris writes it back to the SIEM.

## Work the queue

<figure><picture><source srcset="../.gitbook/assets/polaris-review-queue-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-queue.webp" alt="The Review Queue listing the investigations that wait for a decision, with their AI verdict, confidence, alerts and age"></picture><figcaption><p>The Review Queue</p></figcaption></figure>

1. **Search the queue** finds investigations by title or verdict.
2. **AI verdict** keeps the investigations whose AI analyst proposed the verdicts you choose. The column of the same name shows the proposed verdict, for example **Inconclusive**.
3. **Age** says how long ago the investigation was opened. The queue opens with the oldest first, so the longest wait is on top.

**No AI verdict** in the **AI verdict** column means the AI analyst did not run, for example because the model did not answer, and you decide on your own.

Select a title to open the investigation and decide. See [Review an AI verdict](review-a-verdict.md).

**Confidence** is how sure the AI analyst is of its verdict, and **Alerts** how many alerts the investigation covers.

## Who can do what

| Action | Permission |
| --- | --- |
| Open the queue and decide | `polaris_reviews:manage` |
| Say whether a verdict was right | `polaris_investigations:manage` |

Without `polaris_reviews:manage`, **Review Queue** is missing from the navigation.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing to review** | No investigation waits for a decision. | Nothing to do. Select **Open investigations** to see the others. |
| The queue holds fewer investigations than **Awaiting review** on the Overview | The queue shows the first 50 investigations that wait. | Decide on those first, or filter **Investigations** by **Awaiting review** to see them all. |
| Many investigations wait with **No AI verdict** | The model cannot be reached. | Check the model in [Choose the model Polaris uses](../settings/configure-the-ai-provider.md), then select them on **Investigations** and use **Re-investigate**. |

## Next steps

- [Review an AI verdict](review-a-verdict.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [States and verdicts](../reference/states.md#review-decisions)
