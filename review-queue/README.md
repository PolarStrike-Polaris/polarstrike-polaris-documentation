---
description: "The Review Queue lists the investigations whose verdict waits for a person to approve it, change it or have the case investigated again."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Review Queue

The **Review Queue** lists the investigations that wait for a person. Polaris acts on its own only as far as you allow it for each severity; everything else lands here. Nothing happens to the alerts until someone approves the verdict, changes it or has the case investigated again.

To open it, choose **Operations** in the bar under the top bar, then **Review Queue**.

A case waits here for one of these reasons:

| Reason | What it means |
| --- | --- |
| Your settings leave the decision to a person | For this severity, or for closing an alert. See [Choose what Polaris decides alone](../settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own). |
| The confidence is below what you ask for | The evidence does not settle the case. |
| Something in the case did not add up | For example, the verdict and the summary disagree, a finding has no record, or a text in the evidence tried to steer Polaris. The case says which. |
| There is no verdict | The model could not be reached for an hour, or gave no usable answer after three attempts. |

## Work the queue

<figure><picture><source srcset="../.gitbook/assets/polaris-review-queue-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-queue.webp" alt="The Review Queue listing the investigations that wait for a decision, with the verdict from Polaris, the confidence, the severity, the alerts and when each was opened"></picture><figcaption><p>The Review Queue</p></figcaption></figure>

1. **Search the queue** finds investigations by title.
2. **Verdict** keeps the investigations with the verdicts you choose. **Verdict from Polaris** shows the proposed verdict. **No verdict. You decide.** means Polaris could not reach one.
3. **Opened** says how long ago the case was opened. The queue starts with the oldest first, so the longest wait is on top.

Select a title to read the case and decide. See [Review a verdict](review-a-verdict.md).

The queue shows every case that waits, a page at a time, and changes by itself when a case arrives or is decided.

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
| Many cases wait without a verdict | The model could not be reached for a while. | Correct the model, see [Check the model](../settings/configure-the-ai-provider.md#check-the-model). Then tick the cases on **Investigations** and select **Investigate again**. |
| Too many cases wait for a decision you always approve | Polaris may not decide those alone yet. | Allow it for that severity in [Settings](../settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own), or record what is normal as an [environment fact](../settings/record-an-environment-fact.md). |

## Next steps

- [Review a verdict](review-a-verdict.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [States and verdicts](../reference/states.md#review-decisions)
