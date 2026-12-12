---
description: "Approve a verdict from Polaris, change it, or have the case investigated again with a hint, and say whether a verdict was right."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Review a verdict

An investigation that is **Awaiting review** needs one decision from a person. Read what it found, then approve the verdict, change it, or have the case investigated again. Your decision changes the alerts and is written back to the SIEM.

Open the investigation from the [Review Queue](README.md), or from **Investigations** filtered to **Awaiting review**. Read it first: see [Read an investigation](../investigations/read-an-investigation.md).

| You want to | Read |
| --- | --- |
| Accept the verdict | [Decide](#decide) |
| Put your own verdict in its place | [Change the verdict](#change-the-verdict) |
| Have Polaris look again with your hint | [Investigate again](#investigate-again) |
| Tell Polaris whether a verdict was right | [Say whether the verdict was right](#say-whether-the-verdict-was-right) |

## Decide

<figure><picture><source srcset="../.gitbook/assets/polaris-review-decision-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-decision.webp" alt="An investigation awaiting review with the line This case waits for your decision and the Approve verdict, Change verdict and Investigate again buttons"></picture><figcaption><p>Decide on a case</p></figcaption></figure>

1. **This case waits for your decision** appears at the top of the investigation and says why Polaris did not decide it alone, for example that it was not confident enough. The alerts stay as they are until you decide.
2. **Approve verdict** makes the verdict final. It cannot be selected when Polaris reached no verdict: set one, or investigate again.
3. **Change verdict** puts your own verdict in its place. Without a verdict, the button reads **Set verdict**. See [Change the verdict](#change-the-verdict).
4. **Investigate again** starts the case from the beginning. See [Investigate again](#investigate-again).

When a verdict becomes final, the investigation and its alerts change:

| Final verdict | Investigation | Alerts |
| --- | --- | --- |
| **True positive** | **Escalated** | **Escalated** |
| **False positive** or **Benign true positive** | **Concluded** | **Closed** |
| **Inconclusive** | **Concluded** | **Investigated** |

The decision and your note are added to the **Record** of the case.

Before you decide, read **Not backed by evidence**, **What limits the confidence** and **Still unknown** under the verdict. They say where the case is weak.

To approve several investigations you have already read, tick them on **Investigations** and select **Approve verdicts**. See [Investigations](../investigations/README.md#run-investigations-again-or-approve-several).

## Change the verdict

<figure><picture><source srcset="../.gitbook/assets/polaris-review-override-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-override.webp" alt="The Change the verdict sheet with the verdict list, the Why box and the Save verdict button"></picture><figcaption><p>Change the verdict</p></figcaption></figure>

1. **Verdict**: choose **True positive**, **False positive**, **Benign true positive** or **Inconclusive**. See [Verdicts](../reference/states.md#verdicts).
2. **Why**: say what makes this the right verdict. It is required, because Polaris remembers it for later cases from the same rule.
3. **Save verdict** makes your verdict final.

## Investigate again

<figure><picture><source srcset="../.gitbook/assets/polaris-review-send-back-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-send-back.webp" alt="The Investigate again sheet with the note box and the Start again button"></picture><figcaption><p>Investigate again</p></figcaption></figure>

1. **Note (optional)**: what Polaris should look at, for example "Check whether the service account signed in from anywhere else that night." A note is what makes the new run better.
2. **Start again** puts the case back in the queue.

The new run starts without a verdict. The steps of the earlier run stay on the **Record**, so you can compare the two.

## Say whether the verdict was right

Under any verdict, **Was this verdict right?** offers **Yes** and **No**. The number beside each is how many people chose it. **No** asks why. Polaris reads your answer before it judges the next case from the same rule, and disagreements count in **Noisiest rules** on the [Overview](../overview/README.md#find-noisy-rules). See [Read an investigation](../investigations/read-an-investigation.md#say-whether-the-verdict-was-right).

## Who can do what

| Action | Permission |
| --- | --- |
| Approve, change or investigate again | `polaris_reviews:manage` |
| Say whether a verdict was right | `polaris_investigations:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that the investigation does not wait for a review | Someone decided first. | The page shows the decision. Nothing to do. |
| **Approve verdict** cannot be selected | The case has no verdict. | Select **Set verdict** or **Investigate again**. |
| The buttons cannot be selected and name a permission | Your role lacks `polaris_reviews:manage`. | Ask an administrator. See [Permissions](../reference/permissions.md). |

## Next steps

- [Export an investigation report](../investigations/export-a-report.md)
- [Indicators](../indicators/README.md)
- [States and verdicts](../reference/states.md)
